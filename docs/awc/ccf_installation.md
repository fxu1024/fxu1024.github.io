---
layout: default
title: Deploying Cloudera Cloud Factory on Platform9
nav_order: 3
parent: Deployment
grand_parent: Anywhere Cloud
---

# Deploying Cloudera Cloud Factory on Platform9
{: .no_toc }

- TOC
{:toc}

---

## 1. Prerequisites

- Get the paywall registry credential for accessing the following images. Save as /opt/ccc-installation/creds/paywall.txt.

|Category|Item|Registry|
|Cloudera Cloud Core|ccc-lcm|container.repository.cloudera.com/awc/cloudera/ccc-lcm:1.1.0-b50|
|Cloudera Cloud Core|flux|container.repository.cloudera.com/awc/cloudera/ccc-flux-manifest:2.0.0-b.135|
|Cloudera Cloud Factory|ccf-install|container.repository.cloudera.com/cloudera/ccf-install:2.0.0-b.25|
|Cloudera Cloud Factory|ccf|container.repository.cloudera.com/awc/cloudera/taikun/ccf:2.0.0-b.344|
|Anywhere Cloud|anywhere-cloud|container.repository.cloudera.com/awc/cloudera-helm/awc-core/anywhere-cloud:2.0.0-b.421|
|Anywhere Cloud|Data Services Marketplace|container.repository.cloudera.com/awc/cloudera/awc-marketplace|

- Provide at least [three virtual machines](https://fxu1024.github.io/docs/awc/ccc_installation/#2-launch-three-openstack-virtual-machines).

|IP addresss |hostname |OS |description|Hardware Size|
|10.129.80.140|ip-10-129-80-140.iopscloud.cloudera.com |Centos 8.4|FREEIPA Server|2 vcores, 8GB RAM, 40GB disk|
|10.129.80.144|ip-10-129-80-144.iopscloud.cloudera.com |Ubuntu 24.04|CCC Node 1|32 vcores, 128GB RAM, 1TB disk|
|10.129.80.145|ip-10-129-80-145.iopscloud.cloudera.com |Ubuntu 24.04|CCC Node 2|32 vcores, 128GB RAM, 1TB disk|
|10.129.80.146|ip-10-129-80-146.iopscloud.cloudera.com |Ubuntu 24.04|CCC Node 3|32 vcores, 128GB RAM, 1TB disk|

- Create the [wildcard records](https://fxu1024.github.io/docs/awc/ccc_installation/#4-manually-create-ccc-dns-records) to covers all service hostnames.

- [VLAN requirements](https://fxu1024.github.io/docs/awc/ccc_installation/#3-update-the-hostname-and-configure-network-interface):

|Network|CIDR|Gateway|MTU|Purpose|
|SE_INTERNAL_NET|10.129.80.0/22|10.129.80.1|9000|management, tunnel_vlan ,ceph_vlan|
|COMPUTE_POOL_01_NET|10.129.28.0/22|10.129.28.1|1500|provider_external_vlan|

- [Self-signed wildcard certificates](https://fxu1024.github.io/docs/awc/ccc_installation/#15-pre-create-openstack-tls-secrets-during-the-flux-stage):

|File|Path on CCC Node 1|
|CCC certificate|/opt/ccc-installation/tls/ccc/ccc-wildcard.crt|
|CCC private key|/opt/ccc-installation/tls/ccc/ccc-wildcard.key|
|CCF certificate|/opt/ccc-installation/tls/ccf/ccf.ecscloud.iopscloud.cloudera.com.key|
|CCF private key|/opt/ccc-installation/tls/ccf/ccf.ecscloud.iopscloud.cloudera.com.pem|






