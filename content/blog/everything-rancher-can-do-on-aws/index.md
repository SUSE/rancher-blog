---
title: "Everything Rancher can do on AWS. Numbered, with a source for each."
date: 2026-12-07T07:00:00
slug: "everything-rancher-can-do-on-aws"
authors: ["Victor Estival"]
image: "images/featured.png"
products: ["Rancher Manager", "RKE2", "K3s", "Fleet", "Longhorn", "NeuVector", "Kubewarden"]
tags: ["aws", "eks", "events", "community"]
description: "18 things Rancher does on AWS, from creating EKS clusters to etcd snapshots in S3, each with a doc link, plus what people asked at our booth at AWS re:Invent."
draft: false
---

Four days at the Rancher booth at AWS re:Invent, and many of the questions came back to one: what does Rancher do on AWS, and what only runs next to it?

So here is the list. 18 things, each with a doc you can check. One rule while writing it: anything I could not source stayed off.

## Amazon EKS

1. Create EKS clusters from Rancher. Managed node groups, a new VPC or your own subnets, KMS encryption for secrets, control plane logs to CloudWatch, and public or private endpoints with CIDR limits. [EKS cluster configuration](https://ranchermanager.docs.rancher.com/reference-guides/cluster-configuration/rancher-server-configuration/eks-cluster-configuration)
2. Import EKS clusters you already run. The cluster needs at least one managed node group. Removing an imported cluster from Rancher only disconnects it: the cluster keeps running. [Register existing clusters](https://ranchermanager.docs.rancher.com/how-to-guides/new-user-guides/kubernetes-clusters-in-rancher-setup/register-existing-clusters)
3. Shape your node groups. Bring your own launch template or custom AMI, request spot instances, pick GPU instances. The Minimum and Maximum ASG Size fields only take effect once [Cluster Autoscaler](https://github.com/kubernetes/autoscaler) runs in the cluster. [EKS cluster configuration](https://ranchermanager.docs.rancher.com/reference-guides/cluster-configuration/rancher-server-configuration/eks-cluster-configuration)
4. Run IPv6 EKS clusters. Pods and services get IPv6 addresses, nodes run dual-stack. Supported from Rancher 2.14. [Rancher v2.14.0 release notes](https://github.com/rancher/rancher/releases/tag/v2.14.0), [EKS cluster configuration](https://ranchermanager.docs.rancher.com/reference-guides/cluster-configuration/rancher-server-configuration/eks-cluster-configuration)
5. Install the EBS CSI driver add-on. EKS needs it for EBS volumes from Kubernetes 1.23, and Rancher can install it for you. [EKS in Rancher](https://ranchermanager.docs.rancher.com/how-to-guides/new-user-guides/kubernetes-clusters-in-rancher-setup/set-up-clusters-from-hosted-kubernetes-providers/eks)

## RKE2 and K3s on EC2

6. Provision [RKE2](https://docs.rke2.io/) or [K3s](https://docs.k3s.io/) clusters on EC2. Machine pools per role (etcd, control plane, worker), spot instances with a max price, IMDSv2, encrypted EBS volumes, instance profiles and your own AMI. [Create an Amazon EC2 cluster](https://ranchermanager.docs.rancher.com/how-to-guides/new-user-guides/launch-kubernetes-with-rancher/use-new-nodes-in-an-infra-provider/create-an-amazon-ec2-cluster), [EC2 machine configuration](https://ranchermanager.docs.rancher.com/reference-guides/cluster-configuration/downstream-cluster-configuration/machine-configuration/amazon-ec2)
7. Use the out-of-tree AWS cloud provider. It is required from Kubernetes 1.27, and there is a migration guide for older clusters. [Set up the Amazon cloud provider](https://ranchermanager.docs.rancher.com/how-to-guides/new-user-guides/kubernetes-clusters-in-rancher-setup/set-up-cloud-providers/amazon)
8. Pull images from ECR. The IAM policy for etcd and worker nodes in the cloud provider guide already carries the ECR permissions. Same link as point 7.
9. Provision RKE2 with Cluster API on AWS. Native Cluster API providers, CAPA included, went from tech preview to general availability in Rancher 2.15. The release notes list one known issue: a failed create or edit in the UI can leave orphaned resources behind. [Rancher v2.15.0 release notes](https://github.com/rancher/rancher/releases/tag/v2.15.0)
10. Send etcd snapshots to S3. RKE2 and K3s both save snapshots to an S3 bucket, on a schedule or on demand. [RKE2 backup and restore](https://docs.rke2.io/datastore/backup_restore), [K3s etcd-snapshot](https://docs.k3s.io/cli/etcd-snapshot)

On demand, from a server node, it is one command:

```bash
rke2 etcd-snapshot --s3 \
  --s3-bucket=my-etcd-snapshots \
  --s3-access-key=<access-key> \
  --s3-secret-key=<secret-key> \
  save
```

The RKE2 docs note the S3 region defaults to us-east-1. If your bucket lives elsewhere, check `rke2 etcd-snapshot save --help` for the region flag.

## Rancher Manager itself on AWS

11. Install Rancher Manager on EKS. The current guide uses Traefik as the ingress controller, since community ingress-nginx reached end of life. [Install Rancher on Amazon EKS](https://ranchermanager.docs.rancher.com/getting-started/installation-and-upgrade/install-upgrade-on-a-kubernetes-cluster/rancher-on-amazon-eks)
12. Or on RKE2 or K3s on EC2. Behind a Network Load Balancer in TCP mode on port 443, with a MySQL database in RDS as the external datastore if you go with K3s. [Infrastructure for an HA RKE2 cluster](https://ranchermanager.docs.rancher.com/how-to-guides/new-user-guides/infrastructure-setup/ha-rke2-kubernetes-cluster), [and for K3s](https://ranchermanager.docs.rancher.com/how-to-guides/new-user-guides/infrastructure-setup/ha-k3s-kubernetes-cluster), [Amazon NLB](https://ranchermanager.docs.rancher.com/how-to-guides/new-user-guides/infrastructure-setup/amazon-elb-load-balancer), [RDS for MySQL](https://ranchermanager.docs.rancher.com/how-to-guides/new-user-guides/infrastructure-setup/mysql-database-in-amazon-rds)
13. Log in with Amazon Cognito. Cognito is a built-in authentication provider. [Configure Amazon Cognito](https://ranchermanager.docs.rancher.com/how-to-guides/new-user-guides/authentication-permissions-and-global-configuration/authentication-config/configure-amazon-cognito)
14. Back up Rancher to S3. The rancher-backup operator writes to an S3-compatible store. It backs up the Rancher app only, not your downstream clusters (more on that below). [Back up Rancher](https://ranchermanager.docs.rancher.com/how-to-guides/new-user-guides/backup-restore-and-disaster-recovery/back-up-rancher)

## What runs on top

15. Longhorn, with backups to S3. Point Longhorn's backup target at a bucket, and there is a guide for running it on EKS node groups. [Set a backup target](https://longhorn.io/docs/latest/snapshots-and-backups/backup-and-restore/set-backup-target/), [Longhorn on EKS](https://longhorn.io/docs/latest/advanced-resources/support-managed-k8s-service/manage-node-group-on-eks/)
16. Kubewarden policies on any cluster. A plain Helm install, EKS included. [Kubewarden quick start](https://docs.kubewarden.io/quick-start)
17. Fleet GitOps across EKS, RKE2 and K3s. One Git repo, every registered cluster, EKS treated like any other target. [Fleet: mapping to downstream clusters](https://fleet.rancher.io/gitrepo-targets)
18. NeuVector on EKS. Amazon EKS is on the NeuVector support list, next to RKE2 and K3s. [NeuVector requirements](https://open-docs.neuvector.com/basics/requirements)

## New at re:Invent

This one sits outside Rancher, but Harvester questions came up at the booth. SUSE Virtualization, built on [Harvester](https://docs.harvesterhci.io/), was announced at re:Invent as validated on Amazon EC2 bare metal instances. The announcement names no instance types and no availability date, so treat it as validated, not shipping. [The announcement](https://www.suse.com/news/suse-announces-enterprise-virtualization-modernization-initiative-in-collaboration-with-aws-and-kyndryl/)

## Runs alongside, not part of Rancher

These work next to Rancher on the same clusters. Rancher does not install or manage them for you, so "Rancher integrates with" would be wrong:

![What Rancher does on AWS, and what only runs next to it. Rancher does: create and import EKS clusters, shape node groups, EBS CSI add-on, RKE2 and K3s on EC2, out-of-tree AWS cloud provider, etcd snapshots to S3, Cognito login, back up Rancher to S3. Runs alongside, you install it yourself: EKS Auto Mode, EKS Pod Identity, AWS Load Balancer Controller, EFS CSI driver, external-dns for Route 53, Secrets Store CSI driver, Bottlerocket, CloudWatch Container Insights.](images/aws-split.png)

- EKS Auto Mode
- EKS Pod Identity
- AWS Load Balancer Controller
- EFS CSI driver
- external-dns for Route 53
- Secrets Store CSI driver for Secrets Manager
- Bottlerocket
- CloudWatch Container Insights

## What people asked at the booth

K3s or RKE2? This one came up more than once. The short version: RKE2 when you need CIS or FIPS out of the box, or Windows workers. K3s when nodes are small or the datastore should stay simple. That question got its own post: [K3s or RKE2? Choosing a Kubernetes distribution for production](https://opensource.suse.com/rancher-blog/blog/k3s-or-rke2-kubernetes-distribution-production/).

Harvester or Proxmox? Both are open source (Harvester is Apache 2.0, [Proxmox VE](https://www.proxmox.com/en/products/proxmox-virtual-environment/overview) is AGPLv3). Proxmox is the simpler pick when you want VMs and LXC containers without a Kubernetes layer. Harvester fits when VMs and Kubernetes workloads should share one platform. The practical difference for a migration: Harvester's [VM import add-on](https://docs.harvesterhci.io/v1.8/advanced/addons/vmimport) brings VMs in from VMware, OpenStack and OVA packages, and Proxmox is not on that list. A proper side by side is on my list.

How do I export a cluster so I can recreate it? There is no single export button. rancher-backup saves Rancher itself, not downstream clusters. For those, etcd snapshots in S3 (point 10) bring back cluster state, and workloads with their volumes need a tool like [Velero](https://velero.io/), which Rancher does not ship. The cleanest answer is to keep the desired state in Git and let Fleet put it back.

![Rebuilding a cluster takes four layers: rancher-backup to S3 for Rancher Manager, etcd snapshots to S3 for RKE2 and K3s cluster state, Velero for workloads and volumes (runs next to Rancher), and Git plus Fleet for the desired state.](images/aws-rebuild-layers.png)

How do I do infrastructure as code with Rancher? Three layers: the [rancher2 Terraform provider](https://registry.terraform.io/providers/rancher/rancher2/latest/docs) for Rancher objects and clusters, Fleet for what runs inside them, and Rancher Turtles with Cluster API for the clusters themselves. Turtles now [deploys with Rancher as a system component](https://ranchermanager.docs.rancher.com/integrations-in-rancher/cluster-api/overview). That one gets its own post next.

![Three layers of infrastructure as code around Rancher: the rancher2 Terraform provider for Rancher objects and clusters, Rancher Turtles with Cluster API for the clusters themselves, and Fleet for what runs inside them.](images/aws-iac-layers.png)

## See it yourself

To run it on your own account, [get started with Rancher](https://ranchermanager.docs.rancher.com/getting-started/quick-start-guides).

Rather not run Rancher yourself? [SUSE Rancher for AWS](https://aws.amazon.com/marketplace/pp/prodview-yrzugbpzuukww) is Rancher managed for you, for Amazon EKS clusters, on AWS Marketplace. The import flow from the booth is a self-guided demo, no AWS account needed: [watch the demo](https://demo.suse.com/share/fisd3mcvl0bp).

*Checked against the Rancher Manager 2.15 documentation and release notes.*
