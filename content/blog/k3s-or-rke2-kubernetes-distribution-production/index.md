---
title: "K3s or RKE2? Choosing a Kubernetes distribution for production"
image: "images/featured.png"
date: 2026-12-02T09:00:00
slug: "k3s-or-rke2-kubernetes-distribution-production"
authors: ["Victor Estival"]
products: ["K3s", "RKE2"]
tags: ["security", "installation", "edge"]
description: "K3s or RKE2 in production? Decide by audit needs, node size and Windows, with memory and pod counts from two Rancher-managed lab nodes."
draft: false
---

Pick by who audits the cluster, how small the nodes are and whether you run Windows. Node count is the wrong question.

"For production, which one do you suggest?" shows up in the Rancher community Slack again and again, and the answers tend to drift into "K3s is for the edge, RKE2 is for the datacenter". That rule of thumb is half right. Both run production workloads, and RKE2 builds on the K3s codebase. What decides it is what your cluster has to prove, to whom, and on what hardware.

I spend most of my week with platform teams running Kubernetes, and in those conversations the choice keeps coming down to three things: security profile, footprint and the defaults you live with after day one. To put real output next to the docs, I built one single-node K3s cluster and one single-node RKE2 cluster on the same Kubernetes patch and the same OS, both provisioned and managed by Rancher, and looked at what each one runs.

(If you landed here from an older thread comparing RKE and RKE2: RKE1 has reached end of life. The comparison that matters now is K3s against RKE2.)

## K3s and RKE2, head to head

| | K3s | RKE2 |
| --- | --- | --- |
| Control plane | One process (`k3s server`) | Static pods managed by the kubelet |
| Bundled CNI | Flannel | Canal, Cilium, Calico, Flannel, plus Multus |
| Default ingress | Traefik | Traefik (ingress-nginx on older releases) |
| CIS hardening | Hardening guide, controls you switch on flag by flag | Built-in profile, one line: `profile: "cis"` |
| FIPS and STIG | No FIPS claim in the docs | FIPS 140-3 crypto module, DISA-validated STIG |
| Windows worker nodes | No, Linux only | Yes, Windows Server |
| Minimum server node | 2 CPU, 2 GB RAM | 2 CPU, 4 GB RAM (8 GB recommended) |
| Minimum agent node | 1 CPU, 512 MB RAM | Same as server |
| Single-server datastore | SQLite | Embedded etcd |
| Idle memory, Rancher-managed lab node | About 1.5 GiB | About 3 GiB |
| Pods on a fresh lab node | 16 | 33 |

Where this came from: the K3s and RKE2 documentation for the design rows, and two single-node lab clusters managed by Rancher for the last two. The sections below explain each row, with the sources in the facts block at the end.

## Pick your distro

If you only read one part of this post, read this one.

![Decision tree: start with the audit question, then Windows, then node size, then the host OS question. Each Yes points to RKE2, K3s or Talos Linux. The final No says either works.](images/pick-your-distro.png)
*Figure 1. Read it top to bottom. The first Yes wins.*

- An auditor asks for FIPS 140-3, a STIG or a CIS-hardened cluster: RKE2 with the CIS profile, and check the CNI.
- You need Windows worker nodes: RKE2.
- Nodes under 4 GB of RAM, or one server per site: K3s.
- The host OS is the thing you want to stop managing: run Talos Linux in a lab before you decide.
- None of the above: either works. Pick the one your team already knows and standardize on it. Two distributions means two upgrade playbooks, and that cost grows with every cluster.

## Same family, different architecture

Start with what they share, because it is more than people expect. Both ship as a single binary that runs as a systemd service. Both run highly available control planes on embedded etcd with three or more server nodes, and both can use an external datastore (etcd, MySQL, MariaDB or PostgreSQL) instead.

The difference shows up the moment you list the pods. K3s runs the API server, scheduler and controller manager inside one process, so they never appear as pods. These are the kube-system pods on the lab K3s node a few minutes after Rancher provisioned it, taken from `kubectl get pods -A` with the other namespaces and the IP and node columns removed:

