---
layout: default
title: Deploying Anywhere Cloud on Platform9 in non-air-gapped environments
nav_order: 7
parent: Deployment
grand_parent: Anywhere Cloud
---

# Deploying Anywhere Cloud on Platform9 in non-air-gapped environments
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
2. Add a cloud credential for each cloud provider that Anywhere Cloud uses, such as Amazon Web Services, Microsoft Azure, Google Cloud Platform, or Cloudera Cloud Core.
3. Add a DNS credential for an external DNS provider.
4. Add registry credentials so Cloudera Cloud Factory can log in to a container registry that requires authentication, such as a private Docker registry. For a private-CA or air-gapped registry, you must also supply the registry certificate authority (CA) to Anywhere Cloud.
5. Create a certificate and trust profile by using your organization's certificate authority, or Let's Encrypt if your environment has internet access. Before you choose a profile, confirm that your DNS provider, issuer, and engine combination is supported.
6. Create a robot user and generate its API access key and secret key. Robot user credentials expire automatically after six months by default, so unused credentials stop working on their own.
7. Create a project for the Anywhere Cloud Console.
8. Bind the certificate and trust profile and the DNS credential that you created earlier to the project, enable the project, and record the project ID.
9. Create a Kubernetes cluster in the project. Ensure that it runs Kubernetes version 1.36.2 or higher, and size it according to the sizing requirements. Cloudera Cloud Factory applies a default Kubernetes profile when it installs the cluster. Create a custom Kubernetes profile only if you need non-default cluster options.
10. Locate your Cloudera Cloud Factory domain name under Domain Management or your Profile, and copy it.
11. Configure cluster access on your local machine by using kubectl.

### 2.1 Add a Cloudera Cloud Core cloud credential in CCF

- Prepare for registering `CLOUD CREDENTIALS`.
  
  ```bash
  source /opt/ccc-installation/ccf/ccf-lcm/openstack.rc
  printf 'Auth URL: %s\n' "${OS_AUTH_URL}"
  printf 'Application Credential ID: %s\n' "${OS_APPLICATION_CREDENTIAL_ID}"
  printf 'Application Credential Secret: %s\n' "${OS_APPLICATION_CREDENTIAL_SECRET}"
  ```

  ```text
  https://app.ccf.ecscloud.iopscloud.cloudera.com/cloud-credentials/cloudcore
  ```

- Open cloud-credentials page:
  - Cloud Name: `feng-ccc`
  - Organization: `feng`
  - Login Type: **Use application credentials**
  - Application Credential ID: `OS_APPLICATION_CREDENTIAL_ID` from the command above
  - Application Credential Secret: `OS_APPLICATION_CREDENTIAL_SECRET` from the command above
  - Url: `OS_AUTH_URL` from the command above
  - Continent: `us-no (North America)`
  - Project: `cloudera`
  - Region: `RegionOne`
  - Public Network: `external-net`
  - Load Balancer Provider: `Amphora`
  - Shared Filesystem: `cephfsnativetype`
  - Availability Zone: enable Zone: `nova`
  - Volume Type: leave disabled unless a specific Cinder volume type is required
  - Import Network: leave disabled unless a specific Import Network is required
  - Kubernetes Image: leave disabled unless a specific Kubernetes Image is required

- Leave **ADMIN CLOUD CREDENTIALS** unchecked, then click **ADD CLOUD CREDENTIALS**.

![](../../assets/images/awc/ccf016.png)

![](../../assets/images/awc/ccf017.png)

![](../../assets/images/awc/ccf018.png)

