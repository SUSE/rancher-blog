---
title: "Still on RKE1? Your Rancher is out of support too. A practical plan to move to RKE2"
image: "images/featured.png"
date: 2026-12-08T07:00:00
slug: "rke1-end-of-life-move-to-rke2"
authors: ["Victor Estival"]
products: ["RKE2", "Rancher"]
tags: ["migration", "upgrades", "installation"]
description: "There is no upgrade button from RKE1 to RKE2. Build a new cluster, move in step by step, and keep a rollback at every stage."
draft: false
---

There is no upgrade button from RKE1 to RKE2. You build a new cluster and move in, and this plan gives you a rollback at every step.

At AWS re:Invent last week, more than one person stopped at the SUSE booth with the same question: "I still run RKE1, how do I get to RKE2?" It is also a regular in the Rancher community Slack. The short answer: you replatform it. The SUSE end of life notice says it plainly, replatforming in place is impossible.

That sounds worse than it is. Treat it as moving house. The old cluster keeps serving traffic while you build the new one next to it, and you only switch when the new one has passed your own tests.

## Both clocks have already run out

RKE1 reached end of life on 31 July 2025. That changed four things for every RKE1 cluster still running:

- Rancher stopped managing it. Rancher v2.12.0 and later cannot provision or manage downstream RKE1 clusters. The upgrade runs a pre-upgrade check that fails and lists your RKE1 resources if any are left.
- The CLI line closed. RKE 1.8 is the last release in the RKE 1.x series, and the project recommends RKE2.
- Kubernetes versions ran out. RKE follows the upstream Kubernetes end of life schedule, so every month on RKE1 puts you further from a supported Kubernetes version.
- Your Rancher version is pinned. If you keep RKE1 clusters, you keep Rancher on v2.11 or earlier.

That last point now has a second deadline behind it. On the SUSE lifecycle page for Rancher Prime, the 2.11 line reached end of life on 24 October 2026. So if you still run RKE1 today, the Rancher that manages it is past its own end of life as well. Your clusters did not stop on their own. They stopped getting fixes, and the Rancher above them cannot move forward until they are gone.

You will notice there is no screenshot of an RKE1 cluster in this post. That is the point: the lab behind it runs a current Rancher, and a current Rancher has nowhere to show one.

## Why you cannot upgrade in place

RKE1 and RKE2 run Kubernetes in different ways underneath. RKE1 runs the control plane as Docker containers that it manages itself. RKE2 runs the control plane as static pods managed by the kubelet, uses containerd as the runtime, and Rancher drives it through Cluster API. Even the vocabulary moves: RKE1 node pools are machine pools in RKE2.

Different runtime, different control plane, different provisioning model. There is nothing to upgrade from one to the other, so the plan is a sequence of moves.

![The plan at Rancher Manager level: Step 1 inventory, Step 2 move Rancher itself if it runs on RKE1, Steps 3 to 7 replatform the downstream clusters one at a time, Step 8 upgrade Rancher](images/phases.png)

*Rancher v2.12 and later cannot manage RKE1, so the Rancher upgrade comes last.*

## Step 0: decide your path

Before you touch a cluster, answer five questions in order. The answers decide which of the steps below you run, and how often.

![Step 0 decision flow in two lanes. Rancher server lane, run once: inventory, then if Rancher itself runs on RKE1, move it with rancher-backup on the same URL. Downstream cluster lane, run per cluster: skip clusters that are not RKE1, read the Windows guidance if the cluster has Windows nodes, test nginx annotations on Traefik or keep Ingress-NGINX, build RKE2 and copy the Rancher objects, then redeploy namespaces without PVCs or move the data for namespaces with PVCs, cut over, and loop to the next cluster. When the last RKE1 cluster is gone, upgrade Rancher.](images/decision.png)

*Rancher server actions in dark blue, run once. Downstream cluster actions in bright blue, run per cluster.*