```
NAMESPACE     NAME                                     READY   STATUS      RESTARTS
kube-system   coredns-6b746bdc78-qm8k2                 1/1     Running     0
kube-system   helm-install-traefik-crd-7mwzb           0/1     Completed   0
kube-system   helm-install-traefik-xhwp6               0/1     Completed   2
kube-system   local-path-provisioner-768d67c59-gcjfq   1/1     Running     0
kube-system   metrics-server-7c7655688d-t26tx          1/1     Running     0
kube-system   svclb-traefik-0def5ed4-jtjrs             2/2     Running     0
kube-system   traefik-db98b6f6-9mhxp                   1/1     Running     0
```

RKE2 launches the control plane as static pods managed by the kubelet, so etcd, the API server, the controller manager, the scheduler and kube-proxy each show up by name. Same command, same trimming, Helm install jobs left out:

```
NAMESPACE     NAME                                                   READY   STATUS    RESTARTS
kube-system   cloud-controller-manager-rke2                          1/1     Running   0
kube-system   etcd-rke2                                              1/1     Running   0
kube-system   kube-apiserver-rke2                                    1/1     Running   0
kube-system   kube-controller-manager-rke2                           1/1     Running   0
kube-system   kube-proxy-rke2                                        1/1     Running   0
kube-system   kube-scheduler-rke2                                    1/1     Running   0
kube-system   rke2-coredns-rke2-coredns-autoscaler-c5cb9d954-kw4sq   1/1     Running   0
kube-system   rke2-coredns-rke2-coredns-dc85f447f-qjfpm              1/1     Running   0
kube-system   rke2-metrics-server-7d4c5cdf4c-m2p7p                   1/1     Running   0
kube-system   rke2-snapshot-controller-96f84f7d5-k8hhd               1/1     Running   0
kube-system   rke2-traefik-6sdkw                                     1/1     Running   0
```

Across all namespaces, the K3s node listed 16 pods and the RKE2 node 33, Rancher agents and finished Helm install jobs included. Part of that gap is the control plane. The rest is networking: the RKE2 cluster runs Calico in its own `calico-system` and `tigera-operator` namespaces, while K3s runs Flannel inside its own process.

![Two lanes compare where the control plane runs. K3s: one k3s server process holds the API server, scheduler, controller manager and Flannel, so none appear as pods. RKE2: the rke2 service starts the kubelet and containerd, which run etcd, kube-apiserver, kube-controller-manager, kube-scheduler and kube-proxy as static pods, with Calico as separate CNI pods. Lab nodes: 16 pods on K3s, 33 on RKE2.](images/architecture.png)
*Figure 2. Same Kubernetes, different shape: one process on K3s, static pods on RKE2.*

That points at the networking contract. K3s gives you Flannel and expects you to bring your own CNI if you want more. RKE2 bundles Canal, Cilium, Calico and Flannel, with Multus as a secondary plugin. The RKE2 docs name Canal as the default for a standalone install. The lab cluster, created through Rancher, came up with Calico. If your network team has opinions about Cilium or Calico, RKE2 means fewer moving parts you assemble yourself.

![Rancher cluster dashboard for a single-node K3s cluster: provider K3s, 1 node, 11 deployments, 15 of 110 pods, memory used 1.47 of 1.92 GiB, health checks for Etcd, Scheduler, Controller Manager, Cattle and Fleet all green](images/k3s-dashboard.jpg)
*Figure 3. The K3s node in Rancher: one node, 1.47 GiB of memory in use.*

![Rancher cluster dashboard for a single-node RKE2 cluster: provider RKE2, 1 node, 12 deployments, 20 of 110 pods, memory used 2.92 of 3.83 GiB, health checks for Etcd, Scheduler, Controller Manager, Cattle and Fleet all green](images/rke2-dashboard.jpg)
*Figure 4. The RKE2 node in Rancher, same Kubernetes patch: 2.92 GiB of memory in use on a VM twice the size.*

## Security profile: where RKE2 earns its place

If someone outside your team will audit the cluster, this section decides it.

RKE2 focuses on security and compliance for the U.S. Federal Government sector, and the hardening ships inside the product. The RKE2 docs describe a CIS profile you switch on with one line of RKE2 configuration, `profile: "cis"`. With it on, RKE2 checks the host before it starts and exits with a fatal error if the host fails the checks. It runs etcd as its own user, tightens file permissions on its manifests, applies network policies, configures API server audit logging and enforces the `restricted` Pod Security Standard across the cluster, with a short list of system namespaces exempted. The docs say this lets a cluster pass the CIS Kubernetes Benchmark with minimal operator intervention. One caveat from the same page: the profile does not set kernel parameters for you. You copy the sysctl file into place yourself, and the profile checks that you did.