- If you are unable to modify the Project, Region, or Public Network when adding cloud credentials via the CCF UI, please see [issue 3](https://fxu1024.github.io/docs/awc/ccf_installation/#issue-3-failed-to-verify-certificate-x509-certificate-signed-by-unknown-authority).


### 2.2 Create the access profile

- After logging in CCF UI, open the `Access Profiles` page:

  ```text
  https://app.ccf.ecscloud.iopscloud.cloudera.com/access-profiles
  ```

- Retrieve the installer SSH public key:

  ```text
  ssh feng@ip-10-129-29-27.iopscloud.cloudera.com 'sudo cat /root/.ssh/id_ed25519.pub'
  ssh-ed25519 xxxxx root@ip-10-129-29-27.iopscloud.cloudera.com
  ```
- Add access profile `feng-awc`.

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

## 4. Create the AWC project in CCF

- Project creation workflow
  - 
  - Create a cloud credential for the provider. This unlocks the list of flavors that the provider offers.
  - Create the project and choose the credential.
  - Bind the flavors that the project is allowed to use.
  - Add servers: at least one bastion, one control plane server and one node.
  - Deploy the project, and then install applications on it.



- Navigate to the `Projects` page:

  ```text
  https://app.ccf.ecscloud.iopscloud.cloudera.com/projects
  ```
- Add project `feng-awc` as follows:

| Field              | Value                 |
| ----- | ----- |
| Name               | `feng-awc`           |
| Organization       | `feng`               |
| Cloud              | `OPENSTACK : feng`   |
| K8s Version        | `v1.36.2`             |
| Access Profile     | `feng-awc`           |
| Alerting Profile   | `default`             |
| Kubernetes Profile | `default`             |
| Flavors            | `c04m08` and `c16m32` |

![](../../assets/images/awc/awc015.png)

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



### 5. Permit the router’s MAC address after the `provision-infra` stage

[bootstrap] === phase [bootstrap-hosts] FAILED after 5m0s: servers did not become available within 5m0s; verify that the nodes are reachable through the bastion 10.129.81.134 ===
error: servers did not become available within 5m0s; verify that the nodes are reachable through the bastion 10.129.81.134

root@ip-10-129-29-27:/opt/ccc-installation/ccf/ccf-lcm# /opt/ccc-installation/openstack-cli-admin router list
+--------------------------------------+-------------+--------+-------+----------------------------------+-------------+------+
| ID                                   | Name        | Status | State | Project                          | Distributed | HA   |
+--------------------------------------+-------------+--------+-------+----------------------------------+-------------+------+
| f88666b5-2793-4616-88fc-3b4f54fa2f50 | ccf-cluster | ACTIVE | UP    | f0b1da5f58ae4342895b86800ed88feb | False       | True |
+--------------------------------------+-------------+--------+-------+----------------------------------+-------------+------+

root@ip-10-129-29-27:/opt/ccc-installation/ccf/ccf-lcm# /opt/ccc-installation/openstack-cli-admin network agent list \
  --router f88666b5-2793-4616-88fc-3b4f54fa2f50 \
  --long
+--------------------------------------+------------+-----------------------------------------+-------------------+-------+-------+------------------+----------+
| ID                                   | Agent Type | Host                                    | Availability Zone | Alive | State | Binary           | HA State |
+--------------------------------------+------------+-----------------------------------------+-------------------+-------+-------+------------------+----------+
| 455f006c-4f70-4c17-bdda-d15bebd189f6 | L3 agent   | ip-10-129-29-27.iopscloud.cloudera.com  | nova              | :-)   | UP    | neutron-l3-agent | standby  |
| 9ec577f6-82f7-49f2-b2ce-b70e7a4a38ec | L3 agent   | ip-10-129-30-253.iopscloud.cloudera.com | nova              | :-)   | UP    | neutron-l3-agent | active   |
| e73a81fc-ea49-41c2-9a01-90198f71cdc3 | L3 agent   | ip-10-129-31-43.iopscloud.cloudera.com  | nova              | :-)   | UP    | neutron-l3-agent | standby  |
+--------------------------------------+------------+-----------------------------------------+-------------------+-------+-------+------------------+----------+

- Locate the node with an HA State of "active," then log in to that node and execute the following commands.

root@ip-10-129-29-27:~# /opt/ccc-installation/openstack-cli-admin router list|grep awc
| 63aaeb59-6b7f-43a6-a3cb-4a7ee87ff6f4 | feng-awc-2-1 | ACTIVE | UP    | f0b1da5f58ae4342895b86800ed88feb | False       | True |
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

while read -r name instance; do
  openstack port show $instance -f yaml -c port_security_enabled -c allowed_address_pairs
done <<'EOF'
feng-ccc1 61bdd732-03a9-47a5-87ad-7235ab900436
feng-ccc2 d973562b-8107-49b1-a09e-20f7bc059c53
feng-ccc3 49dc0fd5-a826-4b35-95f2-13b984ed2575
feng-ccc4 4591a558-aade-4c02-a10e-fc2314475ee4
feng-ccc5 6b15cad4-09ab-488d-a964-37b2c795df22
EOF

10.129.82.58  Floating IP for Kubernetes external service traefik/traefik from cluster ccf-cluster  

while read -r name instance; do
  openstack port set $instance \
    --allowed-address ip-address=10.129.82.58,mac-address=fa:16:3e:cf:a5:3f
