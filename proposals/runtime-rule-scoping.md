# Scoped Runtime Rules: ClusterRules and Cluster Rule Bindings

- **Status:** Draft, high level. Open for discussion.
- **Date:** 2026-12-10
- **Scope:** node-agent runtime detection, the `Rules` and `RuntimeRuleAlertBinding` CRDs, and the kubescape-operator Helm chart.

## Summary

Give runtime detection rules and rule bindings a defined scope, following the Kubernetes RBAC pattern (`Role`/`ClusterRole`, `RoleBinding`/`ClusterRoleBinding`) and Kubescape's own `SecurityException`/`ClusterSecurityException`:

| Object | Scope | Applies to |
|---|---|---|
| `ClusterRules` (new) | Cluster | Rule definitions available to every namespace |
| `Rules` (existing) | Namespaced | Rule definitions available only in their own namespace |
| `ClusterRuleBinding` (new) | Cluster | Binds rules to pods in any namespace, selected by namespace and pod selectors |
| `RuleBinding` (new, replaces `RuntimeRuleAlertBinding`) | Namespaced | Binds rules to pods in its own namespace only |

Cluster-scoped objects always take precedence over namespaced ones. The chart settings `alertCRD.scopeClustered` and `alertCRD.scopeNamespaced` are removed: all four CRDs are always installed.

## Motivation

- **The scope of a `Rules` object has no defined meaning today.** `Rules` is a namespaced CRD, but nothing says what a `Rules` object in an application namespace is supposed to do, or how it relates to the default rules in the install namespace.
- **Detection policy is a security decision and should not follow the application's namespace layout.** Cluster-wide detection belongs to the cluster/security administrator. Namespaces belong to application teams. The API should make that split explicit, the same way RBAC does.
- **The binding scope is an install-time switch.** `RuntimeRuleAlertBinding` is a single kind whose CRD is installed either cluster-scoped or namespaced, depending on `alertCRD.scopeClustered`/`scopeNamespaced`. The namespaced variant was added for users without permission to install cluster-scoped CRDs. Two meanings for one kind make the behavior hard to reason about and to document.

## Goals

- Define clear, enforced scope for rules and bindings.
- Cluster-scoped rules and bindings cannot be weakened or overridden by namespaced objects.
- Namespaced objects only ever affect workloads in their own namespace.
- One install mode; remove the clustered/namespaced CRD switch.
- A migration path for existing clusters and for the ARMO backend, which writes rules and bindings today.

## Non-Goals

- Changing the rule language, rule evaluation or the alert format.
- Per-tenant alert routing or exporters.
- Delegated administration beyond what Kubernetes RBAC on the new kinds already gives.

## Proposed Semantics

**Rule resolution.** For a pod in namespace `N`, the rules node-agent can bind are the `ClusterRules` plus the `Rules` in `N`. `Rules` in other namespaces are never visible to that pod.

**Rule identity and precedence.** Rules are keyed by scope and ID (`cluster/<id>` or `<namespace>/<id>`), not by ID alone, so objects in different namespaces never collide. When a namespaced rule uses the same ID as a cluster rule, the cluster rule wins and node-agent logs and reports the conflict. Two objects of the same scope that define the same ID are reported as a conflict.

**Binding resolution.**
- A `ClusterRuleBinding` selects pods across the cluster by namespace and pod selectors. It can reference `ClusterRules` only, so a tag selector on a cluster binding never picks up a team's namespaced rules.
- A `RuleBinding` selects pods only in its own namespace. It can reference `ClusterRules` and the `Rules` in its namespace.
- Bindings are additive: a namespaced binding can add detection for its pods but cannot remove, disable or loosen what a cluster binding applies (for example by binding the same rule with broader ignore parameters).

**Defaults.** The chart installs the default rules as `ClusterRules` and the default bindings as `ClusterRuleBinding`s.

## Installs Without Cluster-Scoped CRD Permission

This proposal removes the namespaced-only install mode. Kubescape's runtime components already need cluster-scoped permissions (ClusterRoles, other cluster-scoped CRDs), so the remaining value of that mode should be confirmed with the users who asked for it.

If it is still needed, those users get only `Rules` and `RuleBinding`, each limited to its own namespace. Cluster-wide coverage then means one set per namespace, which the operator or the backend could generate. That is honest about what the cluster grants, but it is a regression from today's behavior and must be called out.

## Migration and Compatibility

- **CRD scope cannot be changed in place.** Existing clusters have `RuntimeRuleAlertBinding` installed as either cluster-scoped or namespaced, and Kubernetes does not allow changing a CRD's scope without deleting it and all its objects. This is why the namespaced binding is a new kind (`RuleBinding`) and not a re-scoped `RuntimeRuleAlertBinding`.
- **Transition period.** node-agent reads `RuntimeRuleAlertBinding` for one or more releases. Cluster-scoped objects are treated as `ClusterRuleBinding`; namespaced objects as `RuleBinding`. The operator (or a chart hook) converts them to the new kinds, and a later release drops the old CRD.
- **Existing `Rules` in the install namespace** are converted to `ClusterRules`. `Rules` in other namespaces keep working, but only for their own namespace. This is a behavior change and must be in the release notes.
- **ARMO backend.** It writes rules and bindings into the install namespace today. It must switch to `ClusterRules` and `ClusterRuleBinding`, and must support both forms while clusters run mixed chart versions.

## Open Questions

1. **May a namespace weaken cluster detection for its own pods?** This proposal says no: namespaced objects are additive only. The alternative lets a team tune noisy cluster rules for their own workloads, at the cost of letting a namespace owner turn off detection the security team relies on. If tuning is needed, it might be better served by the existing exception mechanisms than by rule overrides.
2. **Naming.** `RuleBinding`/`ClusterRuleBinding` versus `RuntimeRuleBinding`/`ClusterRuntimeRuleBinding`, and whether to move to a new API version at the same time.
3. **Is the namespaced-only install mode still needed**, and by whom?
4. **Conflict reporting.** Log only, a status condition on the object, or an alert.
