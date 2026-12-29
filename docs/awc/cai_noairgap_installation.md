---
layout: default
title: Deploying Cloudera AI on Platform9 in non-air-gapped environments
nav_order: 8
parent: Deployment
grand_parent: Anywhere Cloud
---

# Deploying Cloudera AI on Platform9 in non-air-gapped environments
{: .no_toc }

- TOC
{:toc}

---

## 1. Prerequisites

- You must install the Anywhere Cloud Console. Continue from the completed [AWC installation](https://fxu1024.github.io/docs/awc/awc_noairgap_installation/).
- Your Administrator must set up the required identity provider and your Cloudera Anywhere Cloud account must have Administrator access to the Anywhere Cloud Console. For more - information, see the Configuring the identity provider documentation.
- Your Administrator must register DNS credentials and a signing CA profile in Cloudera Cloud Factory.
- The Secret Service service in Cloudera Anywhere Cloud uses [an external vault](https://docs.cloudera.com/cloudera-anywhere-cloud/2.0/admin-center/topics/awc-secret-service-overview.html#ariaid-title2) to securely store your passwords, tokens, certificates, and encryption keys. Before you deploy Cloudera Data Services on Anywhere Cloud, you must prepare the external vault. 
- The private subnet in that availability zone must be tagged with: `kubernetes.io/role/internal-elb=1`.
- You must register and manage storage services in  Admin Center > Storage.
- To configure Cloudera Base cluster, you must have the following data: 
  - The HTTPS base URL of Cloudera Manager that must be reachable from the cluster.
  - A Cloudera Manager username and password.
  - The CA certificate bundle for the Cloudera Manager TLS certificate. The bundle must be in PEM format and encoded in Base64.
  - The cluster name, if Cloudera Manager manages more than one cluster.
- Cloudera recommends deploying the Cloudera Unified Data Fabric from its Marketplace tile and reusing the engine in your deployment. 
- To use Cloudera AI Workbench with internal NFS in Anywhere Cloud, you must configure a shared filesystem when setting up or importing Cloud Credentials. 


### 1.1 Connect an external HashiCorp Vault instance to Secret Service

- According to [Anywhere Cloud 2.0 – Secret Service](https://docs.cloudera.com/cloudera-ai/2.0/workspaces-privatecloud/topics/cai-deploying-cloudera-ai.html), HashiCorp Vault serves as the external secrets storage backend for the Secret Service in Cloudera Anywhere Cloud.
  - HashiCorp Vault is installed on an external server.
  - Vault is initialized and unsealed.
  - Vault HTTPS endpoint is configured.
  - Vault supports KV v2, JWT authentication, and ACL policies.
  - Vault FQDN is resolvable from the Anywhere Cloud Console cluster.
  - TCP port 8200 is reachable from the Secret Service.
  - Vault CA certificate is available if a private CA is used.
  - Vault administrator credentials are available for bootstrap configuration.
  - Anywhere Cloud `features.crossCluster` is enabled.
  - Secret Service is enabled in the anywhere-cloud Helm release.
  - The Anywhere Cloud administrator has the Platform Admin role.

####  1.1.1 Prepare TLS certificates

- Run on `feng-ccc1` as **`ubuntu`**. switch to **`root`**. 

- Prepare the following certificate files using the internal CA:

|File  |Description|
|vault.crt |Vault server certificate, including intermediate certificates if required|
|vault.key |Vault server private key|
|vault-ca.pem  |Trusted CA certificate chain|

```bash
export VAULT_FQDN="ip-10-129-80-140.iopscloud.cloudera.com"

cd /opt/private-ca

cp -p ca.crt vault-ca.pem

openssl genrsa -out vault.key 2048

openssl req -new \
  -key vault.key \
  -out vault.csr \
  -subj "/CN=${VAULT_FQDN}"

cat > vault.ext <<EOF
basicConstraints=critical,CA:FALSE
keyUsage=critical,digitalSignature,keyEncipherment
extendedKeyUsage=serverAuth,clientAuth
subjectKeyIdentifier=hash
authorityKeyIdentifier=keyid,issuer
subjectAltName=DNS:${VAULT_FQDN}
EOF

openssl x509 -req \
  -in vault.csr \
  -CA ca.crt \
  -CAkey ca.key \
  -CAcreateserial \
  -out vault.crt \
  -days 365 \
  -sha256 \
  -extfile vault.ext

openssl x509 \
  -in vault.crt \
  -noout \
  -subject \
  -issuer \
  -dates \
  -ext subjectAltName

openssl verify -CAfile ca.crt vault.crt

scp vault.crt vault.key vault-ca.pem centos@ip-10-129-80-140.iopscloud.cloudera.com:/tmp
```

####  1.1.2 Install HashiCorp Vault

- Log in to the FreeIPA Server. Using a FreeIPA server as a vault server as well. All subsequent commands run as **`centos`** on node `FreeIPA Server` unless noted.

```bash
ssh centos@ip-10-129-80-140.iopscloud.cloudera.com
```

- Integrated Storage (Raft) is recommended as the storage backend because it eliminates the need to deploy external storage services such as Consul, MySQL, or PostgreSQL.

```bash
export VAULT_FQDN="ip-10-129-80-140.iopscloud.cloudera.com"

sudo dnf config-manager --add-repo https://rpm.releases.hashicorp.com/RHEL/hashicorp.repo
sudo dnf install -y vault
vault version
# Vault v2.2.3 (3631218127df4bcfc3abc48622ac262e43d48470), built 2026-12-21T12:43:56Z

# Create the Vault data directory
sudo mkdir -p /opt/vault/data
sudo chown -R vault:vault /opt/vault/data
sudo chmod 750 /opt/vault/data
sudo cp -a /etc/vault.d/vault.hcl /etc/vault.d/vault.hcl.bak

# Create the certificate directory:
sudo install -d \
  -o root \
  -g vault \
  -m 750 \
  /etc/vault.d/tls

# Install the certificates:
sudo install -o root -g vault -m 644 \
  vault.crt /etc/vault.d/tls/vault.crt

sudo install -o root -g vault -m 640 \
  vault.key /etc/vault.d/tls/vault.key

sudo install -o root -g vault -m 644 \
  vault-ca.pem /etc/vault.d/tls/vault-ca.pem

sudo tee /etc/vault.d/vault.hcl <<EOF
ui = true
disable_mlock = true

api_addr     = "https://${VAULT_FQDN}:8200"
cluster_addr = "https://${VAULT_FQDN}:8201"

storage "raft" {
  path    = "/opt/vault/data"
  node_id = "vault-node-1"
}

listener "tcp" {
  address         = "0.0.0.0:8200"
  cluster_address = "0.0.0.0:8201"

  tls_disable     = false
  tls_cert_file   = "/etc/vault.d/tls/vault.crt"
  tls_key_file    = "/etc/vault.d/tls/vault.key"
  tls_min_version = "tls12"
}
EOF

sudo chown root:vault /etc/vault.d/vault.hcl
sudo chmod 640 /etc/vault.d/vault.hcl

# HashiCorp recommends setting disable_mlock = true and disabling operating system swap to prevent sensitive information from being written to swap storage.
sudo swapoff -a

# Start the Vault Service
sudo systemctl enable --now vault
sudo systemctl status vault
sudo ss -lntp | grep vault

vault status
# Key                     Value
# ---                     -----
# Seal Type               shamir
# Initialized             false
# Sealed                  true
# Total Shares            0
# Threshold               0
# Unseal Progress         0/0
# Unseal Nonce            n/a
# Version                 2.2.3
# Build Date              2026-12-21T12:43:56Z
# Storage Type            raft
# Removed From Cluster    false
# HA Enabled              true

# Initialize Vault
# Securely store all Unseal Keys and the Initial Root Token
vault operator init \
  -key-shares=5 \
  -key-threshold=3

# Unseal Vault
# Enter a different Unseal Key share each time.
vault operator unseal

vault status
# Key                     Value
# ---                     -----
# Seal Type               shamir
# Initialized             true
# Sealed                  false
# Total Shares            5
# Threshold               3
# Version                 2.2.3
# Build Date              2026-12-21T12:43:56Z
# Storage Type            raft
# Cluster Name            vault-cluster-21585186
# Cluster ID              f87718aa-cf79-533a-5666-d2d7ee76c931
# Removed From Cluster    false
# HA Enabled              true
# HA Cluster              https://ip-10-129-80-140.iopscloud.cloudera.com:8201
# HA Mode                 active
# Active Since            2026-12-29T14:23:56.017228929+08:00
# Raft Committed Index    38
# Raft Applied Index      38
```

- Verify Vault Connectivity and TLS Certificates.

```bash
export VAULT_ADDR="https://${VAULT_FQDN}:8200"
export VAULT_CACERT="/etc/vault.d/tls/vault-ca.pem"
openssl s_client \
  -connect "${VAULT_FQDN}:8200" \
  -servername "${VAULT_FQDN}" \
  -CAfile "${VAULT_CACERT}" \
  -verify_hostname "${VAULT_FQDN}" \
  -verify_return_error </dev/null
# Expected results:
# Verify return code: 0 (ok)
# ---
# DONE
```

- Verify the Vault health endpoint

```bash
curl --cacert "${VAULT_CACERT}" \
  "${VAULT_ADDR}/v1/sys/health" | jq .
# Expected results:
# {
#   "initialized": true,
#   "sealed": false,
#   "standby": false,
#   "performance_standby": false,
#   ......
# }
```

- Log in using the Initial Root Token generated during initialization:

```bash
vault login

vault operator raft list-peers
# Node            Address                                         State     Voter
# ----            -------                                         -----     -----
# vault-node-1    ip-10-129-80-140.iopscloud.cloudera.com:8201    leader    true
```

####  1.1.3 Validate Secret Management

- Enable the KV Version 2 Secrets Engine

```bash
vault secrets enable -path=secret kv-v2

# Create a sample secret
vault kv put secret/cdp/database \
  username=hive \
  password=example-password

# Retrieve the secret
vault kv get secret/cdp/database

# Retrieve only the password field:
vault kv get -field=password secret/cdp/database

# enabled Secrets Engines
vault secrets list
# Path               Type              Accessor                   Description
# ----               ----              --------                   -----------
# agent-registry/    agent_registry    agent-registry_54a95437    agent registry
# cubbyhole/         cubbyhole         cubbyhole_e1d2b0d3         per-token private secret storage
# identity/          identity          identity_805a4228          identity store
# secret/            kv                kv_50be4cca                n/a
# sys/               system            system_f898e2fd            system endpoints used for control, policy and debugging

# List enabled Authentication Methods
vault auth list
# Path      Type     Accessor               Description                Version
# ----      ----     --------               -----------                -------
# token/    token    auth_token_1811dcba    token based credentials    n/a
```

####  1.1.4 Create the Vault Bootstrap Policy

- The bootstrap policy grants Anywhere Cloud the permissions required to provision its Vault resources.

- Create the ss-bootstrap policy using the policy definition provided by Cloudera:

```bash
vault policy write ss-bootstrap - <<'EOF'
path "sys/mounts/*" {
  capabilities = ["create", "update"]
}

path "+/config" {
  capabilities = ["create", "update"]
}

path "+/metadata/*" {
  capabilities = ["read"]
}

path "sys/auth/*" {
  capabilities = ["create", "update", "sudo"]
}

path "auth/+/config" {
  capabilities = ["create", "update"]
}

path "sys/policies/acl/*" {
  capabilities = ["create", "update"]
}

path "auth/+/role/*" {
  capabilities = ["create", "update", "read"]
}
EOF

vault policy list
# default
# default-ceiling
# ss-bootstrap
# root

vault policy read ss-bootstrap
```

####  1.1.5 Generate the Vault Bootstrap Token

- Generate a token associated with the ss-bootstrap policy:

```bash
vault token create \
  -orphan \
  -display-name="secret-service-bootstrap" \
  -policy="ss-bootstrap" \
  -ttl="24h" \
  -format=json | jq -r '.auth.client_token'
# Expected result
# hvs.xxxxxx
```

- The 24h TTL is an example selected to provide sufficient time for installation and troubleshooting. Adjust it according to the deployment schedule and organizational security requirements.

- Securely retain the generated token for the Anywhere Cloud configuration. **Do not use the Vault Initial Root Token as the Anywhere Cloud bootstrap token**.

- The bootstrap token is temporary. After onboarding, Secret Service uses JWT-based authentication to obtain its own short-lived Vault tokens.

####  1.1.6 Verify Anywhere Cloud Secret Service Configuration

- Run on `feng-ccc1` as **`ubuntu`**. switch to **`root`**. 

- Retrieve the installed Helm chart information.

```bash
export KUBECONFIG="/opt/ccc-installation/kubeconfig/awc.conf"

# Retrieve the installed Helm chart information
helm get metadata feng-awc -n awc-core
# NAME: feng-awc
# CHART: anywhere-cloud
# VERSION: 2.0.0-b.436
# APP_VERSION: 2.0.0-b.436
# ANNOTATIONS: awc.cloudera.com/platform-services=ccf,awc.cloudera.com/release-date=2026-12-16
# DEPENDENCIES: 
# NAMESPACE: awc-core
# REVISION: 1
# STATUS: deployed
# DEPLOYED_AT: 2026-12-21T13:36:22Z

# Check the current Helm values
helm get values feng-awc \
  -n awc-core \
  --all \
  -o yaml | yq '{
    "crossCluster": .features.crossCluster,
    "secretServiceEnabled": .secretService.enabled
  }'
# crossCluster: null
# secretServiceEnabled: true
```

- Secret Service is enabled by default. Cross-cluster functionality is a prerequisite for Secret Service.

####  1.1.7 Connect Vault Using the Anywhere Cloud Console

- Log in to the Anywhere Cloud Console using an account with the Platform Admin role.

- Navigate to: Anywhere Cloud Console -> Admin Center -> Security -> Secrets

- Configure the Vault connection parameters

|Parameter |Value|
|Vault address |https://ip-10-129-80-140.iopscloud.cloudera.com:8200|
|Vault token |Bootstrap token generated in Section 1.1.5|
|Vault CA certificate  |vault-ca.pem|
|Vault namespace |Leave empty for Vault Community Edition|
|Vault JWT role token TTL  |5m|
|Per-owner secret limit  |Retain default or configure as required|
|Maximum secret payload size |65536 bytes (64 KB)|

- Click Test vault connection.

- If the connection test succeeds, click Connect Vault. The onboarding process may take up to five minutes.

![](../../assets/images/awc/awc018.png)


#### 1.1.8 Verify Vault Resources Created by Anywhere Cloud

- During onboarding, Anywhere Cloud automatically provisions instance-specific Vault resources.

|Resource  |Naming convention|
|KV v2 Secrets Engine  |kv-{instance-digest}/|
|JWT Authentication Mount  |jwt-{instance-digest}/|
|ACL Policy  |scs-service-{instance-digest}|
|JWT Service Role  |{instance-digest}-service-role|

- Do not manually create the KV or JWT mounts at these paths before onboarding.

- Verify the KV v2 Secrets Engine.

```bash
vault secrets list|grep kv-
# kv-12d6db7910b23844db3b440869ea3c205c7d0d7ecfe9c76a0c8069435588ab3e/    kv                kv_67bf2e68                n/a
```

- Verify the JWT Authentication Mount

```bash
vault auth list|grep jwt
# jwt-12d6db7910b23844db3b440869ea3c205c7d0d7ecfe9c76a0c8069435588ab3e/    jwt      auth_jwt_789955be      n/a                        n/a
```

- Verify the ACL policy

```bash
vault policy list|grep scs-service
# scs-service-12d6db7910b23844db3b440869ea3c205c7d0d7ecfe9c76a0c8069435588ab3e
```

- Verify the JWT service role

```bash
export INSTANCE_DIGEST="12d6db7910b23844db3b440869ea3c205c7d0d7ecfe9c76a0c8069435588ab3e"

# List the JWT roles:
vault list "auth/jwt-${INSTANCE_DIGEST}/role"

# Inspect the service role:
vault read "auth/jwt-${INSTANCE_DIGEST}/role/${INSTANCE_DIGEST}-service-role"

# Inspect the generated policy:
vault policy read "scs-service-${INSTANCE_DIGEST}"
```

### 1.2 Register Ozone as a storage service

- Log in to the CDP Namenode Node.

```bash
ssh centos@ip-10-129-80-141.iopscloud.cloudera.com
```

- Retrieve the S3 access credentials for the currently authenticated Kerberos user from the specified Apache Ozone Manager (OM) service.

```bash
sudo kinit admin

sudo ozone s3 getsecret --om-service-id=pvc-base-test
# awsAccessKey=admin@TIGER.COM
# awsSecret=xxxxxx
```

- Navigate to Storage in the Admin Center. Click Connect Storage Service. The Storage Service wizard appears.

|Parameter |Value|
|Storage Type |S3 |
|Name |feng-ozone |
|Endpoint URL |http://ip-10-129-80-141.iopscloud.cloudera.com:9878 |
|Region | us-east-1|
|Access Key/Username|`awsAccessKey` from the command above |
|Secret Key/Password|`awsSecret` from the command above |

- Click Validate. The available S3 buckets are displayed when validation is successful.

- Click Connect.

![](../../assets/images/awc/awc017.png)

- Create 2 buckets `feng-ozone` and `feng-udf`.

![](../../assets/images/awc/awc016.png)


## 2. Deploy Cloudera AI Workbench on Anywhere Cloud

- From the left-hand menu, click **Marketplace**. Go to the **AI Workbench** tile and click **Deploy**.
- In the Package Content section, review the blueprint package content. Click **Deploy Blueprint**.

### 2.1  Wizard section **1. Data Service Configuration**

- Set blueprint version and instance name.

| Field | Value |
| :--- | :--- |
| Blueprint Version | `2.2.0-b.580` (or latest shown in the dropdown) |
| Blueprint Instance Name | `feng-cai` |

- Select the performance tier. 
  - Only the **Default** tier is offered.

- Select whether to deploy on an existing cluster or create a new one.
  - Create a New Cluster.

### 2.2  Wizard section **2. Cluster Configuration**.

- Set cluster definition

| Field | Value |
| :--- | :--- |
| Compute Infrastructure | `CLOUDCORE : feng-ccc` |
| Cluster Name | `feng-cai` |
| DNS Credentials | `feng-cai` |
| Certificate and Trust | `awc-lab-ca` |

- Configure control plane nodes
  - expand **Required Control Plane Node Group 1**:

| Field | Value |
| :--- | :--- |
| Instance Flavor | `c04m08` |
| Node Count | `1` (must be odd: 1, 3, 5…) |
| Storage Per Node (GB) | `30` |

- Leave **Add Control Plane Node Group** untouched — one control plane group is enough.

- Leave **Recommended Cloudera AI GPU Nodes** disabled.

- Configure the security gateway (bastion)
  - Under **Security Gateway** (**Role: Bastion**):

| Field | Value |
| :--- | :--- |
| Instance Flavor | `c02m04` |
| Disk Size (GB) | `30` |


### 2.3  Wizard section **3. Required Engine Configuration**.

### 2.4  Wizard section **4. Network Configuration**.

| Field | Value |
| :--- | :--- |
| IP Address Range (CIDR) | Leave empty |

- AWC allocates the experience cluster network automatically when this field is unset. Only enter a CIDR if site policy requires a specific tenant subnet that does not overlap other cluster or infrastructure networks.

### 2.5  Wizard section **5. Telemetry Export Configuration**.

### 2.6  Wizard section **6. Audit Export Configuration**.

## 4. Troubleshooting Reference

## issue 1. Workbench install failing with secret service as dependancy

**Errors** 

```text
Validation Check Failed
the secret service is enabled but not configured: an administrator must onboard its backend before an engine that requires the secret-service capability can be deployed.
```

**Root Cause**

- CAIW seeing the validation error because one of its dependencies (`cair`) require secret-service. HashiCorp Vault should serve as the external secrets storage backend for the Secret Service in Cloudera Anywhere Cloud.

**Solution**

- Please see [Connect an external HashiCorp Vault instance to Secret Service]().