I did not switch the CIS profile on in this lab, so everything in the paragraph above comes from the RKE2 docs. One lab finding matters if you plan to: a node that Rancher provisions has no `/etc/rancher/rke2/config.yaml`. Rancher writes its own file under `/etc/rancher/rke2/config.yaml.d/` and rewrites it, so on a Rancher-managed cluster you change RKE2 options in the cluster configuration in Rancher. Editing files on the node is the wrong place.

FIPS is the other half. The RKE2 docs say most of its components, including the API server, kubelet, etcd, containerd and runc, are built with a Go toolchain that swaps the standard crypto libraries for the BoringCrypto module, validated for FIPS 140-3 (CMVP certificate 4968). You can see it on the node:

```
$ rke2 --version
rke2 version v1.36.4+rke2r1 (7479a59cdd2c8ce0b8871699a24daa4b7c28cc64)
go version go1.26.7-X:boringcrypto
```

That line tells you how the binary was built. FIPS compliance is a property of the whole cluster, and the binary is one part of it. Read the fine print in the docs: of the bundled CNI plugins, only Canal is rebuilt for FIPS. The lab cluster ran Calico, so if your auditor asks about FIPS and you create clusters through Rancher, check which CNI you selected before you commit. RKE2 also has a DISA-validated STIG, published by Rancher Government Solutions, which matters to anyone selling into U.S. defense.

K3s takes a different approach. It ships a CIS hardening guide, and some controls pass out of the box: the `PodSecurity` and `NodeRestriction` admission controllers are enabled by default. For the rest, you opt in flag by flag, and K3s will not modify the host operating system for you. The K3s docs make no FIPS claim.

Both approaches are valid. They are different contracts. With K3s, hardening is your project. With RKE2, hardening is a setting and you verify it.

## Footprint: where K3s earns its place

The minimums in the head to head table tell most of the story, and K3s also runs on 32-bit ARM (armhf).

Minimums are one thing. What a node uses once it joins a fleet is another. Both lab nodes ran the Rancher agents (cluster agent, Fleet agent, webhook and system upgrade controller), so these are numbers for a Rancher-managed node. A bare install would use less. Each VM sat near its distribution's documented minimum: 2 vCPU and 1.92 GiB for K3s, 2 vCPU and 3.83 GiB for RKE2. The VMs differ, so compare the absolute memory and ignore the percentages.

| Idle single node, Rancher-managed | K3s | RKE2 |
| --- | --- | --- |
| Memory used, first reading | 1,597 MiB | 3,080 MiB |
| Memory used, second reading (`kubectl top node`) | 1,468 MiB | 2,982 MiB |
| CPU, second reading | 213m | 203m |
| Largest processes | k3s server, about 870 MiB | kube-apiserver about 1.1 GiB, etcd 122 MiB |
| Binary on disk | about 79 MB | about 133 MB |
| Unpacked data directory | 253 MB | 297 MB |

Two readings the same afternoon put RKE2 about 1.5 GiB above K3s both times, and the K3s node also carried a small Redis demo app during the second one. This is one lab on two VMs and no benchmark, so read it as the rough size of the gap and keep it out of your sizing spreadsheet. Both nodes sat at about three quarters of their memory, which the minimums table leaves out: once Rancher manages a node, the documented minimum leaves little room for your own workloads. Size above it.

An agent on 512 MB of RAM is the reason K3s fits on a shop-floor gateway or a Raspberry Pi, where an RKE2 node at a 4 GB minimum is a hard fit. SQLite is the other reason: a standalone single-server K3s site carries no etcd at all. The catch is that SQLite cannot be used once you add a second server. The day you want HA at that site, you move to embedded etcd or an external database, so plan that path before you ship a thousand single-node sites.

On ARM devices, the K3s docs give one piece of advice worth repeating: put the datastore on an external SSD. SD cards and eMMC cannot handle the IO load.

If your nodes have 8 GB or more and run in a datacenter or a cloud, footprint stops being a deciding factor. At that size the extra memory RKE2 used in the lab matters less than the audit and Windows questions.

## The defaults that bite after day one

Two differences do not show up in a feature table but will show up in your tickets.

