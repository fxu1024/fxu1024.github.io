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

- Continue from the completed [CSK installation](https://fxu1024.github.io/docs/awc/csk_installation/).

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

- Create the [wildcard records](https://fxu1024.github.io/docs/awc/ccf_installation/#6-manually-create-ccc-dns-entries) to covers all service hostnames.

- [Self-signed wildcard certificates](https://fxu1024.github.io/docs/awc/ccf_installation/#5-apply-customer-tls-secrets):

|File|Path on CCC Node 1|
|CCF certificate|/opt/ccc-installation/tls/ccf/ccf.ecscloud.iopscloud.cloudera.com.key|
|CCF private key|/opt/ccc-installation/tls/ccf/ccf.ecscloud.iopscloud.cloudera.com.pem|

## 2. Load CCF database backup credentials

- Use access key, secret key, and bucket in `bootstrap.env`. CCF needs public
hostname `rgw.ccc.ecscloud.iopscloud.cloudera.com` (not the internal RadosGW
URL). Region: **`default`**.

  ```bash
  ls -l /opt/ccc-installation/credentials/ccf-s3-credentials.yaml
  head -n 6 /opt/ccc-installation/credentials/ccf-s3-credentials.yaml
  ```

## 3. Create `bootstrap.env`

- `bootstrap.env` provides environment variables for CCF installation.

  ```bash
  mkdir -p /opt/ccc-installation/ccf/ccf-lcm
  cd /opt/ccc-installation/ccf/ccf-lcm
  
  export KUBECONFIG=/opt/ccc-installation/ccf/ccf-kubeconfig.yaml
  DEFAULT_HOST_IP="$(kubectl get node feng-csk-control-plane-1 -o jsonpath='{.status.addresses[?(@.type=="InternalIP")].address}')"
  echo "${DEFAULT_HOST_IP}/32"
  ```
  
  ```bash
  PAYWALL_CREDS=/opt/ccc-installation/creds/paywall.txt
  CONTAINER_REGISTRY_USERNAME="$(sed -n '1p' "${PAYWALL_CREDS}")"
  CONTAINER_REGISTRY_PASSWORD="$(sed -n '2p' "${PAYWALL_CREDS}")"
  ```
  
  ```bash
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
  FLUX_OCI_URL="oci://container.repository.cloudera.com/cloudera/taikun/flux-latest"
  FLUX_OCI_TAG="1.0.0-b23"
  DNS_PROVIDER="none"
  REGISTRY_SERVER="container.repository.cloudera.com"
  REGISTRY_USERNAME="${CONTAINER_REGISTRY_USERNAME}"
  REGISTRY_PASSWORD="${CONTAINER_REGISTRY_PASSWORD}"
  SECRET_S3_ACCESS_KEY="${S3_ACCESS_KEY}"
  SECRET_S3_SECRET_KEY="${S3_SECRET_KEY}"
  BASE_HOST="${CCF_BASE_HOST}"
  CLUSTER_VAR_default_host="${DEFAULT_HOST_IP}/32"
  CLUSTER_VAR_storage_class="block-storage"
  CLUSTER_VAR_dns_server_first="10.129.80.140"
  CLUSTER_VAR_dns_server_second="172.17.64.15"
  CLUSTER_VAR_db_s3_backup_repo_endpoint="${S3_ENDPOINT}"
  CLUSTER_VAR_db_s3_backup_repo_region="${S3_REGION}"
  CLUSTER_VAR_db_s3_backup_repo_bucket="${S3_BUCKET}"
  CLUSTER_VAR_taikun_ui_host="app-latest.ccf.ecscloud.iopscloud.cloudera.com"
  CLUSTER_VAR_taikun_api_host="api-latest.ccf.ecscloud.iopscloud.cloudera.com"
  CLUSTER_VAR_artifacthub_host="hub-latest.ccf.ecscloud.iopscloud.cloudera.com"
  CLUSTER_VAR_grafana_host="grafana-latest.ccf.ecscloud.iopscloud.cloudera.com"
  CLUSTER_VAR_prometheus_host="prometheus-latest.ccf.ecscloud.iopscloud.cloudera.com"
  CLUSTER_VAR_taikun_eks_proxy_host="eks-proxy-latest.ccf.ecscloud.iopscloud.cloudera.com"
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

## 4. Run the CCF installer

- Start a tmux session

  ```bash
  tmux new -s ccf-install
  ```
  
  ```bash
  cd /opt/ccc-installation/ccf/ccf-lcm
  source bootstrap.env
  
  CCF_INSTALL_IMAGE="container.repository.cloudera.com/cloudera/ccf-install:1.0.0-b6"
  CA_BUNDLE="/etc/ssl/certs/ca-certificates.crt"
  
  echo "${REGISTRY_PASSWORD}" | podman login container.repository.cloudera.com \
    -u "${REGISTRY_USERNAME}" --password-stdin
  
  podman run -it --rm \
    -v "$(pwd)":/config \
    -v /opt/ccc-installation/ccf/ccf-kubeconfig.yaml:/root/.kube/config:ro \
    -v "${CA_BUNDLE}:/etc/ssl/certs/ca-certificates.crt:ro" \
    -e OS_CACERT=/etc/ssl/certs/ca-certificates.crt \
    -e REQUESTS_CA_BUNDLE=/etc/ssl/certs/ca-certificates.crt \
    --network host \
    "${CCF_INSTALL_IMAGE}" \
    --non-interactive \
    --yes
  ```
  
  - If the `rabbitmq` HelmRelease remains in an "Unknown: reconciliation in progress" state, please see [issue 2](https://fxu1024.github.io/docs/awc/ccf_installation/#issue-2-http-access-denied-user-taikun---invalid-credentials).


## 5. Apply customer TLS secrets

  - Run **after** the CCF installer finishes. One Sectigo cert covers all CCF ingress hostnames — create each TLS Secret from the same PEM files:
  
  ```bash
  mkdir -p /opt/ccc-installation/tls/ccf
  
  openssl req -newkey rsa:4096 \
    -nodes -sha256 -x509 -days 3650 \
    -keyout /opt/ccc-installation/tls/ccf/ccf.ecscloud.iopscloud.cloudera.com.key \
    -out /opt/ccc-installation/tls/ccf/ccf.ecscloud.iopscloud.cloudera.com.pem \
    -subj "/CN=*.ccf.ecscloud.iopscloud.cloudera.com" \
    -addext "subjectAltName=DNS:*.ccf.ecscloud.iopscloud.cloudera.com"
  
  export KUBECONFIG=/opt/ccc-installation/ccf/ccf-kubeconfig.yaml
  CCF_CERT="/opt/ccc-installation/tls/ccf/ccf.ecscloud.iopscloud.cloudera.com.pem"
  CCF_KEY="/opt/ccc-installation/tls/ccf/ccf.ecscloud.iopscloud.cloudera.com.key"
  chmod 600 "${CCF_KEY}"
  
  kubectl wait --for=jsonpath='{.status.phase}'=Active namespace/taikun --timeout=600s
  kubectl wait --for=jsonpath='{.status.phase}'=Active namespace/monitoring --timeout=600s
  kubectl wait --for=jsonpath='{.status.phase}'=Active namespace/tekton-pipelines --timeout=600s
  
  SECRETS=(
    "monitoring:grafana-general-tls"
    "monitoring:prometheus-general-tls"
    "taikun:artifacthub-taikun"
    "taikun:tls-cert-taikun"
    "taikun:tls-cert-taikun-ui"
    "tekton-pipelines:tls-cert-tekton-dashboard"
  )
  
  for entry in "${SECRETS[@]}"; do
    ns="${entry%%:*}"
    name="${entry#*:}"
    echo "=== ${ns}/${name} ==="
    kubectl create secret tls "${name}" \
      --namespace "${ns}" \
      --cert="${CCF_CERT}" \
      --key="${CCF_KEY}" \
      --dry-run=client -o yaml | kubectl apply -f -
  done
  
  kubectl rollout restart deployment -n traefik -l app.kubernetes.io/name=traefik
  kubectl rollout status deployment -n traefik -l app.kubernetes.io/name=traefik --timeout=300s
  ```

## 6. Manually create CCC DNS entries

  - Get the Traefik load balancer IP:
  
  ```bash
  export KUBECONFIG=/opt/ccc-installation/ccf/ccf-kubeconfig.yaml
  TRAEFIK_LB_IP="$(kubectl get svc -n traefik traefik -o jsonpath='{.status.loadBalancer.ingress[0].ip}')"
  echo "${TRAEFIK_LB_IP}"
  ```
  
  ```text
  10.129.29.204
  ```
  
  - Log in to the FreeIPA Server and add A records using the `ipa` command.
  
  ```bash
  ssh centos@ip-10-129-80-140.iopscloud.cloudera.com
  ```
  
  ```bash  
  ipa dnszone-add ccf.ecscloud.iopscloud.cloudera.com
  ipa dnsrecord-add ccf.ecscloud.iopscloud.cloudera.com. '*' --a-rec=10.129.29.204
  ```

  - Validate:

  ```bash
  dig +short app-latest.ccf.ecscloud.iopscloud.cloudera.com A
  ```

  ```text
  10.129.29.204
  ```

## 7. Verify application access

- Artifact Hub: [https://hub-latest.ccf.ecscloud.iopscloud.cloudera.com/](https://hub-latest.ccf.ecscloud.iopscloud.cloudera.com/)

![](../../assets/images/awc/ccf001.png)

- CCF application: [https://app-latest.ccf.ecscloud.iopscloud.cloudera.com/login](https://app-latest.ccf.ecscloud.iopscloud.cloudera.com/login)

![](../../assets/images/awc/ccf002.png)


## 8. Extract CCF application credentials

- Obtain initial credentials:

  ```bash
  export KUBECONFIG=/opt/ccc-installation/ccf/ccf-kubeconfig.yaml
  kubectl get helmrelease taikun-api -n taikun -o jsonpath='{.spec.values.conf.api.BootstrapConfig}' | jq .
  ```
  
  ```text
  {
    "Email": "changeme@taikun.poc",
    "Enabled": true,
    "OrganizationFullName": "changeme",
    "OrganizationName": "changeme",
    "Password": "Changeme123-",
    "User": "changeme"
  }
  ```

- When logging in at the CCF application URL:
1. Enter the `OrganizationName` value in the **Domain Name** field.
2. Click **Use email and password**. Do not use **Sign in with SSO**; SSO is not configured for the initial bootstrap login.
3. Enter the `Email` and `Password` values from the bootstrap credentials.

## 9. Rename the organization/domain

- After logging in, open the organization details page:

  ```text
  https://app-latest.ccf.ecscloud.iopscloud.cloudera.com/domain-management/domain/1/organizations/1
  ```
- Open organization details. Click **Update** and update the organization name to: **`feng`**.

- Open domain details and set name to **`feng`**.

  ```text
  https://app-latest.ccf.ecscloud.iopscloud.cloudera.com/domain-management/domain/1
  ```

- Log out and log back in. Use domain **`feng`** and the bootstrap email/password from the beginning.

## 10. Configure the global registry

- Add Cloudera registry `container.repository.cloudera.com` with credentials from `/opt/ccc-installation/creds/paywall.txt` (same username/password as in `bootstrap.env`). 

- Activate the registry.

![](../../assets/images/awc/ccf003.png)


## 11. Add OpenStack cloud credentials in CCF

- Prepare for registering `CLOUD CREDENTIALS`.
  
  ```bash
  source /opt/ccc-installation/ccf/csk/inputs/openrc.sh
  printf 'Auth URL: %s\n' "${OS_AUTH_URL}"
  printf 'Application Credential ID: %s\n' "${OS_APPLICATION_CREDENTIAL_ID}"
  printf 'Application Credential Secret: %s\n' "${OS_APPLICATION_CREDENTIAL_SECRET}"
  ```

  ```text
  https://app-latest.ccf.ecscloud.iopscloud.cloudera.com/cloud-credentials/openstack
  ```

- Open cloud-credentials page:
  - Cloud Name: `feng-openstack`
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
  - Availability Zone: enable
  - Zone: `nova`
  - Volume Type: leave disabled unless a specific Cinder volume type is required
- Leave **ADMIN CLOUD CREDENTIALS** unchecked, then click **ADD CLOUD CREDENTIALS**.

![](../../assets/images/awc/ccf004.png)

- If you are unable to modify the Project, Region, or Public Network when adding cloud credentials via the CCF UI, please see [issue 3](https://fxu1024.github.io/docs/awc/ccf_installation/#issue-3-failed-to-verify-certificate-x509-certificate-signed-by-unknown-authority).


## 12. Access the Tekton dashboard

- Extract credential from secret `tekton-dashboard-basic-auth-cred`.

  ```bash
  export KUBECONFIG=/opt/ccc-installation/ccf/ccf-kubeconfig.yaml
  kubectl get secret tekton-dashboard-basic-auth-cred -n tekton -o json \
    | jq -r '.data | to_entries[] | "\(.key): \(.value | @base64d)"'
  ```

- log in [https://tekton.ccf.ecscloud.iopscloud.cloudera.com](https://tekton.ccf.ecscloud.iopscloud.cloudera.com).

![](../../assets/images/awc/ccf005.png)


## Troubleshooting Reference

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
  - Check `/opt/ccc-installation/ccf/ccf-lcm/.secrets-vault-init.json` to retrieve the `unseal_keys_b64`.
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