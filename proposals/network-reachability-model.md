# Proposal: Network Reachability Model for Attack Paths

- **Status:** Draft
- **Related:** [attack-path-analysis.md](attack-path-analysis.md)
- **Scope:** [kubescape](https://github.com/kubescape/kubescape) CLI & attack-path engine 
## Summary

[attack-path-analysis.md](attack-path-analysis.md) marks LoadBalancer and NodePort exposure paths as `Certain=false` pending external network information. Meanwhile, `cmd/mcpserver/` already implements partial reachability checks (`network_reachability.go`, `cni_policy_test.go`, `service_exposure.go`, `reference_grants.go`), but lacks a unified reachability graph model and policy semantics specification.

This proposal defines a canonical **network reachability graph** that models Kubernetes `NetworkPolicy`, `CiliumNetworkPolicy` / `CiliumClusterwideNetworkPolicy`, Calico CRDs, `Ingress`, and `Gateway API` (`ReferenceGrant`), along with explicit rules for `Allow`, `Deny`, `Unknown` (`Certain=false`), and default-allow vs. default-deny behavior.

## Motivation

- **False-positive / uncertain attack paths:** Without modeling CNI policies and Gateway/Ingress routing, exposed services cannot be distinguished from policy-blocked services.
- **Divergent policy semantics:** Kubernetes `NetworkPolicy` (additive allow), Cilium (L3/L4/L7 + deny + entity selectors), and Calico (ordered `Allow`/`Deny`/`Pass`) have fundamentally different evaluation rules.
- **Silent `Deny` vs. `Unknown`:** Missing CNI visibility (e.g., unreadable CRDs or unknown CNI) must not be treated as `Deny`; it must surface explicitly as `Unknown` (`Certain=false`).

## Goals

1. **Define a unified reachability graph** (nodes, directed edges, L3/L4/L7 attributes, and `ReachabilityState`).
2. **Specify evaluation semantics** for `NetworkPolicy`, `CiliumNetworkPolicy`, Calico CRDs, `Ingress`, and `Gateway API` (`ReferenceGrant`).
3. **Formalize `Unknown` (`Certain=false`)** and default-allow vs. default-deny handling so attack paths never hide real risk.

## Non-Goals

- Runtime packet-capture or eBPF dataplane tracing.
- Modeling cloud-provider security groups/firewalls outside Kubernetes resources (treated as `Unknown` unless explicitly provided).

---

## Design

### 1. Reachability Graph Model

- **Nodes:**
  - `External` (Internet / external CIDR)
  - `Gateway` / `Ingress` (north-south entry points)
  - `Service` (ClusterIP, NodePort, LoadBalancer)
  - `Workload` (Pod / Deployment / StatefulSet / DaemonSet)
  - `HostNetwork` / `Node` (pods with `hostNetwork: true` or node-level listeners)
- **Directed Edges:** `(src -> dst, protocol, port, l7_predicates?)`—where `l7_predicates` captures HTTP `method`, `path`, and other supported L7 matchers—annotated with:
  - `state`: `Allow` | `Deny` | `Unknown`
  - `certain`: `bool` (`true` for verified `Allow`/`Deny`, `false` for `Unknown`)
  - `evidence`: list of matching/blocking policy or route references
  - When composing multi-hop paths, `l7_predicates` **MUST** be evaluated against any request rewrites between edges (e.g., `HTTPRoute` path/host rewrites) and intersected; if a rewrite cannot be evaluated, retain the path as `Unknown` (`certain: false`) rather than discarding it or marking it verified.

### 2. Default-Allow vs. Default-Deny Semantics

- **Combining policy families:** All applicable policy families (`NetworkPolicy`, `CiliumNetworkPolicy`, Calico) **MUST** be evaluated and combined before assigning the final edge state. A default-allow from no Kubernetes `NetworkPolicy` selecting a pod **MUST NOT** override an applicable CNI deny, and CNI-specific allows combine with Kubernetes `NetworkPolicy` isolation according to the active CNI's precedence rules.
- **Kubernetes `NetworkPolicy`:**
  - If **no** `NetworkPolicy` selects a pod for a direction (Ingress/Egress), that direction is **default-allow** (subject to CNI policy evaluation; `certain: true` if CNI is known to enforce `NetworkPolicy`).
  - Once **any** `NetworkPolicy` selects the pod for a direction, preserve Kubernetes' **local-node exception** (traffic to/from the node hosting the selected pod is not marked `Deny`) before applying **default-deny** (`Deny`, `certain: true`) to unmatched traffic.
- **Cilium (`CiliumNetworkPolicy` / `CiliumClusterwideNetworkPolicy`):**
  - Supports explicit `IngressDeny` / `EgressDeny` (deny takes precedence over allow), L3/L4/L7 rules, and entity selectors (`world`, `cluster`, `host`).
  - Policy enforcement mode (`default` vs. `always` vs. `never`) governs enforcement: `never` disables enforcement for both selected and unselected pods (including pods selected by deny rules), treating those paths as reachable.
- **Calico (`NetworkPolicy` / `GlobalNetworkPolicy`):**
  - Evaluated by **tier order first**, then by ascending `order` within each tier; a terminal `Allow` or `Deny` in an earlier tier is not overridden by a later tier.
  - `Pass` delegates to the next tier; tiers with no policy selecting the endpoint are skipped. When a tier contains a selecting policy and reaches the end without a terminal decision, its `defaultAction` applies (`Pass` continues to the next tier; default `Deny` applies only when `defaultAction` is unset or `Deny`).
  - After the last applicable tier passes, evaluate the endpoint's **Calico Profiles** (defaulting to `Deny` if no Profiles are configured).
- **Ingress & Gateway API:**
  - `Ingress` and `Gateway`/`HTTPRoute` establish north-south routing edges to `Service`s. Proxied backend policy evaluation **MUST** use the ingress controller pod as the source (not the external client); if the controller cannot be identified, mark the hop `Unknown` (`certain: false`).
  - A `Gateway`/`HTTPRoute` `parentRef` creates a north-south edge only when:
    1. It selects an existing `Gateway` (and `sectionName` / `port`, when set) on the same listener.
    2. At least one listener permits the route's kind and namespace via `allowedRoutes`.
    3. Route hostnames intersect the listener hostname when both specify hostnames.
  - Failing `parentRefs` emit no `Allow` edge and record the rejection reason in `evidence`.
  - Cross-namespace `HTTPRoute` -> `Service` references **MUST** be validated against `ReferenceGrant`; missing grants (after a successful read) result in `Deny` (not `Allow`).

### 3. Representing `Unknown` (`Certain=false`)

An edge **MUST** be marked `Unknown` (`certain: false`) when:
- The cluster CNI is unknown or does not enforce `NetworkPolicy`.
- RBAC or API errors prevent reading Kubernetes `NetworkPolicy`, `ReferenceGrant`, or CNI CRDs (`CiliumNetworkPolicy`, Calico `GlobalNetworkPolicy`); default-allow or missing-grant `Deny` **MUST** only be applied after a successful read.
- External LoadBalancer/NodePort firewalling is outside cluster visibility (or an external-aware matcher handling `empty namespaceSelector` is not yet present, per [attack-path-analysis.md](attack-path-analysis.md)).
- `hostNetwork: true` workloads bypass standard pod-network policy enforcement.

Attack-path analysis **MUST** treat `Unknown` as potentially reachable (never as `Deny`), while preserving `certain: false` so downstream consumers can rank verified `Allow` paths higher.

---

## Verification

- **Policy-engine unit tests:** Table-driven tests covering additive `NetworkPolicy`, Cilium deny-over-allow, Calico `order`/`Pass`, and `Gateway API` + `ReferenceGrant`.
- **Unknown-state tests:** Verify that missing CRD permissions or unknown CNI produce `Unknown` (`certain: false`) rather than `Deny`.

## Alternatives Considered

- **Boolean reachable/unreachable only:** Simpler, but collapses `Unknown` into either false-positive `Allow` or dangerous false-negative `Deny`.

## Open Questions

- How should conflicting CNI installations (e.g., Cilium + leftover `NetworkPolicy` objects) be surfaced in `evidence`?

## Rollout

1. **Core reachability graph:** Define the graph types (`Allow`/`Deny`/`Unknown`, `certain`, `evidence`) and `NetworkPolicy` evaluator.
2. **CNI & Gateway evaluators:** Add `CiliumNetworkPolicy`, Calico CRD, `Ingress`, and `Gateway API` (`ReferenceGrant`) evaluators.
3. **Attack-path integration:** Wire the graph into `attack-path-analysis` and `cmd/mcpserver/network_reachability.go`.