| What you move | How | Rollback |
| --- | --- | --- |
| Projects, namespaces, role bindings | cattle-drive, Step 5 | The RKE1 cluster keeps its objects |
| Stateless workloads | Redeploy from Git (Fleet, Argo CD, Helm), Step 6 | DNS back to the idle RKE1 cluster |
| Stateful workloads | Velero file system backup and restore, Step 6 | DNS back to the idle RKE1 cluster, but data written on RKE2 after cut over stays on RKE2 |
| Databases | The application's own replication, promote at cut over, Step 6 | Set up replication back to RKE1 before cut over, otherwise a DNS switch loses every write since cut over |

*Where this came from: the tools and flags documented in Steps 5 to 7, from the cattle-drive and Velero projects linked there.*

## Step 1: inventory every RKE1 cluster

Start from the Rancher local cluster. Every cluster Rancher knows about carries a driver in its status, and RKE1 clusters report `rancherKubernetesEngine`:

```bash
kubectl get clusters.management.cattle.io \
  -o custom-columns=ID:.metadata.name,NAME:.spec.displayName,DRIVER:.status.driver,K8S:.status.version.gitVersion
```

Any row with a different driver is out of scope. Clusters you built with the `rke` CLI and never registered in Rancher will not show up here, so add them to the list by hand (and check the old jump host, that is where the `cluster.yml` files tend to live).

Then, on each RKE1 cluster, record what is stateful and what is exposed:

```bash
kubectl get pvc -A
kubectl get ingress -A
```

A namespace with no PersistentVolumeClaims is a redeploy. A namespace with claims needs its data moved. That one split decides most of your effort.

While you are in the local cluster, note what Rancher itself runs on. If the answer is RKE1, Step 2 is yours.

## Step 2: move Rancher itself, if it runs on RKE1

Some older Rancher installs sit on an RKE1 cluster built with the `rke` CLI. That cluster needs to move too, and the tool is the Rancher backup operator.

The documented path: take a backup with the `rancher-backup` chart, build a new RKE2 cluster, install `rancher-backup-crd` and `rancher-backup` from `https://charts.rancher.io` on it, and apply a `Restore` resource with `prune: false`. Then install cert-manager and Rancher with Helm, using the same hostname as the original server URL, and point DNS at the new cluster. To carry your Helm values across, run `helm get values rancher -n cattle-system -o yaml` against the old cluster before you switch kubeconfig.

The hostname rule is the one that bites. Every downstream agent knows Rancher by its URL, so the new install must answer on the same one.

This move does not depend on your downstream clusters, so you can do it now, before the first of them, or after Step 7. Doing it first means the rest of the plan runs against the Rancher you will keep.

## Step 3: check the ingress before you build

RKE1 deploys the NGINX ingress controller by default. RKE2 v1.36 and later make Traefik the default for new clusters, and Rancher shows it on the create page: Traefik is preselected and marked Recommended, Ingress-NGINX is marked Legacy, and a banner says Rancher is transitioning to Traefik as the default provider.

So depending on which RKE2 version you land on, your workloads may move from NGINX to Traefik in the same step as the cluster move. Grep your Ingress objects for `nginx.ingress.kubernetes.io` annotations, because those are the ones to test on the new controller. If you want one change at a time, you can still choose Ingress-NGINX on the new cluster and move to Traefik later. The ingress-nginx retirement post on this blog walks through running both controllers side by side while you test.

## Step 4: build the RKE2 cluster

Build the new cluster from the same Rancher that manages the old one, on new nodes. In Rancher that is a custom cluster: in Cluster Management you create a cluster, choose Custom, pick an RKE2 version, and Rancher gives you a registration command to run on each node.

![Rancher Cluster Management, Create Custom page for an RKE2 cluster: Kubernetes Version set to v1.36.6+rke2r1, and in the Ingress section Traefik is marked Recommended and preselected while Ingress-NGINX is marked Legacy](images/create-custom-rke2.jpg)

