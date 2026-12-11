---
title: "Fleet drift correction: make your clusters match Git again"
image: "images/featured.png"
date: 2026-12-14T09:00:00
slug: "fleet-drift-correction-match-git"
authors: ["Victor Estival"]
products: ["Fleet"]
tags: ["gitops"]
description: "Fleet reports manual changes by default and reverts them only when you set correctDrift. One GitRepo field, three steps to test it, and what the docs say about the rest."
draft: false
---

[Fleet](https://fleet.rancher.io/) tells you when someone changes a resource by hand. It puts the resource back only if you ask, with one field on the GitRepo: `correctDrift`.

I turned the field on in a lab, scaled a Deployment from 3 replicas to 1 with `kubectl`, and read the replica count again. Seven seconds after the change it was back at 3. Below: the field, three steps to repeat the test, and the parts I only know from the docs.

## Detection is on by default, correction is opt-in

Fleet is the GitOps engine behind Continuous Delivery in Rancher. It compares what it deployed with what is running, and when the two differ the bundle goes to `Modified`. The [status reference](https://fleet.rancher.io/reference/ref-status-fields) defines that state as "some deployed resources were modified externally and not from Git".

Detection needs no configuration. Correction is a separate setting and it starts off. Until you enable `correctDrift`, the bundle stays `Modified` and waits for a person to fix the cluster or the repository.

![Flow diagram in four lanes: you, Git, the Fleet agent and the cluster. A manual kubectl change makes the live state differ from Git and the Fleet agent marks the bundle Modified. With correctDrift enabled the agent runs a Helm rollback and the live state matches Git again. With correctDrift off the bundle stays Modified and waits for a person.](images/drift-loop.png)
*Figure 1. Detection is always on. Correction happens only when correctDrift is enabled.*

People asked for this for years. [Issue #163](https://github.com/rancher/fleet/issues/163), opened in 2020, wanted Fleet to reconcile missing and deleted resources, and the work landed through [issue #1551](https://github.com/rancher/fleet/issues/1551) as `correctDrift`.

## Step 1. Add correctDrift to the GitRepo

This is the GitRepo I applied, as I typed it. It deploys the `simple` example from [rancher/fleet-examples](https://github.com/rancher/fleet-examples/tree/master/simple) to every cluster labelled `env=staging`. In my lab that label matched one [RKE2](https://docs.rke2.io/) cluster.

```yaml
apiVersion: fleet.cattle.io/v1alpha1
kind: GitRepo
metadata: {name: drift-demo, namespace: fleet-default}
spec:
  repo: https://github.com/rancher/fleet-examples
  branch: master
  paths: [simple]
  targetNamespace: drift-demo
  correctDrift: {enabled: true}
  targets:
  - clusterSelector: {matchLabels: {env: staging}}
```

`correctDrift: {enabled: true}` is the whole change. The [GitRepo reference](https://fleet.rancher.io/reference/ref-gitrepo) writes it in block style, with `enabled: true` on its own line under `correctDrift:`, and both forms are the same YAML. `fleet-default` is the workspace Rancher uses for downstream clusters.

Save the GitRepo to a file and apply it with `kubectl apply -f` on the cluster where Rancher runs. The Rancher dashboard exposes the same field as the Enable self-healing checkbox on a Git repository. I used YAML and left the checkbox untested.

A few seconds later the GitRepo reported 1/1 clusters ready, and the target cluster had three Deployments:

```text
$ kubectl get deploy -n drift-demo
NAME           READY   UP-TO-DATE   AVAILABLE   AGE
frontend       3/3     3            3           31s
redis-master   1/1     1            1           31s
redis-slave    2/2     2            2           31s
```

## Step 2. Change something by hand

Git says `frontend` runs 3 replicas. Scale it to 1 on the downstream cluster:

```text
$ kubectl scale deploy frontend -n drift-demo --replicas=1
deployment.apps/frontend scaled
```

Then I read `spec.replicas` of the `frontend` Deployment 2 and 7 seconds after the scale. My log kept the values, not the command that read them:

```text
t+2s spec.replicas=1
t+7s spec.replicas=3
```

At 2 seconds the manual value was still there. At 7 seconds Fleet had already written 3 back.

## Step 3. Confirm the cluster matches Git

Run the first command again. Every Deployment is back to what the repository describes:

```text
$ kubectl get deploy -n drift-demo
NAME           READY   UP-TO-DATE   AVAILABLE   AGE
frontend       3/3     3            3           46s
redis-master   1/1     1            1           46s
redis-slave    2/2     2            2           46s
```

In Rancher, under Continuous Delivery > Git Repos, `drift-demo` showed Active with 1/1 clusters ready.

![Rancher Continuous Delivery, Git Repos table in the fleet-default workspace. Two repositories from rancher/fleet-examples are listed: demo-app, Active, 3/3 clusters ready, and drift-demo, Active, 1/1 clusters ready, age 1 minute.](images/git-repos-drift-demo-v2-20261210.jpg)
*Figure 2. The drift-demo GitRepo after the revert: Active, one cluster ready. Cropped to the table.*

The revert was quick enough that this run has no capture of the bundle in `Modified`. It was also one run on one cluster, so treat seven seconds as what happened here and time your own.

## What the docs say happens underneath

Everything in this section comes from the docs and the issue tracker. I tested none of it.

The [GitRepo reference](https://fleet.rancher.io/reference/ref-gitrepo) says drift correction "performs a Helm rollback, which uses a three-way merge strategy by default". The same comment names a weak spot: the merge "might fail when updating an item inside of an array as it will try to add a new item instead of replacing the existing one". A container list is an array, so a hand edit there is the case to test first.

The documented fix is `force: true` in the same block. Fleet then updates resources with a PUT request, and the reference warns that "resources might be recreated". A failed rollback is removed from the Helm history unless you set `keepFailHistory: true`.

The [fleet.yaml reference](https://fleet.rancher.io/reference/ref-fleet-yaml) accepts `correctDrift` under `targetCustomizations` too. One repository can then correct drift on some targets and only report it on others.

## Check these before you enable it everywhere

- A HorizontalPodAutoscaler also writes `spec.replicas`. The [bundle diffs guide](https://fleet.rancher.io/how-tos-for-users/bundle-diffs) says that since v0.15.0 Fleet ignores replica changes on Deployments and StatefulSets while the value stays inside the range of the HPA that references them. My lab had no HPA, so run that test before both touch the same workload.
- Other controllers write fields too, such as a `caBundle` injected into a webhook. `diff.comparePatches` in `fleet.yaml` tells Fleet to ignore a field, and `fleet bundlediff` with `--bundle-deployment` and `--fleet-yaml` generates the entries. The guide spells out the effect: "The field itself is not reverted. Fleet simply stops reporting it as drift." It also draws the line: "Do not use comparePatches to hide unexpected configuration drift or manual changes."
- Deleted resources: issue #1551 states that Fleet "restores deleted resources". My lab only proved the scale case, so delete something in a test cluster before you count on it.
- Fleet 0.15.0: if drift correction does nothing on that version, read [issue #4878](https://github.com/rancher/fleet/issues/4878). It reports that `correctDrift` without `force` failed to revert changes, and the fix was verified on a 0.15.1 build.

## The facts, plainly

- Lab: SUSE Rancher Prime v2.15.2 with Fleet 0.16.2 (chart `fleet-110.0.2+up0.16.2`), one downstream RKE2 v1.36.4 cluster, `correctDrift` set on the GitRepo. Fleet is the same open source project in community Rancher. I did not repeat the test there.
- Docs read: Fleet 0.16 and 0.17 references, and the issues linked above.
- Tested: one manual `kubectl scale`, reverted within 7 seconds, one run.
- Not tested: deleted resources, `force`, `keepFailHistory`, `correctDrift` under `targetCustomizations`, an HPA, `comparePatches`, `fleet bundlediff`, the Enable self-healing checkbox.

## Where to go next

- Get started: add `correctDrift` to one GitRepo in a test cluster, scale something by hand and time the revert.
- Read the docs: the [bundle diffs guide](https://fleet.rancher.io/how-tos-for-users/bundle-diffs), before you enable it where another controller writes to your resources.
- Running Fleet across production clusters and want support behind it? [Learn more about SUSE Rancher Prime](https://www.suse.com/products/rancher/).
