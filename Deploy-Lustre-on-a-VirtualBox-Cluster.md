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

- A Linux host machine with at least 8Gb of RAM and 22Gb of disk space, connected to the internet
- Oracle's VirtualBox installed



## The big steps

At the highest level, tth tutorial is structured as follows.

1. Create a virtual HPC-like cluster using Oracle's VirtualBox
2. Configure the server

## Glossary

VBox | Oracle's VirtualBox

vm | virtual machine

MGS | Luster Manager Server

MDS | Lustre MetaData Server

OSS | Lustre Object Storage Server

MGT | Lustre Manager Target

MDT | Lustre MetaData Target

OST | Lustre Object Storage Target