*The Create Custom page in a current Rancher. The Rancher you run while RKE1 clusters still exist is older, so it offers older RKE2 versions and its page looks different.*

After you create the cluster, the Registration tab gives you the command. Pick the node roles in Step 1, copy the command in Step 2, and run it on each Linux machine.

![Registration tab of a new custom RKE2 cluster: Step 1 with etcd, Control Plane and Worker roles selected, Step 2 with the registration command, blurred because it carries the token](images/registration-command.jpg)

*The registration command carries a token. Treat it like a password.*

Two things the lab taught that the docs do not spell out:

- Rancher owns the node config. On an RKE2 cluster that Rancher provisions, there is no `/etc/rancher/rke2/config.yaml`. Rancher writes its own file under `/etc/rancher/rke2/config.yaml.d/` and overwrites it. Change settings in the cluster configuration in Rancher.
- The registration token moved. If you script cluster creation with `kubectl`, `ClusterRegistrationToken.status.token` stays empty in current Rancher releases. The token lives in a Secret named by `status.tokenSecretName`, in the cluster namespace. Also use the full resource name, `clusterregistrationtokens.management.cattle.io`, because the short name can resolve to a Fleet resource instead.

If you prefer to build RKE2 yourself and register it later, the RKE2 quick start installs a server node with two commands:

```bash
curl -sfL https://get.rke2.io | sh -
systemctl enable --now rke2-server.service
```

Agents join with `INSTALL_RKE2_TYPE="agent"` and a config file that points at the server on port 9345. The quick start has the paths.

### Running Windows nodes?

