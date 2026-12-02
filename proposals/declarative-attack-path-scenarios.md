# Proposal: Declarative attack path scenarios over Kubescape's static analyzers

- **Status:** Draft – discussion. Not reviewed or approved by any maintainer.
- **Author:** Seoyeon Kim ([@ye11oc4t](https://github.com/ye11oc4t))
- **Contributors:** [@dhlife09](https://github.com/dhlife09), [@jiwhan8655](https://github.com/jiwhan8655), [@Dog-Parka](https://github.com/Dog-Parka)
- **Date:** 2026-12-02
- **Scope:** [`kubescape`](https://github.com/kubescape/kubescape) (a new library package next to `core/pkg/attackpath`). Scenario definitions may later move to [`regolibrary`](https://github.com/kubescape/regolibrary) (see [open questions](#open-questions)).
- **Related:**
  - [`attack-path-analysis`](./attack-path-analysis.md) ([#20](https://github.com/kubescape/designs-and-proposals/pull/20)), §8: converging attack tracks with the reachability graph is left as "a reasonable later discussion". This document covers that convergence.
  - [`vulnerability-rbac-attack-chain`](./vulnerability-rbac-attack-chain.md) ([#25](https://github.com/kubescape/designs-and-proposals/pull/25)): finite permission gains.
  - [`shared-analysis-semantics`](./shared-analysis-semantics.md) ([#42](https://github.com/kubescape/designs-and-proposals/pull/42)) and [#15](https://github.com/kubescape/designs-and-proposals/pull/15): incomplete input must not produce a stronger answer.
  - [`fix-what-matters`](./fix-what-matters.md) ([#36](https://github.com/kubescape/designs-and-proposals/pull/36)): workload ranking. Not duplicated here.
  - kubescape/kubescape [#3944](https://github.com/kubescape/kubescape/pull/3944) (attackpath Phase 1, merged as `f3baa42e`) and [#4295](https://github.com/kubescape/kubescape/pull/4295) (merged follow-up, `512c1305`); [#4024](https://github.com/kubescape/kubescape/pull/4024), [#4025](https://github.com/kubescape/kubescape/pull/4025), [#4026](https://github.com/kubescape/kubescape/pull/4026), [#4027](https://github.com/kubescape/kubescape/pull/4027), [#4028](https://github.com/kubescape/kubescape/pull/4028) (attackpath Phases 2 to 6, open drafts).
- **Code read at:** `kubescape/kubescape@e5f3b71c` (2026-12-01), `kubescape/regolibrary@5f8ae7e` (2026-12-01), `kubescape/designs-and-proposals@96e743c`. Nothing in this document was built or run inside Kubescape. The evaluator described here exists in our own codebase; [Appendix A](#appendix-a-how-the-claims-were-checked) lists what was checked and how.

## Summary

- Kubescape has two separate ways to describe an attack. **Attack tracks** (`--print-attack-tree`) hang *failed controls* on predefined step names. **The static analyzers** (`exposure`, `networkpolicy`, `rbacgraph`, `vulnexposure`, joined by `core/pkg/attackpath`) answer reachability and identity questions. The missing join is a chain such as "this misconfiguration, *and* this identity can reach it, *and* that identity holds this permission".
- The `attackscenario` library evaluates **declarative scenarios**. Each step is a precondition over facts Kubescape already computes: posture control results, exposure, network reachability, RBAC, and workload identity. Each step and scenario evaluates to `TRUE`, `FALSE` or `UNKNOWN`.
- `TRUE` records a configuration-supported chain. `executionVerified` remains `false`, and missing input maps to `UNKNOWN`.
- Steps outside the cluster snapshot are marked explicitly (the [static-snapshot boundary](#static-snapshot-boundary), Phase 1B) and set the scenario ceiling to `UNKNOWN`.
- Phase 1 is library-only. It has no CLI surface or new third-party dependency (`santhosh-tekuri/jsonschema/v6` and `gopkg.in/yaml.v3` are already direct dependencies) and uses only merged attackpath inputs.
- The motivating path combines a namespace-scoped user who can create a custom resource, an operator that reads Secrets cluster-wide on that resource's behalf, and a resource field that sends data somewhere. A scenario with this shape led to a cross-namespace Secret exfiltration finding in an open-source operator, published as [GHSA-4rxw-9v2m-88g5](https://github.com/Hostzero-GmbH/keycloak-operator/security/advisories/GHSA-4rxw-9v2m-88g5) and fixed in `keycloak-operator` v0.13.1.

## Motivation

### Two attack models, one missing join

| | Attack tracks | attackpath analyzers |
|---|---|---|
| Definition | `AttackTrack` (`opa-utils/reporthandling/attacktrack/v1alpha1`), 5 tracks shipped in `regolibrary/attack-tracks/` | Go code in `core/pkg/{exposure,networkpolicy,rbacgraph,vulnexposure,attackpath}` |
| What links the steps | A control is attached to a step by name (`attributes.attackTracks[].categories`). 19 of 294 controls in `regolibrary@5f8ae7e` carry such a mapping | Joins on Service, workload and ServiceAccount identity |
| Conditions | None besides "a mapped control failed on this resource" | Reachability, token mount, RBAC closure, CVE |
| Unknown state | Not represented | `Certain`, `unclear`, `Truncated`, `TokenUnknown`, `*Unavailable` |
| Adding a new chain | Edit a track tree and control metadata | Write Go code |

A privileged container is a posture finding. Its relevance depends on whether an attacker-controlled subject can create or exec into it, which is an RBAC and reachability question. Kubescape answers the two halves in different places and leaves the join to the user. [#20](https://github.com/kubescape/designs-and-proposals/pull/20) §8 keeps the stable attack-track model separate from the new graph work and leaves convergence for a later discussion. A separate reader supplies the join.

### A path neither model can express: operator-mediated Secret read

`keycloak-operator` before v0.13.1 let a namespaced `KeycloakInstance` reference a Secret in another namespace. The operator read that Secret with its own cluster-wide ServiceAccount and sent it to the Keycloak server named in `spec.baseUrl`, which the resource author controls ([fix commit `cac0a49`](https://github.com/Hostzero-GmbH/keycloak-operator/commit/cac0a498bf0918a634421698e7d10e16986596ce)). The "Security Model" section that the fix added to the project's `SECURITY.md` states the general rule: the right to create a namespaced resource is equivalent to reading every Secret that resource can reference.

This path has no exposed Service, CVE, or cluster-admin sink, so it falls outside the current attackpath join. It is a finite permission gain in the sense of [#25](https://github.com/kubescape/designs-and-proposals/pull/25). The gain passes through a controller, outside the RoleBinding relationships modeled by `rbacgraph`.

Static evidence for this path:

| Precondition | Source | Static verdict |
|---|---|---|
| Subject S can `create` kind K in namespace N | `rbacgraph.DirectRules` | Decidable |
| ServiceAccount O can `get` Secrets cluster-wide | `rbacgraph.DirectRules` | Decidable |
| O reconciles K | O holds `watch` on K (heuristic) | `UNKNOWN` unless corroborated, for example by a Deployment running as O in the operator's namespace |
| K's schema has a Secret reference with a `namespace` field | CRD `openAPIV3Schema` | Decidable when the CRD is collected |
| K's schema has a URL-like field the author controls | CRD `openAPIV3Schema` | Decidable, but "URL-like" is a naming heuristic |
| The controller actually follows the cross-namespace reference | Controller source code | `UNKNOWN` (`outside-static-snapshot`) |

The scan resolves the visible preconditions and leaves controller behavior at `UNKNOWN`. Source review confirmed that behavior in `keycloak-operator`; the advisory records the resulting issue. Kubescape currently has no detector for this complete path.

### Why declarative

Each new chain in `core/pkg/attackpath` is new join code, reviewed for the same identity and certainty edge cases that [#3944](https://github.com/kubescape/kubescape/pull/3944) needed several review rounds to settle. A declarative scenario reuses one reviewed evaluator and one reviewed set of fact providers. A new scenario then costs a YAML file and three fixtures (one per verdict), not a new graph join.

## What exists today (verified at `e5f3b71c`)

- **attackpath Phase 1 is merged** (`f3baa42e`, [#3944](https://github.com/kubescape/kubescape/pull/3944); follow-up `512c1305`, [#4295](https://github.com/kubescape/kubescape/pull/4295)): `attackpath.Inputs` (single pass over the scanner's resource map, with `NetworkPolicyUnavailable`, `RBACUnavailable` and ambiguity lists), Service→workload resolution (`service_workload.go`), and workload→ServiceAccount resolution with `TokenState` (`workload_identity.go`, `identity_context.go`).
- **attackpath Phases 2 to 6 are open drafts.** [#4024](https://github.com/kubescape/kubescape/pull/4024) to [#4028](https://github.com/kubescape/kubescape/pull/4028) remain open. Master has no `kubescape scan attack-paths` command or `--fail-on-path` flag. `attackscenario` uses the merged Phase 1 inputs and existing analyzers.
- **rbacgraph** exposes `DirectRules(subject)` and `AnalyzeEscalation(subject)` returning `EscalationResult`.
- **Attack tracks** are loaded through `getter.GetAttackTracks()`, prioritised in `core/pkg/resourcesprioritization`, and printed by `core/pkg/resultshandling/printer/v2/attacktracks.go`.
- **Dependencies** already in `go.mod`: `github.com/santhosh-tekuri/jsonschema/v6`, `gopkg.in/yaml.v3`, `sigs.k8s.io/yaml`, `github.com/google/cel-go`.

## Design

### Example scenario definition

```yaml
apiVersion: scenarios.kubescape.io/v1alpha1
kind: AttackScenario
metadata:
  name: secret-read-via-operator
spec:
  description: A namespaced user makes an operator read and send a Secret it cannot read itself.
  impact: restricted-read-modify
  bind:                       # variables resolved by fact providers
    actor:    {from: rbac.subjects}
    crd:      {from: crd.namespacedKinds}
    operator: {from: rbac.serviceAccounts}
  steps:
    - id: actor-creates-cr
      require: {fact: rbac.can, subject: actor, verb: create, resource: crd}
    - id: operator-reads-secrets
      require:
        all:
          - {fact: rbac.can, subject: operator, verb: get, resource: secrets, scope: cluster}
          - {fact: rbac.can, subject: operator, verb: watch, resource: crd}
    - id: cross-namespace-reference
      require: {fact: crd.schemaField, kind: crd, match: "secretRef.namespace"}
    - id: controller-follows-reference
      require: {fact: external.codeReview}   # outside the static snapshot: always UNKNOWN
  exclude:
    - {fact: rbac.can, subject: actor, verb: get, resource: secrets, scope: cluster}  # no gain
```

The field names are a discussion draft. Our engine uses a richer format. The upstream format starts smaller and is versioned as `v1alpha1`.

### Fact providers

A fact provider is a Go function with a fixed name (`rbac.can`, `exposure.service`, `network.reaches`, `identity.token`, `posture.controlFailed`, `crd.schemaField`) that returns `TRUE`, `FALSE` or `UNKNOWN` plus a typed reason. Phase 2 providers are thin wrappers over existing code:

| Provider | Backed by | Returns `UNKNOWN` when |
|---|---|---|
| `rbac.can` | `rbacgraph.DirectRules` | `Inputs.RBACUnavailable`, or the subject's bindings are ambiguous |
| `identity.token` | `attackpath.ResolveWorkloadIdentities` | `TokenUnknown` |
| `exposure.service` | `exposure.Index.ServiceExposure` | `Inputs.ExposureIndex == nil` or `unclear` |
| `network.reaches` | `networkpolicy.Index.Reaches` | `Inputs.NetworkPolicyUnavailable`, or an external source (see [#20](https://github.com/kubescape/designs-and-proposals/pull/20) §3.5) |
| `posture.controlFailed` | existing control results for the resource | the control was skipped or not evaluated |
| `crd.schemaField` | collected `CustomResourceDefinition` | the CRD was not collected |

A provider inherits its analyzer's certainty. `unclear` maps to `UNKNOWN`.

### Evaluation

- Strong Kleene logic. `all` is `FALSE` if any child is `FALSE`, else `UNKNOWN` if any child is `UNKNOWN`, else `TRUE`. `any` is the dual.
- A scenario is `TRUE` only when every step is `TRUE` and no `exclude` is `TRUE`. An `exclude` that is `UNKNOWN` makes the scenario `UNKNOWN`, not `TRUE`.
- Every `UNKNOWN` carries the missing facts as structured reasons, in the vocabulary of [#42](https://github.com/kubescape/designs-and-proposals/pull/42) where one exists.
- Variable binding is bounded. Candidate sets are capped. Hitting a cap sets `truncated`, the same rule as [#20](https://github.com/kubescape/designs-and-proposals/pull/20) §7.
- Output order is fully sorted, so the same input yields byte-identical output.

### Static-snapshot boundary

The evaluator works on one scan's collected inputs. API calls and source review sit outside its execution boundary. The schema records steps that require those external sources.

- **Three kinds of fact.** The schema assigns every fact name to one of three kinds:
  - *Snapshot* facts come from a provider over collected inputs, for example `rbac.can` or `crd.schemaField`. They can be `TRUE`, `FALSE` or `UNKNOWN`.
  - *Heuristic* facts are also computed from the snapshot but rest on an inference, for example "O reconciles K" inferred from `watch`. By default they return `UNKNOWN` unless a second snapshot fact corroborates them ([open question B1](#b-semantics)).
  - *External* facts live under a reserved `external.*` namespace, for example `external.codeReview` or `external.runtimeObservation`. They have no provider and always return `UNKNOWN` with the reason `outside-static-snapshot`.
- **A ceiling per scenario.** Loading a scenario computes its highest reachable verdict. A required `external.*` step sets `"ceiling": "UNKNOWN"`, separating an absent path from an unresolved external fact.
- **Missing input stays missing.** Uncollected input, such as an out-of-scope CRD, produces `UNKNOWN` with the reason `not-collected`.
- **One fixture is the contract.** `secret-read-via-operator`, with every snapshot precondition set to `TRUE`, evaluates to `UNKNOWN` with `missing: ["external.codeReview"]`.

Phase 1B adds the fact kinds, the ceiling, and the contract fixture before the provider PR.

### Impact

Each scenario declares one impact category. Cluster-admin is one possible sink. The table lists the categories from highest to lowest; the first two rank equally. A result reports the highest category among scenarios that are `TRUE`, and separately among those that are `UNKNOWN`. Categories are not summed or weighted.

| Category | Meaning |
|---|---|
| `cluster-control` | cluster-admin or equivalent |
| `node-control` | container escape, host filesystem or host PID |
| `code-execution` | execution in another workload (`pods/exec`, pod creation as another identity) |
| `service-availability` | delete, modify or cut traffic to workloads |
| `restricted-read-modify` | read or modify specific Secrets, tokens or ConfigMaps |
| `audit-tampering` | delete Events or tamper with audit evidence |
| `recon` | enumerate cluster resources or topology |

### Example result

```json
{
  "scenario": "secret-read-via-operator",
  "verdict": "UNKNOWN",
  "ceiling": "UNKNOWN",
  "impact": "restricted-read-modify",
  "bindings": {"actor": "Group/tenant-a-devs", "crd": "keycloakinstances.keycloak.hostzero.com", "operator": "ServiceAccount/keycloak-system/keycloak-operator"},
  "steps": [
    {"id": "actor-creates-cr",             "verdict": "TRUE",    "evidence": ["RoleBinding/tenant-a/devs-edit"]},
    {"id": "operator-reads-secrets",       "verdict": "TRUE",    "evidence": ["ClusterRoleBinding/keycloak-operator"]},
    {"id": "cross-namespace-reference",    "verdict": "TRUE",    "evidence": ["spec.auth.clientCredentials.secretRef.namespace"]},
    {"id": "controller-follows-reference", "verdict": "UNKNOWN", "missing": ["external.codeReview"], "reason": "outside-static-snapshot"}
  ],
  "executionVerified": false
}
```

Results contain object identities and schema paths. Secret data is excluded. The evaluator reads the scanner's existing collection, and Phase 4 will define how `--hide` and `--encrypt` apply at the selected entry point.

### How this relates to existing work

- **Attack tracks** stay unchanged. A scenario step can reference a control ID through `posture.controlFailed`, so controls that already carry an attack-track category can be reused as preconditions.
- **attackpath** stays unchanged. Scenarios consume `attackpath.Inputs` and the resolvers. After the [#20](https://github.com/kubescape/designs-and-proposals/pull/20) graph lands, a `path.exists` provider can expose it through the same contract.
- **[#25](https://github.com/kubescape/designs-and-proposals/pull/25)**: a scenario whose impact is `restricted-read-modify` is one way to report a finite permission gain.
- **[#36](https://github.com/kubescape/designs-and-proposals/pull/36)** ranks workloads. Scenario verdicts can feed that ranking in future work; workload ranking stays in #36.

## Goals

- One reviewed evaluator and one reviewed set of fact providers, so new chains are data, not code.
- Every verdict is `TRUE`, `FALSE` or `UNKNOWN` with reasons. Summaries count `UNKNOWN` separately.
- External steps set the scenario ceiling to `UNKNOWN`.
- Deterministic output with golden tests.
- No new third-party dependency, no network access, no code execution from scenario files.

## Non-goals

- Replacing or changing attack tracks, `--print-attack-tree`, or the attackpath pipeline.
- New collectors. The evaluator uses only what the scanner already collects. Facts that need control-plane flags, CNI-specific policy or runtime data stay `UNKNOWN`.
- Runtime verification. Phase 1 fixes `executionVerified` at `false`.
- Scoring with an LLM or a probabilistic model.
- Remediation ranking. See [Future work](#future-work).

## Phased delivery

Each phase is its own PR, mergeable on its own, and links back to the section of this document it implements. Every commit is signed off (`git commit -s`), and review is requested only once CI is green.

| Phase | PR title | Repo | Depends on | Scope | Size target | User-visible |
|---|---|---|---|---|---|---|
| **0** | `proposal: declarative attack path scenarios over the static analyzers` | designs-and-proposals | – | This document | 1 file | No |
| **1** | `feat(attackscenario): three-valued scenario evaluator (library only)` | kubescape | 0 agreed | Types, `v1alpha1` JSON Schema, Strong Kleene evaluation of `all` / `any` / `exclude`, bounded binding with `truncated`. Tested against an in-memory fact table only. | < 800 lines incl. tests | No |
| **1B** | `feat(attackscenario): static-snapshot boundary and verdict ceiling` | kubescape | 1 | Snapshot / heuristic / external fact kinds, reserved `external.*` namespace, per-scenario ceiling, `not-collected` reason, and the `secret-read-via-operator` contract fixture. | < 400 lines incl. tests | No |
| **2** | `feat(attackscenario): fact providers over attackpath, rbacgraph, exposure and networkpolicy` | kubescape | 1B | The six providers above. Each has a `TRUE`, `FALSE` and `UNKNOWN` fixture, including the analyzer's own uncertainty states (`RBACUnavailable`, `NetworkPolicyUnavailable`, nil `ExposureIndex`, `TokenUnknown`, ambiguous inputs). | < 800 lines incl. tests | No |
| **3** | `feat(attackscenario): seed scenarios with golden tests` | kubescape | 2 | 3 scenarios whose snapshot facts all come from Phase 2 providers, including `secret-read-via-operator`. Golden output per verdict, and timings on a large fixture. | 3 scenarios | No |
| **4** | `feat(attackscenario): <entry point> with json and pretty output` | kubescape | 3, [question C1](#c-user-facing-surface) answered | User-facing entry point. Summary counts of `TRUE`, `FALSE`, `UNKNOWN` and `truncated`. | – | Yes |
| **5+** | `feat(attackscenario): <impact category> scenarios` | kubescape or regolibrary ([question A2](#a-placement)) | 4 | Further scenarios grouped by impact category. | ≤ 5 scenarios per PR | Yes |

## Reliability bar

1. No `UNKNOWN` is dropped or printed as a pass. A summary always shows counts of `TRUE`, `FALSE`, `UNKNOWN` and `truncated`.
2. Every scenario ships one fixture per verdict it can reach, and a golden output: `TRUE`, `FALSE` and `UNKNOWN`, or `FALSE` and `UNKNOWN` when its ceiling is `UNKNOWN`. A scenario with ceiling `UNKNOWN` also ships a fixture showing that it stays `UNKNOWN` when every snapshot fact is `TRUE`.
3. Fact providers are tested against the uncertainty states of the analyzer they wrap (`unclear`, `Truncated`, `TokenUnknown`, `*Unavailable`, ambiguous inputs).
4. Binding has explicit caps. Hitting a cap sets `truncated` in the result.
5. Repeated runs on the same input are byte-identical.

## Security, privacy, performance

- Scenario files are schema-validated, size-limited data (the same 32 MiB bound `core/pkg/ruledir` uses). The loader accepts no executable code or network operations.
- The evaluator reads the scanner's existing collection. Results include object identities and schema paths; Secret values are excluded.
- Binding is the main cost. Variables are bound from indexed provider outputs, and the caps keep large clusters bounded. We will publish timings on a large fixture with Phase 3.

## Alternatives considered

- **Extend the `AttackTrack` schema with conditions.** It would change a stable `v1alpha1` type in `opa-utils` that other consumers read, which is the coupling [#20](https://github.com/kubescape/designs-and-proposals/pull/20) §8 wanted to avoid.
- **Write each chain in Rego.** Controls receive one resource plus a fixed set of related objects. `rbacgraph` closure, reachability, token state, and an `UNKNOWN` verdict require a separate join layer.
- **Use CEL for step conditions.** `cel-go` is already a dependency and fits field matching inside a step. Three-valued semantics and cross-analyzer binding still require evaluator support. CEL remains an option for `crd.schemaField`-style matching.
- **Keep adding chains in Go inside `attackpath`.** This works for a few chains, but each one repeats the join and uncertainty review.
- **Wait for the attackpath graph ([#4024](https://github.com/kubescape/kubescape/pull/4024) to [#4028](https://github.com/kubescape/kubescape/pull/4028)).** Phases 1 to 3 use current inputs. A later `path.exists` provider can consume the graph after it lands.
- **Drop external steps.** The remaining snapshot preconditions could produce `TRUE` from incomplete input, violating the semantics in [#42](https://github.com/kubescape/designs-and-proposals/pull/42) and [#15](https://github.com/kubescape/designs-and-proposals/pull/15).

## Open questions

### A. Placement

1. **Package location.** `core/pkg/attackscenario` as a sibling of `attackpath`, or a subpackage `core/pkg/attackpath/scenario`?
2. **Where scenario files live.** Embedded in `kubescape` (`go:embed`) for Phases 3 to 5, or in `regolibrary` next to `attack-tracks/` and released the same way?

### B. Semantics

1. **Heuristic facts.** "O reconciles K" is inferred from `watch` permission. Should heuristic facts be allowed to return `TRUE` when corroborated by a second snapshot fact, or must they always stay `UNKNOWN`?
2. **External facts upstream.** Should upstream scenarios accept a reserved `external.*` namespace, or contain only snapshot facts and leave external steps to downstream definitions?

### C. User-facing surface

1. **Entry point.** An MCP tool next to the existing analyzer tools in `cmd/mcpserver`, a flag on `kubescape scan attack-paths` once that command exists, or a separate subcommand?
2. **Custom scenarios.** Should users be able to load their own scenario files in Phase 4, and if so, should their results be labelled as unreviewed definitions?

### D. Process

1. **Library before caller.** Can Phases 1 to 3 land before a user-facing caller, or should Phases 1 to 4 stay in one branch until the entry point is agreed?

## Future work

- **Remediation that verifies itself.** Re-evaluate scenarios on a copy of the inputs with one binding or rule removed, and report which change turns `TRUE` into `FALSE`. Coordinate this with "highest-leverage fix" in [#20](https://github.com/kubescape/designs-and-proposals/pull/20) Phase 5 ([#4027](https://github.com/kubescape/kubescape/pull/4027)).
- **Runtime facts.** Facts from node-agent observations move some `external.*` steps into the snapshot. Runtime fact integration belongs in a separate proposal.

## Appendix A: how the claims were checked

| Claim | How it was checked |
|---|---|
| attackpath Phase 1 merged, later phases not | `git log -- core/pkg/attackpath` on `e5f3b71c` shows `f3baa42e` ([#3944](https://github.com/kubescape/kubescape/pull/3944)) and `512c1305` ([#4295](https://github.com/kubescape/kubescape/pull/4295)). `refs/pull/4024..4028/merge` still exist (open); #4027 shows draft, `needs-rebase`. |
| No `scan attack-paths` command or `--fail-on-path` on master | `grep` over `cmd/` and `core/` at `e5f3b71c`. |
| Attack track count and control mapping | Parsed `regolibrary@5f8ae7e`: 5 files in `attack-tracks/`, 19 of 294 `controls/*.json` with `attributes.attackTracks`. |
| Dependencies already present | `go.mod` at `e5f3b71c`. |
| 32 MiB rule file bound | `maxRuleFileBytes` in `core/pkg/ruledir/ruledir.go` at `e5f3b71c`. |
| `rbacgraph`, `exposure`, `networkpolicy` APIs | Read `rbacgraph/closure.go`, `rbacgraph/index.go`, `exposure/index.go`, `networkpolicy/reachability.go` and `attackpath/inputs.go` at `e5f3b71c`. |
| [#20](https://github.com/kubescape/designs-and-proposals/pull/20) §3.5, §7 and §8 wording | `proposals/attack-path-analysis.md` at `designs-and-proposals@96e743c`. |
| keycloak-operator issue and fix | Read commit `cac0a49` and the `SECURITY.md` section it adds; the chart's ClusterRole grants `get`/`list` on `secrets`. Severity and credits are not restated here; see the advisory. |
| The scenario evaluator and verdict semantics | Our own implementation; upstream execution pending. |