done <<'EOF'
feng-ccc1 61bdd732-03a9-47a5-87ad-7235ab900436
feng-ccc2 d973562b-8107-49b1-a09e-20f7bc059c53
feng-ccc5 6b15cad4-09ab-488d-a964-37b2c795df22
EOF


kubectl -n tekton get pipelineruns,taskruns | grep -i feng-awc
pipelinerun.tekton.dev/create-feng-awc-2-1-jhhcg   True        Succeeded   14h         14h
taskrun.tekton.dev/create-feng-awc-2-1-jhhcg-bootstrap                  True        Succeeded   14h         14h
taskrun.tekton.dev/create-feng-awc-2-1-jhhcg-build-infra                True        Succeeded   14h         14h
taskrun.tekton.dev/create-feng-awc-2-1-jhhcg-final-task                 True        Succeeded   14h         14h
taskrun.tekton.dev/create-feng-awc-2-1-jhhcg-haproxy                    True        Succeeded   14h         14h
taskrun.tekton.dev/create-feng-awc-2-1-jhhcg-kubernetes-install         True        Succeeded   14h         14h
taskrun.tekton.dev/create-feng-awc-2-1-jhhcg-pull-bootstrap             True        Succeeded   14h         14h
taskrun.tekton.dev/create-feng-awc-2-1-jhhcg-pull-kubevap               True        Succeeded   14h         14h
taskrun.tekton.dev/create-feng-awc-2-1-jhhcg-pull-terraform-templates   True        Succeeded   14h         14h
taskrun.tekton.dev/create-feng-awc-2-1-jhhcg-vault-sign                 True        Succeeded   14h         14h

kubectl get jobs,pods -A | grep -Ei 'feng-awc|app.*install'
tekton             pod/create-feng-awc-2-1-jhhcg-bootstrap-pod                     0/2     Completed   0                14h
tekton             pod/create-feng-awc-2-1-jhhcg-build-infra-pod                   0/2     Completed   0                14h
tekton             pod/create-feng-awc-2-1-jhhcg-final-task-pod                    0/2     Completed   0                14h
tekton             pod/create-feng-awc-2-1-jhhcg-haproxy-pod                       0/2     Completed   0                14h
tekton             pod/create-feng-awc-2-1-jhhcg-kubernetes-install-pod            0/2     Completed   0                14h
tekton             pod/create-feng-awc-2-1-jhhcg-pull-bootstrap-pod                0/1     Completed   0                14h
tekton             pod/create-feng-awc-2-1-jhhcg-pull-kubevap-pod                  0/1     Completed   0                14h
tekton             pod/create-feng-awc-2-1-jhhcg-pull-terraform-templates-pod      0/1     Completed   0                14h
tekton             pod/create-feng-awc-2-1-jhhcg-vault-sign-pod                    0/2     Completed   0                14h



## 6. Open the project terminal for kubectl access

- **Kubeconfigs** tab → **Add Kubeconfig** (name `feng`, cluster-admin, all namespaces) → **Open Terminal**.

![](../../assets/images/awc/awc005.png)

## 7. Create a CCF robot user

- Navigate to the `Robot Users` page:

  ```text
  https://app.ccf.ecscloud.iopscloud.cloudera.com/robot-users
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
    --from-literal=MARKETPLACE_REGISTRIES="container.repository.cloudera.com/awc/cloudera/marketplace" \
    --from-literal=MARKETPLACE_SYNC_INTERVAL="60" \
    --from-literal=TAIKUN_API_HOST="api.ccf.ecscloud.iopscloud.cloudera.com" \
    --from-literal=TAIKUN_PROJECT_ID="1" \
    --from-literal=TAIKUN_ACCESS_KEY="ccf_hN2TPwxTfpkNNjS-pt_m" \
    --from-literal=TAIKUN_SECRET_KEY="QhKsC8CwKv1//TgH2epYcv9SPAN+MR+xNz72jMNfTKc=" \
    --from-literal=TAIKUN_ACCOUNT_NAME="feng"
  ```

注意：MARKETPLACE_REGISTRIES="container.repository.cloudera.com/awc/cloudera/marketplace"，不能写成"container.repository.cloudera.com/awc/cloudera/awc-marketplace". 因为最终访问的地址被固定为："container.repository.cloudera.com/awc/cloudera/marketplace/catalog:latest" 