Windows workloads have their own guidance. Read [RKE1 to RKE2 Windows Migration Guidance](https://documentation.suse.com/cloudnative/rancher-manager/latest/en/cluster-deployment/custom-clusters/windows/workload-migration-guidance.html) before you plan those clusters. On a custom RKE2 cluster, Windows nodes can only be workers, and Rancher shows the Windows registration command only after the cluster has Linux nodes for etcd, control plane and worker.

## Step 5: move the Rancher objects

Workloads are only half of what lives in a cluster. Rancher keeps projects, namespace assignments and role bindings for each downstream cluster, and rebuilding those by hand is where permissions go missing.

[cattle-drive](https://github.com/rancherlabs/cattle-drive) copies them from a source cluster to a target cluster. Its documentation names projects, namespaces, ProjectRoleTemplateBindings, ClusterRoleTemplateBindings, cluster apps and cluster catalog repos. It needs a kubeconfig with admin access to the Rancher local cluster. The documented flow is check first, then migrate:

```bash
cattle-drive status -s <rke1-cluster> -t <rke2-cluster> --kubeconfig kubeconfig.yaml
cattle-drive migrate -s <rke1-cluster> -t <rke2-cluster> --kubeconfig kubeconfig.yaml
```

Per its documentation, `status` reports each object as Migrated, Not Migrated, or Migrated but with wrong spec. Run it again after `migrate` and do not move on until the list reads Migrated. Read the repository before you run it, including what it says about support.

## Step 6: move the workloads

![Moving one downstream cluster from RKE1 to RKE2, in two lanes: the old cluster keeps serving while the new one is built, objects and workloads move across, traffic cuts over, and the old cluster is kept idle for rollback before deletion](images/cluster-move.png)

*One downstream cluster, start to finish. The dashed step is optional.*

Stateless workloads are the easy half. If they already deploy from Git, through Fleet, Argo CD or a Helm pipeline, add the new cluster as a target and let your tooling do the work. If somebody deployed them with `kubectl apply` from a laptop two years ago, this is the moment to put them in Git. You will thank yourself at the next migration.

Stateful workloads need their data moved. [Velero](https://velero.io/docs/main/migration-case/) is the open source route. Install it on both clusters, pointing at the same object storage bucket, and set the backup location on the new cluster to read-only so the restore cannot delete the backup by mistake. Then back up from RKE1 and restore on RKE2:

```bash
# on the RKE1 cluster
velero backup create rke1-shop --include-namespaces shop --default-volumes-to-fs-backup

# on the RKE2 cluster
velero restore create --from-backup rke1-shop
```

The `--default-volumes-to-fs-backup` flag uses file system backup for the volume data, which needs the node agent (`velero install --use-node-agent`). Velero does not migrate volume snapshots across providers natively, which is why the file system route is the safer default when the old and new clusters sit on different storage. Check both flags against `velero backup create --help` for the Velero version you install.

For databases, the application's own replication often beats a volume copy. Run a replica on RKE2, let it catch up, and promote it at cut over. Your downtime then depends on the promotion time, whatever the size of the volume.

## Step 7: cut over, then wait

Switch DNS or the load balancer to the RKE2 ingress. Keep the RKE1 cluster running but idle for a rollback window you agree with the application owners up front. If something breaks, rollback is a DNS change for stateless apps. For anything that writes data, plan how those writes get back to RKE1 before you switch, or agree with the owners that rollback means losing them.

When the window closes, delete the RKE1 cluster from Rancher and reclaim the nodes. Then go back to Step 3 for the next cluster on your list. Start with the cluster you would miss least. The first run teaches you more than any plan, this one included.

## Step 8: upgrade Rancher

The Rancher upgrade to v2.12 or later waits until the last RKE1 downstream cluster is gone. From there you climb one minor version at a time, on the last patch of each.

## The facts, plainly

- RKE1 end of life: 31 July 2025.
- Rancher v2.12.0 and later: no provisioning or management of downstream RKE1 clusters, and a pre-upgrade check that fails while RKE1 resources exist.
- Rancher Prime 2.11: end of life on 24 October 2026, per the SUSE lifecycle page.
- In-place conversion from RKE1 to RKE2: unsupported. The path is a new cluster plus a workload move.
- RKE 1.8: the last release in the RKE 1.x series.
- RKE2 v1.36 and later: Traefik is the default ingress for new clusters.
- Sources: [SUSE end of life notice](https://www.suse.com/c/rke-end-of-life-by-july-2025-replatform-to-rke2-or-k3s/), [Rancher v2.12.0 release notes](https://github.com/rancher/rancher/releases/tag/v2.12.0), [RKE1 and RKE2 differences](https://ranchermanager.docs.rancher.com/v2.11/how-to-guides/new-user-guides/launch-kubernetes-with-rancher/rke1-vs-rke2-differences), [RKE2 quick start](https://docs.rke2.io/install/quickstart), [RKE2 ingress migration](https://docs.rke2.io/reference/ingress_migration), [Migrating Rancher to a new cluster](https://ranchermanager.docs.rancher.com/how-to-guides/new-user-guides/backup-restore-and-disaster-recovery/migrate-rancher-to-new-cluster), [SUSE lifecycle](https://www.suse.com/lifecycle/).

## The lab, for the record

The screenshots and the two lab findings in Step 4 come from Rancher Prime v2.15.2 managing RKE2 clusters. The lab did not run an RKE1 cluster, cattle-drive or a Velero restore, because a current Rancher cannot manage RKE1. Those steps follow the project documentation linked above.

## Where to go next

Run the inventory command from Step 1 today. It takes a minute and tells you how big this project is.

- Read the docs: [RKE2 documentation](https://docs.rke2.io/)
- Read the end of life notice and the replatforming guidance: [RKE End of Life by July 2025](https://www.suse.com/c/rke-end-of-life-by-july-2025-replatform-to-rke2-or-k3s) and the SUSE knowledge base article [RKE EOL: what, when, why](https://support.scc.suse.com/s/kb/RKE-EOL-what-when-why)
- Join the Slack: [Rancher community Slack](https://slack.rancher.io/), where the migration questions get answered
- Support for the move, extended support included: [suse.com](https://www.suse.com/)
