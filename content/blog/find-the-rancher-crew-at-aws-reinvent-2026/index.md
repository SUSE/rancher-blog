---
title: "Find the Rancher crew at AWS re:Invent. Booth #1403."
date: 2026-11-28T13:00:00
slug: "find-the-rancher-crew-at-aws-reinvent-2026"
authors: ["Victor Estival"]
image: "images/featured.jpg"
products: ["Rancher Manager", "K3s", "RKE2", "Fleet"]
tags: ["events", "community"]
description: "EKS, K3s and RKE2 in one Rancher dashboard, importing an EKS cluster you already run, and live EKS clusters, at booth #1403, Venetian Expo, 30 November to 3 December."
draft: false
---

Live clusters, rough edges included, and the people who built the demos.

If you run Kubernetes on AWS, you rarely run only one kind of cluster. EKS in a couple of accounts, K3s at the edge, an RKE2 cluster someone built on EC2 two years ago. This year we are bringing all three to AWS re:Invent, managed from one Rancher dashboard, so you can see how it holds together and ask what happens when it does not.

## Where to find us

- Booth #1403, Venetian Expo, Las Vegas
- Monday 30 November: welcome reception, 4:00 PM to 7:00 PM
- Tuesday 1 and Wednesday 2 December: 10:00 AM to 6:00 PM
- Thursday 3 December: 10:00 AM to 4:00 PM

## What you can try

### EKS, K3s and RKE2 in one dashboard

A self-guided demo on the current Rancher release. Start from one home screen with seven clusters (EKS, K3s, RKE2 and K3k virtual clusters), open the EKS cluster, then push one Git repo to EKS, K3s and RKE2 at once with Fleet.

### Import an EKS cluster you already run

Most teams already have EKS clusters, so this demo starts with one Rancher did not create: a cluster built with CloudFormation, with an app deployed through kubectl. Import it and it turns Active in under two minutes. Nothing is rebuilt, the app keeps running, and Fleet rolls the standard apps out to the new cluster on its own. The demo runs on SUSE Rancher for AWS, the managed Rancher at the end of this post.

### Live EKS clusters

Seven EKS clusters run for the whole show, spread across us-west-2, us-east-1, us-east-2 and eu-west-3, including the imported one. If you would rather click around a live environment than a recorded demo, ask at the booth and we will hand you the mouse.

![A printed AWS re:Invent 2026 expo floor map with booth 1403 circled in blue and a mug of coffee on a Las Vegas hotel desk](images/featured.jpg)

## Bring the awkward questions

The people at the booth built these demos. Ask them the questions a slide cannot answer: how to upgrade a cluster without a maintenance window, how to mix EKS with clusters that live outside AWS, what changes when you import a cluster Rancher did not create.

Can't make it to Las Vegas? The multi-cluster demo starts from the same place you can start today: [get started with Rancher](https://ranchermanager.docs.rancher.com/getting-started/quick-start-guides).

Don't want to run Rancher yourself? [SUSE Rancher for AWS](https://aws.amazon.com/marketplace/pp/prodview-yrzugbpzuukww) is Rancher managed for you, for Amazon EKS clusters, with a 30-day free trial on AWS Marketplace.
