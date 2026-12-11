# Proposal: GitOps-aware Helm scanning and fix

- **Status:** Draft – discussion. Not reviewed or approved by any maintainer.
- **Author:** Sanchit Kumar ([@Sanchit2662](https://github.com/Sanchit2662))
- **Date:** 2026-12-10
- **Scope:** `kubescape` CLI repository scans and `kubescape fix` (`core/cautils`, `core/pkg/resourcehandler`, a new `core/pkg/gitops`, `core/pkg/fixhandler`, `core/pkg/anonymizer`, `core/pkg/reportcrypto`, `cmd/scan`, `cmd/fix`), plus small additive changes in `opa-utils` (resource identity, owner metadata, scan metadata)
- **Related:** kubescape#4009 / #4020 (no network fetch during Helm scans), kubescape#901 (per-chart values), kubescape#5463 (values-path correlation for Helm fixes), kubescape#5459 (overlay remediation), [repository-scan-contracts](./repository-scan-contracts.md), [evidence-of-finding](./evidence-of-finding.md), [shared-analysis-semantics](./shared-analysis-semantics.md), [streaming-printer-api-and-output-contracts](./streaming-printer-api-and-output-contracts.md), [fix-what-matters](./fix-what-matters.md), designs-and-proposals#15 (partial-scan outcome)
- **Code read at:** kubescape/kubescape@602b1c9a (2026-12-09), opa-utils v0.0.322. Phases 1 to 3 were prototyped and tested on that commit (Appendix B).

## 1. Summary

**What.** When a repo deploys a Helm chart through an Argo CD `Application` or a Flux `HelmRelease`, `kubescape scan` checks the chart with its default `values.yaml`, not with the values the GitOps object sets. With a new `--gitops` flag, Kubescape renders each chart once per GitOps owner, with that owner's values, release name and namespace, **in addition to** today's default render. `kubescape fix` then proposes the fix in the place the value is really set: the HelmRelease or Application values, or the values file they point to.

**Why.** Today the report can pass a workload that runs privileged in the cluster, or fail one the team already fixed, and `fix` tells the user to edit a chart `values.yaml` that is either overridden or not in the repo at all.

**How I checked that it's needed.** I measured it before designing it (section 3). In 69 public GitOps repos:

- Only 1 of 2,892 Flux `HelmRelease`s uses a chart in the same repo. Almost all the rest use a Helm repository, an OCI registry or another Git repo.
- The risky overrides sit on those remote charts: 351 apps in 29 repos set at least one risky value (privileged, host namespaces, root user, writable root filesystem, hostPath, added capabilities, NodePort or LoadBalancer and similar).
- Three real repos show wrong results today (GOV.UK, a homelab Flux repo, a Flux repo with namespace-less workloads).

So reading only charts already in the repo would change almost nothing, and #4009 rules out fetching during a scan. The design keeps the scanner offline and lets the user hand it charts they pulled themselves (`--helm-chart-dir`), each with a record of the source it came from, so a chart is only used for an owner that names that source. Adding a GitOps object can't remove an existing finding, because everything the pass produces is added next to what is scanned today (section 7.6).

**What argues against it.** User demand is weak: nobody has asked for this in Kubescape or in any other scanner I checked (section 3.3). I shared the idea with a maintainer on Slack, who was positive and suggested adding the `fix` part. Section 12 keeps a smaller fallback in case the design review goes the other way.

**Is it buildable.** I prototyped both halves on upstream master. The scan side (about 4,500 lines with tests) makes C-0057 fail only under `--gitops`, gives two owners of one chart two resource IDs, and leaves output unchanged without the flags. The fix side (about 2,200 lines with tests) produces a `git apply`-clean patch that edits a HelmRelease's `spec.values`. The prototypes also found about 20 problems in my earlier draft, all fixed in this version.

## 2. Motivation

### 2.1 The bug, on master

A chart with `privileged: false` in `values.yaml`, deployed by a `HelmRelease` (or an `Application`) that sets `privileged: true` and namespace `prod`:

| Command | C-0057 (privileged container) |
|---|---|
| `kubescape scan repo/` | passed. The Deployment is rendered with defaults and no namespace. The HelmRelease is dropped because no control asks for that kind (`filesloader.go:140-149`). |
| `kubescape scan repo/ --set privileged=true` | failed. The control works; the override is just never applied. |
| `kubescape fix report.json` | prints "Suggested values.yaml edits" for the chart's `values.yaml`, which already says `false`. |

### 2.2 Real repos

From the survey in section 3:

- **alphagov/govuk-helm-charts.** 66 of the 69 Argo CD Applications that the app-config chart renders use charts in the same repo, 51 of them `charts/generic-govuk-app`, with inline values. Rendered with defaults, the generic chart gives 4 resources. With the whitehall-admin production values it gives 17, and these controls go from pass to fail: C-0034, C-0190, C-0017, C-0012, C-0259, C-0263, C-0305, C-0307. (Caveat: these Applications are themselves rendered by an app-of-apps chart with an environment value set outside the repo, so v1 of this design doesn't reach them. See non-goals.)
- **thaynes43/haynes-ops.** A `HelmRelease` points at a chart in the same repo. With default values the chart's own `fail` check fires, Kubescape logs "Skipping Helm chart that failed to render", and the 30 templates are reported as skipped manifests (the scan is marked degraded). None of C-0016, C-0007, C-0188, C-0053 or C-0305 fails today. With the HelmRelease values the chart renders and all five fail. In the survey, 15 of 325 in-repo charts (about 5%) fail like this with default values.
- **bluevulpine/flux-talos.** Workloads with no namespace, deployed by a Flux `Kustomization` with `targetNamespace: home`. C-0061 (pods in default namespace) fails today and passes once the namespace is applied. 87 workloads in 6 of the surveyed repos are in this state. checkov#3910 is a similar wrong-namespace complaint against another scanner.

### 2.3 Why at PR time

The in-cluster side already sees rendered objects. The operator scans after sync, and VAPs generated with `kubescape vap` can block a privileged pod at admission. Neither can comment on the pull request that introduces the change. That's where the repo scan runs (CLI, GitHub Action, SARIF upload), and that's where it reads the wrong values today.

### 2.4 Why `fix` has to know about owners

`fix` already handles Helm resources as print-only: `PrepareHelmSuggestions` (`fixhandler.go:1278`) collects the failed fix paths and `CorrelateFixPathsWithValues` (`helm_values.go:62`) matches them to `.Values` keys the template reads. For a GitOps app that advice points at the wrong file. Editing the chart's `values.yaml` either changes every environment, or does nothing because the owner overrides the key. For a remote chart there's no `values.yaml` in the repo at all. The value that has to change lives in the HelmRelease or Application, which is plain YAML that `fix` can already edit safely.

## 3. Evidence: is this needed?

I wanted this justified by data, so here is all of it, including the parts that argue against the project. The raw data and scripts are listed in Appendix A, and every number below was recomputed from those files a second time for this version.

### 3.1 Where GitOps charts come from (69 repos)

69 public repos (41 homelab, 21 reference or vendor samples, 7 company or government: HMCTS, GOV.UK, Telekom das-schiff, DoD Big Bang, SKT decapod and others). Homelabs dominate the unit counts, so treat percentages as indicative.

| Kind | Units (repos) | Chart in same repo | Remote Helm / OCI | Other Git repo | Templated / unresolved |
|---|---|---|---|---|---|
| Flux HelmRelease | 2,892 (37) | **1** | 84.3% (93.1% per repo) | 15.0% | 0.7% (19) |
| Argo CD Application | 253 (15) | 45 chart (1 with unvendored deps), 42 plain dir, 23 kustomize | 42 | 17 | 84 |
| Argo CD ApplicationSet | 204 (9) | 2 chart, 16 kustomize, 10 plain | 82 (plus 82 `$values` ref sources) | 1 | 11 |

Other findings:

- 196 of 325 in-repo charts (60%) depend on subcharts that aren't vendored. Kubescape renders only the wrapper's own templates for those, because #4020 stopped dependency downloads (`helmchart.go:78`).
- 10 of the 69 repos have no literal GitOps YAML. Their Applications come from Terraform, Jinja, a values-driven chart or a CLI. No static reader would see them.

### 3.2 What the values change

| | Units | Repos |
|---|---|---|
| Same-repo chart units with value overrides | 40 | 7 |
| ...with a security-relevant key different from the default | 7 | 3 |
| ...with a clearly risky value | 0 | 0 |
| Remote-chart units setting security-relevant values | 1,858 of 2,563 (72%) | 38 of 42 |
| ...with `privileged: true` / `hostNetwork: true` / `runAsUser: 0` / `type: LoadBalancer` (lower bounds) | 58 / 25 / 58 / 132 | 20 / 15 / 15 / 22 |

The 351 risky apps from section 1 are 350 Flux HelmReleases and 1 Argo CD Application. The survey read only values written in the GitOps object itself (Flux `spec.values`; Argo CD `helm.values`, `helm.valuesObject` and `helm.parameters`), so all of them sit in a place `fix` can propose an edit for. Values files and ConfigMaps weren't read, so the survey can't say how many risky values live there.

Flux `Kustomization` objects (2,584 same-repo units in 33 repos) mostly add `targetNamespace` (67%) and `postBuild` substitution (35%). Patches are rare (2%), and `images` and `namePrefix` weren't used at all. Only 8 `${VAR}` placeholders in 4,841 manifest documents sit in security-relevant fields. So the only Flux Kustomization feature that changes results in practice is the namespace.

### 3.3 Demand

| Signal | What I found |
|---|---|
| Kubescape issues and Discussions | No request to read Argo CD or Flux objects. #901 (2022, 3 reactions) asked for per-chart values; closed in 2026-08 as covered by the global `--values` flags. |
| Other scanners (Trivy, Checkov, kube-linter, Polaris, kubeconform, Kyverno) | No request to read HelmRelease or Application. Nearby: kube-linter#48 "non-default values for Helm charts" (24 reactions, open since 2020), checkov#3910 wrong `default` namespace on Helm-rendered templates (7 reactions, closed). |
| Renderer trackers | flux2#2808 "flux build helmrelease" (96 reactions, open since 2022), argo-cd#11129 offline rendering (84 reactions). People want rendering; nobody has connected it to scanning. |
| Public repos running `kubescape/github-action` | 13 of 81 (16%) contain Argo CD or Flux objects. |
| Adoption | CNCF Argo CD end-user survey 2025: about 60% of respondents' clusters use Argo CD (185 responses). |

### 3.4 Prior art

| Tool | What it does | Why it doesn't close the gap |
|---|---|---|
| flate (Go, AGPL-3.0, active) | Renders Flux repos without a cluster, including HelmReleases | Fetches remote sources. AGPL, so Kubescape can't link it. Renders only, no checks. |
| flux-local (Python, Apache-2.0) | Same idea | Deprecated in favour of flate. |
| flux-build (Go, Apache-2.0) | Renders HelmReleases | Code is all `internal/`. Fetches charts. |
| kubechecks, argocd-diff-preview, `argocd app manifests --local` | Argo CD PR checks and diffs | All need a running Argo CD. There is no offline Argo CD renderer. |
| Checkov, Trivy, kube-linter, Polaris, kubeconform, Kyverno CLI | Scan YAML, Helm, Kustomize | None reads Application or HelmRelease. |

Lessons I'm taking: "offline" has to mean "no network" (flate's offline mode still fetches), values precedence has to follow the controller code exactly (flate and flux-local both shipped precedence bugs), and users need a way to supply inputs the tool can't fetch.

### 3.5 Verdict

| For | Against |
|---|---|
| The bug is real and reproducible on master (2.1). | Nobody is asking Kubescape for it (3.3). |
| Real repos get wrong results today (2.2). | Same-repo charts barely matter (1 of 2,892 HelmReleases), so it only pays off if users pass `--helm-chart-dir`. |
| Risky overrides are common on remote charts (351 apps, 29 repos). | Some layouts can't be reached statically (10 of 69 repos). |
| No other scanner does it, and there's no offline Argo CD renderer. | It adds a flag users must learn and a CI step (`helm pull`). |
| `fix` gives wrong advice for every GitOps app today (2.4). | |

My reading: the problem is real and affects many repos, but this is a feature that creates demand rather than answering it. Phase 1 (section 10) is useful to every Helm user on its own, so the risk of building it is small.

## 4. What exists today

Verified in code at 602b1c9a:

1. `getResourcesFromInput` (`core/pkg/resourcehandler/filesloader.go:597`) loads Kustomize folders, then Helm charts (skipping charts a Kustomize build owns), then plain files, then Terraform.
2. Argo CD and Flux kinds are wrapped as generic objects and dropped with no skip record, because no control asks for them (`filesloader.go:140-149`).
3. Helm values are global. One `HelmValueOptions` from `--values/--set/--set-string/--set-file/--release-name/--release-namespace/--kube-version/--api-versions` applies to every chart. The renderer already takes values and release options per call: `(*HelmChart).GetWorkloadsWithCapabilities` (`core/cautils/helmchart.go:277`).
4. Rendering merges the chart's `values.yaml` back in under whatever values are passed. To *replace* defaults (Flux `valuesFiles`), values must be swapped on a copy of the chart; `copyChartTree` (`helmchart.go:166`) already makes such copies.
5. Missing chart dependencies are not downloaded; the chart renders without them and Kubescape warns (`warnMissingHelmDependencies`, `helmchart.go:78`).
6. Rendered objects get no namespace unless the template sets one.
7. A file-based resource ID is `path=<FNV(source path)>/api=<group/version>/<namespace>/<kind>/<name>` (opa-utils `localworkloadenvelope.go:26`). The later of two equal IDs silently overwrites the earlier. Two owners of one chart produce equal IDs.
8. Each skipped manifest costs 5 coverage points and marks the scan degraded (`core/cautils/scancoverage.go`).
9. Path containment helpers exist: `pathcontainment.ResolveContainedPath` (`core/pkg/pathcontainment/containment.go:34`).
10. `KustomizeRenderResult` (`core/cautils/fileutils.go:835`) maps output objects to the local file they came from, where known. Every Kustomize base is also built on its own today.
11. `fix`: Helm sources are print-only (`PrepareHelmSuggestions`, `fixhandler.go:1278`; `isFixableSourceType`, `:2059`). Writes go through `YAMLTreeEditor` (`yaml_tree_editor.go`), which keeps comments and formatting, and `verifyFixTargets` (`fix_target.go:38`) checks the target document's apiVersion, kind, namespace and name before writing. `--verify` rescans the scan roots (`rescan.go`).
12. Kustomize remote bases and `helmCharts.repo` are fetched during a scan today. That is a #4009-class gap, separate from this proposal. It needs its own issue, which I'll file before this proposal is merged.

## 5. Related work and overlap

No existing proposal covers GitOps objects. This one is complementary to the ones below.

- **#4009 / #4020.** This design keeps their rule: the scanner never fetches. Charts come from the repo or from directories the user passes in.
- **#901.** Asked for chart-to-values mapping. This is that mapping, read from GitOps objects instead of a flag.
- **`repository-scan-contracts.md`.** Deferred Helm inputs. No contract fields in v1 (open question 8).
- **`evidence-of-finding.md`.** Owner attribution reuses the evidence model; no new evidence format.
- **designs-and-proposals#15 (partial-scan outcome).** "Not rendered" owners are exactly the partial-scan case. I'll align with it once it lands, and avoid a separate strict flag until then.
- **#5463 (Helm values correlation).** Reused as is. The fix side adds render checks on top, so a write never depends on the name match alone.
- **#5459 / #5462 (overlay remediation).** Not changed. Owner renders are Helm sources, so they never reach the overlay path. Writing into Kustomize patches that set HelmRelease values is left out of v1.
- **[shared-analysis-semantics](./shared-analysis-semantics.md).** Its completeness and typed limitations fit the rendered, partial and not-rendered states. v1 keeps `Partial` as a list of strings so it doesn't depend on that proposal; if it lands first, the reasons become its typed limitations.
- **[streaming-printer-api-and-output-contracts](./streaming-printer-api-and-output-contracts.md).** This proposal adds a report section (the GitOps summary) and a SARIF related location. Both go through the existing printers; if output contracts land first, the summary is added to them.
- **[fix-what-matters](./fix-what-matters.md).** It ranks what to fix first using runtime data. This proposal changes where a fix is written for GitOps apps. They don't overlap; a ranked finding on an owner render would get its fix from section 7.8.

## 6. Goals and non-goals

### Goals

1. With `--gitops`, every Argo CD Application with a Helm source and every Flux HelmRelease is rendered with its own values, release name and namespace, when its chart is available offline.
2. Charts are available offline if they're in the repo or in a directory passed with `--helm-chart-dir` with a record of the source they came from. A chart is only used for an owner (or a dependency) that names that same source. The same directories also fill in missing subchart dependencies, with or without `--gitops`.
3. Namespaced objects get the namespace Argo CD or Flux would give them. Objects whose scope can't be worked out offline are left as rendered and marked partial, never guessed.
4. Nothing is hidden: the default render stays, owner renders are added, and every owner that can't be rendered is listed with the reason and the `helm pull` command that would fix it.
5. The GitOps pass and `--helm-chart-dir` add no network access and no writes. Existing Kustomize remote fetches are unchanged (section 4, item 12).
6. Without the flags, output is unchanged (the same as upstream once timestamps, report IDs and result ordering are normalised).
7. `kubescape fix` proposes the change in the owner's own values for findings on owner renders, and writes it only when render checks confirm it fixes the finding and changes nothing else.

### Non-goals (v1)

- Fetching anything from the network.
- Re-running Kustomize with Flux `Kustomization` or Argo CD Kustomize edits (patches, images, prefix, `postBuild` substitution). The survey shows these rarely change results. The namespace is the exception, and it's handled without a rebuild.
- ApplicationSets, Helm-templated app-of-apps (the GOV.UK layout), Config Management Plugins, `sourceHydrator`, Flux `ArtifactGenerator`, Flux `postRenderers` (marked partial).
- Argo CD multi-source `$values` references and URL value files (marked not rendered; phase 4 stretch).
- Reading Secrets (`valuesFrom` with `kind: Secret`) or SOPS.
- `fix` writing into Kustomize patches, Secrets, ConfigMaps, Argo CD `helm.values` string blocks, `helm.parameters` or shared values files. These get a printed proposal only.
- `fix` editing chart templates (same rule as today).
- Any change in the operator, node-agent, storage or helm-charts.

## 7. Design

### 7.1 Where it runs

```mermaid
flowchart LR
    K[Kustomize pass] --> H[Helm pass, defaults as today]
    H --> P[Plain files]
    P --> G[GitOps pass]
    G --> O[Owner renders added]
    G --> N[Namespace applied to owned outputs]
    G --> S[GitOps summary]
```

The GitOps pass is one call at the end of `getResourcesFromInput`, behind `--gitops`. It runs **after** the existing passes:

- Flux keeps production values in overlay patches (`apps/production/podinfo-values.yaml` in the reference layout). The Kustomize pass already outputs the patched HelmRelease, so reading owners from build outputs gives the right values with no Flux emulation.
- The existing passes run exactly as they do today.

### 7.2 Finding owners

Owners come from Kustomize build outputs and from plain files no build consumed.

- Kubescape builds every Kustomize base on its own today. A base HelmRelease would then be an owner with base values, next to the overlay owners. The pass records which kustomizations each build includes and only takes owners from builds that no other build includes. If two overlays include one base (staging and production), there are two owners.
- An object is an owner only if it's complete: a HelmRelease with `spec.chart.spec.chart` or `spec.chartRef`; an Application with `spec.source` or `spec.sources`, and `spec.destination`. Patch files that only set `spec.values` are never owners.
- Kinds are matched on the API group: `argoproj.io` Application; `helm.toolkit.fluxcd.io` HelmRelease (`v2`, `v2beta1`, `v2beta2`); `kustomize.toolkit.fluxcd.io` Kustomization (namespace only). Kustomize's own `kustomize.config.k8s.io` Kustomization is never confused with Flux's.

### 7.3 Finding the chart

1. **Same repo.**
   - Argo CD: `path` on a source whose `repoURL` matches a git remote of the scanned repo (normalised: scheme, user, `.git`, case).
   - Flux: `chart.spec.chart: ./path` with a `GitRepository` whose URL matches the same way.
   - If the repo has no git remote, the owner is assumed to point at this repo and the render is marked partial with that reason.
   - Paths go through `pathcontainment.ResolveContainedPath` against the repo root.
2. **A chart directory, matched on its source.** A name and version alone can't show that a pulled chart is the one the owner names: two repositories can both publish `app` 1.0 with different templates. If only the wrong one is supplied, a name match would render it and report it as the owner's chart. So every chart under `--helm-chart-dir` must be listed in a record file at the root of that directory, `kubescape-charts.yaml`, that says where it came from:

   ```yaml
   charts:
     - repo: https://stefanprodan.github.io/podinfo   # HelmRepository / Argo CD repoURL
       chart: podinfo
       version: 6.7.1
       path: podinfo                                   # relative to this file
     - repo: oci://ghcr.io/stefanprodan/charts/podinfo  # OCIRepository URL; chart name is its last path element
       version: 6.7.1
       digest: sha256:...                              # only needed when the owner pins one
       path: podinfo-oci
   ```

   - The owner's source is the key:
     - Argo CD: `repoURL`, `chart` and `targetRevision`.
     - Flux HelmRepository: `spec.url`, `chart.spec.chart` and `chart.spec.version`.
     - Flux `OCIRepository`: `spec.url` and the tag, semver or digest in `spec.ref`.
   - URLs are compared after the same normalisation as git remotes. Version ranges pick the highest version among records with the same repo and chart.
   - The chart at `path` must have the recorded name and version in its `Chart.yaml`, or the record is rejected.
   - If the owner pins a digest, the record must carry the same digest, or the owner is not rendered. Kubescape can't check the content against the registry offline, so the record is the user's statement of what they pulled, like any other CI input (section 8).
   - **No record for the owner's source means not rendered**, with the reason "no chart from <repo> in --helm-chart-dir", even when a chart with the same name and version from another source is there. Two records for one source, chart and version that point at different content are an error for that owner, not a guess.
   - Charts without a record are never used. The CI recipe in the docs writes the record next to each `helm pull`, and the summary prints both.
3. **Otherwise not rendered.** The summary lists the owner, the reason, and the command to fix it (illustrative output):

   ```text
   Not rendered (2):
     clusters/prod/podinfo.yaml  HelmRelease podinfo/podinfo: no chart podinfo 6.7.x from https://stefanprodan.github.io/podinfo in --helm-chart-dir
       helm pull podinfo --repo https://stefanprodan.github.io/podinfo --version 6.7.x --untar -d <dir>
       and add {repo: https://stefanprodan.github.io/podinfo, chart: podinfo, version: <pulled>, path: podinfo} to <dir>/kubescape-charts.yaml
   ```

Source objects (`GitRepository`, `HelmRepository`, `OCIRepository`) and ConfigMaps are looked up in the owner's own build output first, then in parent directories up to the repo root; the nearest match wins. This covers the usual Flux layout, where sources live in `clusters/<env>/flux-system` and apps in `apps/`. Copies of one name that disagree make the render partial with a reason, rather than picking one.

Directories passed with `--helm-chart-dir` are excluded from the default Helm pass, even when they sit under the scan root, so pulled charts aren't scanned with their defaults. The CI recipe in the docs pulls outside the workspace anyway.

The same chart directories also fill in missing subchart dependencies for **every** chart in the scan, matched the same way on the dependency's `repository`, `name` and `version` from `Chart.yaml`. Dependencies with an `@alias` repository, or with no matching record, stay missing as they are today. That helps without `--gitops`: 60% of in-repo charts in the survey have unvendored dependencies.

### 7.4 Values

Lowest priority first. Every row was checked against controller source: Argo CD v3.6.6 (`reposerver/repository/repository.go:1334-1383`, `util/helm/cmd.go:500-514`), helm-controller v1.7.2 with `fluxcd/pkg/chartutil` v1.35.0 (`values.go:182-255`), source-controller v1.10.2.

| | Argo CD Application | Flux HelmRelease |
|---|---|---|
| Base | chart `values.yaml` | chart `values.yaml`, or `chart.spec.valuesFiles` merged in order, which *replace* it (the default is kept only if `values.yaml` is listed) |
| Then | `helm.valueFiles` in order (globs expand in lexical order) | `valuesFrom` ConfigMaps and Secrets in order (`valuesKey` default `values.yaml`) |
| Then | `helm.valuesObject`; `helm.values` is used only when `valuesObject` is unset, and ignored entirely otherwise | `spec.values` |
| Then | `helm.parameters`, `forceString` parameters, `fileParameters` (parsed like `--set`) | `valuesFrom` entries with `targetPath` |

Edge rules, also from the code:

- A missing Argo CD value file is an error unless `helm.ignoreMissingValueFiles` is true. A missing local Flux `valuesFiles` entry is an error unless `chart.spec.ignoreMissingValuesFiles` is true. Both make the owner "not rendered".
- A missing Flux `valuesFrom` resource or key marked `optional` is skipped. A Secret is never read, so the render is partial.
- When a `targetPath` entry and `spec.values` set the same key, the winner depends on entry order (map aliasing in chartutil). The render is marked partial instead of guessing.
- Value files and ConfigMaps must be inside the repo root.

### 7.5 Release name, namespace, Kubernetes version

| | Argo CD | Flux |
|---|---|---|
| `.Release.Name` | `helm.releaseName`, else the Application name. Over 53 characters or an invalid name is an error in Argo CD, so the owner is not rendered. | `spec.releaseName`, else `<targetNamespace>-<name>` or `<name>`. Over 53 characters: the first 40 characters, a hyphen, then the first 12 hex digits of the SHA-256 of the full name. |
| `.Release.Namespace` and namespace for namespaced objects without one | `helm.namespace`, else `destination.namespace` | `spec.targetNamespace`, else `metadata.namespace` (`storageNamespace` doesn't matter) |
| CRDs in `crds/` | rendered unless `helm.skipCrds` | not part of the render (applied separately) |

**Scope.** The namespace above is only added to namespaced objects, so the pass has to know each object's scope offline, the way the controller learns it from the cluster's discovery API. A list of built-in kinds can't do that for custom resources: a chart that installs a cluster-scoped custom resource would otherwise get the release namespace, unlike the deployed object, and namespace-based controls, exclusions and exceptions would then see the wrong thing. Scope is looked up by API group and kind, never by kind alone:

- **Built-in groups** (core and the `*.k8s.io` groups client-go knows): a static table in `core/pkg/gitops`. `IsResourceInNamespaceScope` in k8s-interface takes resource names, not kinds, so it can't be used directly.
- **Custom resources:** `spec.scope` of the CRD with the same `spec.group` and `spec.names.kind`, looked for in this order: the chart's own `crds/` directory and CRD templates, its subcharts (including ones filled from `--helm-chart-dir`), then CRDs anywhere else in the scan (other renders and plain manifests). CRDs are read for scope even when they aren't part of the render (Flux, or Argo CD with `skipCrds`).
- **Unknown:** no CRD for the group and kind is found, or two CRDs disagree. The object is kept exactly as rendered, with no namespace added, and the owner render is marked partial with "scope unknown for <group>/<kind>". Because no namespace is guessed, namespace-based exclusions and exceptions can't match it by accident. A bundled table of common third-party CRDs could shrink this case later, but isn't part of v1.

The same lookup decides which objects get a namespace copy for Kustomize-based apps below; objects of unknown scope get no copy and the reason is listed.

Helm v3, which Kubescape vendors (`helm.sh/helm/v3 v3.22.1`), reports Kubernetes v1.20 by default, so some charts emit removed APIs. Argo CD and Flux render with Helm 4 and the real cluster version. For owner renders without `--kube-version`, the prototype uses the newest Kubernetes minor Kubescape vendors (v1.37), unless the chart's `kubeVersion` constraint says otherwise. Default renders keep today's rule: the newest version the chart's `kubeVersion` allows, else v1.20 (open question 4).

Global `--values`/`--set` flags are not applied to owner renders. They describe one chart for the whole scan, and mixing them into an owner's values would change what that owner deploys.

**Namespace for Kustomize-based apps.** For a Flux `Kustomization` with `targetNamespace`, or an Argo CD Application with a Kustomize or plain-directory source, the pass finds that owner's objects in the existing outputs (by source folder) and **adds** a copy of each object that is namespaced (by the scope lookup above) and has none, with the owner's namespace and a discriminator (7.6). The original object keeps its ID and its findings; nothing loaded by an earlier pass is changed. It doesn't rebuild anything. If the owner also has patches, images, prefix or substitution, the copy is marked partial ("namespace applied, Kustomize edits not applied").

### 7.6 Additive renders and identity

Owner renders are **added**. The chart's default render stays as it is today.

- **Why additive.** Replacing the default render lets a pull request hide findings: add a HelmRelease that no cluster applies, give it safe values or an unresolvable chart, and the default render disappears. Namespace copies for Kustomize apps (7.5) are added the same way. So adding a GitOps object can only add findings; it can't flip or hide one that is reported today. Editing a real owner's values can change that owner's own findings, which is a normal change and what review is for. The cost is that default-render findings keep showing, as they do today (open question 2).
- **Identity.** Two environments of one chart are the normal case for Flux, and their renders would get equal IDs and overwrite each other. opa-utils gets an optional discriminator on `LocalWorkload`, stored in the object under `sourceDiscriminator` (next to the existing `sourcePath` key, and removed by `DeletePathEntry` the same way). `GetID` hashes `path + "\x00" + discriminator` into the same FNV hash, so the ID **format** doesn't change and `fix`'s ID parsing keeps working. With no discriminator the ID is exactly today's, so default renders, existing exceptions and the incremental cache are unaffected. It has to live inside the object, because the anonymizer and report decryption rebuild IDs from objects.
- **This is required, not cosmetic.** Without it, the `fix` prototype's `--verify` rescan saw the default render under the owner's ID and reported a fix as "resolved" when it wasn't.

### 7.7 Reporting

- **Pretty output:** owner-rendered resources show `Rendered by: HelmRelease flux-system/podinfo (clusters/prod/podinfo.yaml)`.
- **JSON:** an optional `gitOpsOwner` on the resource source (opa-utils, `omitempty`). `fix` reads the report, not the repo, so it carries everything `fix` needs (section 10.2 has the exact type): the owner's apiVersion, kind, namespace, name, file and document ordinal; the source index for multi-source Argo CD; the Kustomize build directory if it came from one; the chart and release settings; and the ordered values layers, each with its file, document, YAML path, whether it was applied, whether `fix` may edit it, and whether other owners share it.
- **Scan metadata:** `gitOps` and `helmChartDirs`, so `fix --verify` can rescan the same way.
- **`--hide` / `--encrypt`:** the owner record, the summary (console included) and the discriminator are pseudonymised and encrypted like the rest of the source. Chart directories are host paths and are treated as files.
- **Fingerprints:** the GitLab code-quality fingerprint (`codeQualityFingerprint`, `gitlabcodequalityprinter.go:215`) is built from the resource and file, so two Argo CD Applications deploying one chart to the same namespace on different clusters would collide. When `GitOpsOwner` is set, the owner's kind, namespace and name are added to the fingerprint. Fingerprints without an owner are unchanged.
- **Report size:** each owner-rendered resource carries its owner record, values layers included. Phase 2 measures the JSON size on the survey corpus; if it grows by more than about 10%, owners move into one table in the GitOps summary and resources point at them by index.
- **SARIF:** for charts in the repo, the template stays the primary location, so existing code-scanning alerts don't move. For charts from `--helm-chart-dir` the template isn't in the repo, so the location is the owner file. The owner is added as a related location.
- **GitOps summary:** rendered, partial and not rendered, with reasons. It is its own report section, not part of `SkippedManifests`: 20 remote apps × 5 points would take coverage to 0 the moment someone enables the flag (open question 3). A chart whose default render fails (the haynes-ops case) is still listed in `SkippedManifests` as today, even when its owner renders succeed; the GitOps summary links the two.

### 7.8 `fix`: edit the values where they are set

For a failed finding on an owner render:

1. **Find candidate keys.** Reuse `CorrelateFixPathsWithValues` unchanged. It needs two matching trailing path segments, so simple charts that use `.Values.privileged` never correlate. When exactly one template key's last segment matches the fix path's leaf, that key is also tried as a candidate. Candidates are only written if every check in step 3 passes.
2. **Pick the layer.** Walk the owner's values layers (7.4) from highest precedence down. The first layer that sets the key is the one to edit, because anything below it is overridden. If no layer sets it, the target is the owner's inline values: `spec.values` for Flux, `helm.valuesObject` (or `spec.sources[i].helm.valuesObject`) for Argo CD, created if missing. That only changes this one environment. **Exception:** if an Argo CD source has `helm.values` and no `valuesObject`, the edit is print-only, because creating `valuesObject` would make Argo CD drop the whole `helm.values` block.
3. **Render checks.** Re-render the chart in memory with all of the owner's layers:
   - without the edit, the render must reproduce the scanned value (otherwise our model of the layers is wrong);
   - with the edit, the failed fix path must have the expected value;
   - with the edit, nothing else may change in any rendered resource (a key that also feeds a label or another container is refused).

   Only then is the edit confirmed. Otherwise it's printed as a suggestion with the candidate keys, like today. An owner with a layer we can't read (a Secret, `fileParameters`) can't be checked, so it's always print-only.
4. **Where it can write.** Plain YAML in the repo: the owner document's inline values, or a values file from `valuesFiles` / `helm.valueFiles`. Edits go through `YAMLTreeEditor` with an expression like `select(di==N).spec.values.a.b |= false`, so comments and formatting are kept. The owner's identity is checked before writing (`verifyFixTargets` is given the owner, not the rendered Deployment). Values files have no identity, so they're checked by path containment.
5. **Print-only cases.** The winning layer is a Secret, a ConfigMap, an Argo CD `helm.values` string, `helm.parameters`, a file outside the repo, a values file or inline block shared by more than one owner, or the owner was built by Kustomize (the value could come from a base or any patch). The output names the layer and the file, and says that editing a lower layer won't help.
6. **Output.** Confirmed edits become ordinary `ResourceFixInfo`s, so they appear in the expected changes, go through the same confirmation prompt, stop before writing with `--dry-run`, and land in `--output-patch`. Print-only suggestions come after, grouped by owner. `--output-kustomize` declines owner renders with "edit the owner's values instead". The existing chart-values suggestions skip owner renders.
7. **`--verify`.** The rescan reads `gitOps` and `helmChartDirs` from the report and passes them on. `ScanRoots` includes the owners' roots, and that check moves before any file is written. A report made with `--hide` or `--encrypt` has pseudonymised chart directories, so `--verify` on it needs `--helm-chart-dir` again on the command line.

Default renders keep today's behaviour (suggestions against the chart's `values.yaml`). When the value is deliberate (a CNI that needs `privileged`), the right answer is still an exception, and `fix` only proposes.

### 7.9 What else changes

- **Exceptions:** owner renders have real namespaces and release names, so namespace-based exceptions match them as they would in the cluster.
- **Namespace-sensitive controls:** owner renders and namespace copies carry real namespaces, so they get different results from the default objects on purpose (C-0061 passes on the copy while the original keeps its finding). NetworkPolicy pairing and `--exclude-namespaces` see those namespaces too. Documented when the flag is turned on.
- **Watch, LocalScanner (and LSP through it), MCP `scan_local_iac` and the MCP remediation-verify tool (`cmd/mcpserver/remediation.go`):** these build `ScanInfo` themselves and need the two new fields passed through (phase 4).
- **Path filters:** an owner render is included when the owner file is included by the scan's path filters, even if the chart directory is not, because the owner is what deploys it.
- **Default exceptions:** owner renders and namespace copies have real namespaces, so default exceptions that match `kube-system` and similar namespaces apply to them (open question 6).

## 8. Security and trust

- **No new network access.** The GitOps pass reads the repo and the `--helm-chart-dir` directories, nothing else. Owner renders never run Kustomize, so no remote bases or `helmCharts.repo` are involved. Existing Kustomize remote fetches are unchanged and get their own issue (section 4, item 12). A test with a local HTTP server checks that dependency filling never connects (0 hits in the prototype); the GitOps pass gets the same test in phase 2.
- **Chart directories are trusted input.** They come from the user's CI, not from the pull request. If CI builds its pull list from the PR's own HelmReleases, a PR can make CI fetch any chart. Flux would fetch the same thing on merge. The docs will recommend pinning versions or digests and building the list from the base branch. Each chart is tied to its source by the record file (7.3), so a chart pulled for one owner can't be used for an owner that names a different source.
- **Paths.** Every path from a GitOps object (`path`, `valueFiles`, `fileParameters`, local chart paths) goes through `pathcontainment.ResolveContainedPath` before any read. Symlink escapes are rejected. `fix` writes go through the same containment checks as other fixes.
- **Bounded work.** Existing file size limits apply. Owners per scan and renders per chart are capped (defaults 1,000 and 50); anything over the cap is listed as not rendered. The Helm engine can't be cancelled mid-render, so the caps carry the weight.
- **Adding GitOps objects can't hide findings** (7.6).
- **No secrets.** Secret values are never read.
- **`fix` never writes a guess.** Every write passes three render checks (7.8 step 3) and the owner identity check.
- **The discriminator is not a secret.** It's a short hash of the owner's kind, namespace, name, file and position, so a known name can be confirmed by guessing. The prototype keeps it unchanged with `--hide`; phase 2 derives it from the pseudonymised values instead.

## 9. Performance and compatibility

- Cost: one extra walk over objects already in memory, plus one Helm render per (owner, chart). Each chart is loaded once and reused across owners.
- Prototype timing, median of 3 runs: a fleet fixture 6.6 s → 8.8 s (with `--gitops --helm-chart-dir`, so including the podinfo render); fluxclassic 9.3 s → 9.5 s; flux2-kustomize-helm-example 0.10 s → 0.10 s; argocd-example-apps 95.5 s → 96.5 s. The fleet fixture gap isn't explained yet and will be profiled in phase 2. Target: under 2x on real repos.
- Without the flags, output is unchanged. The prototype was compared to the upstream binary on 7 targets after normalising timestamps, report IDs and result ordering, which also differ between two upstream runs. The only remaining difference was the last digit of `complianceScore` on one target, which differs between upstream runs too.
- The opa-utils fields are optional with `omitempty`, so old reports decode unchanged.

## 10. Implementation plan

Phases 1 to 3 were mostly built and tested in the prototypes on 602b1c9a (Appendix B). Each phase lists what is still missing. Phase 4 is not built yet. Sizes are from the prototypes, including tests.

The core is phases 1, 2 and 3a. Phase 3b (writes) comes next, and phase 4 is stretch. The opa-utils PR is opened in week 1, so its release isn't on the critical path at week 4.

### 10.1 Phase 1: `--helm-chart-dir` (weeks 1-3, kubescape, about 965 lines)

Useful on its own, even if nothing else lands.

- `core/cautils/helmchartindex.go` (new):

  ```go
  // One entry per chart listed in a kubescape-charts.yaml record (7.3).
  type HelmChartIndexEntry struct {
      Repo    string // normalised source URL from the record
      Name    string
      Version string
      Digest  string // from the record, empty unless the owner pins one
      Path    string // chart directory or .tgz archive
      Root    string // the --helm-chart-dir it was found under
  }

  var (
      ErrHelmChartNotInDirectories = errors.New("no chart from this source in the --helm-chart-dir directories")
      ErrHelmChartAmbiguous        = errors.New("two different charts in the --helm-chart-dir directories have this source, name and version")
      ErrHelmChartRecordMismatch   = errors.New("the chart's Chart.yaml doesn't match its kubescape-charts.yaml record")
      ErrHelmChartDigestMismatch   = errors.New("the owner pins a digest the record doesn't carry")
  )

  func NewHelmChartIndex(dirs []string) (*HelmChartIndex, error)
  func (i *HelmChartIndex) Lookup(repo, name, constraint, digest string) (HelmChartIndexEntry, error)
  func (i *HelmChartIndex) Load(e HelmChartIndexEntry) (*HelmChart, error)
  func (i *HelmChartIndex) FillMissingDependencies(hc *HelmChart)
  func (i *HelmChartIndex) Len() int
  func NewHelmChartWithIndex(path string, index *HelmChartIndex) (*HelmChart, error)
  ```

- `core/cautils/helmrender.go` (new), used by both phase 2 and phase 3:

  ```go
  type ChartRenderOptions struct {
      Release      chartutil.ReleaseOptions
      Capabilities HelmCapabilityOptions
      IncludeCRDs  bool
  }

  // base, when non-nil, replaces the chart's values.yaml (Flux valuesFiles)
  // with no defaults leaking back. layers are merged on top, lowest first.
  func RenderChartWithValues(hc *HelmChart, base map[string]any, layers []map[string]any,
      opts ChartRenderOptions) (map[string][]workloadinterface.IMetadata, []error)
  ```

  Built on `GetWorkloadsWithCapabilities` (`helmchart.go:277`) and `copyChartTree` (`:166`). It never writes into the caller's maps.
- `ScanInfo.HelmChartDirs []string` and the `--helm-chart-dir` flag (repeatable) in `cmd/scan/scan.go`; `HelmValueOptions.ChartIndex` so the Helm pass fills dependencies.
- **Tests:** `TestHelmChartIndexLookup`, `TestHelmChartIndexAmbiguousVersion`, `TestHelmChartIndexMissingDirectory`, `TestHelmChartIndexSameNameVersionTwoSources`, `TestHelmChartIndexOnlyWrongSourceSupplied`, `TestHelmChartIndexUnrecordedChartIgnored`, `TestHelmChartIndexRecordMismatch`, `TestHelmChartIndexDigestMismatch`, `TestHelmChartDirFillsMissingDependenciesWithoutNetwork`, `TestHelmChartDirDependencyFromOtherSourceNotUsed`, `TestRenderChartWithValues` (base replace, layers, release, capabilities, subchart conditions), `TestRenderChartWithValuesDoesNotWriteIntoLayers`, `TestRenderChartWithValuesKeepsTemplatePaths`, `TestRenderChartWithValuesIncludeCRDs`.
- **Not built yet:** the record file. The prototype matches on name and version only, which is the gap 7.3 now closes.
- **Exit:** wrapper charts with pulled dependencies render fully; a chart with the right name and version from the wrong source is never used; the no-network test passes; output without the flag is unchanged.

### 10.2 Phase 2: opa-utils fields and `--gitops` (weeks 4-7, about 220 lines in opa-utils, 3,500 in kubescape)

**opa-utils PR** (opened in week 1; needs a release before the kubescape PR can drop its `replace`):

```go
// objectsenvelopes/localworkload/localworkloadenvelope.go
const DiscriminatorKey = "sourceDiscriminator"
func (localWorkload *LocalWorkload) SetDiscriminator(d string)
func (localWorkload *LocalWorkload) GetDiscriminator() string
// GetID hashes GetPath() + "\x00" + discriminator when it is set; unchanged otherwise.

// reporthandling: Source gains
GitOpsOwner *GitOpsOwner `json:"gitOpsOwner,omitempty"`

type GitOpsOwner struct {
    APIVersion   string              `json:"apiVersion"`
    Kind         string              `json:"kind"`
    Namespace    string              `json:"namespace,omitempty"`
    Name         string              `json:"name"`
    File         string              `json:"file,omitempty"`
    DocIndex     int                 `json:"docIndex"`    // the scanner's workload ordinal in File
    SourceIndex  int                 `json:"sourceIndex"` // -1 for spec.source and Flux
    BuiltBy      string              `json:"builtBy,omitempty"` // kustomization dir, if built
    Chart        GitOpsChart         `json:"chart"`
    Release      GitOpsRelease       `json:"release"`
    ValuesLayers []GitOpsValuesLayer `json:"valuesLayers"` // lowest precedence first
    Partial      []string            `json:"partial,omitempty"`
}

type GitOpsChart struct {
    Name    string `json:"name"`
    Version string `json:"version,omitempty"`
    Path    string `json:"path,omitempty"`
    Origin  string `json:"origin,omitempty"`
}

type GitOpsRelease struct {
    Name        string   `json:"name"`
    Namespace   string   `json:"namespace,omitempty"`
    KubeVersion string   `json:"kubeVersion,omitempty"`
    APIVersions []string `json:"apiVersions,omitempty"`
}

type GitOpsValuesLayer struct {
    Kind       string `json:"kind"` // chartValues, valuesFile, configMap, secret, inline,
                                    // valuesString, parameters, fileParameters
    File       string `json:"file,omitempty"`
    DocIndex   int    `json:"docIndex"`
    Path       string `json:"path,omitempty"` // e.g. spec.sources[1].helm.valuesObject
    ValuesKey  string `json:"valuesKey,omitempty"`
    Name       string `json:"name,omitempty"`
    TargetPath string `json:"targetPath,omitempty"`
    Editable   bool   `json:"editable"`
    Applied    bool   `json:"applied"` // false for an inline layer the owner doesn't set yet
    Shared     bool   `json:"shared,omitempty"`
}

// reporthandling/v2 ScanMetadata gains
GitOps        bool     `json:"gitOps,omitempty"`
HelmChartDirs []string `json:"helmChartDirs,omitempty"`
```

Tests: `TestDiscriminator` (ID changes with a discriminator, keeps its format, survives a rebuild from the object, is restored when removed), `TestDeletePathEntryRemovesDiscriminator`, `TestSourceWithoutGitOpsOwnerIsUnchanged`, `TestSourceGitOpsOwnerRoundTrip`.

**kubescape PR(s):**

- `core/pkg/gitops` (new, about 1,770 lines + 900 test). `owner.go` (decode owners, `FindOwners`), `lookup.go` (chart and source lookup), `plan.go` (one render plan per owner), `flux.go` and `argo.go` (the 7.4 and 7.5 rules), `render.go`, `record.go` (builds `GitOpsOwner`), `summary.go`:

  ```go
  type Document struct {
      Object   map[string]any
      File     string
      DocIndex int
      Raw      map[string]any // the object as written in File; nil when not known
      BuildDir string // set when the object came from a Kustomize build
  }
  type Owner struct {
      Kind, APIVersion, Namespace, Name string
      Doc         Document
      SourceIndex int
  }
  func FindOwners(docs []Document) []Owner
  func (o Owner) Discriminator(repoRoot string) string

  type Resolver struct {
      RepoRoot    string
      Remotes     []string
      Index       *cautils.HelmChartIndex
      Docs        []Document
      KubeVersion string
      APIVersions []string
  }
  func (r *Resolver) Plan(o Owner) *Plan
  func (r *Resolver) Record(p *Plan) *reporthandling.GitOpsOwner
  func MarkShared(plans []*Plan)
  func Render(p *Plan, hc *cautils.HelmChart, repoRoot string) (map[string][]workloadinterface.IMetadata, error)
  func NormalizeRepoURL(u string) string
  func ShortenName(name string) string // helm-controller's 53-character rule

  type Scope int
  const (
      ScopeUnknown Scope = iota
      ScopeNamespaced
      ScopeCluster
  )
  // Built from the built-in table plus every CRD found for the render (7.5).
  type ScopeIndex struct {
      byGroupKind map[schema.GroupKind]Scope // built-in table, then CRDs; disagreeing CRDs store ScopeUnknown
  }
  func NewScopeIndex(chartCRDs, dependencyCRDs, scanCRDs []workloadinterface.IMetadata) *ScopeIndex
  func (s *ScopeIndex) Scope(apiVersion, kind string) Scope
  ```

- `core/pkg/resourcehandler/gitops.go` (new): the pass called at the end of `getResourcesFromInput`. It collects documents, finds owners, plans, renders, sets the discriminator and `Source.GitOpsOwner`, and fills the summary.
- `core/cautils`: `ScanInfo.GitOps` and the `--gitops` flag; `KustomizeRenderResult.BuildKustomizationFiles` and `IncludedByAnotherBuild(dir)` (7.2); `(*LocalGitRepository).GetRemoteUrls()`; `OPASessionObj.GitOpsSummary`; scan metadata fields in `scanInfoToScanMetadata` (`scaninfo.go:606`).
- `core/pkg/anonymizer/session.go` and `core/pkg/reportcrypto/decrypt.go`: transform and decrypt `GitOpsOwner` field by field (both transform `Source` field by field today, so a new field would otherwise stay in cleartext).
- Printers: the `Rendered by:` line, the GitOps summary, the SARIF related location.
- `core/pkg/fixhandler`: a guard so `fix` and the chart-values suggestions skip owner renders until phase 3.
- **Tests:** `TestFindOwners`, `TestNormalizeRepoURL`, `TestFluxReleaseNameAndNamespace`, `TestFluxValuesPrecedence`, `TestArgoValuesPrecedence`, `TestNamespaceAndReleaseRules`, `TestArgoReleaseNameRules`, `TestChartLookup`, `TestScopeBuiltIn`, `TestScopeFromChartCRDs`, `TestScopeFromDependencyCRDs`, `TestScopeFromOtherScanOutput`, `TestScopeMissingCRDIsUnknown`, `TestScopeConflictingCRDsIsUnknown`, `TestClusterScopedCustomResourceGetsNoNamespace`, `TestNamespacedCustomResourceGetsNamespace`, `TestUnknownScopeMarksPartial`, `TestSourceLookupScope`, `TestTwoOwnersOfOneChartGetDifferentIDs`, `TestCRDsInRender`, `TestRecord`, `TestMarkShared`, `TestSummaryText`, `TestGitOpsPassInLoader`, `TestGitOpsPassOffChangesNothing`, `TestTransformResourceSourceGitOpsOwner`, `TestEncryptedGitOpsOwnerDecrypts`, `TestTransformGitOpsSummary`, `TestTransformSessionHidesGitOpsSummary`.
- **Not built yet:** the CRD scope lookup (the prototype uses a built-in list only), the `Rendered by:` line, the SARIF related location, the fingerprint change, owner caps, the discriminator and console summary under `--hide`, the no-network test for the GitOps pass, the report-size measurement.
- **Exit:** the section 2.1 repro and the haynes-ops case fail with `--gitops`; two owners of one chart give two sets of findings; output without the flags is unchanged.

### 10.3 Phase 3: `fix` on owner values (weeks 8-9, about 2,200 lines)

Split in two, so the part the maintainer asked for lands first:

- **3a (core): proposals.** For every finding on an owner render, print the owner file, the layer and the YAML path to change, with candidate keys and the reason when it can't be confirmed. No writes.
- **3b: render-checked writes.** Confirmed edits join the normal fix flow (7.8 steps 3 to 7).

- `core/pkg/fixhandler/gitops_values.go` (new, about 1,360 lines + 670 test). It chooses the layer, applies the edit, runs the three render checks and builds suggestions. The exported surface:

  ```go
  func (h *FixHandler) GitOpsSuggestions() []GitOpsFixSuggestion
  func (h *FixHandler) PrintGitOpsSuggestions(s []GitOpsFixSuggestion)
  func (h *FixHandler) HasGitOpsResources() bool
  ```

  Internally: layer choice walks the 7.4 order from the top, the render checks call `cautils.RenderChartWithValues`, and unique leaf candidates are added next to `CorrelateFixPathsWithValues` results. The prototype used a local copy of the owner types and a minimal render helper, because it was built before the scan side. In the real PR it takes `reporthandling.GitOpsOwner` from opa-utils and calls `cautils.RenderChartWithValues` from phase 1.
- `fixhandler.go`: `PrepareResourcesToFix` sends resources with an owner to the per-owner planner; `PrepareHelmSuggestions` skips them. `ResourceFixInfo` gains an unexported `gitOps *gitOpsTarget` (owner, layer, and the identity to check, nil for a values file); `fix_target.go` checks that identity instead of the rendered resource.
- `rescan.go`: `ScanRoots` includes the owners' roots. `core/core/fix.go`: the roots check moves before writing; `--verify` passes `gitOps` and `helmChartDirs` into the rescan's `ScanInfo`; `--output-kustomize` prints the decline.
- **Tests:** `TestChooseValuesLayer` (19 rows: every 7.4 row for both controllers, key set nowhere, shared file, file outside the repo, Kustomize-built owner, Secret above and below inline), `TestWithInlineLayerPosition`, `TestGitOpsFix_FluxFixture`, `TestGitOpsFix_ArgoFixture`, `TestGitOpsFix_RenderCheck` (confirmed; key the template ignores; key behind an `if`), `TestGitOpsFix_RenderCheckRefusesEditThatChangesMore`, `TestGitOpsFix_GoldenKeepsComments`, `TestGitOpsFix_WrongDocIndexRefusedAtApply`, `TestGitOpsFix_ValuesFileEdited`, `TestGitOpsFix_SharedValuesFileNeverWritten`, `TestGitOpsFix_ArgoMultiSourceIndex`, `TestGitOpsFix_KustomizeBuiltOwnerPrintOnly`, `TestGitOpsFix_ConfigMapLayerPrintOnly`, `TestGitOpsFix_ValuesFileOutsideRepoPrintOnly`, `TestDecodeGitOpsOwnersSurvivesReportDecode`. 
- **Not built yet:** passing `gitOps` and `helmChartDirs` into the `--verify` rescan, moving the roots check before writing, a fixture test for Argo `helm.values` without `valuesObject` (the layer-choice table already has the row), a symlink-escape test for owner and values files, and the `fix --verify` round trip with the scan side joined in.
- **Exit:** `fix` on the 2.1 repro edits the HelmRelease and `fix --verify` reports it resolved (and reports it still failing when the edit is reverted); a Kustomize-built HelmRelease and a Secret-backed value give a printed proposal and no write.

### 10.4 Phase 4 (stretch): namespace for Kustomize apps, pass-through, validation, docs (weeks 10-12)

Not built yet.


- Namespace for Flux `Kustomization` and Argo CD Kustomize or directory sources (7.5).
- Pass `GitOps` and `HelmChartDirs` through watch, LocalScanner and MCP `scan_local_iac`.
- Real-repo validation on the survey corpus; a fuzz target for owner decoding and path resolution.
- Docs: a getting-started section, the CLI reference, and a short GitOps guide with a CI recipe for `helm pull`.
- Stretch: Argo CD multi-source `$values`; Helm-templated app-of-apps.
- **Exit:** the flux-talos case gets a namespaced copy that passes C-0061 next to the original; the section 11 success criteria are met.

### 10.5 PR order

| # | Repo | PR | Depends on |
|---|---|---|---|
| 1 | opa-utils | discriminator, `GitOpsOwner`, scan metadata fields (opened in week 1) | none |
| 2 | kubescape | `--helm-chart-dir`, chart index, dependency fill, `RenderChartWithValues` | none |
| 3 | kubescape | `core/pkg/gitops` package with unit tests (not wired in) | 1, 2 |
| 4 | kubescape | `--gitops` loader pass, reporting, hide/encrypt, `fix` guard | 3 |
| 5 | kubescape | `fix` proposals (3a), then render-checked writes and `--verify` (3b) | 4 |
| 6 | kubescape | namespace for Kustomize apps, pass-through | 4 |
| 7 | kubescape | docs, fuzz target | 5, 6 |

Each PR stands alone and keeps output unchanged without the new flags.

## 11. Test plan

- **Unit:** one table per rule (owner detection, URL matching, chart lookup and version ranges, chart source records (same name and version from two sources, only the wrong one supplied, unrecorded charts, digest pins), scope (built-in, CRD in the chart, in a dependency, elsewhere in the scan, missing, conflicting), each 7.4 precedence row, release names including the 53-character rule, namespace rules, CRDs), with the controller source line linked in each test. The tests named in section 10 already pass in the prototypes.
- **Loader:** owners from Kustomize outputs vs plain files, bases only through the builds that include them, two owners of one chart, patch files ignored, ID stability for default renders.
- **Scan level:** the 2.1 repro, a chart with `required` values, a namespace-less Flux Kustomization, a remote HelmRelease with and without `--helm-chart-dir`, the same HelmRelease with only a same-name chart from another repository supplied (not rendered), and a chart that installs cluster-scoped and namespaced custom resources, with and without their CRDs.
- **Regression:** JSON output without the flags compared with the previous build on the fixture set, after normalising timestamps, report IDs, result ordering and the score digits that already vary between runs.
- **Fix:** the table in 10.3, plus golden diffs and the `--verify` round trip.
- **Security:** no-network tests for dependency filling and the GitOps pass, path escape and symlink tests, owner caps, `--hide` leaks nothing in the report or the console (names, paths, chart dirs, discriminators).
- **Oracles (local, not in CI):** `helm template` with the same values; `flate build` for Flux layouts (an AGPL tool run as a separate binary, never imported).
- **Success criteria:** the three cases in section 2.2 behave as described (GOV.UK rendered by hand with its values). On the 69-repo corpus, every HelmRelease and Helm Application is rendered, partial or not rendered with a reason; none is silently dropped. Scan time under 2x.

## 12. Alternatives considered

- **Docs only.** A recipe for `flate build | kubescape scan -` (Flux) and `argocd-diff-preview --output-app-manifests` (Argo CD, needs a running Argo CD). Cheap and honest given the weak demand, but it loses the link to source files, the PR annotations and `fix`, and leaves Argo CD users without an offline path. **This is my fallback** if maintainers don't want the feature: docs, phase 1, and the separate remote-fetch issue.
- **Same-repo charts only.** My first draft. It would render 1 of 2,892 HelmReleases. Rejected.
- **Fetch charts during the scan.** Covers the most repos, but breaks #4009, and Kubescape would need its own allowlist, auth and digest pinning. Rejected for now; `--helm-chart-dir` keeps fetching in the user's hands.
- **Replace the default render.** Cleaner output, but a pull request could hide findings. Rejected for v1.
- **Full Flux emulation (generator, overlay rebuild, substitution).** Rarely changes results and is most of the cost. Rejected for v1.
- **Import flate.** AGPL. Rejected.
- **`fix` through `--output-kustomize` post-renderer patches.** They would fight the GitOps controller's own render and hide the real setting. Rejected.
- **`fix` writing on a name match alone.** #5463 kept Helm suggestions print-only because a name match can point at the wrong key. Rejected; writes need the render checks.

## 13. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Not enough users care (weak demand) | Phase 1 is useful on its own; docs fallback in section 12. |
| Users won't set up `--helm-chart-dir` and its record file | The summary prints the exact `helm pull` command and record line; the docs give a CI recipe that writes both. |
| Custom resources whose CRD isn't in the scan | Left as rendered with no namespace and marked partial (7.5); counted on the corpus in phase 2. |
| Our values precedence differs from the controllers | Rules taken from controller source with line references; oracle checks; anything not modelled is marked partial. |
| Helm 3 (Kubescape) vs Helm 4 (Argo CD 3.6, Flux helm-controller 1.7) template differences | Documented; checked on the corpus. |
| `fix` writes a change that doesn't fix the finding, or changes more | Three render checks and the identity check; everything else is print-only; `--dry-run` and `--verify` as for other fixes. |
| Few findings get a confirmed edit | Measured on the corpus in phase 3. A printed proposal that names the right file is still better than today's advice. |
| Namespace changes surprise existing exceptions | Only owner renders and owned outputs change, and only with the flag. Documented. |
| opa-utils release timing | Small, additive fields; phase 1 doesn't need them. |
| Unexplained slowdown on some layouts (fleet fixture +2 s) | Profiled in phase 2; owners per scan are capped. |
| Reports grow because each resource carries its owner record | Measured in phase 2; owners move into one table if it grows by more than about 10% (7.7). |
| Review load: about 7,000 lines over 7 PRs | Prototypes exist for phases 1 to 3; PRs are small and ordered (10.5); phase 4 is stretch. |

## 14. Open questions

Each has my current recommendation.

1. **Scope.** Phases 1, 2 and 3a as the core, 3b next, phase 4 as stretch (my recommendation), or should namespace handling for Kustomize apps move ahead of `fix`?
2. **Additive vs replace.** Keep the default render always (my recommendation for v1), or drop it when every owner of the chart rendered cleanly?
3. **How unrendered owners count toward coverage.** One degradation entry for the whole GitOps summary (my recommendation), one per owner like skips today, or nothing until #15 lands? Should namespace copies (7.5) count as owner renders here?
4. **Kubernetes version for owner renders.** Use the newest vendored minor unless the chart constrains it (my recommendation, documented, overridable with `--kube-version`), or keep Helm's v1.20?
5. **Namespace copies without rebuilding.** Is "namespace applied, edits not applied, marked partial" acceptable, or should those owners be listed as not rendered?
6. **Default exceptions on owner renders.** Default exceptions that match `kube-system` and similar namespaces will now apply to owner renders and namespace copies, like in the cluster. Is that intended (my recommendation: yes, and documented)?
7. **The opa-utils discriminator.** Is a `sourceDiscriminator` key in the object, hashed into `GetID` only when set, the right place?
8. **Scan contracts.** Contracts are implemented (`cmd/scan/apply_contract.go`), and a `coverageBelow` gate won't see unrendered owners if they stay out of coverage. Leave GitOps settings out of contracts for now (my recommendation), or add `gitops` and chart directories in phase 4?
9. **`fix` writes or only proposes.** Ship 3a proposals first and add render-checked writes in 3b behind the same prompt, `--dry-run` and `--output-patch` (my recommendation), or keep owner fixes print-only in v1?
10. **Kustomize-built HelmReleases in `fix`.** Print-only in v1 (my recommendation), or pick the file when exactly one of the kustomization's inputs sets the key?
11. **Single-key candidates in `fix`.** Accept a unique leaf match as a candidate when all three render checks pass (my recommendation), or require #5463's two-segment match even with the checks?

## 15. Decision requested

1. Confirm the scope in open question 1.
2. Answers to open questions 2, 3 and 7, which shape phase 2, and 9 and 11, which shape phase 3.
3. OK to start with phase 1 (`--helm-chart-dir`), which is useful either way.

## Appendix A: how the claims were checked

- **Code:** read at upstream master 602b1c9a. Every file and line reference was checked on that commit.
- **Controller rules:** Argo CD v3.6.6 (`reposerver/repository/repository.go`, `controller/state.go`, `util/helm/cmd.go`, `pkg/apis/application/v1alpha1/types.go`); helm-controller v1.7.2 (`internal/release/name.go`, `internal/action/install.go`, `api/v2/helmrelease_types.go`); `fluxcd/pkg/chartutil` v1.35.0 (`values.go`, behaviour also run in a small Go program for the `targetPath` clash); source-controller v1.10.2 (`internal/helm/chart/builder_local.go`).
- **Repro:** CLI built from master, run on the section 2.1 fixtures (Flux and Argo CD), C-0057 read from the JSON report.
- **Survey:** 69 public repos shallow-cloned on 2026-12-09. Every HelmRelease, Application, ApplicationSet and Flux Kustomization parsed and classified; app-of-apps charts rendered with defaults to find templated Applications (25 of 33 rendered); units de-duplicated per repo. Every number in section 3 was recomputed from the saved data a second time for this version.
- **Real cases:** scanned with the CLI from master, with and without the owner's values applied by hand.
- **Demand:** issue and discussion searches across Kubescape repos and 7 other scanners; reaction counts re-read from the GitHub API on 2026-12-10; 81 public repos using `kubescape/github-action` cloned and checked.
- **Prior art:** tool source and READMEs, checked 2026-12-09.

## Appendix B: prototype results

Two throwaway prototypes on 602b1c9a (opa-utils v0.0.322 through a `replace`). Nothing was merged or pushed. `go test` and `go vet` pass for every touched package, including the full cautils, gitops, resourcehandler, anonymizer, reportcrypto, fixhandler, cmd/scan, printer/v2 and opa-utils suites.

**Scan side** (28 files, +4,467 lines in kubescape; 5 files, +217 in opa-utils). Fleet fixture: git remote `example/fleet`, two HelmReleases of `charts/app` (staging `privileged: false`, prod `true`), podinfo 6.7.x from a HelmRepository, and an Argo CD Application for cilium 1.16.5:

| Scan | C-0057 | Resources |
|---|---|---|
| no flags | passed | 1 passed (default render) |
| `--gitops` | failed | 2 passed, 1 failed (default, staging pass; prod fails) |
| `--gitops --helm-chart-dir` | failed | 2 passed, 2 failed (podinfo now rendered and failing) |

The three IDs were different (`path=2100148397/…`, `path=3643935517/…`, `path=407708001/…`) and stable across runs. cilium and podinfo were listed as not rendered with their `helm pull` commands. In the JSON report, `--hide` leaked no names, paths or chart directories. The console summary and the discriminators still showed them; both are listed under phase 2 as not built yet.

**Fix side** (+2,195 lines). On the Flux fixture, `fix --dry-run` listed "Values of: HelmRelease flux-system/app … spec.values.privileged = false", and `fix --output-patch` wrote a patch that `git apply --check` accepts:

```diff
diff --git a/clusters/prod/helmrelease.yaml b/clusters/prod/helmrelease.yaml
--- a/clusters/prod/helmrelease.yaml
+++ b/clusters/prod/helmrelease.yaml
@@ -13,4 +13,4 @@
         kind: GitRepository
         name: repo
   values:
-    privileged: true
+    privileged: false
```

The render check confirmed the edit fixes C-0057. C-0016 (`allowPrivilegeEscalation`) has no values key in that chart, so it was printed with the candidate keys. `--output-kustomize` printed the decline and wrote no Kustomize files. The fix prototype ran before the scan prototype existed, so it read hand-injected owner metadata. Joining the two and running `fix --verify` end to end is the first task of phase 3. (A `--verify` run without the discriminator reported a false "resolved"; that is why 7.6 makes it required.)

The prototypes found about 20 problems in my earlier draft (wrong controller rules, ID and identity gaps, `--verify` and hide/encrypt gaps, missing render checks). All of them are fixed in the design above.

## References

- kubescape [#4009](https://github.com/kubescape/kubescape/issues/4009), [#4020](https://github.com/kubescape/kubescape/pull/4020), [#901](https://github.com/kubescape/kubescape/issues/901), [#5459](https://github.com/kubescape/kubescape/issues/5459), [#5463](https://github.com/kubescape/kubescape/pull/5463)
- designs-and-proposals [#15](https://github.com/kubescape/designs-and-proposals/pull/15)
- [kube-linter#48](https://github.com/stackrox/kube-linter/issues/48), [checkov#3910](https://github.com/bridgecrewio/checkov/issues/3910), [flux2#2808](https://github.com/fluxcd/flux2/issues/2808), [argo-cd#11129](https://github.com/argoproj/argo-cd/issues/11129)
- [CNCF Argo CD end-user survey 2025](https://www.cncf.io/announcements/2025/07/24/cncf-end-user-survey-finds-argo-cd-as-majority-adopted-gitops-solution-for-kubernetes)
- Real-world cases: [alphagov/govuk-helm-charts](https://github.com/alphagov/govuk-helm-charts), [thaynes43/haynes-ops](https://github.com/thaynes43/haynes-ops), [bluevulpine/flux-talos](https://github.com/bluevulpine/flux-talos)
- Prior art: [flate](https://github.com/home-operations/flate), [flux-local](https://github.com/allenporter/flux-local), [kubechecks](https://github.com/zapier/kubechecks), [argocd-diff-preview](https://github.com/dag-andersen/argocd-diff-preview)
- Controllers: [argo-cd v3.6.6](https://github.com/argoproj/argo-cd/tree/v3.6.6), [helm-controller v1.7.2](https://github.com/fluxcd/helm-controller/tree/v1.7.2), [fluxcd/pkg chartutil v1.35.0](https://github.com/fluxcd/pkg/tree/chartutil/v1.35.0/chartutil)
