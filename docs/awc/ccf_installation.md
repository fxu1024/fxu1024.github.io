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
|Cloudera Cloud Core|ccc-lcm|container.repository.cloudera.com/ccc-lcm/ccc-lcm:1.1.0-b50|
|Cloudera Service for Kubernetes|openstack-cloud-controller-manager|container.repository.cloudera.com/cloudera-thirdparty-helm/openstack-cloud-controller-manager:2.34.0|
|Cloudera Service for Kubernetes|cinder-csi-plugin|container.repository.cloudera.com/cloudera-thirdparty-helm/openstack-cinder-csi:2.34.0|
|Cloudera Service for Kubernetes|kubelet-csr-approver|container.repository.cloudera.com/cloudera-thirdparty-helm/kubelet-csr-approver:1.2.14|
|Cloudera Service for Kubernetes|metrics-server|container.repository.cloudera.com/cloudera-thirdparty-helm/metrics-server:3.13.0|
|Cloudera Service for Kubernetes|csk-install|container.repository.cloudera.com/cloudera/taikun-csk-cluster-manager:1.0.0-b4|
|Cloudera Cloud Factory|flux|container.repository.cloudera.com/cloudera/taikun/flux-latest:1.0.0-b23|
|Cloudera Cloud Factory|ccf-install|container.repository.cloudera.com/cloudera/ccf-install:1.0.0-b6|
|Anywhere Cloud|anywhere-cloud|container.repository.cloudera.com/cloudera-helm/awc-core/anywhere-cloud:1.0.0-b24|
|Anywhere Cloud|Data Services Marketplace|container.repository.cloudera.com/cloudera/awc/marketplace:latest|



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






