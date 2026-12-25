---
layout: default
title: Deploying Cloudera Cloud Factory on Platform9 in non-air-gapped environments
nav_order: 6
parent: Deployment
grand_parent: Anywhere Cloud
---

# Deploying Cloudera Cloud Factory on Platform9 in non-air-gapped environments
{: .no_toc }

- TOC
{:toc}

---

## 1. Prerequisites

### 1.1 Pre-installation Checklist

- Continue from the completed [CCC installation](https://fxu1024.github.io/docs/awc/ccc_nonairgap_installation/#deploying-cloudera-cloud-core-on-platform9-in-non-air-gapped-environments).

- License requirements: 
  - The CCF installer requires a Cloudera-signed license.txt file in the same folder as your configuration file, and it stops the installation when the license is missing or not valid.
  - The CCF installer requires the paywall registry credential for accessing the following images. Save as /opt/ccc-installation/creds/paywall.txt.

|Category|Item|OCIRepository|
|Cloudera Cloud Factory|ccf installer|container.repository.cloudera.com/awc/cloudera/ccf-install:2.0.0-b.25|
|Cloudera Cloud Factory|ccf flux manifest|container.repository.cloudera.com/awc/cloudera/taikun/ccf:2.0.0-b.369|

- [CA requirements:](https://fxu1024.github.io/docs/awc/ccc_nonairgap_installation/#28-prerequisites---certificate-authority-and-the-endpoint-certificates) Create certificate authority and root CA.

```
/opt/private-ca/
├── ca.crt       # Root CA Certificate
└── ca.key       # Root CA private key
```

- [DNS requirements:](https://fxu1024.github.io/docs/awc/ccf_noairgap_installation/#31-manually-create-ccf-dns-entries) Create the CCF wildcard DNS records.

- [Add the Ubuntu base image](https://fxu1024.github.io/docs/awc/ccf_noairgap_installation/#12-prerequisites---add-the-ubuntu-base-image).

- [Create the network `external-net` and subnet `external-subnet`](https://fxu1024.github.io/docs/awc/ccf_noairgap_installation/#13-prerequisites---create-the-network-external-net-and-subnet-external-subnet).

- [Remove the property hw:mem_page_size](https://fxu1024.github.io/docs/awc/ccf_noairgap_installation/#13-prerequisites---remove-the-property-hwmem_page_size-for-all-flavors).

- [Create the INFRA_CLOUD_CREDENTIALS_FILE openstack.rc](https://fxu1024.github.io/docs/awc/ccf_noairgap_installation/#14-prerequisites---create-the-infra_cloud_credentials_file-openstackrc).

- [Create the bootstrap file bootstrap.env](https://fxu1024.github.io/docs/awc/ccf_noairgap_installation/#15-prerequisites---create-the-bootstrap-file-bootstrapenv).


### 1.2 Prerequisites - Add the Ubuntu base image

- Run on `feng-ccc1` as **`ubuntu`**. switch to **`root`**. All subsequent commands run as **`root`** on node `feng-ccc1` unless noted.

- Create the new yaml file for stage `ccf_resources`

```bash
tee /opt/ccc-installation/config/ccf-ubuntu-image.yaml >/dev/null <<'EOF'
ccf_images:
  - name: ccf-ubuntu-26.04
    source: container.repository.cloudera.com/awc/cloudera_thirdparty/cloud-images/ubuntu:ubuntu-26.04-server-cloudimg-amd64
    credentials_env: LCM_SECRET_CCF_IMAGE_REGISTRY
    disk_format: qcow2
    visibility: public
    image_tags:
      - ccf
      - ubuntu26.04
    image_properties:
      os_distro: ubuntu
      hw_firmware_type: uefi
EOF
```

- Rerun stage `ccf_resources` using the yaml file

```bash
PAYWALL_CREDS=/opt/ccc-installation/creds/paywall.txt
HARBOR_CREDS=/opt/ccc-installation/creds/harbor.txt
REGISTRY_USER="$(sed -n '1p' "${PAYWALL_CREDS}")"
REGISTRY_TOKEN="$(sed -n '2p' "${PAYWALL_CREDS}")"
export LCM_SECRET_OCI_REGISTRY_TOKEN="${REGISTRY_TOKEN}"
export LCM_SECRET_OCI_SITE_REGISTRY_TOKEN="$(sed -n '2p' "${HARBOR_CREDS}")"
export LCM_SECRET_CCF_IMAGE_REGISTRY="${REGISTRY_USER}:${REGISTRY_TOKEN}"
export IMAGE='container.repository.cloudera.com/awc/cloudera/ccc-lcm:2.0.0-b.60'

cd /opt/ccc-installation
podman run --rm --name ccc-lcm --network host \
  -v /opt/ccc-installation:/opt/ccc-lcm \
  -v /root/.ssh:/root/.ssh:ro \
  -v /etc/ssl/certs:/etc/ssl/certs:ro \
  -e SSL_CERT_FILE=/etc/ssl/certs/ca-certificates.crt \
  -e REQUESTS_CA_BUNDLE=/etc/ssl/certs/ca-certificates.crt \
  -e OS_CACERT=/etc/ssl/certs/ca-certificates.crt \
  -e LCM_SECRET_OCI_REGISTRY_TOKEN \
  -e LCM_SECRET_OCI_SITE_REGISTRY_TOKEN \
  -e LCM_SECRET_CCF_IMAGE_REGISTRY \
  "$IMAGE" \
  --site-id feng-ccc \
  --config config/inventory.yaml \
  --config config/site.yaml \
  --config config/ccf-ubuntu-image.yaml \
  --profile-mode merge \
  --stages ccf_resources \
  --log-file ccf-ubuntu-image-import.log \
  --unattended
```

- You can view the logs in another terminal:

```bash
tail -f /opt/ccc-installation/logs/ccf-ubuntu-image-import.log
```

- Verify the glance image `ccf-ubuntu-26.04`

```bash
/opt/ccc-installation/openstack-cli-admin image list --name ccf-ubuntu-26.04
```


### 1.3 Prerequisites - Create the network `external-net` and subnet `external-subnet`

- Check whether external-net and external-subnet exist:

```bash
/opt/ccc-installation/openstack-cli-admin network list --external
/opt/ccc-installation/openstack-cli-admin network show external-net -f yaml
/opt/ccc-installation/openstack-cli-admin subnet list --network external-net
```

- If it does not exist, you need to create it manually.

```bash
/opt/ccc-installation/openstack-cli-admin network create external-net \
  --external --share \
  --provider-network-type flat \
  --provider-physical-network provider
  
/opt/ccc-installation/openstack-cli-admin subnet create external-subnet \
  --network external-net \
  --subnet-range 10.129.80.0/22 \
  --gateway 10.129.80.1 \
  --allocation-pool start=10.129.80.10,end=10.129.83.250 \
  --no-dhcp
```


### 1.3 Prerequisites - Remove the property `hw:mem_page_size` for all flavors

- Remove the property hw:mem_page_size for all flavors.

```bash
OS=/opt/ccc-installation/openstack-cli-admin

"$OS" flavor list --all -f value -c ID |
while read -r id; do
  props=$("$OS" flavor show "$id" -f json -c properties) || {
    echo "Failed to inspect flavor: $id" >&2
    continue
  }

  if echo "$props" | jq -e '.properties | has("hw:mem_page_size")' >/dev/null; then
    echo "Removing hw:mem_page_size from flavor: $id"
    "$OS" flavor unset --property hw:mem_page_size "$id" ||
      echo "Failed to update flavor: $id" >&2
  fi
done
```

### 1.4 Prerequisites - Create the INFRA_CLOUD_CREDENTIALS_FILE `openstack.rc`

- Cloud credentials must never be stored in bootstrap.env. Put the provider's standard credential variables in a separate file in the configuration directory and point INFRA_CLOUD_CREDENTIALS_FILE at it. 
- Note: There are currently two projects in CCC — **"admin"** and **"cloudera"**. All subsequent operations will be based on the project "cloudera", so please ensure the INFRA_CLOUD_CREDENTIALS_FILE `openstack.rc` is available.

```bash
mkdir -p /opt/ccc-installation/ccf/ccf-lcm
cd /opt/ccc-installation/ccf/ccf-lcm

CCF_APP_CREDENTIALS="/opt/ccc-installation/credentials/ccf-app-credentials.yaml"
test -f "${CCF_APP_CREDENTIALS}" || {
  echo "Missing ${CCF_APP_CREDENTIALS}. Complete the CCC CCF resources stage first." >&2
  exit 1
}

mapfile -t _ccf_app_cred < <(
  python3 -c 'import yaml, pathlib, sys
d = yaml.safe_load(pathlib.Path(sys.argv[1]).read_text())
print(d["application_credential_id"], d["application_credential_secret"], d["auth_url"], sep="\n")' \
    "${CCF_APP_CREDENTIALS}"
)
APP_CRED_ID="${_ccf_app_cred[0]}"
APP_CRED_SECRET="${_ccf_app_cred[1]}"
AUTH_URL="${_ccf_app_cred[2]}"

cat >openstack.rc <<EOF
export OS_AUTH_TYPE=v3applicationcredential
export OS_AUTH_URL="${AUTH_URL}"
export OS_IDENTITY_API_VERSION=3
export OS_REGION_NAME=RegionOne
export OS_INTERFACE=public
export OS_APPLICATION_CREDENTIAL_ID="${APP_CRED_ID}"
export OS_APPLICATION_CREDENTIAL_SECRET="${APP_CRED_SECRET}"
export OS_CACERT=/etc/ssl/certs/ca-certificates.crt
EOF

chmod 0644 openstack.rc
```

### 1.5 Prerequisites - Create the bootstrap file `bootstrap.env`

- `bootstrap.env` provides environment variables for CCF installer.
- There is no separate CSK LCM any more. The CCF LCM builds the CCF host cluster itself (`DEPLOY_INFRA=true`) or installs into a Ready cluster you bring.

```bash
mkdir -p /opt/ccc-installation/ccf/ccf-lcm
cd /opt/ccc-installation/ccf/ccf-lcm

PAYWALL_CREDS=/opt/ccc-installation/creds/paywall.txt
CONTAINER_REGISTRY_USERNAME="$(sed -n '1p' "${PAYWALL_CREDS}")"
CONTAINER_REGISTRY_PASSWORD="$(sed -n '2p' "${PAYWALL_CREDS}")"
CCF_S3_CREDENTIALS="/opt/ccc-installation/credentials/ccf-s3-credentials.yaml"
CCC_BASE_DOMAIN="ccc.ecscloud.iopscloud.cloudera.com"
CCF_BASE_HOST="ccf.ecscloud.iopscloud.cloudera.com"
mapfile -t _ccf_s3 < <(
  python3 -c 'import yaml, pathlib, sys
d = yaml.safe_load(pathlib.Path(sys.argv[1]).read_text())
print(d["access_key"], d["secret_key"], d["bucket_name"], sep="\n")' \
    "${CCF_S3_CREDENTIALS}"
)
S3_ACCESS_KEY="${_ccf_s3[0]}"
S3_SECRET_KEY="${_ccf_s3[1]}"
S3_BUCKET="${_ccf_s3[2]}"
S3_ENDPOINT="rgw.${CCC_BASE_DOMAIN}"
S3_REGION="default"

cat >bootstrap.env <<EOF
FLUX_OCI_URL="oci://container.repository.cloudera.com/awc/cloudera/taikun/ccf"
FLUX_OCI_TAG="2.0.0-b.369"
REGISTRY_SERVER="container.repository.cloudera.com/awc"
REGISTRY_USERNAME="${CONTAINER_REGISTRY_USERNAME}"
REGISTRY_PASSWORD="${CONTAINER_REGISTRY_PASSWORD}"
CERT_ISSUER="ca"
CA_CERT_FILE="/certs/ca.crt"
CA_KEY_FILE="/certs/ca.key"
DEPLOY_INFRA=true
INFRA_TERRAFORM_TEMPLATES_PATH=""
INFRA_BOOTSTRAP_PATH=""
INFRA_KUBEVAP_PATH=""
INFRA_TERRAFORM_PROVIDER="openstack"
INFRA_TERRAFORM_VARS_FILE=""
INFRA_CLOUD_CREDENTIALS_FILE="openstack.rc"
INFRA_CLUSTER_NAME="ccf-cluster"
INFRA_KUBERNETES_VERSION="v1.36.6"
INFRA_KUBERNETES_NETWORK_PLUGIN="cilium"
INFRA_CONTROL_PLANE_COUNT="3"
INFRA_WORKER_COUNT="3"
INFRA_CONTROL_PLANE_FLAVOR="c08m08"
INFRA_WORKER_FLAVOR="c08m16"
INFRA_BASTION_FLAVOR="c02m04"
INFRA_IMAGE_ID="d69e8b8a-06bf-4e82-a0bc-c239d261fd90"
INFRA_SUBNET_ID=""
INFRA_SSH_PUBLIC_KEY_PATH="/inputs/id_ed25519.pub"
INFRA_SSH_PRIVATE_KEY_PATH="/inputs/id_ed25519"
INFRA_CIDR="192.168.101.0/24"
INFRA_PUBLIC_NETWORK="external-net"
INFRA_VOLUME_TYPE=""
INFRA_CONTROL_PLANE_DISK_SIZE="50"
INFRA_WORKER_DISK_SIZE="100"
SECRET_S3_ACCESS_KEY="${S3_ACCESS_KEY}"
SECRET_S3_SECRET_KEY="${S3_SECRET_KEY}"
BASE_HOST="${CCF_BASE_HOST}"
CLUSTER_VAR_cluster_env="prod"
CLUSTER_VAR_env_name="dev1"
CLUSTER_VAR_default_host="10.129.80.147/32"
CLUSTER_VAR_ingress_svc_type="LoadBalancer"
CLUSTER_VAR_storage_class="block-storage"
CLUSTER_VAR_dns_server_first="10.129.80.140"
CLUSTER_VAR_dns_server_second="172.17.64.15"
CLUSTER_VAR_db_s3_backup_repo_endpoint="${S3_ENDPOINT}"
CLUSTER_VAR_db_s3_backup_repo_region="${S3_REGION}"
CLUSTER_VAR_db_s3_backup_repo_bucket="${S3_BUCKET}"
CLUSTER_VAR_taikun_ui_host="app.ccf.ecscloud.iopscloud.cloudera.com"
CLUSTER_VAR_taikun_api_host="api.ccf.ecscloud.iopscloud.cloudera.com"
CLUSTER_VAR_artifacthub_host="hub.ccf.ecscloud.iopscloud.cloudera.com"
CLUSTER_VAR_grafana_host="grafana.ccf.ecscloud.iopscloud.cloudera.com"
CLUSTER_VAR_prometheus_host="prometheus.ccf.ecscloud.iopscloud.cloudera.com"
CLUSTER_VAR_taikun_eks_proxy_host="eks-proxy.ccf.ecscloud.iopscloud.cloudera.com"
EMAIL_SENDER="smtp"
EMAIL_FROM="none"
SMTP_EMAIL_SERVER="none"
SMTP_EMAIL_PORT="587"
SMTP_EMAIL_USERNAME="none"
SMTP_EMAIL_PASS="none"
SMTP_EMAIL_SELECTOR="none"
SMTP_EMAIL_DOMAIN="none"
SMTP_EMAIL_PATH="none"
EOF
```

## 2. Installing Cloudera Cloud Factory in non-air-gapped environments

### 2.1 Run the CCF installer

- Start a tmux session

```bash
tmux new -s ccf-install
```

- Start non-interactive install

- When `DEPLOY_INFRA` is true, the `all` command runs the following provisioning phases before the installation phases:
  - **provision-infra** creates the servers, the network, and the bastion with OpenTofu or Terraform.
  - **bootstrap-hosts** prepares the hosts and configures HAProxy on the bastion, which forwards port 6443 to the control plane.
  - **install-kubernetes** installs Kubernetes and writes the kubeconfig that every later phase uses.

- The installation phases follow, starting with **prepare**. You can also run each provisioning phase separately with the --phase option.

|Order |Phase |Description|
|1 |prepare |Creates the cert-manager, taikun, tekton-operator, flux-system, tekton, monitoring, ccf-metering, kyverno, and traefik namespaces. For CERT_ISSUER=acme, it also creates the DNS provider Secret in the cert-manager namespace. For CERT_ISSUER=ca, it creates the ccf-ca-secret TLS Secret from CA_CERT_FILE and CA_KEY_FILE in the cert-manager namespace.|
|2 |license |Reads license.txt from the folder that holds bootstrap.env, verifies its PGP signature and validity dates, and stores the file in the ccf-seed-license Secret (key license.txt) in the taikun namespace. The installer stops when the file is missing, malformed, expired, not yet valid, or has an invalid signature.|
|3 |secrets |Creates the regcred image pull Secret in the flux-system, cert-manager, kyverno, and traefik namespaces. When REGISTRY_CA_FILE is set, it also creates the registry-ca Secret in the flux-system namespace and the registry-ca-bundle Secret in the cert-manager namespace.|
|4 |node-pools  |Reads the worker nodes of the cluster and dedicates the workers beyond the first three to Tekton pipelines. The phase labels and taints the Tekton nodes with ccf_workload=tekton, labels the other workers ccf_workload=apps, and sets the tekton_pod_template cluster variable. A cluster with three or fewer workers gets no dedicated Tekton pool, unless you set CLUSTER_VAR_tekton_nodes.|
|5 |cluster-vars  |Creates the cluster-vars ConfigMap in the flux-system namespace from the CLUSTER_VAR_ and SMTP variables, including the certificate issuer variables and the Kubernetes OIDC kill switch, and detects an existing Kyverno instance.|
|6 |cluster-secrets |Creates the taikun-secrets Secret, the pipeline-api-keys Secret, the percona-s3backup-creds Secrets, the Tekton dashboard credentials, the Grafana administrator Secret, and the monitoring storage Secrets, and generates the passwords, cryptographic keys, and tokens that Cloudera Cloud Factory requires. When you set SECRET_OBSERVABILITY_OTLP_AUTHORIZATION, it also creates the observability-otlp-auth Secret and the metering-dbus-credentials Secret. For VAULT_UNSEAL_MODE set to auto, it creates the ccf-openbao-seal Secret. The phase preserves the generated values when you run it again, but it refreshes the metering-dbus-credentials Secret, so that you can rotate the access key.|
|7 |bootstrap-flux  |Installs Flux, waits for the custom resource definitions, and applies the OCI source manifest and the flux-system Kustomization. Before the first Flux bootstrap, it verifies that the ccf-seed-license Secret holds a valid license. The phase is skipped when Flux is already bootstrapped.|
|8 |wait-flux |Waits until the Flux OCIRepository is ready and the infra-controllers and infra-configs Kustomizations reconcile. When REGISTRY_CA_FILE is set, it also sets certSecretRef on the HelmRepositories that point at the registry host.|
|9 |configure-monitoring  |Waits for the flux-system/monitoring Kustomization, and suspends it when MONITORING_ENABLED is false.|
|10|wait-cert-manager |Waits for the ClusterIssuer custom resource definition. When CERT_ISSUER is set, it then waits for Flux to create the letsencrypt ClusterIssuer. When the ccf artifact has no cert-issuer Kustomization, the phase applies the issuer itself.|
|11  |vault-init  |Waits for the ccf-openbao-0 Pod, initializes OpenBao when it is not yet initialized, and writes the root token with the unseal or recovery keys to the initialization files.|
|12  |vault-unseal |Applies the Shamir keys from the initialization file in manual mode, or waits for the replicas to unseal themselves in auto mode. With VAULT_SEAL_MIGRATE=true, it prints the vault operator unseal -migrate commands for a one-way migration from the Shamir keys to the static key. You run the commands yourself, because the installer applies no keys.|
|13  |vault-configure |Enables the executors, pipelines, and ccf-data key-value engines and the Transit engine, writes the OpenBao policies, and creates the Kubernetes authentication backends and roles. When KUBERNETES_OIDC is true, it also configures the identity token issuer, the signing key, and the ccf-cluster-tokens policy and role, and then publishes the issuer to the cluster-vars ConfigMap.|


```bash
cd /opt/ccc-installation/ccf/ccf-lcm
source bootstrap.env

CCF_INSTALL_IMAGE="container.repository.cloudera.com/awc/cloudera/ccf-install:2.0.0-b.25"

echo "${REGISTRY_PASSWORD}" | podman login container.repository.cloudera.com \
  -u "${REGISTRY_USERNAME}" --password-stdin

set -o pipefail

podman run -it --rm \
  -v "$(pwd)":/config \
  -v /opt/private-ca/ca.crt:/certs/ca.crt:ro \
  -v /opt/private-ca/ca.key:/certs/ca.key:ro \
  -v /etc/ssl/certs/ca-certificates.crt:/certs/ca-bundle.pem:ro \
  -v /root/.ssh/id_ed25519:/inputs/id_ed25519:ro,z \
  -v /root/.ssh/id_ed25519.pub:/inputs/id_ed25519.pub:ro,z \
  -e SSL_CERT_FILE=/certs/ca-bundle.pem \
  -e OS_CACERT=/certs/ca-bundle.pem \
  -e REQUESTS_CA_BUNDLE=/certs/ca-bundle.pem \
  --network host \
  "${CCF_INSTALL_IMAGE}" \
  --phase all \
  --non-interactive \
  --yes
```

- Resume if failed in stage `install-kubernetes`.

```bash
LOG="/tmp/install-kubernetes-$(date +%Y%m%d-%H%M%S).log"

podman run -it --rm \
  -v "$(pwd)":/config \
  -v /opt/private-ca/ca.crt:/certs/ca.crt:ro \
  -v /opt/private-ca/ca.key:/certs/ca.key:ro \
  -v /etc/ssl/certs/ca-certificates.crt:/certs/ca-bundle.pem:ro \
  -v /root/.ssh/id_ed25519:/inputs/id_ed25519:ro,z \
  -v /root/.ssh/id_ed25519.pub:/inputs/id_ed25519.pub:ro,z \
  -e SSL_CERT_FILE=/certs/ca-bundle.pem \
  -e OS_CACERT=/certs/ca-bundle.pem \
  -e REQUESTS_CA_BUNDLE=/certs/ca-bundle.pem \
  --network host \
  "${CCF_INSTALL_IMAGE}" \
  --phase install-kubernetes \
  --non-interactive \
  --yes 2>&1 | tee "$LOG"

echo "Log saved to: $PWD/$LOG"
```

### 2.2 Permit the router’s MAC address after the `provision-infra` stage

- This is the most unique network configuration in this **OpenStack-on-OpenStack** setup.

- Once the openstack router `ccf-cluster` has been successfully created, you will run into the following errors:

```console
[bootstrap] === phase [bootstrap-hosts] FAILED after 5m0s: servers did not become available within 5m0s; verify that the nodes are reachable through the bastion 10.129.81.134 ===
error: servers did not become available within 5m0s; verify that the nodes are reachable through the bastion 10.129.81.134
```
- Get the router ID.

```bash
root@ip-10-129-29-27:/opt/ccc-installation/ccf/ccf-lcm# /opt/ccc-installation/openstack-cli-admin router list
+--------------------------------------+-------------+--------+-------+----------------------------------+-------------+------+
| ID                                   | Name        | Status | State | Project                          | Distributed | HA   |
+--------------------------------------+-------------+--------+-------+----------------------------------+-------------+------+
| f88666b5-2793-4616-88fc-3b4f54fa2f50 | ccf-cluster | ACTIVE | UP    | f0b1da5f58ae4342895b86800ed88feb | False       | True |
+--------------------------------------+-------------+--------+-------+----------------------------------+-------------+------+
```

- Get the list of network agents.

```bash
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
```

- Locate the node with an HA State of "active," then log in to that node and execute the following commands.

```bash
root@ip-10-129-30-253:~# ip netns exec qrouter-f88666b5-2793-4616-88fc-3b4f54fa2f50 \
  ip -br address
lo               UNKNOWN        127.0.0.1/8 ::1/128 
ha-7a6b0516-14@if271 UP             169.254.195.133/18 169.254.0.206/24 
qg-704197bd-ad@if272 UP             10.129.81.215/22 10.129.81.134/32 fe80::f816:3eff:fecf:a53f/64 
qr-cb993aa8-9a@if273 UP             192.168.101.1/24 fe80::f816:3eff:fe12:5ff4/64 

root@ip-10-129-30-253:~# ip netns exec qrouter-f88666b5-2793-4616-88fc-3b4f54fa2f50 \
  ip link show qg-704197bd-ad
3: qg-704197bd-ad@if272: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9000 qdisc noqueue state UP mode DEFAULT group default qlen 1000
    link/ether fa:16:3e:cf:a5:3f brd ff:ff:ff:ff:ff:ff link-netnsid 0
```

- Permit the router’s MAC address for the upstream ports.

```bash
while read -r name instance; do
  openstack port set $instance \
    --allowed-address ip-address=10.129.80.0/22,mac-address=fa:16:3e:cf:a5:3f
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

### 2.3  The monitoring component does not trust the RGW's TLS certificate

- You will run into the following errors in namespace `monitoring`:
  - Mimir: `x509: certificate signed by unknown authority`
  - Tempo: `x509: certificate signed by unknown authority`
  - Loki: TLS certificate verification errors also occur when accessing S3 objects.

- The cluster already has the `taikun-ca-bundle` managed by `trust-manager`, but it is distributed based on namespace labels. You need to perform the following steps to resolve this issue.
  - 1. Created the `ccf-objectstore` Ingress in the `rook-ceph` namespace within the CCC environment. Used `awc-lab-ca` to issue a certificate for `objectstore.ccc.ecscloud.iopscloud.cloudera.com`, with the backend pointing to `rook-ceph-rgw-ceph-objectstore:8080`.

```bash
# Execute the following in the CCC cluster
kubectl --kubeconfig /etc/kubernetes/admin.conf apply -f - <<'EOF'
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: ccf-objectstore
  namespace: rook-ceph
  annotations:
    cert-manager.io/cluster-issuer: awc-lab-ca
spec:
  ingressClassName: ingress-traefik
  tls:
    - hosts:
        - objectstore.ccc.ecscloud.iopscloud.cloudera.com
      secretName: ccf-objectstore-tls
  rules:
    - host: objectstore.ccc.ecscloud.iopscloud.cloudera.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: rook-ceph-rgw-ceph-objectstore
                port:
                  number: 8080
EOF
```

  - 2. Verified access to the `cloudera` bucket via the new HTTPS endpoint using the S3 credentials designated for monitoring; the request returned an HTTP 200 status code. Validation of the Ingress certificate using the monitoring CA bundle was also successful.

  - 3. Restored the CA bundle injection for the `monitoring` namespace and added a label patch to the current `infra-controllers` Kustomization to prevent the label from being removed during the next reconciliation cycle.

```bash
# Execute the following in the CCF cluster
K=/opt/ccc-installation/ccf/ccf-lcm/.kubernetes-install/kubeconf
kubectl --kubeconfig "$K" label namespace monitoring \
  ccf.cloudera.com/inject-ca=true --overwrite

kubectl --kubeconfig "$K" -n flux-system patch \
  kustomization infra-controllers --type merge \
  -p '{
    "spec": {
      "patches": [{
        "target": {
          "version": "v1",
          "kind": "Namespace",
          "name": "monitoring"
        },
        "patch": "apiVersion: v1\nkind: Namespace\nmetadata:\n  name: monitoring\n  labels:\n    ccf.cloudera.com/inject-ca: \"true\"\n"
      }]
    }
  }'  
```

  - 4. Updated the S3 endpoints in the HelmReleases for Loki, Mimir, and Tempo to point to the new Ingress. Recreated two Mimir pods that were still running the old configuration and had failed to reach a ready state.

```bash
kubectl --kubeconfig "$K" -n monitoring patch helmrelease loki \
  --type merge \
  -p '{"spec":{"values":{"loki":{"storage":{"s3":{"endpoint":"objectstore.ccc.ecscloud.iopscloud.cloudera.com"}}}}}}'
kubectl --kubeconfig "$K" -n monitoring patch helmrelease mimir \
  --type merge \
  -p '{"spec":{"values":{"mimir":{"structuredConfig":{"common":{"storage":{"s3":{"endpoint":"objectstore.ccc.ecscloud.iopscloud.cloudera.com"}}}}}}}}'
kubectl --kubeconfig "$K" -n monitoring patch helmrelease tempo \
  --type merge \
  -p '{"spec":{"values":{"storage":{"trace":{"s3":{"endpoint":"objectstore.ccc.ecscloud.iopscloud.cloudera.com"}}}}}}'

kubectl --kubeconfig "$K" -n monitoring delete pod \
  mimir-compactor-0 mimir-store-gateway-0 --wait=false
```

- 5. Run **temporary HelmRelease patches** for the current chart versions, featuring the following:
  - For Loki, component-level `extraEnv` is used to bypass an issue where `global.extraEnv` is incorrectly injected into `envFrom` within the `backend` template.
  - For Mimir, a verified, functional global CA mount configuration is applied.
  - For Tempo, CA certificates are mounted on a per-component basis, while existing S3 credential environment variables are preserved.
  - All three are configured to point to the newly created and validated HTTPS endpoint for `ceph-objectstore`.

- please confirm that the `monitoring` Kustomization remains suspended and that the CA Bundle exists:

```bash
export KUBECONFIG=/opt/ccc-installation/ccf/ccf-lcm/.kubernetes-install/kubeconfig

kubectl -n flux-system get kustomization monitoring \
  -o jsonpath='{.spec.suspend}{"\n"}'

kubectl -n monitoring get configmap taikun-ca-bundle \
  -o jsonpath='{.data.ca-certificates\.crt}' | head -1

# The expected outputs are `true` and `-----BEGIN CERTIFICATE-----`, respectively.  
```

- Loki patch: 

```bash
# Note: The `read` mount is configured separately here because the `read` Deployment template currently in use does not have global mounts applied.
kubectl -n monitoring get helmrelease loki -o json |
  jq '
    .spec.values as $v |
    {
      spec: {
        values: (
          {
            global: {
              extraEnv: (
                ($v.global.extraEnv // [])
                | map(select(.name != "SSL_CERT_FILE"))
              ),
              extraVolumes: (
                (($v.global.extraVolumes // [])
                  | map(select(.name != "monitoring-ca-bundle")))
                + [{
                    name: "monitoring-ca-bundle",
                    configMap: {name: "taikun-ca-bundle"}
                  }]
              ),
              extraVolumeMounts: (
                (($v.global.extraVolumeMounts // [])
                  | map(select(.name != "monitoring-ca-bundle")))
                + [{
                    name: "monitoring-ca-bundle",
                    mountPath: "/etc/monitoring-ca",
                    readOnly: true
                  }]
              )
            },
            loki: {
              storage: {
                s3: {
                  endpoint: "objectstore.ccc.ecscloud.iopscloud.cloudera.com"
                }
              }
            }
          }
          +
          (
            reduce ["backend", "read", "write"][] as $c
              ({};
                .[$c] = {
                  extraEnv: (
                    (($v[$c].extraEnv // [])
                      | map(select(.name != "SSL_CERT_FILE")))
                    + [{
                        name: "SSL_CERT_FILE",
                        value: "/etc/monitoring-ca/ca-certificates.crt"
                      }]
                  )
                }
              )
          )
          +
          {
            read: {
              extraEnv: (
                (($v.read.extraEnv // [])
                  | map(select(.name != "SSL_CERT_FILE")))
                + [{
                    name: "SSL_CERT_FILE",
                    value: "/etc/monitoring-ca/ca-certificates.crt"
                  }]
              ),
              extraVolumes: (
                (($v.read.extraVolumes // [])
                  | map(select(.name != "monitoring-ca-bundle")))
                + [{
                    name: "monitoring-ca-bundle",
                    configMap: {name: "taikun-ca-bundle"}
                  }]
              ),
              extraVolumeMounts: (
                (($v.read.extraVolumeMounts // [])
                  | map(select(.name != "monitoring-ca-bundle")))
                + [{
                    name: "monitoring-ca-bundle",
                    mountPath: "/etc/monitoring-ca",
                    readOnly: true
                  }]
              )
            }
          }
        )
      }
    }
  ' |
  kubectl -n monitoring patch helmrelease loki \
    --type merge --patch-file /dev/stdin
```

- Mimir Patch:

```bash
# This command preserves the existing AWS/S3 credential references in `global.extraEnv` and only modifies the CA configuration for each component
kubectl -n monitoring get helmrelease mimir -o json |
  jq '
    .spec.values as $v |
    {
      spec: {
        values: {
          global: {
            extraEnv: (
              (($v.global.extraEnv // [])
                | map(select(.name != "SSL_CERT_FILE")))
              + [{
                  name: "SSL_CERT_FILE",
                  value: "/etc/monitoring-ca/ca-certificates.crt"
                }]
            ),
            extraVolumes: (
              (($v.global.extraVolumes // [])
                | map(select(.name != "monitoring-ca-bundle")))
              + [{
                  name: "monitoring-ca-bundle",
                  configMap: {name: "taikun-ca-bundle"}
                }]
            ),
            extraVolumeMounts: (
              (($v.global.extraVolumeMounts // [])
                | map(select(.name != "monitoring-ca-bundle")))
              + [{
                  name: "monitoring-ca-bundle",
                  mountPath: "/etc/monitoring-ca",
                  readOnly: true
                }]
            )
          },
          mimir: {
            structuredConfig: {
              common: {
                storage: {
                  s3: {
                    endpoint: "objectstore.ccc.ecscloud.iopscloud.cloudera.com"
                  }
                }
              }
            }
          }
        }
      }
    }
  ' |
  kubectl -n monitoring patch helmrelease mimir \
    --type merge --patch-file /dev/stdin
```

- Tempo Patch:

```bash
kubectl -n monitoring get helmrelease tempo -o json |
  jq '
    .spec.values as $v |
    {
      spec: {
        values: (
          {
            storage: {
              trace: {
                s3: {
                  endpoint: "objectstore.ccc.ecscloud.iopscloud.cloudera.com"
                }
              }
            }
          }
          +
          (
            reduce [
              "compactor",
              "distributor",
              "ingester",
              "querier",
              "queryFrontend",
              "metricsGenerator"
            ][] as $c
              ({};
                .[$c] = {
                  extraEnv: (
                    (($v[$c].extraEnv // [])
                      | map(select(.name != "SSL_CERT_FILE")))
                    + [{
                        name: "SSL_CERT_FILE",
                        value: "/etc/monitoring-ca/ca-certificates.crt"
                      }]
                  ),
                  extraVolumes: (
                    (($v[$c].extraVolumes // [])
                      | map(select(.name != "monitoring-ca-bundle")))
                    + [{
                        name: "monitoring-ca-bundle",
                        configMap: {name: "taikun-ca-bundle"}
                      }]
                  ),
                  extraVolumeMounts: (
                    (($v[$c].extraVolumeMounts // [])
                      | map(select(.name != "monitoring-ca-bundle")))
                    + [{
                        name: "monitoring-ca-bundle",
                        mountPath: "/etc/monitoring-ca",
                        readOnly: true
                      }]
                  )
                }
              )
          )
        )
      }
    }
  ' |
  kubectl -n monitoring patch helmrelease tempo \
    --type merge --patch-file /dev/stdin
```

- Trigger reconcile and check

```bash
TOKEN="$(date +%s)"

for hr in loki mimir tempo; do
  kubectl -n monitoring annotate helmrelease "$hr" \
    --overwrite \
    "reconcile.fluxcd.io/requestedAt=$TOKEN" \
    "reconcile.fluxcd.io/resetAt=$TOKEN"
done

kubectl -n monitoring get helmrelease loki mimir tempo -w
```

## 3. Post-installation tasks

### 3.1 Manually create CCF DNS entries

- Get the Traefik load balancer IP:
  
```bash
export KUBECONFIG=/opt/ccc-installation/ccf/ccf-lcm/.kubernetes-install/kubeconfig
TRAEFIK_LB_IP="$(kubectl get svc -n traefik traefik -o jsonpath='{.status.loadBalancer.ingress[0].ip}')"
echo "${TRAEFIK_LB_IP}"

# Expected result:
# 10.129.82.58
```

- Log in to the FreeIPA Server and add A records using the `ipa` command.

```bash
ssh centos@ip-10-129-80-140.iopscloud.cloudera.com
```

```bash  
ipa dnszone-add ccf.ecscloud.iopscloud.cloudera.com
ipa dnsrecord-add ccf.ecscloud.iopscloud.cloudera.com. '*' --a-rec=10.129.82.58
```
- Validate:

```bash
dig +short app.ccf.ecscloud.iopscloud.cloudera.com A

# Expected result:
# 10.129.82.58
```

- List the Ingress resources and their addresses.

```bash
kubectl get ingress -A
```

### 3.2 Add a separate DNS forwarding block for ConfigMap `nodelocaldns`

- When NodeLocal DNS receives a query for `*.ccf.ecscloud.iopscloud.cloudera.com`, it forwards the request to `10.129.80.140`.

```bash
export KUBECONFIG=/opt/ccc-installation/ccf/ccf-lcm/.kubernetes-install/kubeconfig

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

- Review the new configuration.

```bash
kubectl -n kube-system get configmap nodelocaldns \
  -o jsonpath='{.data.Corefile}'
```

- Verify from an existing Pod in the Tekton namespace:

```bash
kubectl -n tekton exec terraform-db-pg-db-pgbouncer-784bf4ccbd-cfvf2 -- \
  getent ahostsv4 api.ccf.ecscloud.iopscloud.cloudera.com
```

### 3.3 Verify the Cloudera Cloud Factory installation

- Confirm that the Flux source and the Kustomizations reconcile.

```bash
kubectl get ocirepository -n flux-system
# NAME          URL                                                               READY   STATUS                                                                                                             AGE
# flux-system   oci://container.repository.cloudera.com/awc/cloudera/taikun/ccf   True    stored artifact for digest '2.0.0-b.369@sha256:8fe4bc237c5087d73b123a6bd8f4d0b660a4f2fede6a5c5a4244e5f51a8ae8f3'   11d

kubectl get kustomization -n flux-system
# The OCIRepository and the flux-system, infra-controllers, infra-configs, and monitoring Kustomizations report True in the READY column.
# NAME                 AGE   READY   STATUS
# apps                 11d   True    Applied revision: 2.0.0-b.369@sha256:8fe4bc237c5087d73b123a6bd8f4d0b660a4f2fede6a5c5a4244e5f51a8ae8f3
# ccf-metering         11d           
# ccf-metering-infra   11d           
# cert-issuer          11d   True    Applied revision: 2.0.0-b.369@sha256:8fe4bc237c5087d73b123a6bd8f4d0b660a4f2fede6a5c5a4244e5f51a8ae8f3
# flux                 11d   True    Applied revision: 2.0.0-b.369@sha256:8fe4bc237c5087d73b123a6bd8f4d0b660a4f2fede6a5c5a4244e5f51a8ae8f3
# flux-system          11d   True    Applied revision: 2.0.0-b.369@sha256:8fe4bc237c5087d73b123a6bd8f4d0b660a4f2fede6a5c5a4244e5f51a8ae8f3
# infra-configs        11d   True    Applied revision: 2.0.0-b.369@sha256:8fe4bc237c5087d73b123a6bd8f4d0b660a4f2fede6a5c5a4244e5f51a8ae8f3
# infra-controllers    11d   True    Applied revision: 2.0.0-b.369@sha256:8fe4bc237c5087d73b123a6bd8f4d0b660a4f2fede6a5c5a4244e5f51a8ae8f3
# monitoring           11d   False   health check failed after 377.944555ms: failed early due to stalled resources: [HelmRelease/monitoring/loki status: 'Failed']
# tekton               11d   True    Applied revision: 2.0.0-b.369@sha256:8fe4bc237c5087d73b123a6bd8f4d0b660a4f2fede6a5c5a4244e5f51a8ae8f3
# tekton-config        11d   True    Applied revision: 2.0.0-b.369@sha256:8fe4bc237c5087d73b123a6bd8f4d0b660a4f2fede6a5c5a4244e5f51a8ae8f3
# tekton-dashboard     11d   True    Applied revision: 2.0.0-b.369@sha256:8fe4bc237c5087d73b123a6bd8f4d0b660a4f2fede6a5c5a4244e5f51a8ae8f3
# tekton-operator      11d   True    Applied revision: 2.0.0-b.369@sha256:8fe4bc237c5087d73b123a6bd8f4d0b660a4f2fede6a5c5a4244e5f51a8ae8f3
# vars                 11d   True    Applied revision: 2.0.0-b.369@sha256:8fe4bc237c5087d73b123a6bd8f4d0b660a4f2fede6a5c5a4244e5f51a8ae8f3
# versions             11d   True    Applied revision: 2.0.0-b.369@sha256:8fe4bc237c5087d73b123a6bd8f4d0b660a4f2fede6a5c5a4244e5f51a8ae8f3
```

- Confirm that the Cloudera Cloud Factory Pods are running.

```bash
# The database Pods and the taikun-api Pod report Running, and the database migration Job reports Completed.
kubectl get pods -n taikun
```

- Confirm that the certificate issuer is ready.

```bash
# An issuer that is not ready causes Traefik to serve its own default certificate instead of the Cloudera Cloud Factory certificate.
kubectl get clusterissuer
NAME                 READY   AGE
eksproxy-ca-issuer   True    11d
letsencrypt          True    11d
selfsigned-issuer    True    11d
```bash

- Confirm that cert-manager has issued the certificates.

```bash
kubectl get certificate -A \
  -o custom-columns='NAMESPACE:.metadata.namespace,NAME:.metadata.name,READY:.status.conditions[?(@.type=="Ready")].status,SECRET:.spec.secretName,ISSUER:.spec.issuerRef.name,KIND:.spec.issuerRef.kind'
# Every certificate reports True in the READY column.
# NAMESPACE          NAME                                        READY   SECRET                                       ISSUER                          KIND
# cert-manager       eksproxy-ca                                 True    eksproxy-ca-secret                           selfsigned-issuer               ClusterIssuer
# cert-manager       trust-manager                               True    trust-manager-tls                            trust-manager                   Issuer
# monitoring         grafana-db-pg-db-cluster-ca-cert            True    grafana-db-pg-db-cluster-ca-cert             grafana-db-pg-db-ca-issuer      Issuer
# monitoring         grafana-db-pg-db-cluster-cert               True    grafana-db-pg-db-cluster-cert                grafana-db-pg-db-tls-issuer     Issuer
# monitoring         grafana-db-pg-db-grafana-db-vxj5-cert       True    grafana-db-pg-db-grafana-db-vxj5-certs       grafana-db-pg-db-tls-issuer     Issuer
# monitoring         grafana-db-pg-db-pgbackrest-client-cert     True    grafana-db-pg-db-pgbackrest-client-tls       grafana-db-pg-db-tls-issuer     Issuer
# monitoring         grafana-db-pg-db-pgbackrest-repo-cert       True    grafana-db-pg-db-pgbackrest-repo-tls         grafana-db-pg-db-tls-issuer     Issuer
# monitoring         grafana-db-pg-db-pgbouncer-cert             True    grafana-db-pg-db-pgbouncer-frontend-tls      grafana-db-pg-db-tls-issuer     Issuer
# monitoring         grafana-general-tls                         True    grafana-general-tls                          letsencrypt                     ClusterIssuer
# taikun             ccf-openbao-internal-cert                   True    ccf-openbao-tls                              eksproxy-ca-issuer              ClusterIssuer
# taikun             openbao-db-pg-db-cluster-ca-cert            True    openbao-db-pg-db-cluster-ca-cert             openbao-db-pg-db-ca-issuer      Issuer
# taikun             openbao-db-pg-db-cluster-cert               True    openbao-db-pg-db-cluster-cert                openbao-db-pg-db-tls-issuer     Issuer
# taikun             openbao-db-pg-db-openbao-db-ct8z-cert       True    openbao-db-pg-db-openbao-db-ct8z-certs       openbao-db-pg-db-tls-issuer     Issuer
# taikun             openbao-db-pg-db-openbao-db-kgw5-cert       True    openbao-db-pg-db-openbao-db-kgw5-certs       openbao-db-pg-db-tls-issuer     Issuer
# taikun             openbao-db-pg-db-openbao-db-v62w-cert       True    openbao-db-pg-db-openbao-db-v62w-certs       openbao-db-pg-db-tls-issuer     Issuer
# taikun             openbao-db-pg-db-pgbackrest-client-cert     True    openbao-db-pg-db-pgbackrest-client-tls       openbao-db-pg-db-tls-issuer     Issuer
# taikun             openbao-db-pg-db-pgbackrest-repo-cert       True    openbao-db-pg-db-pgbackrest-repo-tls         openbao-db-pg-db-tls-issuer     Issuer
# taikun             openbao-db-pg-db-pgbouncer-cert             True    openbao-db-pg-db-pgbouncer-frontend-tls      openbao-db-pg-db-tls-issuer     Issuer
# taikun             taikun-db-pg-db-cluster-ca-cert             True    taikun-db-pg-db-cluster-ca-cert              taikun-db-pg-db-ca-issuer       Issuer
# taikun             taikun-db-pg-db-cluster-cert                True    taikun-db-pg-db-cluster-cert                 taikun-db-pg-db-tls-issuer      Issuer
# taikun             taikun-db-pg-db-pgbackrest-client-cert      True    taikun-db-pg-db-pgbackrest-client-tls        taikun-db-pg-db-tls-issuer      Issuer
# taikun             taikun-db-pg-db-pgbackrest-repo-cert        True    taikun-db-pg-db-pgbackrest-repo-tls          taikun-db-pg-db-tls-issuer      Issuer
# taikun             taikun-db-pg-db-pgbouncer-cert              True    taikun-db-pg-db-pgbouncer-frontend-tls       taikun-db-pg-db-tls-issuer      Issuer
# taikun             taikun-db-pg-db-taikun-db-k4zn-cert         True    taikun-db-pg-db-taikun-db-k4zn-certs         taikun-db-pg-db-tls-issuer      Issuer
# taikun             taikun-db-pg-db-taikun-db-ppdq-cert         True    taikun-db-pg-db-taikun-db-ppdq-certs         taikun-db-pg-db-tls-issuer      Issuer
# taikun             taikun-db-pg-db-taikun-db-vgpz-cert         True    taikun-db-pg-db-taikun-db-vgpz-certs         taikun-db-pg-db-tls-issuer      Issuer
# taikun             taikun-vault-internal-cert                  True    taikun-vault-tls                             eksproxy-ca-issuer              ClusterIssuer
# taikun             timescale-db-pg-db-cluster-ca-cert          True    timescale-db-pg-db-cluster-ca-cert           timescale-db-pg-db-ca-issuer    Issuer
# taikun             timescale-db-pg-db-cluster-cert             True    timescale-db-pg-db-cluster-cert              timescale-db-pg-db-tls-issuer   Issuer
# taikun             timescale-db-pg-db-pgbackrest-client-cert   True    timescale-db-pg-db-pgbackrest-client-tls     timescale-db-pg-db-tls-issuer   Issuer
# taikun             timescale-db-pg-db-pgbackrest-repo-cert     True    timescale-db-pg-db-pgbackrest-repo-tls       timescale-db-pg-db-tls-issuer   Issuer
# taikun             timescale-db-pg-db-pgbouncer-cert           True    timescale-db-pg-db-pgbouncer-frontend-tls    timescale-db-pg-db-tls-issuer   Issuer
# taikun             timescale-db-pg-db-timescale-db-nrpm-cert   True    timescale-db-pg-db-timescale-db-nrpm-certs   timescale-db-pg-db-tls-issuer   Issuer
# taikun             timescale-db-pg-db-timescale-db-tfkp-cert   True    timescale-db-pg-db-timescale-db-tfkp-certs   timescale-db-pg-db-tls-issuer   Issuer
# taikun             timescale-db-pg-db-timescale-db-zxvl-cert   True    timescale-db-pg-db-timescale-db-zxvl-certs   timescale-db-pg-db-tls-issuer   Issuer
# taikun             tls-cert-ccf-mailbox                        True    tls-cert-ccf-mailbox                         letsencrypt                     ClusterIssuer
# taikun             tls-cert-ccf-mcp                            True    tls-cert-ccf-mcp                             letsencrypt                     ClusterIssuer
# taikun             tls-cert-taikun                             True    tls-cert-taikun                              letsencrypt                     ClusterIssuer
# taikun             tls-cert-taikun-ui                          True    tls-cert-taikun-ui                           letsencrypt                     ClusterIssuer
# taikun             tls-selfcert-eksproxy-ca                    True    tls-selfcert-eksproxy-ca                     eksproxy-ca-issuer              ClusterIssuer
# tekton-pipelines   tls-cert-tekton-dashboard                   True    tls-cert-tekton-dashboard                    letsencrypt                     ClusterIssuer
# tekton             terraform-db-pg-db-cluster-ca-cert          True    terraform-db-pg-db-cluster-ca-cert           terraform-db-pg-db-ca-issuer    Issuer
# tekton             terraform-db-pg-db-cluster-cert             True    terraform-db-pg-db-cluster-cert              terraform-db-pg-db-tls-issuer   Issuer
# tekton             terraform-db-pg-db-pgbackrest-client-cert   True    terraform-db-pg-db-pgbackrest-client-tls     terraform-db-pg-db-tls-issuer   Issuer
# tekton             terraform-db-pg-db-pgbackrest-repo-cert     True    terraform-db-pg-db-pgbackrest-repo-tls       terraform-db-pg-db-tls-issuer   Issuer
# tekton             terraform-db-pg-db-pgbouncer-cert           True    terraform-db-pg-db-pgbouncer-frontend-tls    terraform-db-pg-db-tls-issuer   Issuer
# tekton             terraform-db-pg-db-terraform-db-tlms-cert   True    terraform-db-pg-db-terraform-db-tlms-certs   terraform-db-pg-db-tls-issuer   Issuer
```

- Confirm that every Cloudera Cloud Factory host has an Ingress address.

```bash
kubectl get ingress -A
# Each Cloudera Cloud Factory host is listed with the external address of the Ingress controller.
# NAMESPACE          NAME                            CLASS     HOSTS                                           ADDRESS        PORTS     AGE
# monitoring         kube-prometheus-stack-grafana   traefik   grafana.ccf.ecscloud.iopscloud.cloudera.com     10.129.82.58   80, 443   11d
# taikun             ccf-mailbox                     traefik   mailbox.ccf.ecscloud.iopscloud.cloudera.com     10.129.82.58   80, 443   11d
# taikun             ccf-mcp                         traefik   mcp.ccf.ecscloud.iopscloud.cloudera.com         10.129.82.58   80, 443   11d
# taikun             taikun-api                      traefik   api.ccf.ecscloud.iopscloud.cloudera.com         10.129.82.58   80, 443   11d
# taikun             taikun-console                  traefik   api.ccf.ecscloud.iopscloud.cloudera.com         10.129.82.58   80, 443   11d
# taikun             taikun-eksproxy                 traefik   eks-proxy.ccf.ecscloud.iopscloud.cloudera.com   10.129.82.58   80, 443   11d
# taikun             taikun-ui                       traefik   app.ccf.ecscloud.iopscloud.cloudera.com         10.129.82.58   80, 443   11d
# tekton-pipelines   tekton-dashboard                traefik   tekton.ccf.ecscloud.iopscloud.cloudera.com      10.129.82.58   80, 443   11d
```

### 3.4 Extract CCF application credentials

- Obtain initial credentials:

```bash
export KUBECONFIG=/opt/ccc-installation/ccf/ccf-lcm/.kubernetes-install/kubeconfig
kubectl get helmrelease taikun-api -n taikun -o jsonpath='{.spec.values.conf.api.BootstrapConfig}' | jq .
# Expected result:
# {
#   "Email": "changeme@taikun.poc",
#   "Enabled": true,
#   "LicenseFilePath": "/app/license/license.txt",
#   "OrganizationFullName": "changeme",
#   "OrganizationName": "changeme",
#   "User": "changeme"
# } 
```

- The passwords will only appear in the bootstrap logs.

```console
/tmp/install-kubernetes-20261213-102055.log:[bootstrap] CCF bootstrap admin password: y6lHHAQ^8J-9+*xq
/tmp/install-kubernetes-20261213-102055.log:[bootstrap] Grafana admin credentials — user: admin  password: rKN0yFtHbyRr0WX8
```

### 3.5 Log in to the Cloudera Cloud Factory web interface

- When logging in at the CCF application URL: [https://app.ccf.ecscloud.iopscloud.cloudera.com/login](https://app.ccf.ecscloud.iopscloud.cloudera.com/login)
1. Enter the `OrganizationName` value in the **Domain Name** field.
2. Click **Use email and password**. Do not use **Sign in with SSO**; SSO is not configured for the initial bootstrap login.
3. Enter the `Email` and `Password` values from the bootstrap credentials.

![](../../assets/images/awc/ccf007.png)

![](../../assets/images/awc/ccf008.png)

- Grafana UI: [https://grafana.ccf.ecscloud.iopscloud.cloudera.com/](https://grafana.ccf.ecscloud.iopscloud.cloudera.com/)

![](../../assets/images/awc/ccf006.png)

![](../../assets/images/awc/ccf014.png)

- Artifact Hub: [https://hub.ccf.ecscloud.iopscloud.cloudera.com/](https://hub.ccf.ecscloud.iopscloud.cloudera.com/)

![](../../assets/images/awc/ccf001.png)

### 3.6 Rename the domain/organization/user/e-mail/password

- After logging in, open domain details and set domain name to **`feng`**.

![](../../assets/images/awc/ccf009.png)

![](../../assets/images/awc/ccf010.png)

- Open organization details. Click **Update** and update the organization name to: **`feng`**.

![](../../assets/images/awc/ccf011.png)

- Open the user details page. Click **Update** and update the user name to: **`feng`**.

![](../../assets/images/awc/ccf012.png)

- Click the user icon in the top-right corner to update email address and password.

![](../../assets/images/awc/ccf013.png)

- Log out and log back in. Use domain **`feng`** and the bootstrap email/password from the beginning.

### 3.7 Configure the global container registry

- Add Cloudera registry `container.repository.cloudera.com/awc` with credentials from `/opt/ccc-installation/creds/paywall.txt` (same username/password as in `bootstrap.env`). 

- Download the certificate returned by the server

```bash
openssl s_client \
  -connect container.repository.cloudera.com:443 \
  -servername container.repository.cloudera.com \
  -showcerts </dev/null 2>/dev/null \
  | awk '/-----BEGIN CERTIFICATE-----/{n++} n>=2{print}' \
  | sed -n '/-----BEGIN CERTIFICATE-----/,/-----END CERTIFICATE-----/p' \
  > cloudera-ca.pem
```

- Activate the registry.

![](../../assets/images/awc/ccf015.png)


### 3.8 Add a Cloudera Cloud Core cloud credential in CCF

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


### 3.9 Access the Tekton dashboard

- Extract credential from secret `tekton-dashboard-basic-auth-cred`.

  ```bash
  export KUBECONFIG=/opt/ccc-installation/ccf/ccf-lcm/.kubernetes-install/kubeconfig
  kubectl get secret tekton-dashboard-basic-auth-cred -n tekton -o json \
    | jq -r '.data | to_entries[] | "\(.key): \(.value | @base64d)"'
  ```

- log in [https://tekton.ccf.ecscloud.iopscloud.cloudera.com](https://tekton.ccf.ecscloud.iopscloud.cloudera.com).

![](../../assets/images/awc/ccf019.png)


## 4. Troubleshooting Reference

### issue 1. Vault itself is in a "sealed" state

- Errors
  - The containers in all three Vault pods are running, but **Vault itself is in a "sealed" state**; consequently, the readiness probes fail, showing `0/1 Running`.

- Root Cause
  - This indicates that Vault is **already initialized** and currently uses the manual Shamir unseal process; you will need any 3 of the 5 originally generated unseal keys to unseal each instance.

  ```bash
  kubectl -n taikun exec taikun-vault-0 -- vault status
  ```

  ```text
  Seal Type       shamir
  Initialized     true
  Sealed          true
  Total Shares    5
  Threshold       3
  Unseal Progress 0/3
  Storage Type    raft
  ```

- Solution
  - Check `/opt/ccc-installation/ccf/ccf-lcm/.secrets-vault-init.json` to retrieve the `unseal_keys_b64`.

  ```bash
  export KUBECONFIG=/opt/ccc-installation/ccf/ccf-kubeconfig.yaml
  
  # Execute the following 3 times for each Pod, providing a different unseal key each time.
  kubectl -n taikun exec -it taikun-vault-0 -- vault operator unseal
  kubectl -n taikun exec -it taikun-vault-1 -- vault operator unseal
  kubectl -n taikun exec -it taikun-vault-2 -- vault operator unseal
  ```

### issue 2. HTTP access denied: user 'taikun' - invalid credentials

- Errors
  - RabbitMQ has started on `rabbitmq-0`, but the readiness probe is receiving an HTTP 401 error when accessing the management API. The RabbitMQ logs provide further clarification:

  ```text  
  HTTP access denied: user 'taikun' - invalid credentials
  ```
- Root Cause
  - The node hosting CoreDNS uses two upstream DNS servers: 10.129.80.140, which can resolve internal Nova domain names, and 172.17.64.15, which returns NXDOMAIN.

- Solution
  - First, back up the current CoreDNS ConfigMap, then update the `Corefile` using `kubectl patch`.

  ```bash
  export KUBECONFIG=/opt/ccc-installation/ccf/ccf-kubeconfig.yaml
  
  kubectl -n kube-system get configmap coredns -o yaml \
    > /tmp/csk-coredns-before-20261202.yaml
  
  kubectl -n kube-system patch configmap coredns --type=merge -p '{
    "data": {
      "Corefile": "ccc.ecscloud.iopscloud.cloudera.com:53 {\n    errors\n    cache 30\n    forward . 10.129.80.140\n}\n.:53 {\n    errors\n    health {\n        lameduck 10s\n      }\n    ready\n    kubernetes cluster.local in-addr.arpa ip6.arpa {\n        pods insecure\n        fallthrough in-addr.arpa ip6.arpa\n        ttl 30\n    }\n      prometheus 0.0.0.0:9153\n    forward . /etc/resolv.conf\n    cache 30\n    loop\n    reload\n    loadbalance\n}"
    }
  }'
  ```
  
  The following passage has been added at the beginning:
  
  ```text
  ccc.ecscloud.iopscloud.cloudera.com:53 {
      errors
      cache 30
      forward . 10.129.80.140
  }
  ```

### issue 3. failed to verify certificate: x509: certificate signed by unknown authority

- Errors
  - When `taikun-api` calls Keystone to obtain an authentication token, it does not trust Keystone’s self-signed certificate. Consequently, CCF is unable to retrieve OpenStack projects and regions, rendering the corresponding drop-down menus on the CCF UI non-functional.

  ```bash
  kubectl -n taikun logs \
    -l app=taikun-api \
    --since=3h \
    --max-log-requests=10 |
    grep -E 'OpenStack API error|certificate signed by unknown authority'
  ```

  ```text
  [03:21:32 ERR] OpenStack API error: Post "https://keystone.ccc.ecscloud.iopscloud.cloudera.com/v3/auth/tokens": tls: failed to verify certificate: x509: certificate signed by unknown authority
  ```

- Root Cause
  - `taikun-ca-bundle` did not originally include the Keystone certificate for CCC.

- Solution
  - Create a Secret containing the CCC certificate and add the `trust-manager` label:

  ```bash
  export KUBECONFIG=/opt/ccc-installation/ccf/ccf-kubeconfig.yaml
  
  kubectl -n cert-manager create secret generic ccc-keystone-ca-bundle \
    --from-file=tls.crt=/opt/ccc-installation/tls/ccc/ccc-wildcard.crt \
    --dry-run=client -o json |
    jq '.metadata.labels={"ccf.cloudera.com/ca-bundle":"true"}' |
    kubectl apply -f -
  ```

  - trust-manager automatically updates the bundle; verification is performed as follows:

  ```bash
  kubectl -n taikun get configmap taikun-ca-bundle -o json |
    jq -j '.data["ca-certificates.crt"]' |
    openssl verify \
      -no-CApath \
      -no-CAstore \
      -CAfile /dev/stdin \
      -verify_hostname keystone.ccc.ecscloud.iopscloud.cloudera.com \
      /opt/ccc-installation/tls/ccc/ccc-wildcard.crt
  ```
  
  ```text
  /opt/ccc-installation/tls/ccc/ccc-wildcard.crt: OK
  ```

  - Perform a rolling restart of the clients and wait for the updates to complete:

  ```bash
  kubectl -n taikun rollout restart deployment/openstack-web-client
  kubectl -n taikun rollout status deployment/openstack-web-client --timeout=120s
  ```

### issue 4. CPU does not support x86-64-v3

- Errors
  - The HelmRelease `percona-pg-operator` failed to run.

  ```bash
  kubectl -n pg-operator logs percona-pg-operator-84b8f69d99-qjr5v
  ```

  ```text
  Fatal glibc error: CPU does not support x86-64-v3
  ```  

- Root Cause
  - The current `cpu_models` for Nova Compute need to be changed to `Haswell-noTSX-IBRS`.

- Solution
  - Please see [rebuilding-nova-compute-pods](https://fxu1024.github.io/docs/awc/ccc_installation/#16-rebuilding-nova-compute-pods).


### issue 5. The remote certificate is invalid because of errors in the certificate chain: UntrustedRoot 

- Errors
  - The pod `taikun-alert-poller` logs show an error: The remote certificate is invalid because of errors in the certificate chain: UntrustedRoot

- Root Cause
  - The rules above indicate that Kyverno matches the following two types of Pods:
  1. Pods that carry the label `ccf.cloudera.com/inject-ca: "true"` (namespace labels are not considered).
  2. Pods in the `tekton` namespace that carry the label `app.kubernetes.io/managed-by: tekton-pipelines`.

  ```bash
  root@ip-10-129-80-144:~# kubectl get clusterpolicy inject-ca-bundle -o jsonpath='{range .spec.rules[*]}{.name}{"\n"}{.match}{"\n\n"}{end}'
  inject-ca-bundle
  {"any":[{"resources":{"kinds":["Pod"],"selector":{"matchLabels":{"ccf.cloudera.com/inject-ca":"true"}}}},{"resources":{"kinds":["Pod"],"namespaces":["tekton"],"selector":{"  matchLabels":{"app.kubernetes.io/managed-by":"tekton-pipelines"}}}}]}
  ```

- Solution
  - Configure Ingress to use an issuer already trusted by the bundle. The easiest approach is to use the existing `eksproxy-ca-issuer`, as its CA is already included in the trust store.

  ```bash
  for i in hub taikun-api taikun-console taikun-ui; do
    kubectl -n taikun annotate ingress $i cert-manager.io/cluster-issuer=eksproxy-ca-issuer --overwrite
  done
  kubectl -n tekton-pipelines annotate ingress tekton-dashboard cert-manager.io/cluster-issuer=eksproxy-ca-issuer --overwrite
  kubectl -n taikun delete certificaterequest --all
  kubectl get certificate -A
  ```