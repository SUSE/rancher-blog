---
title: "Rancher in 2026: the year the defaults changed"
image: "images/featured.png"
date: 2026-12-22T09:00:00
slug: "rancher-2026-year-in-review"
authors: ["Victor Estival"]
products: ["Rancher Manager", "RKE2", "K3s", "Fleet", "Longhorn", "Harvester", "NeuVector"]
tags: ["year in review", "releases", "upgrades"]
description: "What shipped across Rancher Manager, RKE2, K3s, Fleet, Longhorn, Harvester, NeuVector and Kubewarden in 2026, and what each change asks of you before your next upgrade."
draft: false
---

In 2026, three defaults changed for Rancher users: the ingress controller on [RKE2](https://docs.rke2.io/), the way [Rancher Manager](https://ranchermanager.docs.rancher.com/) runs Cluster API, and the [Longhorn](https://longhorn.io/) data engine you can put in production. Each one needs a decision before your next upgrade, and for ingress-nginx on RKE2 that decision has a deadline.

This post goes through what shipped across the Rancher projects from January to December, grouped by what each change asks of you. Every version links to its release notes or docs. Where two official pages disagree, I say which one I followed.

![Timeline of 2026 Rancher releases by month: Rancher Manager 2.14 in March, 2.15 in July and 2.16 in November. RKE2 and K3s 1.36 in May and 1.37 in September. Longhorn 1.11, 1.12 and 1.13. Harvester 1.8 and 1.9. Fleet 0.15, 0.16 and 0.17. NeuVector 5.5, 5.6 and 5.7.](images/timeline.png)

*Figure 1. The minor releases of 2026, by month.*

## Rancher Manager: three releases, three Kubernetes versions

Rancher Manager shipped one minor release every four months, and each one moved the supported Kubernetes window up by one version.

| Release | Date | Kubernetes added | Kubernetes removed | The change to know about |
| --- | --- | --- | --- | --- |
| [v2.14.0](https://github.com/rancher/rancher/releases/tag/v2.14.0) | 26 March | 1.35 | 1.32 | Embedded Cluster API removed, Rancher Turtles takes over |
| [v2.15.0](https://github.com/rancher/rancher/releases/tag/v2.15.0) | 30 July | 1.36 | 1.33 | Native CAPI infrastructure providers reach GA |
| [v2.16.0](https://github.com/rancher/rancher/releases/tag/v2.16.0) | 30 November | 1.37 | 1.34 | New image for production installs, new experimental CLI |

The v2.16.0 release notes list RKE2 and K3s v1.37.2 as the default, with v1.36.6 and v1.35.10 also available. Other changes in v2.16.0:

- Production installs now use the `rancher/rancher-server` image. The `rancher/rancher` image stays for single-node Docker installs.
- A new Rancher CLI ships as an experimental release, separately from Rancher, and supports Rancher v2.14 and later. The legacy CLI is deprecated.
- A generic SAML provider, and separate default and maximum TTLs for authentication tokens and kubeconfig tokens.
- Server-side pagination and the SQLite cache are always on.
- The Linode node driver is URL-based and disabled by default on new installs.

One removal from v2.15.0 is easy to miss. Ember-based UI plugins for cluster and node drivers, deprecated since v2.11, are gone. If you maintain a custom driver UI, it has to move to the UI Extensions framework.

## ingress-nginx is on its way out of RKE2

Upstream, [ingress-nginx was retired](https://kubernetes.io/blog/2025/11/11/ingress-nginx-retirement/): best-effort maintenance ended in March 2026, with no further releases or fixes after that. RKE2 is removing it in three steps:

1. [v1.36.0](https://docs.rke2.io/release-notes/v1.36.X), 12 May: [Traefik](https://doc.traefik.io/traefik/) is the default for new clusters. Existing clusters keep their ingress controller on upgrade.
2. [v1.37.0](https://docs.rke2.io/release-notes/v1.37.X), 14 September: you can no longer select `ingress-controller: ingress-nginx` on its own. Dual mode, with Traefik and ingress-nginx side by side, is the last setting that still includes it.
3. v1.38, not released at the time of writing: the [networking docs](https://docs.rke2.io/networking/networking_services) say ingress-nginx will be removed entirely, and clusters still using it will fail on the upgrade to v1.38.

The v1.36 release notes still say ingress-nginx goes away completely in v1.37. The networking page is the newer source and matches the v1.37 notes and the [migration guide](https://docs.rke2.io/reference/ingress_migration), so I followed it.

![The ingress-nginx path in RKE2: v1.35 ingress-nginx is the default, v1.36 Traefik is the default for new clusters, v1.37 ingress-nginx only in dual mode, v1.38 Traefik only and upgrades of clusters still on ingress-nginx fail.](images/ingress-path.png)

*Figure 2. Migrate during v1.36 or v1.37. Once v1.38 ships, there is no ingress-nginx to upgrade with.*

[K3s](https://docs.k3s.io/) already deploys Traefik by default, so this only touches K3s clusters where someone installed ingress-nginx by hand. [Harvester](https://docs.harvesterhci.io/) made the same switch from nginx ingress to Traefik in v1.9.0. The step-by-step migration, run on a Rancher-managed cluster, is in [ingress-nginx is retired: what changes for RKE2 and K3s](../ingress-nginx-retired-rke2-k3s-traefik/).

## Cluster API now runs through Rancher Turtles

Rancher Manager changed how it uses Cluster API (CAPI) in each of the three releases:

- v2.14.0 removed the built-in `rancher-provisioning-capi` feature. [Rancher Turtles](https://turtles.docs.rancher.com/) is now the only supported CAPI integration, and the migration happens on upgrade. The release notes add one condition: if Turtles was disabled before, you have to enable it again yourself.
- v2.15.0 took native CAPI infrastructure providers in the v2 provisioning framework to general availability.
- v2.16.0 ships with [Turtles v0.28.0](https://github.com/rancher/turtles/releases/tag/v0.28.0), which drops the Cluster API Add-on Provider Fleet. Its relevant features now live in Turtles itself.

## Longhorn V2 Data Engine: from preview to GA in one year

![Two step paths. Cluster API: v2.14 Turtles is the only CAPI path, v2.15 native infrastructure providers GA, v2.16 the Fleet add-on provider is dropped. Longhorn V2 Data Engine: 1.11 technical preview, 1.12 generally available, 1.13 live upgrade for V2 volumes.](images/two-arcs.png)

*Figure 3. Two features that went the whole way in 2026.*

- [v1.11.0](https://longhorn.io/docs/1.11.0/important-notes/), January: the V2 Data Engine is a Technical Preview.
- v1.12.0, June: the V2 Data Engine is generally available. V2 backing images are removed, and the docs point to the [Containerized Data Importer](https://github.com/kubevirt/containerized-data-importer) (CDI) instead.
- [v1.13.0](https://longhorn.io/docs/1.13.0/important-notes/), September: live upgrade for V2 volumes and volume group snapshots. v1.13 needs Kubernetes 1.34 or later.

Read one caveat before you rely on live upgrade. The v1.13.0 notes say a V2 live upgrade to v1.13.0 itself is not supported, and tell you to detach V2 volumes first. The [v1.13.1 notes](https://longhorn.io/docs/1.13.1/important-notes/) support live upgrade to v1.13.1 from v1.12.2 or later.

## Fleet: a Policy resource and stricter defaults

[Fleet](https://fleet.rancher.io/) moved its multi-tenant model to a new resource and tightened what it trusts:

- [v0.16.0](https://github.com/rancher/fleet/releases/tag/v0.16.0), 22 July, shipped with Rancher v2.15. It introduces the `Policy` custom resource for multi-tenant authorization. It also stops forwarding Helm repository credentials unless the URL matches `helmRepoURLRegex`, which is a breaking change.
- [v0.17.0](https://fleet.rancher.io/changelogs/v0.17.0), 20 November, shipped with Rancher v2.16. `GitRepoRestriction` is deprecated in favor of `Policy`, with removal planned for Rancher v2.17.0. Unauthenticated webhook calls are deprecated too.

If you use `GitRepoRestriction` today, the move to `Policy` is the Fleet task for 2027. For what Fleet does when someone changes a resource by hand, see [Fleet drift correction](../fleet-drift-correction-match-git/).

## Harvester: storage live migration, and UEFI for new installs

- [v1.8.0](https://github.com/harvester/harvester/releases/tag/v1.8.0), 24 April: you can migrate a running VM's disks between storage providers. Legacy BIOS boot, deprecated in v1.7.0, is removed. New installs need UEFI. Existing BIOS clusters keep running, but the [upgrade notes](https://docs.harvesterhci.io/v1.8/upgrade/v1-7-x-to-v1-8-x) warn that later upgrades may need a reinstall in UEFI mode.
- [v1.9.0](https://github.com/harvester/harvester/releases/tag/v1.9.0), 16 September: Rancher guest clusters on Kube-OVN overlay networks, live migration of several VMs at once, and containerized GPU workloads on Harvester nodes next to VM-based ones. The docs note that cluster load balancers do not work properly with guest clusters on Kube-OVN overlay networks yet.

The v1.9.0 release notes advised against upgrading to v1.9.0 because of known issues that could shut down VMs. From [v1.9.1](https://docs.harvesterhci.io/v1.9/upgrade/v1-8-x-to-v1-9-x), a failed live migration no longer shuts the VM down. In November the project also confirmed that [Harvester stays fully open source](../harvester-v1-9-1-and-suse-virtualization/).

## Security: NeuVector and Kubewarden

[NeuVector](https://open-docs.neuvector.com/releasenotes/5x) 5.5.0, in March, deprecated Docker native support. Authenticated webhook notifications arrived in 5.6.3 in October and are part of 5.7.0 in November.

[Kubewarden](https://www.kubewarden.io/) went past admission control. On 13 November the project announced [two new projects, Runtime Enforcer and Network Enforcer](https://www.kubewarden.io/blog/2026/11/runtime-enforcer-network-enforcer-join-kubewarden/), as it expands into runtime security.

## Smaller releases worth a look

- K3s [v1.36.0](https://docs.k3s.io/release-notes/v1.36.X) shipped on 6 May and [v1.37.0](https://docs.k3s.io/release-notes/v1.37.X) on 14 September. From v1.37, the Gateway API CRDs are bundled.
- [Hauler v2.0.0](https://github.com/hauler-dev/hauler/releases/tag/v2.0.0), June: manifests with `apiVersion: hauler.cattle.io/v1alpha1` are no longer accepted. Move them to `hauler.cattle.io/v1`.
- [K3k](https://github.com/rancher/k3k) v1.2.0, August: an experimental Hosted Control Plane mode that runs an agentless K3s control plane in the host cluster.
- [Rancher Desktop v1.22.0](https://github.com/rancher-sandbox/rancher-desktop/releases/tag/v1.22.0), January: Helm 4, and Alpine Linux 3.23 with Docker 29 in the VM.

## Before your first upgrade in 2027

| If you run | Do this first |
| --- | --- |
| RKE2 with ingress-nginx on its own | Move to dual mode before v1.37, and finish on Traefik before v1.38 |
| Rancher Manager older than v2.14 with Turtles disabled | Read the v2.14.0 notes on enabling Turtles again before you upgrade |
| Fleet with `GitRepoRestriction` | Move to `Policy` before Rancher v2.17 |
| Longhorn V2 volumes | Detach them before upgrading to v1.13.0, or live upgrade to v1.13.1 from v1.12.2 or later |
| Harvester v1.8 | Skip v1.9.0 and go to v1.9.1 or later |
| Harvester on legacy BIOS | Plan a reinstall in UEFI mode |
| A custom Ember-based driver UI | Port it to UI Extensions before Rancher v2.15 |

## The facts, plainly

- Sources: the release notes and docs of each project, linked above, read on 18 December 2026.
- Not tested: nothing in this post was run in my lab for it. The ingress-nginx and Fleet posts linked above were.
- Dates are the release dates on each project's release page or docs.

## Where to go next

- Read the docs: start with the release notes of the next version you plan to upgrade to.
- Join the Slack: ask the community on the [Rancher Users Slack](https://slack.rancher.io/).
- Running Rancher across production clusters and want support behind it? [Learn more about SUSE Rancher Prime](https://www.suse.com/products/rancher/).
