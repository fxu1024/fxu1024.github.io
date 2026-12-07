---
layout: default
title: Deploying Anywhere Cloud on Platform9
nav_order: 4
parent: Deployment
grand_parent: Anywhere Cloud
---

# Deploying Anywhere Cloud on Platform9
{: .no_toc }

- TOC
{:toc}

---

## 1. Prerequisites

- Continue from the completed [CCF installation](https://fxu1024.github.io/docs/awc/ccf_installation/).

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

- Create the [wildcard records](https://fxu1024.github.io/docs/awc/awc_installation/#14-create-awc-dns-records-manually) to covers all service hostnames.

## 2. Create the access profile

- After logging in CCF UI, open the `Access Profiles` page:

  ```text
  https://app-latest.ccf.ecscloud.iopscloud.cloudera.com/access-profiles
  ```

- Retrieve the installer SSH public key:

  ```text
  ssh ubuntu@ip-10-129-80-144.iopscloud.cloudera.com 'sudo cat /root/.ssh/id_ed25519.pub'
  ssh-ed25519 xxxxx root@ip-10-129-80-144.iopscloud.cloudera.com
  ```
- Add access profile `feng-awc`.

| Field              | Value                    |
| ----- | ----- |
| Organization       | `feng`                   |
| Name               | `feng-awc`               |
| HTTP Proxy         | Leave empty               |
| SSH User Name      | `ubuntu`                   |
| SSH Public Key     | Output from command above |
| DNS Address 1      | `10.129.80.140`            |
| DNS Address 2      | `172.17.64.15`             |
| NTP Server         | Leave empty               |
| Allowed Hosts      | Leave empty               |
| Trusted Registries | Leave empty               |

- If the page displays the error: "PredicateValidator: Forbidden name occurred.", please see [issue 1](https://fxu1024.github.io/docs/awc/awc_installation/#issue-1-predicatevalidator-forbidden-name-occurred).

- Also update the **`default`** access profile with the same DNS addresses (keep
Name as `default`).

![](../../assets/images/awc/awc001.png)

## 3. Import the AWC private OCI repository

- Navigate to the `Access Profiles` page:

  ```text
  https://app-latest.ccf.ecscloud.iopscloud.cloudera.com/apps/repositories/private-repos
  ```

- Retrieve the Registry Credential:

  ```bash
  PAYWALL_CREDS=/opt/ccc-installation/creds/paywall.txt
  REGISTRY_USERNAME="$(sed -n '1p' "${PAYWALL_CREDS}")"
  REGISTRY_PASSWORD="$(sed -n '2p' "${PAYWALL_CREDS}")"
  echo "username: ${REGISTRY_USERNAME}"
  ```
- Import Repository `awc` as follows:

| Name               | `awc`                                                                           |
| ----- | ----- |
| OCI Repository URL | `oci://container.repository.cloudera.com/cloudera-helm/awc-core/anywhere-cloud` |
| Credentials        | Username and password from `/opt/ccc-installation/creds/paywall.txt` above      |

![](../../assets/images/awc/awc002.png)

## 4. Create the AWC project in CCF

- Navigate to the `Projects` page:

  ```text
  https://app-latest.ccf.ecscloud.iopscloud.cloudera.com/projects
  ```
- Add project `feng-awc` as follows:

| Field              | Value                 |
| ----- | ----- |
| Name               | `feng-awc`           |
| Organization       | `feng`               |
| Cloud              | `OPENSTACK : feng`   |
| K8s Version        | `v1.34.3`             |
| Access Profile     | `feng-awc`           |
| Alerting Profile   | `default`             |
| Kubernetes Profile | `default`             |
| Flavors            | `c04m08` and `c16m32` |

![](../../assets/images/awc/awc003.png)

## 5. Deploy project servers

- Navigate to project **`feng-awc`** → **Kubernetes Servers**.

- Add Kubernetes servers
  - **Bastion:** `bastion`, role Bastion, `c04m08`, disk `30`.
  - **Control plane:** `cp`, role Control Plane, `c16m32`, disk `100`, count `1`.
  - **Worker:** `node`, role Node, `c16m32`, disk `100`, count `1`.
  - Click **Deploy** when all three servers show `Waiting`.

- Verify project health
  - Project status **Healthy**, Kubernetes **Ready**, all servers **Ready**.

![](../../assets/images/awc/awc004.png)

## 6. Open the project terminal for kubectl access

- **Kubeconfigs** tab → **Add Kubeconfig** (name `feng`, cluster-admin, all namespaces) → **Open Terminal**.

![](../../assets/images/awc/awc005.png)

## 7. Create a CCF robot user

- Navigate to the `Robot Users` page:

  ```text
  https://app-latest.ccf.ecscloud.iopscloud.cloudera.com/robot-users
  ```
- Add Robot User `feng` as follows:

| Field        | Value   |
| ----- | ----- |
| Name         | `feng` |
| Organization | `feng` |

![](../../assets/images/awc/awc006.png)

- Select all scopes. Save access key and secret key to the credentials document.

## 8. Prepare the AWC core namespace and Taikun secret

- Manually create AWC core namespace.

  ```bash
  kubectl create namespace awc-core
  ```

- Fill in values from the CCF UI and the credentials document:

| Secret key | Source |
| ----- | ----- |
| `TAIKUN_PROJECT_ID` | Project ID for **`feng-awc`** in the CCF UI |
| `TAIKUN_ACCESS_KEY` | Robot user **`feng`** — credentials document |
| `TAIKUN_SECRET_KEY` | Robot user **`feng`** — credentials document |

- Manually create secret `awc-taikun-secrets`.

  ```bash
  kubectl delete secret -n awc-core awc-taikun-secrets
  
  kubectl create secret -n awc-core generic awc-taikun-secrets \
    --from-literal=MARKETPLACE_REGISTRIES="container.repository.cloudera.com/cloudera/awc/marketplace" \
    --from-literal=MARKETPLACE_SYNC_INTERVAL="60" \
    --from-literal=TAIKUN_API_HOST="api-latest.ccf.ecscloud.iopscloud.cloudera.com" \
    --from-literal=TAIKUN_PROJECT_ID="1" \
    --from-literal=TAIKUN_ACCESS_KEY="ccf_G63tfT2LcKQ5rMehvajP" \
    --from-literal=TAIKUN_SECRET_KEY="8SVX3/aGY/5R8xyYBCDiCQODERejG9ZfTKFOwyGqOk4=" \
    --from-literal=TAIKUN_ACCOUNT_NAME="feng"
  ```

- Manually create secret `ldap-bootstrap-credentials`.

  ```bash
  kubectl create secret -n awc-core generic ldap-bootstrap-credentials \
    --from-literal=username=admin \
    --from-literal=password=awc-admin-password
  ```

## 9. Create the AWC catalog

- Catalog name **`awc`**, organization **`feng`**.

![](../../assets/images/awc/awc007.png)


## 10. Bind catalog to project

- Bind catalog **`awc`** to project **`feng-awc`**.

![](../../assets/images/awc/awc008.png)


## 11. Add anywhere-cloud to the catalog

- Select **`anywhere-cloud`**, version **`1.0.0-b24`**.

![](../../assets/images/awc/awc009.png)

## 12. Configure catalog application parameters

- Navigate to the `awc/anywhere-cloud` page and add parameters as follows:

| Parameter | Value |
| ----- | ----- |
| `dns.baseDomain` | `ecscloud.iopscloud.cloudera.com` |
| `dns.clusterDomain` | `awc.ecscloud.iopscloud.cloudera.com` |
| `preInstallCheckSingleConsole.enabled` | `true` |
| `externalDns.enabled` | `false` | 

![](../../assets/images/awc/awc010.png)

## 13. Install anywhere-cloud

- Click `install` and input as follows:

| Field | Value |
| ----- | ----- |
| Application Instance Name | `feng-awc` |
| Target Project | `feng-awc` |
| Namespace | `awc-core` |
| Pull Secret | `awc-console-registry-creds` |
| Installation timeout | `40` minutes |

![](../../assets/images/awc/awc011.png)

- After install, continue to [17](#17-create-awc-dns-records-manually).

## 14. Create AWC DNS records manually

- From the CCF project terminal:

  ```bash
  GATEWAY_LB_IP="$(kubectl get svc -n istio-ingress default-awc-istio \
    -o jsonpath='{.status.loadBalancer.ingress[0].ip}')"
  echo "${GATEWAY_LB_IP}"
  ```

  ```text
  10.129.31.170
  ```

- Log in to the FreeIPA Server and add A records using the `ipa` command.
  
  ```bash
  ssh centos@ip-10-129-80-140.iopscloud.cloudera.com
  ```
  
  ```bash  
  ipa dnszone-add awc.ecscloud.iopscloud.cloudera.com.
  ipa dnsrecord-add awc.ecscloud.iopscloud.cloudera.com. '*' --a-rec=10.129.31.170
  ipa dnszone-add app.awc.ecscloud.iopscloud.cloudera.com.
  ipa dnsrecord-add app.awc.ecscloud.iopscloud.cloudera.com. '*' --a-rec=10.129.31.170
  ```

- Validate:

  ```bash
  dig +short *.app.awc.ecscloud.iopscloud.cloudera.com A
  ```

  ```text
  10.129.31.170
  ```

## 15. Log in to the AWC console

- log in using the initial username "admin" and the password "awc-admin-password".

  ```text
  https://console.awc.ecscloud.iopscloud.cloudera.com
  ```

![](../../assets/images/awc/awc012.png)

- If the AWC console fails to open, please see [issue 2](https://fxu1024.github.io/docs/awc/awc_installation/#issue-2-httpsconsoleawcecscloudiopscloudclouderacom-cannot-be-opened).

- Configure the LDAP authentication.

|Field | Value |
| ----- | ----- |
|Name|    feng-awc|
|LDAP URL|ldaps://ip-10-129-80-140.iopscloud.cloudera.com:636|
|LDAP Bind DN|uid=admin,cn=users,cn=accounts,dc=tiger,dc=com|
|LDAP User Search Base|cn=users,cn=accounts,dc=tiger,dc=com|
|LDAP User Search Filter|(uid={0})|
|LDAP Group Search Base|cn=groups,cn=accounts,dc=tiger,dc=com|
|LDAP Group Search Filter|(member={0})|

![](../../assets/images/awc/awc013.png)

- Log out and log back in using LDAP user.


## Troubleshooting Reference

### issue 1. PredicateValidator: Forbidden name occurred

- Errors
  - When creating an Access Profile, the page displays the error: "PredicateValidator: Forbidden name occurred."

  ```bash
  export KUBECONFIG=/opt/ccc-installation/ccf/ccf-kubeconfig.yaml
  kubectl logs -n tekton create-feng-awc-1-1-8pnrv-pull-kubevap-pod -c step-oras-pull
  ```

  ```text  
  + cp /oci-credentials/.dockerconfigjson /tmp/config.json
  + oras pull container.repository.cloudera.com/cloudera/taikun/taikun-kubevap:1.0.0-b6 --registry-config /tmp/config.json --output /workspace/output
  Error: failed to resolve 1.0.0-b6: Get "https://container.repository.cloudera.com/v2/cloudera/taikun/taikun-kubevap/manifests/1.0.0-b6": dial tcp: lookup   container.repository.cloudera.com on 10.233.0.10:53: server misbehaving
  ```

- Root Cause
  - Currently, CoreDNS has dedicated forwarding rules for internal CCC and CCF domain names, while all other domains are handled using `forward . /etc/resolv.conf`.

  ```text  
  root@ip-10-129-80-144:~# kubectl -n kube-system get svc coredns
  NAME      TYPE        CLUSTER-IP    EXTERNAL-IP   PORT(S)         AGE
  coredns   ClusterIP   10.233.0.10   <none>        53/UDP,53/TCP   6d16h
  
  root@ip-10-129-80-144:~# kubectl -n taikun exec deployment/openstack-web-client -- \
    nslookup container.repository.cloudera.com. 172.17.64.15
  Server:   172.17.64.15
  Address:  172.17.64.15:53
  
  Non-authoritative answer:
  container.repository.cloudera.com canonical name = d-izotme8wu0.execute-api.us-west-2.amazonaws.com
  Name: d-izotme8wu0.execute-api.us-west-2.amazonaws.com
  Address: 16.146.229.189
  Name: d-izotme8wu0.execute-api.us-west-2.amazonaws.com
  Address: 44.255.229.88
  Name: d-izotme8wu0.execute-api.us-west-2.amazonaws.com
  Address: 32.186.2.72
  
  Non-authoritative answer:
  container.repository.cloudera.com canonical name = d-izotme8wu0.execute-api.us-west-2.amazonaws.com
  
  root@ip-10-129-80-144:~# kubectl -n taikun exec deployment/openstack-web-client -- \
    nslookup container.repository.cloudera.com. 10.233.0.10
  Server:   10.233.0.10
  Address:  10.233.0.10:53
  
  ** server can't find container.repository.cloudera.com.: REFUSED
  
  Non-authoritative answer:
  container.repository.cloudera.com canonical name = d-izotme8wu0.execute-api.us-west-2.amazonaws.com
  Name: d-izotme8wu0.execute-api.us-west-2.amazonaws.com
  Address: 16.146.229.189
  Name: d-izotme8wu0.execute-api.us-west-2.amazonaws.com
  Address: 32.186.2.72
  Name: d-izotme8wu0.execute-api.us-west-2.amazonaws.com
  Address: 44.255.229.88
  
  command terminated with exit code 1
  ```

- Solution
  - Add a separate server block, placed before the `.:53` block.

  ```bash
  kubectl -n kube-system get configmap coredns -o json |
    jq '{
      data: {
        Corefile: (
          "container.repository.cloudera.com:53 {\n" +
          "    errors\n" +
          "    cache 30\n" +
          "    forward . 172.17.64.15 172.18.64.15\n" +
          "}\n" +
          .data.Corefile
        )
      }
    }' |
  kubectl -n kube-system patch configmap coredns \
    --type merge --patch-file /dev/stdin
  ```

  - Verify:

  ```bash
  kubectl -n kube-system logs deployment/coredns --since=5m --tail=100
  
  kubectl -n taikun exec deployment/openstack-web-client -- \
    nslookup container.repository.cloudera.com. 10.233.0.10
  ```

### issue 2. https://console.awc.ecscloud.iopscloud.cloudera.com/ cannot be opened

- Errors
  - https://console.awc.ecscloud.iopscloud.cloudera.com/ cannot be opened.
  - `console.awc.ecscloud.iopscloud.cloudera.com` resolves to **`10.129.31.170`**.
  - This floating IP is bound to the private VIP (**`192.168.101.214`**) of the Istio load balancer.
  - Accessing the private VIP directly from an AWC worker node—using the console domain name as the Host/SNI—results in an **HTTP 302** response, redirecting to the Knox login page. This indicates that the path from the private VIP to the application is currently functional; note that the `-k` flag was used for this test, meaning **certificate trust was not verified**.
  - Attempts to access `10.129.31.170:443` from the `.144` host result in a timeout.  

- Root Cause
  - The new floating IP has not yet been confirmed as added to the `allowed-address pairs` of the upstream cloud port.

  ```text
  root@ip-10-129-80-146:~# ip netns exec qrouter-ba7938d8-cdd1-482c-9f22-b6c21972be57 \
    ip -br address
  qg-e8e57845-a0@if119 UP             10.129.31.186/22 10.129.30.149/32 10.129.31.170/32 fe80::f816:3eff:fe0e:ac37/64 
  ......

  root@ip-10-129-80-146:~# ip netns exec qrouter-ba7938d8-cdd1-482c-9f22-b6c21972be57 \
      ip link show qg-e8e57845-a0
  3: qg-e8e57845-a0@if119: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9000 qdisc noqueue state UP mode DEFAULT group default qlen 1000
      link/ether fa:16:3e:0e:ac:37 brd ff:ff:ff:ff:ff:ff link-netnsid 0
  ```

- Solution
  - Permit the router's MAC address.

  ```bash  
  # Port feng-ccc1
  openstack port set 0e680f62-5fcc-4a15-8ecb-d400b90533bc \
    --allowed-address ip-address=10.129.31.186,mac-address=fa:16:3e:0e:ac:37 \
    --allowed-address ip-address=10.129.30.149,mac-address=fa:16:3e:0e:ac:37 \
    --allowed-address ip-address=10.129.31.170,mac-address=fa:16:3e:0e:ac:37
  
  # Port feng-ccc2
  openstack port set d733a6bb-1dcf-4ddc-add7-b57a1bb155ac \
    --allowed-address ip-address=10.129.31.186,mac-address=fa:16:3e:0e:ac:37 \
    --allowed-address ip-address=10.129.30.149,mac-address=fa:16:3e:0e:ac:37 \
    --allowed-address ip-address=10.129.31.170,mac-address=fa:16:3e:0e:ac:37

  # Port feng-ccc3
  openstack port set 49525635-6b38-4e73-9a17-7a7748e98ff6 \
    --allowed-address ip-address=10.129.31.186,mac-address=fa:16:3e:0e:ac:37 \
    --allowed-address ip-address=10.129.30.149,mac-address=fa:16:3e:0e:ac:37 \
    --allowed-address ip-address=10.129.31.170,mac-address=fa:16:3e:0e:ac:37
  ```
