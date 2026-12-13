---
title: "ingress-nginx is retired: what changes for RKE2 and K3s, and how to move to Traefik"
image: "images/featured.png"
date: 2026-12-17T09:00:00
slug: "ingress-nginx-retired-rke2-k3s-traefik"
authors: ["Victor Estival"]
products: ["RKE2", "K3s", "Rancher Manager"]
tags: ["networking", "migration", "upgrades"]
description: "Upstream ingress-nginx gets no more fixes. How to check your RKE2 and K3s clusters, and a path to Traefik tested on a Rancher-managed cluster, with real output."
draft: false
---

If your [RKE2](https://docs.rke2.io/) cluster runs [ingress-nginx](https://github.com/kubernetes/ingress-nginx), the upgrade to v1.36 leaves it in place. Upstream, that controller has had no fixes and no security patches since March 2026. RKE2 has kept rebuilding the image it packages since then (the v1.36.1+rke2r2 release notes list a bump for CVE-2026-9256), so nothing breaks on v1.36, and the migration is easy to postpone.

RKE2 v1.37 is where postponing stops working. From that release, ingress-nginx on its own is no longer a setting you can choose.

I ran the four phases of the [RKE2 migration guide](https://docs.rke2.io/reference/ingress_migration) on a single-node cluster that Rancher manages. Every output block below comes from that run, and I say so wherever a step comes from the docs and not from my lab.

![Flowchart. On RKE2, if the cluster runs ingress-nginx and Rancher does not run on it, run both controllers before any v1.37 upgrade unless dual mode is already running, then test side by side, switch over to Traefik and clean up. On K3s, Traefik is the default, and you are only affected if someone installed ingress-nginx themselves.](images/decision.png)

*Find your path before you upgrade.*

## What changed

- Upstream: Kubernetes SIG Network and the Security Response Committee [announced the retirement](https://kubernetes.io/blog/2025/11/11/ingress-nginx-retirement/) in November 2025. Best-effort maintenance ended in March 2026, and the repository has been archived and read-only since 24 March 2026.
- RKE2 v1.36: [Traefik](https://doc.traefik.io/traefik/) is the default for new clusters. ingress-nginx still ships, deprecated, and the [release notes](https://docs.rke2.io/release-notes/v1.36.X) say existing clusters keep their current controller on upgrade.
- RKE2 v1.37, released in September 2026: the [release notes](https://docs.rke2.io/release-notes/v1.37.X) say you can no longer select `ingress-controller: ingress-nginx`. Running both controllers is the only setting that still includes it, kept "to allow a last chance for migration". The [networking page](https://docs.rke2.io/networking/networking_services) says the same: ingress-nginx is unavailable for new v1.37 clusters, and existing clusters can run in dual-ingress mode or switch to Traefik. The same page also covers v1.38: ingress-nginx is removed entirely and Traefik becomes the default, and clusters still using ingress-nginx fail on the upgrade to v1.38. So v1.37 is the last release that ships it, and the migration has to be done before you move past it.
- [K3s](https://docs.k3s.io/networking/networking-services): Traefik is deployed by default, with no ingress-nginx in the bundle. You are only affected if someone disabled Traefik and installed ingress-nginx themselves.

One warning from the migration guide matters more than the rest. The cluster fails to start after the v1.37 upgrade unless you have first pinned every Ingress to the `nginx` class and set both controllers. Those are Steps 1 and 2 of the guide's Phase 1, so if you are still on v1.36, migrate before you upgrade.

## On a Rancher-provisioned cluster, the setting lives in Rancher

The RKE2 guide has you edit `/etc/rancher/rke2/config.yaml` on each server and restart `rke2-server`. That is the standalone path. On my Rancher-provisioned node, `cat` on that file returned:

```
cat: /etc/rancher/rke2/config.yaml: No such file or directory
```

In my lab Rancher kept the node's RKE2 settings in `/etc/rancher/rke2/config.yaml.d/50-rancher.yaml`, a file it generates. So leave the node alone and change the controller in Rancher: Cluster Management, Edit Config, the Ingress section. In the cluster YAML, the same setting is `ingress-controller` under `spec.rkeConfig.machineGlobalConfig`.

After each change, Rancher restarted `rke2-server` for me. On a standalone RKE2 install, the guide puts the same `ingress-controller` option in `/etc/rancher/rke2/config.yaml` on each server, and you restart `rke2-server` yourself.

![Rancher Edit Config, Ingress section: three cards, Traefik (Recommended), Ingress-NGINX (Legacy) and Dual Mode (Migration).](images/ingress-cards.png)

*Figure 1. The three controller options in Rancher, on a lab cluster set to ingress-nginx at the time.*

I made every change in the cluster YAML and checked each result with `kubectl get ingressclass`. I did not test what the cards show on a cluster where the setting was never written. So read the cluster YAML and the IngressClass list before you save the Edit Config form.

## Check where you stand

Start with three read-only checks. First, the ingress classes. An `nginx` class whose controller is `k8s.io/ingress-nginx` means ingress-nginx:

```
$ kubectl get ingressclass
NAME    CONTROLLER             PARAMETERS   AGE
nginx   k8s.io/ingress-nginx   <none>       2m28s
```

Second, on RKE2, look for `rke2-ingress-nginx-controller` in `kubectl get daemonset -n kube-system`. For a self-installed controller, run `kubectl get pods -A -l app.kubernetes.io/name=ingress-nginx` and `helm list -A`.

Third, list the NGINX annotations your Ingresses use. That list decides how much work the move is. You need `jq` (it was missing on my Rancher VM):

```
kubectl get ingress -A -o json | jq '.items[] | {ns: .metadata.namespace, name: .metadata.name, class: .spec.ingressClassName, nginx: ([.metadata.annotations // {} | to_entries[] | select(.key|startswith("nginx.ingress.kubernetes.io/")) | .key])}'
```

Compare your list with the [Traefik support table](https://doc.traefik.io/traefik/v3.7/reference/routing-configuration/kubernetes/ingress-nginx/#annotations-support) for v3.7, which RKE2 ships from v1.36.2 on (v1.36.0 and v1.36.1 ship v3.6). The table has three outcomes: supported, unsupported, and accepted but ignored. `load-balance` is in the last group, so an Ingress that carries it still loads and the annotation does nothing.

Traefik Labs also has an [`ingress-nginx-migration`](https://github.com/traefik/ingress-nginx-migration) tool, which I did not run. Anything unsupported is a rewrite you own.

## The migration in four phases

My test app sat behind an `nginx` Ingress carrying two NGINX annotations, `ssl-redirect` and `proxy-body-size`. Both are on Traefik's supported list. The cluster was created on v1.36 with Traefik and switched to ingress-nginx first, to stand in for one upgraded from v1.35.

Two cases need something else before Phase 1. On an air-gapped v1.36 cluster, the release notes say ingress-nginx now comes in its own `rke2-images-ingress-nginx` tarball, which you provide yourself, and you need it through the dual phase. On the cluster that runs Rancher itself, follow the [Rancher retirement guide](https://documentation.suse.com/cloudnative/rancher-manager/latest/en/cluster-admin/kubernetes-resources/load-balancer-and-ingress-controller/guide-to-ingress-retirement.html) instead, because the Rancher Ingress needs its own handling.

### Phase 1: run both controllers

Pin every Ingress to the `nginx` class (the guide has the patch command). The guide wants each one explicitly bound to ingress-nginx before a second controller arrives. My test Ingress already had the class, so I did not run this step.

Then apply a [`HelmChartConfig`](https://docs.rke2.io/helm) with `kubectl`. It moves Traefik to ports 8000 and 8443 and turns on the compatibility provider with a bridge class:

```yaml
apiVersion: helm.cattle.io/v1
kind: HelmChartConfig
metadata:
  name: rke2-traefik
  namespace: kube-system
spec:
  valuesContent: |-
    ports:
      web:
        hostPort: 8000
      websecure:
        hostPort: 8443
    providers:
      kubernetesIngressNGINX:
        enabled: true
        ingressClass: "rke2-ingress-nginx-migration"
        controllerClass: "rke2.cattle.io/ingress-nginx-migration"
```

Check the key spelling against your version. From v1.33.13, v1.34.9, v1.35.6 and v1.36.2 it is `kubernetesIngressNGINX`, before that `kubernetesIngressNginx`. Running both controllers needs v1.32.11, v1.33.7, v1.34.3 or later.

Then set both controllers in the cluster YAML:

```yaml
spec:
  rkeConfig:
    machineGlobalConfig:
      ingress-controller:
        - ingress-nginx
        - traefik
```

That is the reverse of the guide's order, which sets the controllers first and applies the `HelmChartConfig` second. My order worked. Once both controllers were up, the bridge class sat next to the other two:

```
NAME                           CONTROLLER                               PARAMETERS   AGE
nginx                          k8s.io/ingress-nginx                     <none>       5m9s
rke2-ingress-nginx-migration   rke2.cattle.io/ingress-nginx-migration   <none>       95s
traefik                        traefik.io/ingress-controller            <none>       95s
```

The Rancher docs name the Dual Mode card as the built-in route for this phase on clusters Rancher provisioned. The card shows Traefik on the same ports and a compatibility checkbox. I opened it and cancelled, so I cannot tell you what it writes. If you use it, check afterwards that the `rke2-traefik` `HelmChartConfig` exists.

![Rancher Dual Mode card selected, with annotation compatibility checked and Traefik on 8000 and 8443.](images/dual-mode.png)

*Figure 2. Dual Mode in Rancher.*

### Phase 2: test side by side

Copy each Ingress to the bridge class. The guide has a jq script for this, which I did not run. My own `sed` rewrite of `kubectl get -o yaml` produced broken YAML.

With a working copy in place, NGINX answered on 80 and Traefik served the same app on 8000.

Traefik logs a `SafeNaming` warning. The warning itself advises `true` on a new setup. If something already references Traefik Middleware objects in the `namespace-name@kubernetescrd` form, keep `false` until you update those references, because the [Traefik v3 notes](https://doc.traefik.io/traefik/v3.7/migrate/v3/#safe-naming-configuration-option) say the old form stops resolving.

In the upstream chart the value is `providers.kubernetesCRD.safeNaming`. I left it unset in my lab, so check the key against the chart your RKE2 release ships.

Behind an external load balancer, the guide has you add Traefik as a second backend now, on port 8000. Per the guide, ingress-nginx answers on `/healthz` and Traefik on `/ping`, so give that backend its own health check. I did not test this, including which port serves `/ping`.

### Phase 3: switch over

Remove the ports block from the `HelmChartConfig` and keep the provider. Then set `ingress-controller` to `traefik` alone. About two minutes later only `rke2-traefik` was running, Traefik answered on port 80 and 8000 was closed.

Plan a window, because ingress-nginx is removed and Traefik redeploys. I did not time the gap. If you cannot afford one, the guide splits this phase in two.

### Phase 4: clean up

Delete the old `nginx`-class Ingresses. The app kept answering through the bridge copy. Your Ingresses still depend on the compatibility provider, and rewriting them for native Traefik is a separate job, one Ingress at a time.

## Then Gateway API

The upstream announcement calls [Gateway API](https://gateway-api.sigs.k8s.io/) the modern replacement for Ingress. Traefik, which your cluster now runs, can be the implementation. To turn it on, add one provider to the `rke2-traefik` `HelmChartConfig` from the migration. The K3s docs describe the same switch for the Traefik that K3s ships.

Check your version first. The docs warn that on RKE2 and K3s releases before v1.33.11, v1.34.7 and v1.35.4, disabling Traefik after it has been enabled removes the Gateway API CRDs, and every Gateway and HTTPRoute with them.

`valuesContent` is one block, so whatever you leave out is removed. Keep the compatibility provider in it, because the bridge-class Ingresses depend on it. I patched the existing object. Written out in full, the object after Phase 3 with the Gateway provider added looks like this:

```yaml
apiVersion: helm.cattle.io/v1
kind: HelmChartConfig
metadata:
  name: rke2-traefik
  namespace: kube-system
spec:
  valuesContent: |-
    providers:
      kubernetesIngressNGINX:
        enabled: true
        ingressClass: "rke2-ingress-nginx-migration"
        controllerClass: "rke2.cattle.io/ingress-nginx-migration"
      kubernetesGateway:
        enabled: true
```

On my migrated cluster Traefik redeployed in about 75 seconds and registered a `traefik` GatewayClass. A Gateway listening on 8000 plus an HTTPRoute for the test app came up programmed. That 8000 is the container port of Traefik's `web` entry point, and the temporary host port from Phase 1 was already gone.

A request sent to the Traefik pod on that port reached the app. I did not send one through the node's port 80.

Swap the controller first, with your Ingress objects unchanged, then try Gateway API on new services. Doing both at once leaves you two changes to debug and a harder rollback. The RKE2 docs say no deprecation of the Ingress API is planned.

## If you cannot move yet

If a cluster cannot change ingress soon and you run SUSE Rancher Prime, the [Rancher retirement guide](https://documentation.suse.com/cloudnative/rancher-manager/latest/en/cluster-admin/kubernetes-resources/load-balancer-and-ingress-controller/guide-to-ingress-retirement.html) names one more route: Prime LTS support for RKE2 v1.35, with patches for critical and important CVEs in ingress-nginx until December 2027 and no new features.

## What I tested

Tested: all four phases and the Gateway API check, on one single-node RKE2 v1.36.4 cluster managed by Rancher v2.15.2. On K3s v1.36.4 I only confirmed the default Traefik class.

Not tested: a cluster upgraded from v1.35, the v1.37 upgrade, standalone RKE2, multi-node, air-gapped, the checks for a self-installed controller, saving the Rancher UI cards, and the cluster that runs Rancher.

Run the three checks on one cluster first. If an annotation will not translate, bring it to the [Rancher Users Slack](https://slack.rancher.io/).
