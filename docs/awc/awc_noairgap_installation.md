---
layout: default
title: Deploying Cloudera Anywhere Cloud on Platform9 in non-air-gapped environments
nav_order: 7
parent: Deployment
grand_parent: Anywhere Cloud
---

# Deploying Cloudera Anywhere Cloud on Platform9 in non-air-gapped environments
{: .no_toc }

- TOC
{:toc}

---

## 1. Prerequisites

- Continue from the completed [CCF installation](https://fxu1024.github.io/docs/awc/ccf_noairgap_installation/).

- Get the paywall registry credential for accessing the following images. Save as /opt/ccc-installation/creds/paywall.txt.

|Category|Item|Registry|
|Anywhere Cloud|Anywhere Cloud|container.repository.cloudera.com/awc/cloudera-helm/awc-core/anywhere-cloud:2.0.0-b.436|
|Anywhere Cloud|Data Services Marketplace|container.repository.cloudera.com/awc/cloudera/marketplace/catalog:latest|

- Create the [wildcard records](https://fxu1024.github.io/docs/awc/awc_installation/#14-create-awc-dns-records-manually) to covers all service hostnames.

## 2. Prepare Cloudera Cloud Factory for Anywhere Cloud

- Before installing the Anywhere Cloud Console, you need to perform the following configurations in the CCF UI.
1. Sign in to Cloudera Cloud Factory as a domain administrator.
2. Add a cloud credential for each cloud provider that Anywhere Cloud uses, such as Cloudera Cloud Core.
3. Add a DNS credential so that Cloudera Cloud Factory can create DNS records in a zone of your DNS provider.
4. Add registry credentials so Cloudera Cloud Factory can log in to a container registry that requires authentication, such as a private Docker registry. For a private-CA or air-gapped registry, you must also supply the registry certificate authority (CA) to Anywhere Cloud.
5. Create a certificate and trust profile by using your organization's certificate authority, or Let's Encrypt if your environment has internet access. Before you choose a profile, confirm that your DNS provider, issuer, and engine combination is supported.
6. Create a robot user and generate its API access key and secret key. Robot user credentials expire automatically after six months by default, so unused credentials stop working on their own.
7. Create a project for the Anywhere Cloud Console.
8. Bind the certificate and trust profile and the DNS credential that you created earlier to the project, enable the project, and record the project ID.
9. Create a Kubernetes cluster in the project. Ensure that it runs Kubernetes version 1.36.2 or higher, and size it according to the sizing requirements. Cloudera Cloud Factory applies a default Kubernetes profile when it installs the cluster. Create a custom Kubernetes profile only if you need non-default cluster options.
10. Locate your Cloudera Cloud Factory domain name under Domain Management or your Profile, and copy it.
11. Configure cluster access on your local machine by using kubectl.

### 2.1 Add a cloud credential in CCF

- Sign in to Cloudera Cloud Factory UI as a domain administrator.

- Prepare for registering `CLOUD CREDENTIALS`.
  
  ```bash
  source /opt/ccc-installation/ccf/ccf-lcm/openstack.rc
  printf 'Auth URL: %s\n' "${OS_AUTH_URL}"
  printf 'Application Credential ID: %s\n' "${OS_APPLICATION_CREDENTIAL_ID}"
  printf 'Application Credential Secret: %s\n' "${OS_APPLICATION_CREDENTIAL_SECRET}"
  ```

- Open cloud-credentials page:

| Field              | Value                    |
| ----- | ----- |
| Cloud Name         | `feng-ccc`                   |
| Organization       | `feng`               |
| Login Type         | **Use application credentials** |
| Application Credential ID  |`OS_APPLICATION_CREDENTIAL_ID` from the command above|
| Application Credential Secret| `OS_APPLICATION_CREDENTIAL_SECRET` from the command above|
| Url       | `OS_AUTH_URL` from the command above |
| Continent          | `us-no (North America)` |
| Project            | `cloudera`          |
| Region             | `RegionOne`         |
| Public Network     | `external-net`      |
| Load Balancer Provider| `Amphora`        |
| ADMIN CLOUD CREDENTIALS|**unchecked**  | 
| Shared Filesystem    | `cephfsnativetype`    |
| Availability Zone    | enable Zone: `nova`   |
| Volume Type     |leave disabled unless a specific Cinder volume type is required|
| Import Network  |leave disabled unless a specific Cinder volume type is required|
| Kubernetes Image|leave disabled unless a specific Cinder volume type is required|

![](../../assets/images/awc/ccf016.png)

![](../../assets/images/awc/ccf017.png)

![](../../assets/images/awc/ccf018.png)

- If you are unable to modify the Project, Region, or Public Network when adding cloud credentials via the CCF UI, please see [issue 3](https://fxu1024.github.io/docs/awc/ccf_installation/#issue-3-failed-to-verify-certificate-x509-certificate-signed-by-unknown-authority).


### 2.2 Add a DNS credential

- Log in to the FreeIPA Server and add FreeIPA Zone using the `ipa` command.

```bash
ssh centos@ip-10-129-80-140.iopscloud.cloudera.com
```

```bash  
ipa dnszone-add ecscloud.iopscloud.cloudera.com.
```

- Generate a key file for exclusive use by CCF.

```bash  
sudo install -d -o root -g named -m 750 /etc/named/ccf-keys

sudo sh -c 'umask 077; tsig-keygen -a hmac-sha256 ccf-dns-update \
  > /etc/named/ccf-keys/ccf-dns-update.key'
sudo chown root:named /etc/named/ccf-keys/ccf-dns-update.key
sudo chmod 640 /etc/named/ccf-keys/ccf-dns-update.key
sudo restorecon -Rv /etc/named/ccf-keys

sudo -u named test -r /etc/named/ccf-keys/ccf-dns-update.key \
  && echo "Key is readable"
```

- Configuring BIND to Load a TSIG Key.

```bash 
# Add the custom key to /etc/named/ipa-ext.conf
sudo cp -a /etc/named/ipa-ext.conf \
  /etc/named/ipa-ext.conf.bak
echo 'include "/etc/named/ccf-keys/ccf-dns-update.key";' \
  | sudo tee -a /etc/named/ipa-ext.conf

# Check configuration syntax and reload:
sudo named-checkconf && sudo rndc reconfig

# Check service logs:：
sudo journalctl -u named -u named-pkcs11 \
  --since "5 minutes ago" --no-pager
```

- Enable Dynamic Update and configure authorization.

```bash
# Retain existing Kerberos update policies while allowing CCF updates
ZONE="ecscloud.iopscloud.cloudera.com."
KEY_NAME="ccf-dns-update"
ipa dnszone-mod "$ZONE" \
  --dynamic-update=TRUE \
  --update-policy="grant TIGER.COM krb5-self * A; grant TIGER.COM krb5-self * AAAA; grant TIGER.COM krb5-self * SSHFP; grant ${KEY_NAME} subdomain ${ZONE} A AAAA CNAME TXT;"

ipa dnszone-show "$ZONE"
```

- Verify dynamic updates using nsupdate.

```bash
# Add a test record
sudo nsupdate -d -k /etc/named/ccf-keys/ccf-dns-update.key <<EOF
server 10.129.80.140
zone ${ZONE}
update add ccf-test.${ZONE} 60 A 192.0.2.100
send
EOF
# Query Test Records
dig @10.129.80.140 ccf-test.${ZONE} A +short
# Delete test records
sudo nsupdate -d -k /etc/named/ccf-keys/ccf-dns-update.key <<EOF
server 10.129.80.140
zone ${ZONE}
update delete ccf-test.${ZONE} A 192.0.2.100
send
EOF
```

- Open DNS Credentials page in CCF UI:

| Field | Value |
|---|---|
| **DNS Credentials Name** | `feng-cai`|
| **Domain** | `ecscloud.iopscloud.cloudera.com`|
| **Provider** | RFC2136 (BIND) |
| **Name Server** | `10.129.80.140:53` |
| **TSIG Key Name** | `ccf-dns-update` |
| **TSIG Secret** | Base64 Secret in the Key File |
| **TSIG Algorithm** | `hmac-sha256` |

![](../../assets/images/awc/ccf020.png)

### 2.3 Add registry credentials

- For non-airgapped clusters, you only need to configure the [Global Container Registry](https://fxu1024.github.io/docs/awc/ccf_noairgap_installation/#37-configure-the-global-container-registry).
  - **Global Container Registry: Where to pull from?** — Where should platform images be pulled from?
  - **Registry Credentials: How to authenticate?** — What credentials should be used to access the registry?
  - **Trusted Registries: How to establish trust?** — How should the registry's TLS certificates be trusted?
- Registry credentials are separate from trusted registries in an access profile. Trusted registries make clusters accept a registry that uses a self-signed certificate. Registry credentials supply the user name and password. A private registry that uses a self-signed certificate usually needs both.


### 2.4 Create a certificate and trust profile

- In the left navigation, click Profiles > Certificate & Trust Profiles.
- Click Add Certificate & Trust Profile. The Create Cert Trust Profile form opens.

| Field        | Value   |
| ----- | ----- |
| Organization |`feng` |
| Profile Name |`awc-lab-ca` |
| Issuer Mode  |**Customer-Provided CA** |
| CA Certificate |Contents of the `/opt/private-ca/ca.crt` file|
| CA Private Key |Contents of the `/opt/private-ca/ca.key` file|

![](../../assets/images/awc/ccf021.png)


### 2.5 Create a CCF robot user

- Navigate to the `Robot Users` page:

```text
https://app.ccf.ecscloud.iopscloud.cloudera.com/robot-users
```

- Add Robot User `feng` as follows:

| Field        | Value   |
| ----- | ----- |
| Name         | `feng` |
| Organization | `feng` |

![](../../assets/images/awc/ccf030.png)

- Select all scopes. Save access key and secret key to the credentials document.

![](../../assets/images/awc/ccf031.png)

### 2.6 Create the access profile

- Retrieve the installer SSH public key:

```text
ssh feng@ip-10-129-29-27.iopscloud.cloudera.com 'sudo cat /root/.ssh/id_ed25519.pub'
ssh-ed25519 xxxxx root@ip-10-129-29-27.iopscloud.cloudera.com
```

- Open the `Access Profiles` page. Add access profile `feng-awc`.

| Field              | Value                    |
| ----- | ----- |
| Organization       | `feng`                   |
| Name               | `feng-awc`               |
| HTTP Proxy         | Leave empty               |
| SSH User Name      | `feng`                   |
| SSH Public Key     | Output from command above |
| DNS Address 1      | `10.129.80.140`            |
| DNS Address 2      | `172.17.64.15`             |
| NTP Server         | Leave empty               |
| Allowed Hosts      | Leave empty               |
| Trusted Registries | Leave empty               |

- If the page displays the error: "PredicateValidator: Forbidden name occurred.", please see [issue 1](https://fxu1024.github.io/docs/awc/awc_installation/#issue-1-predicatevalidator-forbidden-name-occurred).

- Also update the **`default`** access profile with the same DNS addresses (keep
Name as `default`).

![](../../assets/images/awc/awc014.png)

### 2.7 Create the AWC project in CCF

- Navigate to the `Projects` page. Add project `feng-awc` as follows:

| Field              | Value                 |
| ----- | ----- |
| Name               | `feng-awc`           |
| Organization       | `feng`               |
| Cloud              | `CLOUDCORE : feng-ccc`|
| CIDR               | Leave empty           |
| K8s Version        | Leave empty           |
| Access Profile     | `feng-awc`            |
| Alerting Profile   | `default`             |
| Kubernetes Profile | `default`             |
| Certificate & Trust Profile| `awc-lab-ca`  |
| Enable Project Monitoring| Leave disabled  |
| Backup             |  Leave disabled       |
| Configure Project DNS |  Leave disabled    |
| Set Project Expireation Time| Leave disabled|
| Flavors            | `c04m08` and `c16m32` |
| Enable Autoscaler For This Project| Leave disabled|

![](../../assets/images/awc/ccf022.png)

### 2.8 Deploy project servers

- Navigate to project **`feng-awc`** → **Kubernetes Servers**.

![](../../assets/images/awc/ccf024.png)

- Add Kubernetes servers
  - **Bastion:** `bastion`, role Bastion, `c04m08`, disk `30`.
  - **Control plane:** `cp`, role Control Plane, `c16m32`, disk `100`, count `1`.
  - **Worker:** `node`, role Node, `c16m32`, disk `100`, count `1`.

![](../../assets/images/awc/ccf023.png)

- Click **Deploy** when all three servers show `Waiting`.

![](../../assets/images/awc/ccf025.png)

- The **Deploy** backend triggers a Tekton TaskRun `create-feng-awc-2-1-abcd`.

![](../../assets/images/awc/ccf026.png)

- Tekton TaskRun will handle the creation of infrastructure/Kubernetes.

![](../../assets/images/awc/ccf027.png)

- During the `kubernetes-install` phase, it is necessary to add `allowed_address_pairs` rules for the new router `feng-awc-2-1`.

- Verify the status of tekton pipelineruns and taskruns.

```bash
kubectl -n tekton get pipelineruns,taskruns | grep -i feng-awc
# pipelinerun.tekton.dev/create-feng-awc-2-1-jhhcg   True        Succeeded   14h         14h
# taskrun.tekton.dev/create-feng-awc-2-1-jhhcg-bootstrap                  True        Succeeded   14h         14h
# taskrun.tekton.dev/create-feng-awc-2-1-jhhcg-build-infra                True        Succeeded   14h         14h
# taskrun.tekton.dev/create-feng-awc-2-1-jhhcg-final-task                 True        Succeeded   14h         14h
# taskrun.tekton.dev/create-feng-awc-2-1-jhhcg-haproxy                    True        Succeeded   14h         14h
# taskrun.tekton.dev/create-feng-awc-2-1-jhhcg-kubernetes-install         True        Succeeded   14h         14h
# taskrun.tekton.dev/create-feng-awc-2-1-jhhcg-pull-bootstrap             True        Succeeded   14h         14h
# taskrun.tekton.dev/create-feng-awc-2-1-jhhcg-pull-kubevap               True        Succeeded   14h         14h
# taskrun.tekton.dev/create-feng-awc-2-1-jhhcg-pull-terraform-templates   True        Succeeded   14h         14h
# taskrun.tekton.dev/create-feng-awc-2-1-jhhcg-vault-sign                 True        Succeeded   14h         14h

kubectl get jobs,pods -A | grep -Ei 'feng-awc|app.*install'
# tekton             pod/create-feng-awc-2-1-jhhcg-bootstrap-pod                     0/2     Completed   0                14h
# tekton             pod/create-feng-awc-2-1-jhhcg-build-infra-pod                   0/2     Completed   0                14h
# tekton             pod/create-feng-awc-2-1-jhhcg-final-task-pod                    0/2     Completed   0                14h
# tekton             pod/create-feng-awc-2-1-jhhcg-haproxy-pod                       0/2     Completed   0                14h
# tekton             pod/create-feng-awc-2-1-jhhcg-kubernetes-install-pod            0/2     Completed   0                14h
# tekton             pod/create-feng-awc-2-1-jhhcg-pull-bootstrap-pod                0/1     Completed   0                14h
# tekton             pod/create-feng-awc-2-1-jhhcg-pull-kubevap-pod                  0/1     Completed   0                14h
# tekton             pod/create-feng-awc-2-1-jhhcg-pull-terraform-templates-pod      0/1     Completed   0                14h
# tekton             pod/create-feng-awc-2-1-jhhcg-vault-sign-pod                    0/2     Completed   0                14h
```

### 2.9 Permit the router’s MAC address during the `kubernetes-install` phase

- Get the router ID.

```bash
root@ip-10-129-29-27:~# /opt/ccc-installation/openstack-cli-admin router list|grep awc
+--------------------------------------+-------------+--------+-------+----------------------------------+-------------+------+
| ID                                   | Name        | Status | State | Project                          | Distributed | HA   |
+--------------------------------------+-------------+--------+-------+----------------------------------+-------------+------+
| 63aaeb59-6b7f-43a6-a3cb-4a7ee87ff6f4 | feng-awc-2-1| ACTIVE | UP    | f0b1da5f58ae4342895b86800ed88feb | False       | True |
+--------------------------------------+-------------+--------+-------+----------------------------------+-------------+------+
```

- Get the list of network agents.

```bash
root@ip-10-129-29-27:~# /opt/ccc-installation/openstack-cli-admin network agent list \
  --router 63aaeb59-6b7f-43a6-a3cb-4a7ee87ff6f4 \
  --long
+--------------------------------------+------------+----------------------------------------+-------------------+-------+-------+------------------+----------+
| ID                                   | Agent Type | Host                                   | Availability Zone | Alive | State | Binary           | HA State |
+--------------------------------------+------------+----------------------------------------+-------------------+-------+-------+------------------+----------+
| 455f006c-4f70-4c17-bdda-d15bebd189f6 | L3 agent   | ip-10-129-29-27.iopscloud.cloudera.com | nova              | :-)   | UP    | neutron-l3-agent | active   |
| ecb5c3bc-6875-4a14-8b1b-8874dbe4e205 | L3 agent   | ip-10-129-28-82.iopscloud.cloudera.com | nova              | :-)   | UP    | neutron-l3-agent | standby  |
| eeae3cdc-8b3c-4e67-af63-293bac0cea52 | L3 agent   | ip-10-129-29-61.iopscloud.cloudera.com | nova              | :-)   | UP    | neutron-l3-agent | standby  |
+--------------------------------------+------------+----------------------------------------+-------------------+-------+-------+------------------+----------+
```

- Locate the node with an HA State of "active," then log in to that node and execute the following commands.

```bash
root@ip-10-129-29-27:~# ip netns exec qrouter-63aaeb59-6b7f-43a6-a3cb-4a7ee87ff6f4 ip -br address
lo               UNKNOWN        127.0.0.1/8 ::1/128 
ha-eba722bc-e3@if525 UP             169.254.192.202/18 169.254.0.68/24 
qg-f32d6634-fd@if526 UP             10.129.81.64/22 10.129.83.173/32 fe80::f816:3eff:fed5:4aeb/64 
qr-98e911ef-55@if527 UP             192.168.101.1/24 fe80::f816:3eff:fe01:13b8/64 
root@ip-10-129-29-27:~# ip netns exec qrouter-63aaeb59-6b7f-43a6-a3cb-4a7ee87ff6f4 ip link show qg-f32d6634-fd@if526
Device "qg-f32d6634-fd@if526" does not exist.
root@ip-10-129-29-27:~# ip netns exec qrouter-63aaeb59-6b7f-43a6-a3cb-4a7ee87ff6f4 ip link show qg-f32d6634-fd
3: qg-f32d6634-fd@if526: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9000 qdisc noqueue state UP mode DEFAULT group default qlen 1000
    link/ether fa:16:3e:d5:4a:eb brd ff:ff:ff:ff:ff:ff link-netnsid 0
```

- Permit the router’s MAC address for the upstream ports.

```bash
while read -r name instance; do
  openstack port set $instance \
    --allowed-address ip-address=10.129.80.0/22,mac-address=fa:16:3e:d5:4a:eb
done <<'EOF'
feng-ccc1 61bdd732-03a9-47a5-87ad-7235ab900436
feng-ccc2 d973562b-8107-49b1-a09e-20f7bc059c53
feng-ccc3 49dc0fd5-a826-4b35-95f2-13b984ed2575
feng-ccc4 4591a558-aade-4c02-a10e-fc2314475ee4
feng-ccc5 6b15cad4-09ab-488d-a964-37b2c795df22
EOF
```

- Verify the allowed_address_pairs rules.

```bash
while read -r name instance; do
  openstack port show $instance -f yaml -c port_security_enabled -c allowed_address_pairs
done <<'EOF'
feng-ccc1 61bdd732-03a9-47a5-87ad-7235ab900436
feng-ccc2 d973562b-8107-49b1-a09e-20f7bc059c53
feng-ccc3 49dc0fd5-a826-4b35-95f2-13b984ed2575
feng-ccc4 4591a558-aade-4c02-a10e-fc2314475ee4
feng-ccc5 6b15cad4-09ab-488d-a964-37b2c795df22
EOF
```

### 2.10 Open the project terminal for kubectl access

- Verify project health
  - Project status **Healthy**, Kubernetes **Ready**, all servers **Ready**.

![](../../assets/images/awc/ccf028.png)

- **Kubeconfigs** tab → **Add Kubeconfig** (name `feng`, cluster-admin, all namespaces) → **Open Terminal**.

![](../../assets/images/awc/ccf029.png)

- **Open Terminal** will create a new pod in the namespace `taikun-apps`.

![](../../assets/images/awc/ccf032.png)

### 2.11 Connect to the cluster with a kubeconfig file

- **Kubeconfigs** tab → Click the More Options (three dots) icon next to the new kubeconfig file, and then select **Download**. Save the file locally as `~/.kube/awc.conf`.

- Verify the connection, run the following commands:

```bash
export KUBECONFIG=~/.kube/awc.conf

kubectl cluster-info
# Kubernetes control plane is running at https://10.129.83.173:6443
# CoreDNS is running at https://10.129.83.173:6443/api/v1/namespaces/kube-system/services/coredns:udp-53/proxy
# To further debug and diagnose cluster problems, use 'kubectl cluster-info dump'.

kubectl get nodes
# NAME                STATUS   ROLES           AGE     VERSION
# feng-awc-2-1-cp     Ready    control-plane   6d20h   v1.36.2
# feng-awc-2-1-node   Ready    <none>          6d20h   v1.36.2
```

## 3. Install Anywhere Cloud Console

The following are the installation steps:
1. Configure kubectl access to your Kubernetes cluster and create the required authentication, bootstrap, and container registry secrets to prepare your environment for the Anywhere Cloud Console deployment.
2. Import the Anywhere Cloud Console repository into your catalog to enable the application deployment.
3. Create an application catalog in Cloudera Cloud Factory to organize applications from your repositories and control which versions are available to your projects.
4. Add an application from the Explore Applications page to a catalog so that the projects bound to the catalog can install it.
5. Bind a project to an application catalog to enable application installations from that catalog.
6. Install the Anywhere Cloud Console application into your target project and namespace by using custom DNS and registry configurations.

### 3.1 Configuring kubectl access and Kubernetes secrets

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
  - Note: MARKETPLACE_REGISTRIES="container.repository.cloudera.com/awc/cloudera/marketplace" must not be written as "container.repository.cloudera.com/awc/cloudera/awc-marketplace", because the final access URL is hardcoded as "container.repository.cloudera.com/awc/cloudera/marketplace/catalog:latest".

```bash
kubectl delete secret -n awc-core awc-taikun-secrets

kubectl create secret -n awc-core generic awc-taikun-secrets \
  --from-literal=MARKETPLACE_REGISTRIES="container.repository.cloudera.com/awc/cloudera/marketplace" \
  --from-literal=MARKETPLACE_SYNC_INTERVAL="60" \
  --from-literal=TAIKUN_API_HOST="api.ccf.ecscloud.iopscloud.cloudera.com" \
  --from-literal=TAIKUN_PROJECT_ID="1" \
  --from-literal=TAIKUN_ACCESS_KEY="ccf_hN2TPwxTfpkNNjS-pt_m" \
  --from-literal=TAIKUN_SECRET_KEY="QhKsC8CwKv1//TgH2epYcv9SPAN+MR+xNz72jMNfTKc=" \
  --from-literal=TAIKUN_ACCOUNT_NAME="feng"
```

- Verify the access URL of MARKETPLACE_REGISTRIES.

```bash
curl -u "$AWC_OCI_USERNAME:$AWC_OCI_PASSWORD" \
  "https://container.repository.cloudera.com/v2/awc/cloudera/marketplace/catalog/tags/list"
# {"name": "awc/cloudera/marketplace/catalog", "tags": ["latest"]}%        
```

- Manually create secret `ldap-bootstrap-credentials`.

  ```bash
  kubectl delete secret -n awc-core ldap-bootstrap-credentials

  kubectl create secret -n awc-core generic ldap-bootstrap-credentials \
    --from-literal=username=admin \
    --from-literal=password=Cloudera#123
  ```

### 3.2 Import Anywhere Cloud Console repository

- Navigate to the `Application` page.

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
| OCI Repository URL | `oci://container.repository.cloudera.com/awc/cloudera-helm/awc-core/anywhere-cloud` |
| Credentials        | Username and password from `/opt/ccc-installation/creds/paywall.txt` above      |

![](../../assets/images/awc/ccf033.png)

### 3.3 Create the AWC catalog

- Catalog name **`awc`**, organization **`feng`**.

![](../../assets/images/awc/ccf034.png)


### 3.4 Add an application to a catalog

- Click Applications > Explore Applications. On the All Applications tab, locate the Anywhere Cloud Console application `anywhere-cloud`, and click the add (+) icon on its card.
The Select catalog page opens.

![](../../assets/images/awc/ccf035.png)

- On the Select catalog page, click the add (+) icon on the catalog that you want to add the application to. The catalog application page opens. Click the Add to the catalog button.

![](../../assets/images/awc/ccf036.png)

### 3.5 Bind projects to a catalog

- Open the catalog that you created earlier, and select the Bound Projects tab. 

![](../../assets/images/awc/ccf037.png)

- Click the Add Project button. Bind project **`feng-awc`** to catalog **`awc`**.

![](../../assets/images/awc/ccf038.png)

![](../../assets/images/awc/ccf039.png)

### 3.6 Install Anywhere Cloud Console

- Open project `feng-awc` in Cloudera Cloud Factory and go to Applications. Select the Anywhere Cloud Console application that you want to install, and click Install.

![](../../assets/images/awc/ccf040.png)

- In Application Instance Name, enter a name `feng-awc`.
  - Select `awc-core` in the Namespace field.
  - Enable Extra Values.
  - Enable the Pull Secret toggle, and in Pull Secret Name enter `awc-console-registry-creds`. Click Continue. 

![](../../assets/images/awc/ccf041.png)

- On the Add Parameters step, click Continue. The No parameters available to add message is expected and does not indicate an error. The Anywhere Cloud Console chart exposes its settings through Extra Values rather than parameters.

![](../../assets/images/awc/ccf042.png)

- On the Extra Values tab, paste the DNS configuration in YAML format, replacing the placeholders with your environment values.

```cosole
apiServerIp: "{{taikun_ingress}}"

dns:
  baseDomain: "ecscloud.iopscloud.cloudera.com"
  consoleDomain: "awc.ecscloud.iopscloud.cloudera.com"   # must end with baseDomain

global:
  registryCredsSecret: "awc-console-registry-creds"   # must match the Pull Secret Name
  registries:
    default: container.repository.cloudera.com/awc
    internal: container.repository.cloudera.com/awc

marketplace:
  prereleaseLimit: 20

preInstallCheckSingleConsole:
  enabled: false
```

![](../../assets/images/awc/ccf043.png)

- Click Check extra values to validate the YAML.

![](../../assets/images/awc/ccf044.png)

- Set the Timeout value to `40` minutes.

![](../../assets/images/awc/ccf045.png)

- Click **Run Installation**.

![](../../assets/images/awc/ccf046.png)


- The installation interface is somewhat unresponsive, so you may need to check the progress using the following command:

```bash
helm -n awc-core status feng-awc
```

- Two modifications are required for the **AWC cluster**. 

#### 3.6.1 Add dedicated forwarding for CCF domain names to NodeLocal DNS

- This command preserves the existing Corefile; if a server block with the same name already exists, it will not be added again, nor will the existing block be modified.

```bash
export KUBECONFIG=~/.kube/awc.conf

kubectl -n kube-system get configmap nodelocaldns -o json |
  python3 -c '
import sys, json

data = json.load(sys.stdin)
corefile = data["data"]["Corefile"]

zone = "ccf.ecscloud.iopscloud.cloudera.com:53"

block = zone + """ {
    errors
    cache 30
    reload
    loop
    bind 169.254.25.10
    forward . 10.129.80.140
}
"""

updated = corefile if zone in corefile else block + corefile
print(json.dumps({"data": {"Corefile": updated}}))
' |
  kubectl -n kube-system patch configmap nodelocaldns \
    --type merge --patch-file /dev/stdin
```

- View results:

```bash
kubectl -n kube-system get configmap nodelocaldns \
  -o jsonpath='{.data.Corefile}'
```

#### 3.6.2 Configure a CA Bundle for the `awc-console` HelmRelease

- This command preserves other entries in the existing `backend.env`, `backend.volumes`, and `backend.volumeMounts`, replacing only those with the same names:

```bash
kubectl -n awc-core get helmrelease awc-console -o json |
  jq '
    .spec.values.backend as $b |
    {
      spec: {
        values: {
          backend: {
            env: (
              (($b.env // [])
                | map(select(.name != "SSL_CERT_FILE")))
              + [{
                  name: "SSL_CERT_FILE",
                  value: "/etc/ccf-trust/ca.crt"
                }]
            ),
            volumes: (
              (($b.volumes // [])
                | map(select(.name != "ccf-trust-bundle")))
              + [{
                  name: "ccf-trust-bundle",
                  configMap: {name: "ccf-trust-bundle"}
                }]
            ),
            volumeMounts: (
              (($b.volumeMounts // [])
                | map(select(.name != "ccf-trust-bundle")))
              + [{
                  name: "ccf-trust-bundle",
                  mountPath: "/etc/ccf-trust",
                  readOnly: true
                }]
            )
          }
        }
      }
    }
  ' |
  kubectl -n awc-core patch helmrelease awc-console \
    --type merge --patch-file /dev/stdin
```

- You can request a reconciliation by adding the `requestedAt` annotation from Flux:

```bash
kubectl -n awc-core annotate helmrelease awc-console \
  --overwrite \
  "reconcile.fluxcd.io/requestedAt=$(date +%s)"

# Then, observe the status and detailed events:
kubectl -n awc-core get helmrelease awc-console -w
```

- Open another terminal to check:

```bash
kubectl -n awc-core describe helmrelease awc-console

kubectl -n awc-core get pods -o wide

kubectl -n awc-core get events \
  --sort-by=.lastTimestamp | tail -40
```

- Verify the Cloudera Anywhere Cloud installation.

```bash
kubectl get hr -n awc-core
# NAME                        AGE   READY   STATUS
# abs-operator                31m   True    Helm install succeeded for release abs/abs-abs-operator.v1 with chart abs-operator@2.0.0-b.436
# ace-hub                     31m   True    Helm install succeeded for release ace-hub-system/ace-hub-system-ace-hub.v1 with chart ace-hub@2.0.0-b.436
# auth-config-operator        31m   True    Helm install succeeded for release auth-config-operator-system/auth-config-operator-system-auth-config-operator.v1 with chart # auth-config-operator@2.0.0-b.436
# awc-abs                     31m   True    Helm install succeeded for release abs/abs-awc-abs.v1 with chart abs@2.0.0-b.436
# awc-abs-db                  31m   True    Helm install succeeded for release cnpg-system/cnpg-system-awc-abs-db.v1 with chart awc-dbs@2.0.0-b.436
# awc-auth                    31m   True    Helm install succeeded for release awc-core/awc-auth.v1 with chart awc-auth@2.0.0-b.436
# awc-auth-config             31m   True    Helm install succeeded for release awc-core/awc-auth-config.v1 with chart awc-auth-config@2.0.0-b.436
# awc-console                 31m   True    Helm install succeeded for release awc-core/awc-console.v1 with chart awc-console@2.0.0-b.436
# awc-dbs                     31m   True    Helm install succeeded for release cnpg-system/cnpg-system-awc-dbs.v1 with chart awc-dbs@2.0.0-b.436
# awc-istio-ca                31m   True    Helm install succeeded for release awc-core/awc-istio-ca.v1 with chart awc-istio-ca@2.0.0-b.436
# awc-istio-cacerts           31m   True    Helm install succeeded for release istio-system/istio-system-awc-istio-cacerts.v1 with chart awc-istio-cacerts@2.0.0-b.436
# awc-mcp                     31m   True    Helm install succeeded for release awc-core/awc-mcp.v1 with chart awc-mcp@2.0.0-b.436
# cnpg                        31m   True    Helm install succeeded for release cnpg-system/cnpg-system-cnpg.v1 with chart cloudnative-pg@0.29.0
# cnpg-mesh                   31m   True    Helm install succeeded for release cnpg-system/cnpg-system-cnpg-mesh.v1 with chart cnpg-mesh@2.0.0-b.436
# cnpg-mesh-exceptions        31m   True    Helm install succeeded for release cnpg-system/cnpg-system-cnpg-mesh-exceptions.v1 with chart cnpg-mesh-exceptions@2.0.0-b.436
# diagnostics                 31m   True    Helm install succeeded for release awc-core/diagnostics.v1 with chart diagnostics@2.0.0-b.436
# flint-passthrough           31m   True    Helm install succeeded for release awc-core/flint-passthrough.v1 with chart flint-passthrough@0.5.14
# flint-s3-csi                31m   True    Helm install succeeded for release flint-s3-system/flint-s3-system-flint-s3-csi.v1 with chart flint-s3-csi@0.5.12
# istio-base                  31m   True    Helm install succeeded for release istio-system/istio-system-istio-base.v1 with chart base@1.32.0-fips
# istio-cni                   31m   True    Helm install succeeded for release istio-system/istio-system-istio-cni.v1 with chart cni@1.32.0-fips
# istiod                      31m   True    Helm install succeeded for release istio-system/istio-system-istiod.v1 with chart istiod@1.32.0-fips
# knox                        31m   True    Helm install succeeded for release knox/knox.v1 with chart knox@2.0.0-b1390
# knox-networking             31m   True    Helm install succeeded for release knox/knox-knox-networking.v1 with chart knox-networking@2.0.0-b.436
# kyverno-topology-policies   31m   True    Helm install succeeded for release awc-core/kyverno-topology-policies.v1 with chart kyverno-topology-policies@2.0.0-b.436
# observability-operator      31m   True    Helm install succeeded for release observability/observability-observability-operator.v1 with chart observability-operator@1.9.0-b50
# projector                   31m   True    Helm install succeeded for release projector-system/projector-system-projector.v1 with chart projector@0.1.0-b11
# proxinator                  31m   True    Helm install succeeded for release abs/abs-proxinator.v1 with chart proxinator@2.0.0-b.436
# pull-secret-webhook         31m   True    Helm install succeeded for release awc-core/pull-secret-webhook.v1 with chart pull-secret-webhook@2.0.0-b.436
# reflector                   31m   True    Helm install succeeded for release awc-core/reflector.v1 with chart reflector@10.0.22
# secret-service              31m   True    Helm install succeeded for release secret-service/secret-service-secret-service.v1 with chart secret-service@2.0.0-b.436
# simple-registry             31m   True    Helm install succeeded for release awc-core/simple-registry.v1 with chart simple-registry@2.0.0-b.436
# ztunnel                     31m   True    Helm install succeeded for release istio-system/istio-system-ztunnel.v1 with chart ztunnel@1.32.0-fips
```

### 3.7 Create AWC DNS records manually

- From the CCF project terminal:

```bash
GATEWAY_LB_IP="$(kubectl get svc -n istio-ingress default-awc-istio \
  -o jsonpath='{.status.loadBalancer.ingress[0].ip}')"
echo "${GATEWAY_LB_IP}"
# Expected result
# 10.129.80.135
```

- Log in to the FreeIPA Server and add A records using the `ipa` command.
  
```bash
ssh centos@ip-10-129-80-140.iopscloud.cloudera.com
```

```bash  
ipa dnszone-add awc.ecscloud.iopscloud.cloudera.com.
ipa dnsrecord-add awc.ecscloud.iopscloud.cloudera.com. '*' --a-rec=10.129.80.135
ipa dnszone-add app.awc.ecscloud.iopscloud.cloudera.com.
ipa dnsrecord-add app.awc.ecscloud.iopscloud.cloudera.com. '*' --a-rec=10.129.80.135
ipa dnszone-add ecscloud.iopscloud.cloudera.com.
```

- Validate:

```bash
dig +short *.app.awc.ecscloud.iopscloud.cloudera.com A
# Expected result
# 10.129.80.135
```


### 3.8 Log in to the AWC console

- log in using the initial username "admin" and the password "awc-admin-password".

```text
https://console.awc.ecscloud.iopscloud.cloudera.com
```

- Configure the LDAP authentication.

|Field | Value |
| ----- | ----- |
|Name|    feng-awc|
|LDAP URL|ldaps://ip-10-129-80-140.iopscloud.cloudera.com:636|
|LDAP Bind DN|uid=admin,cn=users,cn=accounts,dc=tiger,dc=com|
|LDAP User Search Base|cn=users,cn=accounts,dc=tiger,dc=com|
|LDAP User Search Filter|(uid={0})|
|LDAP Group Search Base|cn=groups,cn=accounts,dc=tiger,dc=com|

![](../../assets/images/awc/ccf047.png)

![](../../assets/images/awc/ccf048.png)

- Log out and log back in using LDAP user.

- Confirm that the latest marketplace page is visible.

![](../../assets/images/awc/ccf049.png)


## Troubleshooting Reference

### issue 1. PredicateValidator: Forbidden name occurred

- Errors
  - When creating an Access Profile, the page displays the error: "PredicateValidator: Forbidden name occurred."

  ```bash
  export KUBECONFIG=/opt/ccc-installation/ccf/ccf-lcm/.kubernetes-install/kubeconfig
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


  root@ip-10-129-29-27:~# kubectl -n taikun exec deployment/taikun-api -- curl -v --connect-timeout 5   https://container.repository.cloudera.com/v2/
  
  root@ip-10-129-80-144:~# kubectl -n taikun exec deployment/taikun-api -- \
    dig @172.17.64.15 container.repository.cloudera.com. 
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