Ingress. K3s has shipped Traefik for a long time. RKE2 used ingress-nginx for years, and upstream ingress-nginx is now end of life. The RKE2 docs say new clusters default to Traefik from v1.36, ingress-nginx stays available but deprecated in that release, and it is removed for new clusters in v1.37. The lab matches the first part: both clusters came up with `traefik` as the default IngressClass. K3s runs it as a Deployment behind a ServiceLB DaemonSet (`svclb-traefik`), RKE2 as a DaemonSet called `rke2-traefik`. On the lab RKE2 cluster, setting ingress-nginx explicitly in the Rancher cluster configuration still brought it back. If you run RKE2 with ingress-nginx annotations today, read the RKE2 ingress migration guide before your next minor upgrade.

Windows. The RKE2 docs list Windows Server worker nodes, with Calico or Flannel as the CNI and the Windows Server Containers feature enabled. The K3s requirements list Linux only. If you have .NET Framework workloads that cannot move, this one question picks RKE2 for you.

## Support and release cadence

Both projects version the same way: the upstream Kubernetes version plus a build suffix. The lab nodes ran `v1.36.4+k3s1` and `v1.36.4+rke2r1`. Both projects publish patch releases roughly once a month per supported minor, keep several minors in maintenance at the same time, and tend to ship the same patch together.

So support makes little difference between the two open source projects. Check the support matrix for how long each minor is maintained before you plan an upgrade calendar, because that window drives how often your team upgrades, whichever distribution you pick.

## Talos Linux: the other question

Some teams that ask "K3s or RKE2?" are asking the wrong question. K3s and RKE2 both install on a Linux host you already run: SUSE Linux, Ubuntu, RHEL, whatever your company approved (hopefully something with a support date). You still patch that OS, manage SSH keys and drift, and harden the host before the CIS profile will start. If that host layer is where your team loses time, swapping distributions will not fix it.

Talos Linux, from Sidero Labs, replaces the host. Its docs describe an immutable operating system built only for Kubernetes: fewer than 50 binaries, no SSH, no shell, no package manager, every node managed through a gRPC API with mutual TLS. It is open source under MPL-2.0, with paid support from Sidero Labs. The trade-offs are real. No SSH means your runbooks move to `talosctl`. Moving to it is an OS migration, so your image pipeline and security tooling move too. It supports amd64 and arm64, so 32-bit ARM boards are out, and community support for a minor ends when the next minor ships. If host management is your biggest cost, Talos is worth a lab of its own. If your pain is compliance evidence or small hardware, RKE2 or K3s gets you there with less change.

## The facts, plainly

- Lab versions: K3s v1.36.4+k3s1 and RKE2 v1.36.4+rke2r1, single node each, openSUSE Leap 16.0, provisioned and managed by Rancher v2.15.2. Docs read for K3s and RKE2 current releases, RKE2 v1.36 and v1.37 ingress notes, Talos Linux 1.13 documentation.
- The memory figures come from two readings on one lab, on VMs of different sizes, with Rancher agents running. Treat them as a lab observation, never as a benchmark.
- The CIS profile, Windows nodes, SQLite and Talos Linux were outside the lab run. Those statements come from the docs listed below.
- RKE1 reached end of life on 31 July 2025.
- K3s requirements and datastore: docs.k3s.io/installation/requirements, docs.k3s.io/datastore.
- K3s hardening: docs.k3s.io/security/hardening-guide.
- RKE2 requirements and Windows support: docs.rke2.io/install/requirements.
- RKE2 CIS profile: docs.rke2.io/security/hardening_guide. FIPS 140-3: documentation.suse.com/cloudnative/rke2/latest/en/security/fips3_support.html.
- RKE2 networking and ingress change: docs.rke2.io/networking/basic_network_options, docs.rke2.io/networking/networking_services.
- RKE2 DISA STIG: validated by DISA in November 2022, published by Rancher Government Solutions.
- Talos Linux: siderolabs.com/talos-linux, docs.siderolabs.com (system requirements and support matrix).

## Where to go next

- Read the docs: [K3s quick start](https://docs.k3s.io/quick-start) and [RKE2 quick start](https://docs.rke2.io/install/quickstart). Both take minutes on a spare VM, so try the one you are leaning towards before you argue about it.
- Join the Slack: the [Rancher community Slack](https://slack.rancher.io) is where this question keeps getting asked. Bring your answer.
- Running K3s or RKE2 in production and need a longer support window? [Learn more about SUSE Rancher Prime](https://www.suse.com/products/rancher/).
