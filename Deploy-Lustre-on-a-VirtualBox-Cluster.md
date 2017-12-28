# How to deploy Lustre 2.10 on a VirtualBox's virtual cluster

## Intro

This is a quick tutorial on how to install and deploy a Lustre parallel filesystem in a virtual cluster for learning/testing purposes. The tutorial  provides scripts for (1) creating the virtual cluster, including VMs, storage devices, and networks using VirtualBox (2) full installation and configuration of Luster servers and client (3) Deploying and testing the installed Lustre filesystem. More will be added eventually, tutorial is still in progress ...

I am in no way a Lustre expert, this exists only to document the procedure and push to a reproducible way of doing it. All used references are listed in the [References](https://github.com/lrahmani/lustre-on-virtualbox/wiki/references) wikipage. In short, here is the main references I used for this tutorial:
- ORNL's Lustre 101 courses "[Basic Lustre Installation and Setup from Stock RPMs](http://lustre.ornl.gov/lustre101-courses/content/C1/L3/LustreBasicInstall.pdf)" tutorial, 
- Intel's Lustre deployement walk-through "[Walk-thru- Deploying Lustre pre-built RPMs](https://wiki.hpdd.intel.com/display/PUB/Walk-thru-+Deploying+Lustre+pre-built+RPMs)",
- and (obviously) Lustre reference manual ["Lustre Software Release 2.x - Operations Manual"](http://doc.lustre.org/lustre_manual.pdf), which is very complete

## What this tutorial will allow you to do
>_**To install, configure, and deploy a complete Lustre filesystem in an HPC-like (software) architecture VirtualBox virtualized cluster**_

#### This includes
- creating the virtual cluster: virtual machines (vms), virtual networks, virtual storage devices
- configuring the virtual cluster: install base-os, configure compute nodes, admin node with NFS and DHCP server
- installing and deploying Lustre: configure storage nodes to host Lustre servers and compute nodes as Lustre client

#### Here is how the virtual cluster will look like by the end of this tutorial

![virtual-cluster-arch](virtual-cluster-arch.png)

## Requirements

- A Linux host machine with at least 8Gb of RAM and 22Gb of free disk space, connected to the internet
- Oracle's VirtualBox installed



## The Big Steps

At the highest level, the tutorial is structured as follows.

- I. Create a virtual HPC-like architecture cluster using Oracle's VirtualBox
- II. Configure the admin and compute nodes
- III. Install and configure Lustre servers and clients

## Step by step tutorial

- I.1. [Provision the virtual cluster using `VBoxManage`]()
- I.2. [Prepare base-os virtual disk image and add it to nodes within the compute section of the cluster (i.e., `adminNode` and `computeNode`s)](https://github.com/lrahmani/lustre-on-virtualbox/wiki/configure-machines-basic)
- II.1. Configure `adminNode` for NFS and DHCP servers and internet access
- II.2. [Configure `computeNode`s network](https://github.com/lrahmani/lustre-on-virtualbox/wiki/configure-client)
- III.1. [Prepare Lustre kernel-modified OS virtual disk images for its servers](https://github.com/lrahmani/lustre-on-virtualbox/wiki/configure-Servers-(OSS,MSG,MSD))
- III.2. [Configure and deploy Lustre Manager Server (MGS) and Metadata Server (MDS)]()https://github.com/lrahmani/lustre-on-virtualbox/wiki/configure-mgs-mds
- III.3. [Configure and deploy Lustre Object Storage Servers (OSSs)](https://github.com/lrahmani/lustre-on-virtualbox/wiki/configure-OSS)
- III.4. [Configure Lustre clients (on `computeNode`s) and test deployed filesystem](https://github.com/lrahmani/lustre-on-virtualbox/wiki/configure-client)

## Glossary

VBox | Oracle's VirtualBox

vm | virtual machine

MGS | Luster ManaGer Server

MDS | Lustre MetaData Server

OSS | Lustre Object Storage Server

MGT | Lustre ManaGer Target

MDT | Lustre MetaData Target

OST | Lustre Object Storage Target
