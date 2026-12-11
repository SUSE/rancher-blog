---
title: "Fleet vs Argo CD vs Flux: when Rancher's built-in GitOps is enough"
image: "images/featured.png"
date: 2026-12-17T09:00:00
slug: "fleet-vs-argo-cd-vs-flux-rancher-gitops"
authors: ["Victor Estival"]
products: ["Fleet"]
tags: ["gitops", "multi-cluster"]
description: "Fleet ships with Rancher. When it is enough, when Argo CD or Flux fits better, and how to run Argo CD through the Rancher proxy, from a lab run."
draft: false
---

If you run [Rancher](https://ranchermanager.docs.rancher.com/), you already have a GitOps engine. [Fleet](https://fleet.rancher.io/) comes preinstalled and sits behind the Continuous Delivery menu. So the useful question is whether Fleet is enough, or whether you need [Argo CD](https://argo-cd.readthedocs.io/) or [Flux](https://fluxcd.io/) as well.

Fleet is enough when the job is delivering the same platform configuration to many clusters that Rancher already manages. Application teams that want their own GitOps console, with a live diff and ordered syncs, are better served by Argo CD. Teams that want every cluster to reconcile itself, with no hub, are better served by Flux. And you do not have to pick one. I ran Argo CD next to Rancher in a lab, pointed it at two Rancher-managed clusters through the Rancher proxy, and gave each tool one job. Here is what worked, and the one thing that surprised me.

One note on evidence before the table. I ran Fleet and Argo CD. I did not run Flux, so everything this post says about Flux comes from the Flux documentation, with links.

## Fleet, Argo CD and Flux, head to head

| | Fleet | Argo CD | Flux |
| --- | --- | --- | --- |
| Licence and home | Apache 2.0, a Rancher project from SUSE | Apache 2.0, CNCF graduated | Apache 2.0, CNCF graduated |
| Where it runs | Controller on the Rancher cluster, agent in each cluster | Usually one central instance | Controllers in each cluster by default |
| Who connects to whom | Agents connect to the controller | The controller calls each cluster's API | Each cluster pulls its own sources |
| Cluster selection | Labels on the clusters in Rancher | Labels on Argo CD's own cluster Secrets | Not needed per cluster, `kubeConfig` for remote clusters |
| Ordering | `dependsOn` between bundles | Sync waves and hooks inside an application | `dependsOn` between Kustomizations or HelmReleases |
| Web UI | Rancher Continuous Delivery | Built in, one view per application | Not in Flux itself, the separate Flux Operator embeds one |
| Manual changes | Flagged as Modified, reverted only with `correctDrift` | Flagged as OutOfSync, reverted only with `selfHeal` | Kustomizations revert them on every reconcile, HelmReleases with `driftDetection` |

Where this came from: the Fleet and Argo CD columns are the documentation plus the lab described at the end. The Flux column is documentation only.

## Pick your tool

If you only read one part of this post, read this one.

![Decision tree. First question: are your clusters registered in Rancher? If no: do you want one central UI for all clusters? Yes leads to Argo CD, no leads to Flux, one per cluster. If yes: do app teams need their own console, live diffs and ordered syncs? No leads to Fleet with nothing to add, yes leads to Fleet for the baseline and Argo CD for apps.](images/which-gitops-tool.png)
*Figure 1. Three questions decide most cases. The post spends the most time on the outcome at the bottom right.*

Flux is missing from the Rancher branch of the tree only because Fleet is already installed there. Flux installs on any Kubernetes cluster, Rancher-managed ones included, and the Flux reasons below apply there too. I did not run that combination.

- Pick Fleet when your clusters are registered in Rancher and the main user is the platform team, deploying a baseline (monitoring agents, policies, ingress, operators) to groups of clusters selected by label.
- Pick Argo CD when application teams need a UI of their own, per-application RBAC, sync waves and hooks, or when your clusters do not live in Rancher.
- Pick Flux when you want each cluster to reconcile itself from Git or an OCI registry, with no central server to run.
- Run Fleet and Argo CD together when you need both: Fleet for the cluster baseline, Argo CD for the apps.

## What Fleet is good at

Fleet is a set of Kubernetes controllers and custom resources. You point a `GitRepo` at a repository, and Fleet turns each path into a bundle. A bundle can hold raw YAML, a Helm chart, Kustomize, or a mix, and the [Fleet docs](https://fleet.rancher.io/) say all of it is turned into a Helm chart before it is deployed. That Helm detail comes back in the next section.

Labels do the targeting. Clusters you provision or import in Rancher land in the `fleet-default` workspace, and the labels on those clusters show up on Fleet's own cluster objects. This is my lab, seven clusters, read from the Rancher local cluster:

```
$ kubectl -n fleet-default get clusters.fleet.cattle.io -L env,location,type,team
NAME          BUNDLES-READY   ENV       LOCATION   TYPE      TEAM
eks-prod      2/2             prod      aws        eks
k3k-team-a    1/1             dev       on-prem    virtual   team-a
k3k-team-b    1/1             dev       on-prem    virtual   team-b
k3k-team-c    0/1             dev       on-prem    virtual   team-c
k3s-single    2/2             prod      edge       k3s
rke2-ha       2/2             prod      on-prem    rke2
rke2-single   2/2             staging   on-prem    rke2
```

(LAST-SEEN and STATUS columns trimmed. The 0/1 on k3k-team-c is a Fleet agent that had not checked in yet, unrelated to this test.)

![Rancher Continuous Delivery Clusters table in the fleet-default workspace. Seven clusters listed, all Active, each with its labels under the name, such as env=prod, location=on-prem and type=rke2.](images/fleet-clusters-labels-v2-20261210.jpg)
*Figure 2. The labels you set on clusters in Rancher are the labels Fleet selects on. Cropped to the cluster table.*

One commit can reach several clusters with different values per group. I pointed a `GitRepo` at a path with this `fleet.yaml`, targeting `env: prod`. It deploys the [podinfo](https://github.com/stefanprodan/podinfo) Helm chart everywhere and changes only the colour per distribution, chosen by the `type` label:

```yaml
defaultNamespace: one-commit
helm:
  repo: https://stefanprodan.github.io/podinfo
  chart: podinfo
  version: 6.15.0
  releaseName: podinfo
  values:
    replicaCount: 1
    ui:
      message: "v2, one commit"
targetCustomizations:
  - name: eks
    clusterSelector:
      matchLabels: {type: eks}
    helm:
      values:
        ui: {color: "#ff9900"}
  - name: k3s
    clusterSelector:
      matchLabels: {type: k3s}
    helm:
      values:
        ui: {color: "#30ba78"}
  - name: rke2
    clusterSelector:
      matchLabels: {type: rke2}
    helm:
      values:
        ui: {color: "#0c322c"}
```

The first deploy reached 3 of 3 clusters (EKS, K3s and RKE2) in 102 seconds, with Git polling at 15 seconds, the default. Then I changed the message in one commit. When I checked two minutes after the push, all three BundleDeployments carried the new commit and were ready:

```
NS                                               NAME                    READY
cluster-fleet-default-eks-prod-7b0804244ccc      one-commit-one-commit   true
cluster-fleet-default-k3s-single-0591cd51549c    one-commit-one-commit   true
cluster-fleet-default-rke2-ha-b7b5233c9ef8       one-commit-one-commit   true
-- eks-prod:   PODINFO_UI_MESSAGE=v2, one commit PODINFO_UI_COLOR=#ff9900
-- k3s-single: PODINFO_UI_MESSAGE=v2, one commit PODINFO_UI_COLOR=#30ba78
-- rke2-ha:    PODINFO_UI_MESSAGE=v2, one commit PODINFO_UI_COLOR=#0c322c
```

(Commit column trimmed. All three rows showed the same commit hash.)

Fleet pulls, in two stages. The [Fleet architecture page](https://fleet.rancher.io/explanations/architecture) puts it this way: the Fleet controller pulls from Git, and the cluster agents pull from the Fleet controller. The controller does not initiate connections to downstream clusters, so those clusters can sit in private networks or behind NAT, as long as each agent can reach the Kubernetes API of the cluster that runs the controller. That design fits edge sites, where the hub often cannot reach in. I did not cut a link in the lab, so I have no measurement of how an agent behaves when it loses the connection and gets it back.

![Flow from a Git repository to a GitRepo resource on the Rancher cluster, rendered into bundles, with an agent in each downstream cluster pulling its own BundleDeployment.](images/fleet-pull-flow.png)
*Figure 3. The Fleet controller reads Git and renders bundles. Each downstream agent pulls what is meant for its cluster.*

## Where Fleet is thin

Knowing the gaps now saves you a migration later.

The UI is built around bundles. Rancher's Continuous Delivery view shows GitRepos, bundles and their state per cluster. Argo CD's UI shows a resource tree for each application, a diff against Git, and sync and rollback buttons per application. If your application developers spend their day in the GitOps console, they will notice the difference.

Ordering is per bundle. Fleet's `dependsOn`, set in [`fleet.yaml`](https://fleet.rancher.io/reference/ref-fleet-yaml), holds a bundle back until the bundles it depends on are ready. That covers "install the operator before the custom resources". Argo CD goes further inside one application: [sync waves](https://argo-cd.readthedocs.io/en/stable/user-guide/sync-waves/) order individual resources, and `PreSync`, `Sync` and `PostSync` hooks run jobs at fixed points, for example a database migration before the new pods roll out.

Everything becomes a Helm release. Because Fleet deploys every bundle through Helm, adopting resources that already exist in a cluster runs into Helm's ownership checks. `fleet.yaml` has a `takeOwnership` option that makes Helm skip the check for its own annotations. Plan for it before you point Fleet at clusters that someone has been managing by hand.

Drift correction is off unless you turn it on. Out of the box, the [Fleet docs](https://fleet.rancher.io/how-tos-for-users/bundle-diffs) say a manual `kubectl edit` on a managed resource marks the bundle as Modified, and Fleet leaves the change in place. To have Fleet revert it, set `correctDrift.enabled: true` on the [`GitRepo`](https://fleet.rancher.io/reference/ref-gitrepo). When I did, and then scaled a managed Deployment from 3 replicas to 1 by hand, Fleet set it back to 3 within 7 seconds.

## Where Argo CD is the better tool

Argo CD is built for application delivery. You get the per-application UI, its own RBAC and SSO options, notifications, and the sync waves and hooks above. [ApplicationSets](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/Generators-Cluster/) cover multi-cluster: one template, many generated applications, one per matching cluster.

The trade-off is architectural. In the usual setup, one Argo CD instance manages many clusters. Its application controller talks to each cluster's Kubernetes API, with credentials stored as Secrets in the Argo CD namespace, so the hub needs a network path to every cluster. The Rancher proxy changes that part. The [Rancher docs](https://ranchermanager.docs.rancher.com/reference-guides/rancher-manager-architecture/communicating-with-downstream-user-clusters) say the authentication proxy forwards all Kubernetes API calls to downstream clusters, and each cluster agent opens a tunnel to the Rancher server. Registered through the proxy, as in the steps below, Argo CD then needs a network path to Rancher only, at the price of depending on Rancher. My lab did not put a downstream cluster behind NAT, so that is a reading of the docs. When one controller manages too many clusters and uses too much memory, the [high availability guide](https://argo-cd.readthedocs.io/en/stable/operator-manual/high_availability/) describes sharding clusters across controller replicas. A pull-based option exists too: [argocd-agent](https://github.com/argoproj-labs/argocd-agent), under argoproj-labs, has agents in the workload clusters connect back to the hub. Its README says the project is still working toward GA, so check its status before you design around it.

## Where Flux is the better tool

Flux removes the hub. In the default layout you install it into each cluster, and each cluster reconciles its own [`Kustomization`](https://fluxcd.io/flux/components/kustomize/kustomizations/) and [`HelmRelease`](https://fluxcd.io/flux/components/helm/helmreleases/) objects from Git, a Helm repository, a bucket or an OCI registry. There is no central server to keep running, and nothing outside the cluster needs credentials to it. If you do want one cluster to deploy into others, both resources take a `kubeConfig` field for remote clusters.

Three more things from the Flux docs matter for this comparison. OCI artifacts are a supported source, with verification of [artifacts signed with Cosign](https://fluxcd.io/flux/cheatsheets/oci-artifacts/), which suits teams that already sign and scan everything in a registry. A Kustomization reverts manual changes every time it reconciles, with no extra setting. And `dependsOn` gives you ordering between Kustomizations or between HelmReleases.

Flux itself ships no web UI. The [Flux Operator](https://fluxoperator.dev/web-ui/), a separate AGPL-3.0 project built by Flux maintainers at ControlPlane, embeds one. As said at the top, I did not run Flux for this post, so treat this section as a reading of the docs.

## Running Argo CD alongside Rancher

This is the pattern for teams that want both: Fleet owns the cluster baseline, Argo CD owns the applications.

### Step 1: put Argo CD on its own cluster

Pick a cluster other than Rancher's local cluster. In the lab I used an EKS cluster imported into Rancher and applied the stable Argo CD install manifest. All seven pods were running in about 70 seconds. Once you settle on a version, you can hand the manifest or the `argo-cd` Helm chart to Fleet, so Argo CD itself lives in Git. I did not run that last part.

### Step 2: register your Rancher clusters through the Rancher proxy

Argo CD reads clusters from Secrets labelled `argocd.argoproj.io/secret-type: cluster`, as its [declarative setup guide](https://argo-cd.readthedocs.io/en/stable/operator-manual/declarative-setup/) describes. Point `server` at Rancher's proxy endpoint for the cluster, `/k8s/clusters/<cluster-id>`, so every call goes through Rancher's authentication and RBAC:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: cluster-rke2-ha
  namespace: argocd
  labels:
    argocd.argoproj.io/secret-type: cluster
    env: prod
    distro: rke2
type: Opaque
stringData:
  name: rke2-ha
  server: "https://<rancher-host>/k8s/clusters/<cluster-id>"
  config: |
    {
      "bearerToken": "<Rancher token for this cluster>",
      "tlsClientConfig": { "insecure": false }
    }
```

In the lab I took the token from the kubeconfig Rancher generates for each provisioned cluster. Outside a lab, give Argo CD its own Rancher user with only the access it needs, because calls through the proxy run with that user's permissions. My lab certificate was self-signed, so I set `insecure: true`. Do not copy that: put the CA in `caData` instead.

Both clusters came up as Successful in Argo CD, on Kubernetes v1.36.4. Both are clusters that Rancher provisioned. I did not register an imported cluster this way.

![Argo CD Settings, Clusters page listing in-cluster, k3s-single and rke2-ha. The two Rancher clusters are reached through a /k8s/clusters URL, with the host and cluster IDs blurred, and show connection status Successful.](images/argocd-clusters-rancher-proxy.jpg)
*Figure 4. Two Rancher-managed clusters registered in Argo CD through the Rancher proxy. Host and cluster IDs are blurred.*

Here is the part that surprised me. Argo CD does not read the labels you set in Rancher. Fleet selects on the cluster labels in Rancher. Argo CD's cluster generator selects on the labels of Argo CD's own cluster Secrets, and nothing copies the Rancher labels there. So `env=prod` lives in two places, and you keep the two copies in step yourself:

```
$ kubectl -n argocd get secrets -l argocd.argoproj.io/secret-type=cluster --show-labels
NAME                 TYPE     DATA   LABELS
cluster-k3s-single   Opaque   3      argocd.argoproj.io/secret-type=cluster,distro=k3s,env=prod
cluster-rke2-ha      Opaque   3      argocd.argoproj.io/secret-type=cluster,distro=rke2,env=prod
```

(AGE column trimmed.)

If you add a cluster to `env=prod` in Rancher and forget the Secret, Fleet deploys the baseline to that cluster and Argo CD generates no application for it. Generate the Secrets from one source, or at least check both lists in the same review.

Two more warnings, both from the Rancher docs. Kubeconfig tokens that Rancher issues to a user expire: the [default lifetime](https://ranchermanager.docs.rancher.com/api/api-tokens) is 43200 minutes, which is 30 days, so plan the rotation before a sync fails at night. I did not check the lifetime of the token I used in the lab. And the proxy path depends on Rancher being up. For RKE2 and K3s clusters, the [authorized cluster endpoint](https://ranchermanager.docs.rancher.com/reference-guides/rancher-manager-architecture/communicating-with-downstream-user-clusters) adds a kubeconfig context that talks to the downstream API server directly, which the docs recommend for reaching a cluster while Rancher is down. Hosted clusters such as Amazon EKS do not offer that endpoint. I did not test Argo CD over it.

### Step 3: generate applications by label

One ApplicationSet deploys an app to every cluster whose Secret carries `env: prod`. I did not keep the file I applied, so this is rebuilt from the lab log: the generator, the selector, the chart and the sync policy are what ran. The `goTemplate` lines and `CreateNamespace=true` are my reconstruction, so test the file before you rely on it:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: shop-frontend
  namespace: argocd
spec:
  goTemplate: true
  goTemplateOptions: ["missingkey=error"]
  generators:
  - clusters:
      selector:
        matchLabels:
          env: prod
  template:
    metadata:
      name: 'shop-frontend-{{.name}}'
    spec:
      project: default
      source:
        repoURL: https://stefanprodan.github.io/podinfo
        chart: podinfo
        targetRevision: 6.15.0
      destination:
        server: '{{.server}}'
        namespace: shop-frontend
      syncPolicy:
        automated:
          prune: true
          selfHeal: true
        syncOptions:
        - CreateNamespace=true
```

Both applications were Synced and Healthy 15 seconds after I applied it:

```
NAME                       SYNC STATUS   HEALTH STATUS
shop-frontend-k3s-single   Synced        Healthy
shop-frontend-rke2-ha      Synced        Healthy
```

![Argo CD Applications page with two tiles, shop-frontend-k3s-single and shop-frontend-rke2-ha, both Healthy and Synced to podinfo chart 6.15.0.](images/argocd-apps-synced.jpg)
*Figure 5. One ApplicationSet, one application per cluster Secret labelled env=prod.*

![Argo CD application tree for shop-frontend-rke2-ha showing the Service, Deployment, ReplicaSet and running pod, all healthy, with auto sync enabled.](images/argocd-app-tree.jpg)
*Figure 6. The per-application view that Rancher's Continuous Delivery pages do not have: every resource, its health and its sync state.*

### The one rule: one owner per object

With `correctDrift` on in Fleet and `selfHeal` on in Argo CD, two controllers can keep rewriting the same Deployment to two different versions of the truth. Split by namespace and write the split down: Fleet owns the platform namespaces (monitoring, policy, ingress), Argo CD owns the application namespaces. Review new paths against that list before you merge them. (A list called "who owns what" is less exciting than a GitOps tool. It is also easier to forget.)

## So, is Fleet enough?

For a platform team that already runs Rancher and needs the same baseline on many clusters, yes. You get label targeting, per-group values and a pull model that suits clusters the hub cannot reach, with nothing extra to install. Add Argo CD when application teams need their own console and ordered syncs, keep Fleet for the layer underneath, and keep one list of cluster labels that feeds both tools. Pick Flux when you would rather have no hub at all.

If you are designing for dozens of clusters, the patterns matter more than the tool choice. I wrote those up separately in a [vendor-neutral article for devm.io](https://devm.io/devops/gitops-scale-kubernetes) on repository layout, promotion and drift policy for growing fleets.

## The facts, plainly

- Lab versions: SUSE Rancher Prime v2.15.2 with Fleet 0.16.2 (chart `fleet-110.0.2+up0.16.2`), Argo CD v3.6.1, downstream clusters on Kubernetes v1.36.4. Fleet is the same open source project in community Rancher. Docs read: Fleet 0.17, Argo CD stable, Flux 2.10.
- Flux was not installed in the lab. Every Flux statement comes from fluxcd.io.
- Also from documentation only, not from the lab: Fleet's `dependsOn` and `takeOwnership`, the Modified state without drift correction, Argo CD sync waves, hooks, sharding and argocd-agent, the Rancher token lifetime and the authorized cluster endpoint.
- Fleet comes preinstalled in Rancher and is managed from Continuous Delivery. It is a separate open source project and also installs with Helm on any Kubernetes cluster.
- Argo CD's cluster generator selects clusters by the labels on Argo CD's cluster Secrets. It does not read Rancher cluster labels.
- The Rancher documentation describes Fleet as designed to manage up to a million clusters. I found no published benchmark for that number, so read it as a design target.
- Rancher kubeconfig tokens default to a 30 day lifetime, set by `kubeconfig-default-token-ttl-minutes`.

## The lab, for the record

One Rancher server on K3s and seven downstream clusters: an imported EKS cluster, one single-node K3s, two RKE2 clusters (one node and three nodes) and three k3k virtual clusters. Fleet tests used the `fleet-default` workspace with selectors on `env` and `type`. Argo CD ran on the EKS cluster and reached the three-node RKE2 cluster and the K3s cluster through the Rancher proxy. Timings come from polling with kubectl every few seconds, not from the dashboards.

The `fleet.yaml` and the command output are copied from the run. The cluster Secret is shown with placeholders in place of the host, the cluster ID and the token. The ApplicationSet is rebuilt from the lab log (generator, selector, chart and sync policy), because I did not keep the applied file.

## Where to go next

- Read the docs: the [Fleet quick start](https://fleet.rancher.io/tutorials/quickstart), the [Argo CD cluster generator](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/Generators-Cluster/) and the [Flux get started guide](https://fluxcd.io/flux/get-started/).
- Join the Slack: bring your Fleet questions, and your `fleet.yaml`, to the [Rancher community Slack](https://slack.rancher.io).
- Need support for Rancher in production? [Learn more about SUSE Rancher Prime](https://www.suse.com/products/rancher/).
