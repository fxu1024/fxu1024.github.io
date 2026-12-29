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

- Create the [wildcard records](https://fxu1024.github.io/docs/awc/awc_noairgap_installation/#37-create-awc-dns-records-manually) to cover AWC service.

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

- Tekton task `create-feng-awc-2-1-jhhcg-bootstrap` got stuck at stage `bootstrap`. it is necessary to add `allowed_address_pairs` rules for the new router `feng-awc-2-1`.

```console
PLAY [Host connection check] ***************************************************

TASK [Wait for SSH to be available] ********************************************
Terminated                 timeout 5m ansible-playbook -b -i ../bastion_hosts.yml -i ../hosts.yml -u ubuntu wait-for-servers.yml $LIMIT_HOSTS     
```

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

### 2.9 Permit the router’s MAC address during the `bootstrap` phase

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

- The AWC installation consists of the following steps:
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
  - Note: MARKETPLACE_REGISTRIES cannot be assigned the value `container.repository.cloudera.com/awc/cloudera/awc-marketplace`, because the final access URL is hardcoded as `container.repository.cloudera.com/awc/cloudera/marketplace/catalog:latest`.

```bash
kubectl delete secret -n awc-core awc-taikun-secrets

kubectl create secret -n awc-core generic awc-taikun-secrets \
  --from-literal=MARKETPLACE_REGISTRIES="container.repository.cloudera.com/awc/cloudera/marketplace" \
  --from-literal=MARKETPLACE_SYNC_INTERVAL="60" \
  --from-literal=TAIKUN_API_HOST="api.ccf.ecscloud.iopscloud.cloudera.com" \
  --from-literal=TAIKUN_PROJECT_ID="1" \
  --from-literal=TAIKUN_ACCESS_KEY=<access key> \
  --from-literal=TAIKUN_SECRET_KEY=<secret key> \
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
    --from-literal=password=<password>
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

```bash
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

zone = "ecscloud.iopscloud.cloudera.com:53"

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


## 4. Troubleshooting Reference

## issue 1. Deployment failed: timeout waiting for cluster to be ready after 60 minutes

**Errors** 

```console
kubectl logs -n awc-core deploy-feng-cos-1798370081-skdc6

2026/12/27 11:14:46 INFO Starting deployment job clusterID=5 blueprintDeploymentID=5
2026/12/27 11:14:46 INFO Connecting to database host=awc-core-postgres-rw.cnpg-system.svc.cluster.local port=5432 database=awc_console user=console_user
2026/12/27 11:14:46 INFO Database connection established
2026/12/27 11:14:46 INFO Current migration version version=45
2026/12/27 11:14:46 INFO No new migrations to apply
2026/12/27 11:14:46 INFO Database initialized successfully
2026/12/27 11:14:46 INFO Loaded docker config.json for registry auth size=203
2026/12/27 11:14:47 INFO ManifestBundle created name=feng-cos-blueprint-bundle url=container.repository.cloudera.com/awc/cloudera/marketplace/blueprints/cloudera-object-store tag=2.0.0-b.1314 digest=sha256:d6b0d21967e70729cf7d40e15cfe3495dd5eae39fea2fe72cb0eb37b6a8511cf
2026/12/27 11:14:47 INFO ManifestBundle created name=feng-cos-cloudera-object-store-bundle url=container.repository.cloudera.com/awc/cloudera/marketplace/engines/cos-engine tag=2.0.0-b.1314 digest=sha256:efc08cf3d713c23631d35af89f3a58f03c0edab2ded774364a2714401be87e8b
2026/12/27 11:14:47 INFO [1/9] Creating Taikun project...
2026/12/27 11:14:48 INFO Binding CCF DNS/cert to Taikun project dnsCredentialId=0x1d91b574f3e0 certificateProfileId=0x1d91b574f3e4
2026/12/27 11:14:57 INFO Taikun project created projectId=67 name=feng-cos flavors="[c16m32 c02m02 c02m04 c08m16]"
2026/12/27 11:14:58 INFO Project quota bumped projectId=67 serverCpu=10000 serverRamTiB=100 serverDiskTiB=100
2026/12/27 11:14:58 INFO [2/9] Adding nodes...
2026/12/27 11:14:58 INFO Exclusive node pools planned pools="[{NodeGroupID:ozone-nodes Reservation:5.ozone-nodes}]"
2026/12/27 11:15:06 INFO   Bastion added
2026/12/27 11:15:12 INFO   Master group added name=optional-master-nodegroup-1-18303c92 count=1 flavor=c02m04
2026/12/27 11:15:20 INFO   Worker group added name=platform-nodes count=3 flavor=c08m16
2026/12/27 11:15:26 INFO   Worker group added name=ozone-nodes count=5 flavor=c16m32
2026/12/27 11:15:26 INFO [3/9] Committing deployment...
2026/12/27 11:15:32 INFO Deployment committed
2026/12/27 11:15:32 INFO [4/9] Waiting for cluster to be ready (up to 60 minutes)...
2026/12/27 11:15:33 INFO   [1/120] Status: Updating, Servers: 10, AccessIP: 

2026/12/27 12:16:19 INFO   [120/120] Status: Updating, Servers: 10, AccessIP: 
2026/12/27 12:16:19 ERROR Marking deployment as failed reason="Deployment failed: timeout waiting for cluster to be ready after 60 minutes"
Error: timeout waiting for cluster to be ready after 60 minutes
```

**Root Cause**

- The Helm values for `awc-console` contain the following section:

```text
deploymentJob:
waitForClusterReady:
maxAttempts: 120     # Number of polling attempts
pollInterval: 30     # Interval in seconds (120 × 30 seconds = 60 minutes)
```

**Solution**

- Increase `DEPLOYMENT_JOB_CLUSTER_READY_MAX_ATTEMPTS` from 120 to **240**.

```bash
sudo kubectl --kubeconfig /opt/ccc-installation/kubeconfig/awc.conf -n awc-core patch helmrelease awc-console --type=json -p '[{"op":"test","path":"/spec/values/deploymentJob/waitForClusterReady/maxAttempts","value":120},{"op":"replace","path":"/spec/values/deploymentJob/waitForClusterReady/maxAttempts","value":240}]'

kubectl rollout restart deploy/awc-console -n awc-core

kubectl describe cm awc-console-infra-config -n awc-core|grep -A2 -i DEPLOYMENT_JOB_CLUSTER_READY_MAX_ATTEMPTS
# DEPLOYMENT_JOB_CLUSTER_READY_MAX_ATTEMPTS:
# ----
# 240
```

## issue 2. etcdserver: request timed out

**Errors** 

- `kube-apiserver-feng-awc-2-1-cp` has restarted 92 times; the most recent occurrence was at 04:06:37 (due to a failed liveness probe, with exit code 137), approximately 9 hours after the previous restart.
- Around the same time, `ace-hub` reported "API server check failed ... context deadline exceeded," leading to a crash and subsequent restart.
- In the management cluster, the `controller-manager` has restarted 167 times, the `scheduler` 157 times, and the `cloud-controller-manager` 361 times.
- The disks for the two VMs (c16m32) in the management cluster are backed by Ceph volumes on HDD storage; the load on the host machine is not high (approx. 7/32 on `ip-10-129-31-43`).
- Inference: High disk I/O latency is slowing down the control plane, causing probes to time out. This is consistent with the "etcdserver: request timed out" symptoms previously observed in `feng-cos-2-68`.

**Root Cause**

- Currently, each OSD allows 3 concurrent scrub operations. Furthermore, `osd_scrub_sleep` is set to 0, meaning the scrubbing process performs continuous reads without yielding the disk.
- With 5 OSDs and 521 PGs, each PG is configured to undergo a "shallow" scrub at least once a day by default, and a "deep" scrub at least once every 7 days.
- A review of recent cluster logs reveals a concentration of scrub activity: 55 operations at 04:00 and 44 operations at 05:00, with the frequency dropping to single digits per hour thereafter.
- This timeframe aligns closely with the termination of the `apiserver` at 04:06, as well as reports of "slow operations" on `osd.3` between 04:26 and 04:29.

**Solution**

```bash
export KUBECONFIG=~/.kube/admin.conf
sudo kubectl -n rook-ceph exec -it deploy/rook-ceph-tools -- bash
```

- Since the Pod name changes every time it is recreated, using `deploy/rook-ceph-tools` is more reliable. Once inside, execute the following commands:

```bash
# New scrubs are only permitted to start during 0:00 ~ 6:00 Beijing Time
ceph config set osd osd_scrub_begin_hour 16
ceph config set osd osd_scrub_end_hour   22
ceph config set osd osd_max_scrubs       1
ceph config set osd osd_mclock_profile   high_client_ops
ceph config set osd osd_mclock_profile high_client_ops
```

## Verification Commands

```bash
ceph config dump | grep -E "scrub|mclock"            # Values in the configuration database
ceph tell osd.0 config get osd_mclock_profile        # Runtime value for a specific OSD
ceph config show osd.0 osd_mclock_profile            # Display value and its source
```

## Rollback Command

```bash
ceph config rm osd osd_mclock_profile
```