curl -u "$AWC_OCI_USERNAME:$AWC_OCI_PASSWORD" \
  "https://container.repository.cloudera.com/v2/awc/cloudera/marketplace/catalog/tags/list"
{"name": "awc/cloudera/marketplace/catalog", "tags": ["latest"]}%        


- Manually create secret `ldap-bootstrap-credentials`.

  ```bash
  kubectl delete secret -n awc-core ldap-bootstrap-credentials

  kubectl create secret -n awc-core generic ldap-bootstrap-credentials \
    --from-literal=username=admin \
    --from-literal=password=Cloudera#123
  ```


## 3. Import the AWC private OCI repository

- Navigate to the `Application` page:

  ```text
  https://app.ccf.ecscloud.iopscloud.cloudera.com/apps/repositories/private-repos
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
| OCI Repository URL | `oci://container.repository.cloudera.com/awc/cloudera-helm/awc-core/anywhere-cloud` |
| Credentials        | Username and password from `/opt/ccc-installation/creds/paywall.txt` above      |

![](../../assets/images/awc/awc002.png)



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
|Extra Values | enabled |
| Namespace | `awc-core` |
| Pull Secret | `awc-console-registry-creds` |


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



| Installation timeout | `40` minutes |

![](../../assets/images/awc/awc011.png)


安装界面会比较滞后，需要随时查询下面的命令：
helm -n awc-core status feng-awc

以下是在 **AWC 集群**执行的两项修改。先确认 kubeconfig：

```bash
export KUBECONFIG=~/.kube/awc.conf

kubectl get node
```

### 1. 给 NodeLocal DNS 添加 CCF 域名专用转发

该命令保留现有 Corefile；如果已存在同名 server block，则不会重复添加，也不会修改已有 block。

```bash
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

查看结果：

```bash
kubectl -n kube-system get configmap nodelocaldns \
  -o jsonpath='{.data.Corefile}'
```

### 2. 给 `awc-console` HelmRelease 配置 CA Bundle

该命令保留现有 `backend.env`、`backend.volumes` 和 `backend.volumeMounts` 中的其他项，仅替换同名项：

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



可以通过添加 Flux 的 `requestedAt` 注解请求重新协调：

```bash
kubectl -n awc-core annotate helmrelease awc-console \
  --overwrite \
  "reconcile.fluxcd.io/requestedAt=$(date +%s)"
```

然后观察状态和详细事件：

```bash
kubectl -n awc-core get helmrelease awc-console -w
```

另开一个终端查看：

```bash
kubectl -n awc-core describe helmrelease awc-console

kubectl -n awc-core get pods -o wide

kubectl -n awc-core get events \
  --sort-by=.lastTimestamp | tail -40
```

**当前状态是 `Running 'install' action`**：注解会请求后续协调，但不会强制中断正在执行的 Helm 安装。如果过一会儿仍保持这个状态，应重点查看 `describe` 中的事件、Pod 状态和 helm-controller 日志：

```bash
kubectl -n flux-system logs deployment/helm-controller \
  --since=20m --all-containers \
  | grep -i -C 3 'awc-console'
```

如果 AWC 集群没有 `flux-system/helm-controller`，先用下面的命令找出它所在命名空间：

```bash
kubectl get pods -A | grep helm-controller
```


kubectl get hr -n awc-core
NAME                        AGE   READY   STATUS
abs-operator                31m   True    Helm install succeeded for release abs/abs-abs-operator.v1 with chart abs-operator@2.0.0-b.436
ace-hub                     31m   True    Helm install succeeded for release ace-hub-system/ace-hub-system-ace-hub.v1 with chart ace-hub@2.0.0-b.436
auth-config-operator        31m   True    Helm install succeeded for release auth-config-operator-system/auth-config-operator-system-auth-config-operator.v1 with chart auth-config-operator@2.0.0-b.436
awc-abs                     31m   True    Helm install succeeded for release abs/abs-awc-abs.v1 with chart abs@2.0.0-b.436
awc-abs-db                  31m   True    Helm install succeeded for release cnpg-system/cnpg-system-awc-abs-db.v1 with chart awc-dbs@2.0.0-b.436
awc-auth                    31m   True    Helm install succeeded for release awc-core/awc-auth.v1 with chart awc-auth@2.0.0-b.436
awc-auth-config             31m   True    Helm install succeeded for release awc-core/awc-auth-config.v1 with chart awc-auth-config@2.0.0-b.436
awc-console                 31m   True    Helm install succeeded for release awc-core/awc-console.v1 with chart awc-console@2.0.0-b.436
awc-dbs                     31m   True    Helm install succeeded for release cnpg-system/cnpg-system-awc-dbs.v1 with chart awc-dbs@2.0.0-b.436
awc-istio-ca                31m   True    Helm install succeeded for release awc-core/awc-istio-ca.v1 with chart awc-istio-ca@2.0.0-b.436
awc-istio-cacerts           31m   True    Helm install succeeded for release istio-system/istio-system-awc-istio-cacerts.v1 with chart awc-istio-cacerts@2.0.0-b.436
awc-mcp                     31m   True    Helm install succeeded for release awc-core/awc-mcp.v1 with chart awc-mcp@2.0.0-b.436
cnpg                        31m   True    Helm install succeeded for release cnpg-system/cnpg-system-cnpg.v1 with chart cloudnative-pg@0.29.0
cnpg-mesh                   31m   True    Helm install succeeded for release cnpg-system/cnpg-system-cnpg-mesh.v1 with chart cnpg-mesh@2.0.0-b.436
cnpg-mesh-exceptions        31m   True    Helm install succeeded for release cnpg-system/cnpg-system-cnpg-mesh-exceptions.v1 with chart cnpg-mesh-exceptions@2.0.0-b.436
diagnostics                 31m   True    Helm install succeeded for release awc-core/diagnostics.v1 with chart diagnostics@2.0.0-b.436
flint-passthrough           31m   True    Helm install succeeded for release awc-core/flint-passthrough.v1 with chart flint-passthrough@0.5.14
flint-s3-csi                31m   True    Helm install succeeded for release flint-s3-system/flint-s3-system-flint-s3-csi.v1 with chart flint-s3-csi@0.5.12
istio-base                  31m   True    Helm install succeeded for release istio-system/istio-system-istio-base.v1 with chart base@1.32.0-fips
istio-cni                   31m   True    Helm install succeeded for release istio-system/istio-system-istio-cni.v1 with chart cni@1.32.0-fips
istiod                      31m   True    Helm install succeeded for release istio-system/istio-system-istiod.v1 with chart istiod@1.32.0-fips
knox                        31m   True    Helm install succeeded for release knox/knox.v1 with chart knox@2.0.0-b1390
knox-networking             31m   True    Helm install succeeded for release knox/knox-knox-networking.v1 with chart knox-networking@2.0.0-b.436
kyverno-topology-policies   31m   True    Helm install succeeded for release awc-core/kyverno-topology-policies.v1 with chart kyverno-topology-policies@2.0.0-b.436
observability-operator      31m   True    Helm install succeeded for release observability/observability-observability-operator.v1 with chart observability-operator@1.9.0-b50
projector                   31m   True    Helm install succeeded for release projector-system/projector-system-projector.v1 with chart projector@0.1.0-b11
proxinator                  31m   True    Helm install succeeded for release abs/abs-proxinator.v1 with chart proxinator@2.0.0-b.436
pull-secret-webhook         31m   True    Helm install succeeded for release awc-core/pull-secret-webhook.v1 with chart pull-secret-webhook@2.0.0-b.436
reflector                   31m   True    Helm install succeeded for release awc-core/reflector.v1 with chart reflector@10.0.22
secret-service              31m   True    Helm install succeeded for release secret-service/secret-service-secret-service.v1 with chart secret-service@2.0.0-b.436
simple-registry             31m   True    Helm install succeeded for release awc-core/simple-registry.v1 with chart simple-registry@2.0.0-b.436
ztunnel                     31m   True    Helm install succeeded for release istio-system/istio-system-ztunnel.v1 with chart ztunnel@1.32.0-fips




- After install, continue to [17](#17-create-awc-dns-records-manually).

## 14. Create AWC DNS records manually

- From the CCF project terminal:

  ```bash
  GATEWAY_LB_IP="$(kubectl get svc -n istio-ingress default-awc-istio \
    -o jsonpath='{.status.loadBalancer.ingress[0].ip}')"
  echo "${GATEWAY_LB_IP}"
  ```

  ```text
  10.129.80.135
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
  ```

  ```text
  10.129.80.135
  ```



root@ip-10-129-29-27:~# ip netns exec qrouter-63aaeb59-6b7f-43a6-a3cb-4a7ee87ff6f4 ip -br address
lo               UNKNOWN        127.0.0.1/8 ::1/128 
ha-eba722bc-e3@if525 UP             169.254.192.202/18 169.254.0.68/24 
qg-f32d6634-fd@if526 UP             10.129.81.64/22 10.129.83.173/32 fe80::f816:3eff:fed5:4aeb/64 
qr-98e911ef-55@if527 UP             192.168.101.1/24 fe80::f816:3eff:fe01:13b8/64 


root@ip-10-129-29-27:~# ip netns exec qrouter-63aaeb59-6b7f-43a6-a3cb-4a7ee87ff6f4 ip -br address
lo               UNKNOWN        127.0.0.1/8 ::1/128 
ha-eba722bc-e3@if525 UP             169.254.192.202/18 169.254.0.68/24 
qg-f32d6634-fd@if526 UP             10.129.81.64/22 10.129.83.173/32 10.129.82.166/32 10.129.80.196/32 fe80::f816:3eff:fed5:4aeb/64 
qr-98e911ef-55@if527 UP             192.168.101.1/24 fe80::f816:3eff:fe01:13b8/64

root@ip-10-129-29-27:~# ip netns exec qrouter-63aaeb59-6b7f-43a6-a3cb-4a7ee87ff6f4 ip -br address
lo               UNKNOWN        127.0.0.1/8 ::1/128 
ha-eba722bc-e3@if525 UP             169.254.192.202/18 169.254.0.68/24 
qg-f32d6634-fd@if526 UP             10.129.81.64/22 10.129.83.173/32 10.129.82.154/32 10.129.80.135/32 fe80::f816:3eff:fed5:4aeb/64 
qr-98e911ef-55@if527 UP             192.168.101.1/24 fe80::f816:3eff:fe01:13b8/64 


我查询了 OpenStack 和 AWC 集群：这两个新增地址都是 Octavia 负载均衡器的 Floating IP，由 AWC 的 Kubernetes LoadBalancer Service 使用。
Floating IP 内网 VIP  对应 Service  用途
10.129.82.166 192.168.101.46  istio-system/istio-eastwestgateway  Istio east-west 网关；Service 暴露 15021、`15008`
10.129.80.196 192.168.101.168 istio-ingress/default-awc-istio AWC 的 Istio 入口网关；Service 暴露 443、`8443`、`10636`、`15021`


root@ip-10-129-29-27:~# ip netns exec qrouter-63aaeb59-6b7f-43a6-a3cb-4a7ee87ff6f4 ip link show qg-f32d6634-fd
3: qg-f32d6634-fd@if526: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9000 qdisc noqueue state UP mode DEFAULT group default qlen 1000
    link/ether fa:16:3e:d5:4a:eb brd ff:ff:ff:ff:ff:ff link-netnsid 0


export OS_AUTH_URL=https://cloudera-iopscloud.platform9.net/keystone/v3
export OS_IDENTITY_API_VERSION=3
export OS_REGION_NAME="iopscloud"
export OS_PROJECT_NAME="se"
export OS_PROJECT_DOMAIN_ID=default
export OS_USER_DOMAIN_ID=default
export OS_USERNAME=feng.xu@cloudera.com
export OS_PASSWORD='A11r!ght'
export OS_USER_DOMAIN_NAME="default"
export OS_PROJECT_DOMAIN_NAME="default"

while read -r name instance; do
  openstack port unset $instance \
    --allowed-address ip-address=10.129.82.166,mac-address=fa:16:3e:d5:4a:eb \
    --allowed-address ip-address=10.129.80.196,mac-address=fa:16:3e:d5:4a:eb
done <<'EOF'
feng-ccc1 61bdd732-03a9-47a5-87ad-7235ab900436
feng-ccc3 49dc0fd5-a826-4b35-95f2-13b984ed2575
feng-ccc4 4591a558-aade-4c02-a10e-fc2314475ee4
EOF

while read -r name instance; do
  openstack port set $instance \
    --allowed-address ip-address=10.129.82.154,mac-address=fa:16:3e:d5:4a:eb \
    --allowed-address ip-address=10.129.80.135,mac-address=fa:16:3e:d5:4a:eb
done <<'EOF'
feng-ccc1 61bdd732-03a9-47a5-87ad-7235ab900436
feng-ccc3 49dc0fd5-a826-4b35-95f2-13b984ed2575
feng-ccc4 4591a558-aade-4c02-a10e-fc2314475ee4
EOF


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

![](../../assets/images/awc/awc013.png)

- Log out and log back in using LDAP user.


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
