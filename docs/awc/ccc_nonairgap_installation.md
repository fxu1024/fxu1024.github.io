---
layout: default
title: Deploying Cloudera Cloud Core on Platform9 in non-air-gapped environments
nav_order: 5
parent: Deployment
grand_parent: Anywhere Cloud
---

# Deploying Cloudera Cloud Core on Platform9 in non-air-gapped environments
{: .no_toc }

- TOC
{:toc}

---

## 1. Kubernetes-Managed OpenStack with VM-Based Kubernetes Clusters

- This document provides guidance on deploying the Cloudera Anywhere Cloud 2.0 on Platform9 virtual machines. The key distinguishing feature of this deployment is its layered cloud architecture, which combines **Kubernetes-managed OpenStack with VM-based Kubernetes clusters**.
- The architecture uses four types of Kubernetes clusters to separate infrastructure services, cloud management, platform management, and data service workloads.
  - **CCC infrastructure cluster**: Runs on the Cloudera Cloud Core (CCC) nodes and hosts OpenStack, Ceph, and supporting infrastructure services. OpenStack manages compute, networking, and storage resources; Nova uses QEMU and libvirt on the compute hosts to run virtual machines.
  - **CCF cloud services cluster**: Runs on OpenStack VMs and hosts Cloudera Cloud Factory (CCF) and its supporting services. CCF provides a management interface for cloud resources and projects.
  - **AWC console cluster**: Also runs on OpenStack VMs and hosts the Anywhere Cloud Console, the Marketplace, and supporting platform services. It provides a centralized management interface for discovering, deploying, and managing Cloudera Data Services through the Marketplace.
  - **DS workload cluster**: Also runs on OpenStack VMs and hosts Cloudera Data Services (DS), including data engineering, data warehousing, and AI/ML workloads etc. It provides a dedicated Kubernetes environment for workload execution, resource isolation, and independent scaling, separating application workloads from cloud management and underlying infrastructure services.
- The clusters share the underlying CCC infrastructure but have distinct roles and lifecycle boundaries. OpenStack connects the VM-based clusters through separate tenant networks and provides external connectivity through Neutron routers and the provider network.
- This design combines Kubernetes-based management of the infrastructure layer with VM isolation for the upper-layer Kubernetes clusters. The VMs are created by OpenStack and run as QEMU processes on compute hosts; they are not necessarily Kubernetes Pods.


## 2. Prerequisites for Cloudera Cloud Core in non-air-gapped environments

### 2.1 Pre-installation Checklist

- License requirements: 
  - The CCF installer requires a Cloudera-signed license.txt file in the same folder as your configuration file, and it stops the installation when the license is missing or not valid.
  - The CCC installer requires the paywall registry credential for accessing the following images. Save as /opt/ccc-installation/creds/paywall.txt.

|Category|Item|OCIRepository|
|Cloudera Cloud Core|ccc installer|container.repository.cloudera.com/awc/cloudera/ccc-lcm:2.0.0-b.60|
|Cloudera Cloud Core|ccc flux manifest|container.repository.cloudera.com/awc/cloudera/ccc-flux-manifest:2.0.0-b.148|

- [OCI Repository requirements:](https://fxu1024.github.io/docs/awc/ccc_nonairgap_installation/#33-create-local-site-oci-registry) Provide two deployment manifests for Cloudera Cloud Core to deliver OCI artifacts. 

|Manifest  |Scope |OCI Repository|
|Base manifest |Helm releases for all services, the chart and image versions, and the Flux controller manifests|container.repository.cloudera.com/awc/cloudera/ccc-flux-manifest:2.0.0-b.148|
|Site manifest |Local site cluster variables, the encrypted service passwords, and the registry source definitions|ip-10-129-29-27.iopscloud.cloudera.com:5000/awc-site|

- [Network Requirements:](https://fxu1024.github.io/docs/awc/ccc_nonairgap_installation/#24-prerequisites---configure-network-interface-and-update-the-hostname):
  - Two upstream networks connect the CCC infrastructure. `COMPUTE_POOL_01_NET` (`10.129.28.0/22`) carries management, Ceph, and VXLAN tunnel traffic through `ens3`. `SE_INTERNAL_NET` (`10.129.80.0/22`) provides external connectivity through `ens8` and `br-ex`; CCC exposes it internally as the flat OpenStack `external-net`.
  - CCF and AWC use separate OpenStack VXLAN tenant networks. Both use `192.168.101.0/24`, but they have different VNIs and separate HA routers.

![](../../assets/images/awc/ccc005.png)

- [Hardware requirements:](https://fxu1024.github.io/docs/awc/ccc_nonairgap_installation/#22-prerequisites---openstack-virtual-machines) 6 VMs recommended, with a minimum of 4 VMs required.

|IP addresss |hostname |OS |description|Hardware Size|
|10.129.80.140|ip-10-129-80-140.iopscloud.cloudera.com |Centos 8.4|FREEIPA Server|2 vcores, 8GB RAM, 40GB disk|
|10.129.29.27|ip-10-129-29-27.iopscloud.cloudera.com |Ubuntu 24.04|CCC Node 1|32 vcores, 128GB RAM, 500GB disk|
|10.129.30.253|ip-10-129-30-253.iopscloud.cloudera.com |Ubuntu 24.04|CCC Node 2|32 vcores, 128GB RAM, 500GB disk|
|10.129.28.82|ip-10-129-28-82.iopscloud.cloudera.com |Ubuntu 24.04|CCC Node 3|32 vcores, 128GB RAM, 500 GB disk|
|10.129.29.61|ip-10-129-29-61.iopscloud.cloudera.com |Ubuntu 24.04|CCC Node 4|32 vcores, 128GB RAM, 500 GB disk|
|10.129.31.43|ip-10-129-31-43.iopscloud.cloudera.com |Ubuntu 24.04|CCC Node 5|32 vcores, 128GB RAM, 500 GB disk|

- [Storage requirements:](https://fxu1024.github.io/docs/awc/ccc_nonairgap_installation/#26-prerequisites---prepare-data-disks-for-rook-ceph-osd-discovery) Prepare data disks for Rook Ceph OSD discovery.

- [DNS requirements:](https://fxu1024.github.io/docs/awc/ccc_nonairgap_installation/#23-prerequisites---ccc-wildcard-dns-records) Create the CCC wildcard DNS records.

- [CA requirements:](https://fxu1024.github.io/docs/awc/ccc_nonairgap_installation/#28-prerequisites---certificate-authority-and-the-endpoint-certificates) Create certificate authority and the endpoint certificates.

```
/opt/private-ca/
├── ca.crt       # Root CA Certificate
├── ccc.crt      # Wildcard Certificate
├── ccc.key      # Wildcard Private Key
├── lcm.crt      # Life Cycle Manager's host certificate
└── lcm.key      # Life Cycle Manager's host private key
```

- [Enable Passwordless SSH](https://fxu1024.github.io/docs/awc/ccc_nonairgap_installation/#25-prerequisites---enable-passwordless-ssh) for the CCC installer.

- [Set kernel sysctl settings](https://fxu1024.github.io/docs/awc/ccc_nonairgap_installation/#27-prerequisites---set-kernel-sysctl-settings-on-all-nodes) on all nodes.


### 2.2 Prerequisites - Openstack Virtual Machines

- Get environment variables directly from the OpenStack Dashboard (Horizon) under Access & Security > Openstack RC.

![](../../assets/images/awc/ccc001.png)

- Load the above variables into the current shell session.

- Lunch 5 instances (`feng-ccc1` ~ `feng-ccc5`) using the OpenStack CLI. Taking `feng-ccc1` as an example.
  - *--image*: Specifies the source operating system image (**Ubuntu 24.04**) used to boot the instance.
  - *--flavor*: Defines the hardware sizing profile (**32 CPU cores, 128GB RAM**).
  - *--security-group*: Attaches the default virtual firewall ruleset.
  - *--availability-zone*: Targets the specific CLOUD physical compute zone.
  - *--key-name*: Injects the public SSH key associated with feng-keypair.
  - *--property group*: Attaches custom metadata (key=value) to the instance.
  - *--boot-from-volume*: Instructs OpenStack (Cinder) to create a persistent **200 GB** block storage volume.
  - *--port*: Connects the instance to a pre-created Neutron network port (osft-nw-port-10-129-80-144).
  - *feng-ccc1*: Specify the display name of the new virtual machine.

```bash
openstack server create \
  --image GOES-ubuntu-24.04 \
  --flavor  r2.2xlarge \
  --security-group default \
  --availability-zone CLOUD \
  --key-name feng-keypair \
  --property group=602829f3-78eb-45e8-8cc2-e570f8be5378 \
  --boot-from-volume 200  \
  --port osft-nw-port-10-129-80-142 \
  feng-ccc1
```

- Create 5 Cinder block storage volumes (`feng-ccc1` ~ `feng-ccc5`) using the OpenStack CLI.

```bash
openstack volume create \
  --size 500 \
  --availability-zone nova \
  --non-bootable \
  --read-write \
  feng-ccc1
```

- Attache the volume (`feng-ccc1` ~ `feng-ccc5`) to the running instance.

```bash
openstack server add volume \
  --device '/dev/vdb' \
  feng-ccc1   \
  feng-ccc1
```

- Attache an additional virtual network interface (NIC) to the running instance (`feng-ccc1` ~ `feng-ccc5`).

```bash
openstack server add network feng-ccc1 COMPUTE_POOL_01_NET
```

![](../../assets/images/awc/ccc002.png)

- Get MAC Address of the additional virtual network interface (`feng-ccc1` ~ `feng-ccc5`).

```bash
openstack port list \
  --server feng-ccc1 \
  --network COMPUTE_POOL_01_NET \
  -c "MAC Address"
```
```text
+-------------------+
| MAC Address       |
+-------------------+
| fa:16:3e:13:dd:26 |
+-------------------+
```


### 2.3 Prerequisites - CCC wildcard DNS records

- Log in to the FreeIPA Server and add A records using the `ipa` command

```bash
ssh centos@ip-10-129-80-140.iopscloud.cloudera.com
```

```bash  
ipa dnszone-del iopscloud.cloudera.com.
ipa dnszone-del 80.129.10.in-addr.arpa.
ipa dnszone-del 28.129.10.in-addr.arpa.  
ipa dnszone-add iopscloud.cloudera.com.
ipa dnszone-add --name-from-ip=10.129.28.0/22
ipa dnszone-add --name-from-ip=10.129.80.0/24
# Every node
ipa dnsrecord-add iopscloud.cloudera.com. ip-10-129-80-140 --a-rec  10.129.80.140 --a-create-reverse    
ipa dnsrecord-add iopscloud.cloudera.com. ip-10-129-29-27 --a-rec  10.129.29.27 --a-create-reverse  
ipa dnsrecord-add iopscloud.cloudera.com. ip-10-129-30-253 --a-rec 10.129.30.253 --a-create-reverse
ipa dnsrecord-add iopscloud.cloudera.com. ip-10-129-28-82 --a-rec  10.129.28.82 --a-create-reverse
ipa dnsrecord-add iopscloud.cloudera.com. ip-10-129-29-61 --a-rec  10.129.29.61 --a-create-reverse
ipa dnsrecord-add iopscloud.cloudera.com. ip-10-129-31-43 --a-rec  10.129.31.43 --a-create-reverse
# base_domain
ipa dnszone-add ccc.ecscloud.iopscloud.cloudera.com.
# IP addresses of the three control plane nodes
ipa dnsrecord-add ccc.ecscloud.iopscloud.cloudera.com. '*' --a-rec={10.129.29.27,10.129.30.253,10.129.28.82}
```
- Wildcard covers all service hostnames (`keystone.ccc...`, `horizon.ccc...`, etc.). No separate **`A`** record is required for the apex `ccc.ecscloud.iopscloud.cloudera.com`.

- Configure the corporate DNS server as a global forwarder:

```bash 
ipa dnsconfig-mod \
  --forwarder=172.17.64.15 \
  --forward-policy=only

ipa dnsconfig-show
```


### 2.4 Prerequisites - Configure network interface and Update the hostname

|Network  |CIDR  |Used for|
|COMPUTE_POOL_01_NET |10.129.28.0/22  |CCC Management / VXLAN|
|SE_INTERNAL_NET |10.129.80.0/22  |OVS br-ex / External Network|


- Configure an additional network interface (using Netplan) and rename it predictably to `ens8` for VLAN trunks. Update `feng-ccc1` through `feng-ccc5` in sequence.

```bash
ssh ubuntu@feng-ccc1
```

```bash
# Disable automatic network configuration by cloud-init  
sudo tee /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg <<'EOF'
network: {config: disabled}
EOF

# Keep the /etc/netplan/ directory empty
sudo mv /etc/netplan/50-cloud-init.yaml /tmp/50-cloud-init.yaml.bak 
ls /etc/netplan/

# Create a unified Netplan configuration
# According to the https://docs.openvswitch.org/en/stable/faq/issues/, physical network interfaces added to an OVS bridge should not have IP addresses configured directly on them. If the host machine requires an IP address on that network, the IP address should be configured on an internal interface of the OVS bridge, rather than on the physical network interface itself.
export ens3_mac="fa:16:3e:be:54:22"
export ens8_mac="fa:16:3e:4d:69:d6"
sudo tee /etc/netplan/60-ccc-network.yaml <<EOF
network:
  version: 2
  renderer: networkd
  ethernets:
    ens3:
      match:
        macaddress: "${ens3_mac}"
      set-name: ens3
      mtu: 1500
      dhcp4: false
      dhcp6: false
      accept-ra: false
      link-local: []
      optional: true
    ens8:
      match:
        macaddress: "${ens8_mac}"
      set-name: ens8
      mtu: 1500
      dhcp4: true
      dhcp4-overrides:
        route-metric: 100
        use-dns: false
      nameservers:
        addresses:
          - 10.129.80.140
      optional: false
EOF

sudo chmod 600 /etc/netplan/60-ccc-network.yaml
sudo netplan generate
sudo netplan get
sudo reboot
```

- Verify on each host (`feng-ccc1` ~ `feng-ccc5`) after rebooting.

```bash
# First, verify on feng-ccc1 that the corporate DNS is accessible:
dig @172.17.64.15 container.repository.cloudera.com
# Expected result: 
# ;; flags: qr rd ra; QUERY: 1, ANSWER: 4, AUTHORITY: 0, ADDITIONAL: 1

# Then, query the external domain via FreeIPA:
dig @10.129.80.140 container.repository.cloudera.com
# Expected result: 
# ;; flags: qr rd ra; QUERY: 1, ANSWER: 4, AUTHORITY: 0, ADDITIONAL: 1

# Query custom domain:
dig @10.129.80.140 console.ccc.ecscloud.iopscloud.cloudera.com
# Expected result:
# ;; flags: qr aa rd; QUERY: 1, ANSWER: 3, AUTHORITY: 1, ADDITIONAL: 2

# Query reverse lookup:
dig @10.129.80.140 -x 10.129.29.27
# Expected result:
# ;; flags: qr aa rd; QUERY: 1, ANSWER: 1, AUTHORITY: 1, ADDITIONAL: 2
```

- Use standardized hostnames(i.e. `ip-<ipv4 address>.iopscloud.cloudera.com`). Update `feng-ccc1` through `feng-ccc5` in sequence.

```bash
ssh ubuntu@feng-ccc1
```

```bash    
sudo -i
hostnamectl set-hostname ip-10-129-29-27.iopscloud.cloudera.com
```

### 2.5 Prerequisites - Enable Passwordless SSH

- First, verify that the original private key on your Mac allows for passwordless login, then copy it to the corresponding directory on `feng-ccc1`.

```bash
ssh -i ~/.ssh/openstack.pem \
  -o IdentitiesOnly=yes \
  ubuntu@feng-ccc
```

- Run on `feng-ccc1` as **`ubuntu`**. 

```bash
ssh ubuntu@feng-ccc1
```

- Since using the `ubuntu` or `root` user is prohibited when creating an AWC cluster, it is necessary to create a `feng` user and grant it `sudo` privileges.
- Run as **`ubuntu`** on node `feng-ccc1`. Uses `/root/.ssh/id_ed25519` for the CCC installer and for **`feng@`** SSH to cluster nodes (create the key only if missing).

- Create the `feng` user on all nodes**

```bash
BOOTSTRAP_KEY="/home/ubuntu/.ssh/openstack.pem"
SSH_OPTS=(-o StrictHostKeyChecking=accept-new)
NODES=(
  ip-10-129-29-27.iopscloud.cloudera.com 
  ip-10-129-30-253.iopscloud.cloudera.com 
  ip-10-129-28-82.iopscloud.cloudera.com 
  ip-10-129-29-61.iopscloud.cloudera.com 
  ip-10-129-31-43.iopscloud.cloudera.com 
)

TARGET_USER="feng"
NODE1="${NODES[0]}"

for node in "${NODES[@]}"; do
  echo "=== Creating ${TARGET_USER} on ${node} ==="

  ssh -i "${BOOTSTRAP_KEY}" "${SSH_OPTS[@]}" \
    "ubuntu@${node}" "
      set -e

      # Create user if it does not exist
      if ! id ${TARGET_USER} >/dev/null 2>&1; then
        sudo useradd -m -s /bin/bash ${TARGET_USER}
      fi

      # Add user to sudo group
      sudo usermod -aG sudo ${TARGET_USER}

      # Configure passwordless sudo
      echo '${TARGET_USER} ALL=(ALL:ALL) NOPASSWD:ALL' |
        sudo tee /etc/sudoers.d/99-${TARGET_USER} >/dev/null

      sudo chmod 440 /etc/sudoers.d/99-${TARGET_USER}

      # Validate sudoers configuration
      sudo visudo -cf /etc/sudoers.d/99-${TARGET_USER}

      # Create SSH directory
      sudo install -d -m 700 \
        -o ${TARGET_USER} \
        -g \$(id -gn ${TARGET_USER}) \
        /home/${TARGET_USER}/.ssh

      # Verify user and group membership
      id ${TARGET_USER}
    "
done
```


- Get the public key for the root user on the Node `feng-ccc1`.

```bash
ROOT_PUB_KEY=$(
  ssh -i "${BOOTSTRAP_KEY}" "${SSH_OPTS[@]}" \
    "ubuntu@${NODE1}" \
    "sudo cat /root/.ssh/id_ed25519.pub"
)

if [ -z "${ROOT_PUB_KEY}" ]; then
  echo "ERROR: Failed to retrieve SSH public key"
  exit 1
fi

echo "${ROOT_PUB_KEY}"
```

- Distribute the public key to all nodes. This also includes the Node `feng-ccc1` itself, allowing the `root` user on Node `feng-ccc1` to SSH into `feng` without a password.

```bash
for node in "${NODES[@]}"; do
  echo "=== Installing SSH public key on ${node} ==="

  printf '%s\n' "${ROOT_PUB_KEY}" |
    ssh -i "${BOOTSTRAP_KEY}" "${SSH_OPTS[@]}" \
      "ubuntu@${node}" \
      "sudo -H -u ${TARGET_USER} bash -c '
        umask 077
        touch ~/.ssh/authorized_keys

        while IFS= read -r key; do
          grep -qxF \"\$key\" ~/.ssh/authorized_keys ||
            printf \"%s\n\" \"\$key\" >> ~/.ssh/authorized_keys
        done

        chmod 600 ~/.ssh/authorized_keys
      '"
done
```

- Verify passwordless login from the Node `feng-ccc1`.

```bash
for node in "${NODES[@]}"; do
  echo "=== Verifying root -> feng@${node} ==="

  sudo -n -H -u root ssh \
    -F /dev/null \
    -i /root/.ssh/id_ed25519 \
    -o IdentitiesOnly=yes \
    -o IdentityAgent=none \
    -o BatchMode=yes \
    -o StrictHostKeyChecking=accept-new \
    -o ConnectTimeout=10 \
    "feng@${node}" \
    'set -e
     echo "Hostname: $(hostname -f)"
     echo "SSH user: $(whoami)"
     echo "Sudo user: $(sudo -n whoami)"
     test "$(whoami)" = "feng"
     test "$(sudo -n id -u)" = "0"' \
    && echo "=== SUCCESS: ${node} ===" \
    || echo "=== FAILED: ${node} ==="

  echo
done
```

### 2.6 Prerequisites - Prepare data disks for Rook Ceph OSD discovery

- Each node has 500GB data disks. Use the `/dev/vdb` (kernel names differ per node).

```bash
for node in "${NODES[@]}"; do
  echo "=== ${node} ==="
  ssh -o BatchMode=yes "ubuntu@${node}" "device='/dev/vdb'
      set -e
      if [ ! -e \"\${device}\" ]; then
        echo \"ERROR: \${device} does not exist on ${node}\" >&2
        exit 1
      fi
      if sudo lsblk -no MOUNTPOINT \"\${device}\" | grep -q .; then
        echo \"ERROR: \${device} has a mounted filesystem; refusing to wipe\" >&2
        exit 1
      fi
      sudo sgdisk --zap-all \"\${device}\"
      sudo partprobe \"\${device}\" || true
    "
done
```

### 2.7 Prerequisites - Set kernel sysctl settings on all nodes

- update sysctl parameters.

```bash
for node in "${NODES[@]}"; do
  echo "=== ${node} ==="
  ssh "ubuntu@${node}" "sudo tee /etc/sysctl.d/10-cldr-sysctl.conf >/dev/null <<'EOF'
fs.file-max=2000000
fs.inotify.max_user_instances=100000
fs.inotify.max_user_watches=100000
fs.inotify.max_queued_events=524288
net.ipv4.tcp_mtu_probing=1
EOF
sudo sysctl -p /etc/sysctl.d/10-cldr-sysctl.conf >/dev/null && echo applied"
done
```

- Apply KVM device permissions udev rule. Note that the kvm group ID is `34`.

```bash
for node in "${NODES[@]}"; do
  echo "=== ${node} ==="
  ssh "ubuntu@${node}" "sudo tee /etc/udev/rules.d/99-cldr-udev.rules >/dev/null <<'EOF'
KERNEL==\"kvm\", OWNER=\"root\", GROUP=\"34\", MODE=\"0660\"
EOF
sudo udevadm control --reload-rules && sudo udevadm trigger --sysname-match=kvm && echo applied"
done
```

- Disable 5-level paging by adding `no5lvl` to the GRUB kernel boot parameters. This change **requires a host reboot to take effect**. 

```bash
for node in "${NODES[@]}"; do
  echo "=== ${node} ==="

  ssh "ubuntu@${node}" 'sudo bash -s' <<'EOF'
set -e

# Back up the original configuration only once
if [ ! -f /etc/default/grub.before-no5lvl ]; then
    cp -a /etc/default/grub /etc/default/grub.before-no5lvl
fi

# Append no5lvl if it does not already exist
if ! grep -Eq '^GRUB_CMDLINE_LINUX="([^"]* )?no5lvl( [^"]*)?"' /etc/default/grub; then
    sed -i '/^GRUB_CMDLINE_LINUX="/ {
        s/""$/"no5lvl"/
        / no5lvl"$/! {
            /="no5lvl"$/! s/"$/ no5lvl"/
        }
    }' /etc/default/grub
fi

# Verify the configuration
grep '^GRUB_CMDLINE_LINUX=' /etc/default/grub

# Regenerate GRUB configuration
update-grub
EOF

  if [ $? -eq 0 ]; then
    echo "=== ${node}: SUCCESS ==="
  else
    echo "=== ${node}: FAILED ==="
  fi
done
```

- Reboot all nodes **one at a time**. Wait for each node to come back before.
- After rebooting, verify that 5-level paging (`la57`) is no longer active by running:

```bash
for node in "${NODES[@]}"; do
  echo "=== ${node} ==="
  ssh "ubuntu@${node}" \
    'if grep -qw no5lvl /proc/cmdline; then
       echo "no5lvl: ENABLED"
     else
       echo "no5lvl: NOT ENABLED"
     fi'
done
```


### 2.8 Prerequisites - Certificate authority and the endpoint certificates


#### 2.8.1  Generate a self-signed certificate authority

- An environment that has no public DNS can use [a self-signed certificate authority](https://docs.cloudera.com/cloudera-cloud-core/2.0/prerequisites/topics/ccc-preparing-private-ca-airgapped.html) instead of ACME validation. cert-manager requires an X.509 version 3 certificate that carries the basicConstraints and keyUsage extensions. 

- On node `feng-ccc1` as **`ubuntu`**, switch to **`root`**. All subsequent commands run as **`root`** on node `feng-ccc1` unless noted.

- Generate the certificate authority private key.

```bash
mkdir -p /opt/private-ca
cd /opt/private-ca

umask 077

openssl genrsa -out ca.key 4096
```

- Create the certificate configuration file.

```bash
cat > ca.cnf <<'EOF'
[req]
distinguished_name = dn
x509_extensions    = v3_ca
prompt             = no

[dn]
CN = AWC Lab Root CA

[v3_ca]
basicConstraints       = critical,CA:TRUE
keyUsage               = critical,digitalSignature,keyCertSign,cRLSign
subjectKeyIdentifier   = hash
authorityKeyIdentifier = keyid:always
EOF
```

- Generate the version 3 certificate authority certificate, which is valid for 10 years.

```bash
openssl req -x509 -new -nodes -key ca.key -sha256 -days 3650 \
  -config ca.cnf -extensions v3_ca -out ca.crt

  - Verify that the certificate carries the extensions that cert-manager requires.

openssl x509 -in ca.crt -noout -text \
  | grep -A1 -E 'Version:|Basic Constraints|Key Usage'
```

- The verification command returns Version: 3, X509v3 Basic Constraints: critical CA:TRUE, and X509v3 Key Usage: critical Digital Signature, Certificate Sign, CRL Sign.

#### 2.8.2 Import the Root CA to all nodes 

- This is the key step for resolving `x509: certificate signed by unknown authority`.

```bash
NODES=(
  ip-10-129-29-27.iopscloud.cloudera.com 
  ip-10-129-30-253.iopscloud.cloudera.com 
  ip-10-129-28-82.iopscloud.cloudera.com 
  ip-10-129-29-61.iopscloud.cloudera.com 
  ip-10-129-31-43.iopscloud.cloudera.com 
)
  
CA_FILE="/opt/private-ca/ca.crt"
FIRST_NODE="${NODES[0]}"

for node in "${NODES[@]}"; do
  echo "=== ${node} ==="

  if [[ "${node}" == "${FIRST_NODE}" ]]; then
    sudo cp /opt/private-ca/ca.crt /usr/local/share/ca-certificates/awc-root-ca.crt &&
    sudo chmod 644 /usr/local/share/ca-certificates/awc-root-ca.crt &&
    sudo update-ca-certificates
  else
    sudo scp "${CA_FILE}" "ubuntu@${node}:/tmp/ca.crt" && \
    ssh "ubuntu@${node}" "
      sudo mkdir -p /opt/private-ca &&
      sudo cp /tmp/ca.crt /opt/private-ca/ca.crt &&
      sudo cp /opt/private-ca/ca.crt /usr/local/share/ca-certificates/awc-root-ca.crt &&
      sudo chmod 644 /usr/local/share/ca-certificates/awc-root-ca.crt &&
      sudo update-ca-certificates &&
      rm -f /tmp/ca.crt
    "
  fi
done
```

- The above command `update-ca-certificates` updates the system CA Trust Store: **`/etc/ssl/certs/ca-certificates.crt`**.

#### 2.8.3  Generate CCC and CCF wildcard certificates

- Use a single certificate that includes two wildcard domains. 

```bash
# Generate the server-side private key:
openssl genrsa -out ccc.key 2048

# Generate the CSR：
openssl req -new \
  -key ccc.key \
  -out ccc.csr \
  -subj "/CN=*.ccc.ecscloud.iopscloud.cloudera.com"

# Create certificate extension configuration:
cat > ccc.ext <<'EOF'
basicConstraints=critical,CA:FALSE
keyUsage=critical,digitalSignature,keyEncipherment
extendedKeyUsage=serverAuth,clientAuth
subjectKeyIdentifier=hash
authorityKeyIdentifier=keyid,issuer
subjectAltName=@alt_names

[alt_names]
DNS.1=*.ccc.ecscloud.iopscloud.cloudera.com
DNS.2=*.ccf.ecscloud.iopscloud.cloudera.com
DNS.3=ccc.ecscloud.iopscloud.cloudera.com
DNS.4=ccf.ecscloud.iopscloud.cloudera.com
EOF

# Issue certificates using a Root CA:
openssl x509 -req \
  -in ccc.csr \
  -CA ca.crt \
  -CAkey ca.key \
  -CAcreateserial \
  -out ccc.crt \
  -days 365 \
  -sha256 \
  -extfile ccc.ext

# Verify the generated certificate
openssl x509 \
  -in ccc.crt \
  -noout \
  -subject \
  -issuer \
  -dates \
  -ext subjectAltName

# Verify the signature and trust chain:
openssl verify -CAfile ca.crt ccc.crt
# Expected results：
# ccc.crt: OK

# Update the system CA Trust Store
install -m 0644 \
  /opt/private-ca/ccc.crt \
  /usr/local/share/ca-certificates/ccc-wildcard.crt

update-ca-certificates
```

#### 2.8.4  Generate LCM (Life Cycle Manager) host certificates

```bash
openssl genrsa -out lcm.key 2048

openssl req -new \
  -key lcm.key \
  -out lcm.csr \
  -subj "/CN=ip-10-129-29-27.iopscloud.cloudera.com"

cat > lcm.ext <<'EOF'
basicConstraints=critical,CA:FALSE
keyUsage=critical,digitalSignature,keyEncipherment
extendedKeyUsage=serverAuth,clientAuth
subjectKeyIdentifier=hash
authorityKeyIdentifier=keyid,issuer
subjectAltName=DNS:ip-10-129-29-27.iopscloud.cloudera.com
EOF

openssl x509 -req \
  -in lcm.csr \
  -CA ca.crt \
  -CAkey ca.key \
  -CAcreateserial \
  -out lcm.crt \
  -days 365 \
  -sha256 \
  -extfile lcm.ext

openssl x509 \
  -in lcm.crt \
  -noout \
  -subject \
  -issuer \
  -dates \
  -ext subjectAltName

openssl verify -CAfile ca.crt lcm.crt
```

## 3. Installing Cloudera Cloud Core in non-air-gapped environments

### 3.1 Create the base directory

- On node `feng-ccc1` as **`ubuntu`**, switch to **`root`**. All subsequent commands run as
**`root`** on node `feng-ccc1` unless noted. SSH to other nodes stays **`ubuntu@`**.

```bash
sudo -i
mkdir -p /opt/ccc-installation
cd /opt/ccc-installation
```


### 3.2 Log in to Cloudera container registry and pull the CCC LCM installer image 

- Install Podman on the installation node

```bash
apt update
apt install -y podman
podman --version
```

- Pull the CCC LCM installer image

```bash
PAYWALL_CREDS=/opt/ccc-installation/creds/paywall.txt
CLDR_REGISTRY="container.repository.cloudera.com"
CLDR_USERNAME="$(sed -n '1p' "${PAYWALL_CREDS}")"
CLDR_PASSWORD="$(sed -n '2p' "${PAYWALL_CREDS}")"
IMAGE="${CLDR_REGISTRY}/awc/cloudera/ccc-lcm:2.0.0-b.60"

echo "${CLDR_PASSWORD}" | podman login --compat-auth-file /root/.docker/config.json \
  "${CLDR_REGISTRY}" -u "${CLDR_USERNAME}" --password-stdin
podman pull "${IMAGE}"
podman image exists "${IMAGE}" && echo "PASS ${IMAGE}"
```

### 3.3 Create local Site OCI registry

- Download and run the Docker Registry version 2 container on the node `feng-ccc1`.

```bash
sudo mkdir -p /opt/site-registry/{data,auth,tls}

sudo apt update
sudo apt install -y apache2-utils
# Create and maintain an HTTP user authentication file; 
sudo htpasswd -Bc /opt/site-registry/auth/htpasswd admin

# please manually add usernames and passwords to /opt/ccc-installation/creds/harbor.txt
sudo vi /opt/ccc-installation/creds/harbor.txt
admin
<password>
```

- OCI registry presents a certificate signed by the above self-signed certificate authority.

```bash  
sudo tee /opt/site-registry/config.yml > /dev/null <<'EOF'
version: 0.1

log:
  level: info
  fields:
    service: awc-site-registry

storage:
  filesystem:
    rootdirectory: /var/lib/registry
  cache:
    blobdescriptor: inmemory
  delete:
    enabled: true

http:
  addr: 0.0.0.0:5000
  tls:
    certificate: /certs/registry.crt
    key: /certs/registry.key
  headers:
    X-Content-Type-Options: [nosniff]

auth:
  htpasswd:
    realm: awc-site-registry
    path: /auth/htpasswd

health:
  storagedriver:
    enabled: true
    interval: 10s
    threshold: 3
EOF
  
sudo cp /opt/private-ca/lcm.key /opt/site-registry/tls/registry.key
sudo cp /opt/private-ca/lcm.crt /opt/site-registry/tls/registry.crt
sudo chmod 600 /opt/site-registry/tls/registry.key
sudo chmod 644 /opt/site-registry/tls/registry.crt
sudo chmod 600 /opt/site-registry/auth/htpasswd
sudo chmod 644 /opt/site-registry/config.yml

sudo podman pull docker.io/library/registry:2

sudo podman rm -f awc-site-registry 2>/dev/null || true

sudo podman run -d \
  --name awc-site-registry \
  --restart=always \
  --network host \
  -v /opt/site-registry/data:/var/lib/registry \
  -v /opt/site-registry/config.yml:/etc/docker/registry/config.yml:ro \
  -v /opt/site-registry/auth:/auth:ro \
  -v /opt/site-registry/tls:/certs:ro \
  docker.io/library/registry:2

sudo podman logs awc-site-registry
sudo ss -lntp | grep ':5000'
  
# CA trust check
curl -v https://ip-10-129-29-27.iopscloud.cloudera.com:5000/v2/
```

- Login and read/write test (credentials from file; no copy-paste)

```bash
HARBOR_CREDS=/opt/ccc-installation/creds/harbor.txt
OCI_REGISTRY="ip-10-129-29-27.iopscloud.cloudera.com:5000"
OCI_REPO="awc-site"
OCI_USERNAME="$(sed -n '1p' "${HARBOR_CREDS}")"
OCI_PASSWORD="$(sed -n '2p' "${HARBOR_CREDS}")"
OCI_TEST="cloudera-oci-rw-test:$(date +%Y%m%d)"
SOURCE="docker.io/library/alpine:3.20"
TARGET="${OCI_REGISTRY}/${OCI_REPO}/${OCI_TEST}"

echo "${OCI_PASSWORD}" | podman login --compat-auth-file /root/.docker/config.json \
  "${OCI_REGISTRY}" -u "${OCI_USERNAME}" --password-stdin
podman pull "${SOURCE}"
podman tag "${SOURCE}" "${TARGET}"
podman push "${TARGET}"
podman rmi "${TARGET}" "${SOURCE}"
podman pull "${TARGET}"
podman rmi "${TARGET}"
echo "PASS ${TARGET}"
```

### 3.4 Generate the host inventory

- Prepare installer config files (inventory.ini, inventory.yaml, site.yaml)

```bash
mkdir -p /opt/ccc-installation/config

cat >/opt/ccc-installation/config/inventory.ini <<EOF
[all]
ip-10-129-29-27.iopscloud.cloudera.com ansible_host=10.129.29.27 ip=10.129.29.27
ip-10-129-30-253.iopscloud.cloudera.com ansible_host=10.129.30.253 ip=10.129.30.253
ip-10-129-28-82.iopscloud.cloudera.com ansible_host=10.129.28.82 ip=10.129.28.82
ip-10-129-29-61.iopscloud.cloudera.com ansible_host=10.129.29.61 ip=10.129.29.61
ip-10-129-31-43.iopscloud.cloudera.com ansible_host=10.129.31.43 ip=10.129.31.43

[kube_control_plane]
ip-10-129-29-27.iopscloud.cloudera.com
ip-10-129-30-253.iopscloud.cloudera.com
ip-10-129-28-82.iopscloud.cloudera.com

[etcd]
ip-10-129-29-27.iopscloud.cloudera.com
ip-10-129-30-253.iopscloud.cloudera.com
ip-10-129-28-82.iopscloud.cloudera.com

[kube_node]
ip-10-129-29-27.iopscloud.cloudera.com 
ip-10-129-30-253.iopscloud.cloudera.com 
ip-10-129-28-82.iopscloud.cloudera.com 
ip-10-129-29-61.iopscloud.cloudera.com 
ip-10-129-31-43.iopscloud.cloudera.com

[k8s_cluster:children]
kube_node
kube_control_plane
EOF

PAYWALL_CREDS=/opt/ccc-installation/creds/paywall.txt
HARBOR_CREDS=/opt/ccc-installation/creds/harbor.txt

export CLDR_USERNAME="$(sed -n '1p' "${PAYWALL_CREDS}")"
export SITE_REGISTRY_BASE='ip-10-129-29-27.iopscloud.cloudera.com:5000/awc-site'
export SITE_REGISTRY_USERNAME="$(sed -n '1p' "${HARBOR_CREDS}")"

cat >/opt/ccc-installation/config/inventory.yaml <<EOF
kubernetes_inventory_file: config/inventory.ini
kubernetes_ssh_user: ubuntu
kubernetes_ssh_private_key_path: /root/.ssh/id_ed25519

network_plugin_mtu: "1450"
calico_vxlan_mode: Always
calico_ipip_mode: Never
oci_registry_base: container.repository.cloudera.com/awc
oci_registry_username: ${CLDR_USERNAME}
oci_site_registry_base: ${SITE_REGISTRY_BASE}
oci_site_registry_username: ${SITE_REGISTRY_USERNAME}

node_label_storage_daemon_nodes:
  - ip-10-129-29-27.iopscloud.cloudera.com
  - ip-10-129-30-253.iopscloud.cloudera.com
  - ip-10-129-28-82.iopscloud.cloudera.com
node_label_storage_osd_nodes:
  - ip-10-129-29-27.iopscloud.cloudera.com 
  - ip-10-129-30-253.iopscloud.cloudera.com 
  - ip-10-129-28-82.iopscloud.cloudera.com 
  - ip-10-129-29-61.iopscloud.cloudera.com 
  - ip-10-129-31-43.iopscloud.cloudera.com
node_label_control_plane_nodes:
  - ip-10-129-29-27.iopscloud.cloudera.com
  - ip-10-129-30-253.iopscloud.cloudera.com
  - ip-10-129-28-82.iopscloud.cloudera.com
node_label_compute_nodes:
  - ip-10-129-29-27.iopscloud.cloudera.com
  - ip-10-129-30-253.iopscloud.cloudera.com
  - ip-10-129-28-82.iopscloud.cloudera.com
  - ip-10-129-29-61.iopscloud.cloudera.com
  - ip-10-129-31-43.iopscloud.cloudera.com
node_label_octavia_nodes:
  - ip-10-129-29-27.iopscloud.cloudera.com
  - ip-10-129-30-253.iopscloud.cloudera.com
  - ip-10-129-28-82.iopscloud.cloudera.com

storage_disk_selection:
  ip-10-129-29-27.iopscloud.cloudera.com:
    - /dev/vdb
  ip-10-129-30-253.iopscloud.cloudera.com:
    - /dev/vdb
  ip-10-129-28-82.iopscloud.cloudera.com:
    - /dev/vdb
  ip-10-129-29-61.iopscloud.cloudera.com:
    - /dev/vdb
  ip-10-129-31-43.iopscloud.cloudera.com:
    - /dev/vdb
EOF
  
cat >/opt/ccc-installation/config/site.yaml <<EOF
base_domain: ccc.ecscloud.iopscloud.cloudera.com
tunnel_interface: ens8
bridge_interface: ens3
ceph_mons_raw:
  - 10.129.29.27
  - 10.129.30.253
  - 10.129.28.82
ceph_public: 10.129.28.0/22
ceph_cluster: 10.129.28.0/22
cinder_default_volume_type: ssd
base_manifest_version: 2.0.0-b.148

ext_net_vlan_id: ""
ext_net_mtu: "1500"
ext_net_cidr: 10.129.80.0/22
ext_net_gateway: 10.129.80.1
ext_net_pool: 10.129.80.10,10.129.83.250
EOF
  ```

### 3.5 Run the CCC LCM installer (unattended)

- The life-cycle manager runs 13 idempotent stages in three groups, with the Kubernetes and cloud service stages taking most of the elapsed time. Stages run in sequence. Because each one is idempotent, a stage that fails can be run again without undoing earlier work. Use the stage and group identifiers in the following tables with the stage selection options, and confirm the names for your release with the list option.

|Order |Stage |Action |Typical duration|
|1 |preflight |Probes SSH access, checks the installer tools and validates the configured paths  |10 seconds|
|2 |inventory |Generates and validates the host inventory  |30 seconds|
|3 |kubernetes|Provisions the Kubernetes cluster across every host |20 to 60 minutes|
|4 |node_labeling|Applies the host role labels, discovers the storage disks and detects the storage cipher  |2 minutes|
|5 |keepalived|Configures the control plane virtual IP, and is skipped when no virtual IP is set |1 minute|
|6 |site_config|Generates the cluster variables and pushes the site manifest  |30 seconds|
|7 |secrets|Generates the service passwords, encrypts them and pushes them  |10 seconds|
|8 |flux|Installs the Flux controllers, the registry sources and the reconciliation targets  |2 minutes|
|9 |flux_secrets|Applies the decryption key and verifies that reconciliation starts  |30 seconds|
|10|reconcile_rook  |Deploys the storage operator, the storage cluster and the storage services  |5 to 15 minutes|
|11|reconcile_openstack |Deploys every cloud service and the load balancer service |10 to 30 minutes|
|12|ccc_validation  |Runs the verification tests across compute, volumes and networking  |3 minutes|
|13|ccf_resources |Creates the project, flavors, images, application credentials and object store bucket |2 minutes|

- Start a tmux session

```bash
tmux new-session -A -s ccc-install
```

- Start unattended install

```bash
cd /opt/ccc-installation

PAYWALL_CREDS=/opt/ccc-installation/creds/paywall.txt
HARBOR_CREDS=/opt/ccc-installation/creds/harbor.txt
export LCM_SECRET_OCI_REGISTRY_TOKEN="$(sed -n '2p' "${PAYWALL_CREDS}")"
export LCM_SECRET_OCI_SITE_REGISTRY_TOKEN="$(sed -n '2p' "${HARBOR_CREDS}")"
export IMAGE='container.repository.cloudera.com/awc/cloudera/ccc-lcm:2.0.0-b.60'

podman run --rm --name ccc-lcm --network host \
  -v /opt/ccc-installation:/opt/ccc-lcm \
  -v /root/.ssh:/root/.ssh:ro \
  -v /etc/ssl/certs:/etc/ssl/certs:ro \
  -e SSL_CERT_FILE=/etc/ssl/certs/ca-certificates.crt \
  -e REQUESTS_CA_BUNDLE=/etc/ssl/certs/ca-certificates.crt \
  -e OS_CACERT=/etc/ssl/certs/ca-certificates.crt \    
  -e LCM_SECRET_OCI_REGISTRY_TOKEN \
  -e LCM_SECRET_OCI_SITE_REGISTRY_TOKEN \
  "${IMAGE}" \
  --site-id feng-ccc \
  --config config/inventory.yaml \
  --config config/site.yaml \
  --unattended
```

- Resume if failed in stage `reconcile_openstack`.
  
```bash
podman run --rm --name ccc-lcm --network host \
  -v /opt/ccc-installation:/opt/ccc-lcm \
  -v /root/.ssh:/root/.ssh:ro \
  -v /etc/ssl/certs:/etc/ssl/certs:ro \
  -e SSL_CERT_FILE=/etc/ssl/certs/ca-certificates.crt \
  -e REQUESTS_CA_BUNDLE=/etc/ssl/certs/ca-certificates.crt \
  -e OS_CACERT=/etc/ssl/certs/ca-certificates.crt \
  -e LCM_SECRET_OCI_REGISTRY_TOKEN \
  -e LCM_SECRET_OCI_SITE_REGISTRY_TOKEN \
  "${IMAGE}" \
  --site-id feng-ccc \
  --config config/inventory.yaml \
  --config config/site.yaml \
  --profile-mode merge \
  --from-stage reconcile_openstack \
  --unattended
```

- Troubleshoot the installation log in another terminal:
  
```bash
sudo podman logs -f ccc-lcm

sudo tail -f /opt/ccc-installation/logs/installer-runtime-log-*.log
```

### 3.6 Create `ClusterIssuer` and Switch the OpenStack ingress during the `reconcile_openstack` stage

####  3.6.1 Temporary handling

- Create a CA Secret named `awc-lab-root-ca` in the `cert-manager` namespace, and create a `ClusterIssuer` named `awc-lab-ca`.

```bash
sudo kubectl --kubeconfig /etc/kubernetes/admin.conf \
  -n cert-manager create secret tls awc-lab-root-ca \
  --cert=/opt/private-ca/ca.crt \
  --key=/opt/private-ca/ca.key \
  --dry-run=client -o yaml |
sudo kubectl --kubeconfig /etc/kubernetes/admin.conf apply -f -
```

```bash
printf '%s\n' \
  'apiVersion: cert-manager.io/v1' \
  'kind: ClusterIssuer' \
  'metadata:' \
  '  name: awc-lab-ca' \
  'spec:' \
  '  ca:' \
  '    secretName: awc-lab-root-ca' |
sudo kubectl --kubeconfig /etc/kubernetes/admin.conf apply -f -
```

- Verify that the new issuer’s status is `Ready=True`.

```bash
sudo kubectl --kubeconfig /etc/kubernetes/admin.conf \
  wait --for=condition=Ready \
  clusterissuer/awc-lab-ca --timeout=45s
```

- Change variables that have the value `letsencrypt` and whose names end in `_endpoint_issuer_name` or `_ingress_cluster_issuer` to `awc-lab-ca` (26 matches found):

```bash
sudo kubectl --kubeconfig /etc/kubernetes/admin.conf \
  -n flux-system get cm cluster-vars -o json |
jq '{
  data: (
    .data |
    with_entries(
      if (
        (.key | test("(_endpoint_issuer_name|_ingress_cluster_issuer)$"))
        and .value == "letsencrypt"
      )
      then .value = "awc-lab-ca"
      else empty
      end
    )
  )
}' |
sudo kubectl --kubeconfig /etc/kubernetes/admin.conf \
  -n flux-system patch cm cluster-vars \
  --type merge --patch-file /dev/stdin
```

- Switch the OpenStack Ingress currently referencing `letsencrypt` to the new issuer(12 matches found):

```bash
sudo kubectl --kubeconfig /etc/kubernetes/admin.conf \
  -n openstack get ingress -o json |
jq -r '
  .items[] |
  select(.metadata.annotations["cert-manager.io/cluster-issuer"]
         == "letsencrypt") |
  .metadata.name
' |
while read -r ingress; do
  sudo kubectl --kubeconfig /etc/kubernetes/admin.conf \
    -n openstack annotate ingress "$ingress" \
    cert-manager.io/cluster-issuer=awc-lab-ca \
    --overwrite
done
```

- Trigger the `platform-apps` reconciliation:

```bash
sudo kubectl --kubeconfig /etc/kubernetes/admin.conf \
  -n flux-system annotate kustomization platform-apps \
  --overwrite reconcile.fluxcd.io/requestedAt="$(date +%s)"
```

- Confirm that the 12 ingress `Certificate` resources are in a `Ready=True` state.

```bash
sudo kubectl --kubeconfig /etc/kubernetes/admin.conf \
  -n openstack get certificate
```


####  3.6.2 Releaseing version 1.0.4 of the site OCI artifact (optional)

- First, download the OCI content layers for the current 1.0.3 artifact and extract them to: /tmp/ccc-site-ca.OHvxDT/extracted. Then, within this extracted copy:
  - Update the 26 instances of the Let's Encrypt issuer value in `infrastructure/config/feng-ccc/cluster-vars.yaml` to `awc-lab-ca`.
  - Add a new file, `01-awc-lab-ca-issuer.yaml`, to the `infrastructure/config/feng-ccc/site-config/` directory.
  - Include this new file in the `kustomization.yaml` located in the same directory.
  - Use `kubectl kustomize` to verify that both the site variables and the `site-config` can be successfully built.


- Run the following commands to publish; do not execute the same tag again.
  - The `config.json` file is a config blob downloaded beforehand from a 1.0.3 OCI artifact; it is not an empty file created manually.

```bash
cd /tmp/ccc-site-ca.OHvxDT

sudo find extracted -maxdepth 5 | sort |   sed -e 's/[^-][^\/]*\//│   /g' -e 's/│   \([^│]\)/├── \1/'
# Expected results:
# extracted
# ├── clusters
# │   ├── feng-ccc
# │   │   ├── kustomizations.yaml
# │   │   ├── sources.yaml
# ├── infrastructure
# │   ├── config
# │   │   ├── feng-ccc
# │   │   │   ├── cluster-vars.yaml
# │   │   │   ├── kustomization.yaml
# │   │   │   ├── site-config
# │   │   │   │   ├── 00-common-encryptedsecret.yaml
# │   │   │   │   ├── 01-awc-lab-ca-issuer.yaml
# │   │   │   │   ├── kustomization.yaml
# │   │   │   │   ├── placeholder.yaml


sudo grep awc-lab-ca /tmp/ccc-site-ca.OHvxDT/extracted/infrastructure/config/feng-ccc/cluster-vars.yaml
# Expected results:
# barbican_endpoint_issuer_name: "awc-lab-ca"
# barbican_ingress_cluster_issuer: "awc-lab-ca"
# cinder_ingress_cluster_issuer: "awc-lab-ca"
# cinder_volume_endpoint_issuer_name: "awc-lab-ca"
# cinder_volumev3_endpoint_issuer_name: "awc-lab-ca"
# glance_endpoint_issuer_name: "awc-lab-ca"
# glance_ingress_cluster_issuer: "awc-lab-ca"
# grafana_ingress_cluster_issuer: "awc-lab-ca"
# horizon_endpoint_issuer_name: "awc-lab-ca"
# horizon_ingress_cluster_issuer: "awc-lab-ca"
# keystone_endpoint_issuer_name: "awc-lab-ca"
# keystone_ingress_cluster_issuer: "awc-lab-ca"
# manila_endpoint_issuer_name: "awc-lab-ca"
# manila_ingress_cluster_issuer: "awc-lab-ca"
# neutron_endpoint_issuer_name: "awc-lab-ca"
# neutron_ingress_cluster_issuer: "awc-lab-ca"
# nova_compute_endpoint_issuer_name: "awc-lab-ca"
# nova_novncproxy_endpoint_issuer_name: "awc-lab-ca"
# nova_novncproxy_ingress_cluster_issuer: "awc-lab-ca"
# nova_osapi_ingress_cluster_issuer: "awc-lab-ca"
# octavia_endpoint_issuer_name: "awc-lab-ca"
# octavia_ingress_cluster_issuer: "awc-lab-ca"
# placement_endpoint_issuer_name: "awc-lab-ca"
# placement_ingress_cluster_issuer: "awc-lab-ca"
# radosgw_endpoint_issuer_name: "awc-lab-ca"
# radosgw_ingress_cluster_issuer: "awc-lab-ca"

sudo cat /tmp/ccc-site-ca.OHvxDT/extracted/infrastructure/config/feng-ccc/site-config/01-awc-lab-ca-issuer.yaml
# Expected results:
# apiVersion: cert-manager.io/v1
# kind: ClusterIssuer
# metadata:
#   name: awc-lab-ca
# spec:
#   ca:
#     secretName: awc-lab-root-ca

sudo cat /tmp/ccc-site-ca.OHvxDT/extracted/infrastructure/config/feng-ccc/site-config/kustomization.yaml
# Expected results:
# apiVersion: kustomize.config.k8s.io/v1beta1
# kind: Kustomization
# resources:
#   - 00-common-encryptedsecret.yaml
#   - 01-awc-lab-ca-issuer.yaml


sudo tar -C extracted -czf ccc-site-ca.tar.gz .

sudo oras push \
  --ca-file /opt/private-ca/ca.crt \
  --image-spec v1.0 \
  --config config.json:application/vnd.cncf.flux.config.v1+json \
  --annotation org.opencontainers.image.source=ccc-site-local-ca-overlay \
  --annotation org.opencontainers.image.revision=1.0.4 \
  ip-10-129-29-27.iopscloud.cloudera.com:5000/awc-site/ccc-feng-ccc-flux-manifest:1.0.4 \
  ccc-site-ca.tar.gz:application/vnd.cncf.flux.content.v1.tar+gzip
```

- Trigger reconcile after publication:

```bash
sudo kubectl --kubeconfig /etc/kubernetes/admin.conf \
  -n flux-system annotate ocirepository ccc-site-manifest \
  --overwrite reconcile.fluxcd.io/requestedAt="$(date +%s)"
```

### 3.7  Modify the `libvirt` values for Nova and remove `--use-fqdn` setting during the `reconcile_openstack` stage

####  3.7.1 Temporary handling

- Pause the entire `kustomize-controller` while keeping the `helm-controller` running:

```bash
kubectl -n flux-system scale deployment kustomize-controller --replicas=0
```

- Verify that it has stopped:

```bash
kubectl -n flux-system get deployment kustomize-controller
```
```text
Expected output:
0/0
```

- Modify the `libvirt` values for Nova:

```bash
kubectl -n openstack patch helmrelease nova \
  --type=merge \
  -p '{
    "spec": {
      "values": {
        "conf": {
          "nova": {
            "libvirt": {
              "virt_type": "kvm",
              "cpu_mode": "custom",
              "cpu_model_extra_flags":null,
              "cpu_models": "Haswell-noTSX-IBRS"
            }
          }
        }
      }
    }
  }'
```

- Check if the Helm Controller has processed this new generation:

```bash
kubectl -n openstack get helmrelease nova \
-o jsonpath='{.metadata.generation}{" observed="}{.status.observedGeneration}{"\n"}{range .status.conditions[*]}{.type}{"="}{.status}{" reason="}{.reasonmessage="}{.message}{"\n"}{end}'  
``` 

- Monitor the `Reconciling` status; Trigger an immediate Helm reconciliation if it's not `True`.

```bash
kubectl -n openstack annotate helmrelease nova \
reconcile.fluxcd.io/requestedAt="$(date -Iseconds)" \
--overwrite
```

- Monitor the `Ready` status; wait until it becomes True.

- Add a `post-render` patch to prevent the chart from overwriting the configuration with an incorrect `--use-fqdn` setting:

```bash
kubectl -n openstack patch daemonset nova-compute-default \
--type=json \
-p '[
  {
    "op": "remove",
    "path": "/spec/template/spec/containers/0/startupProbe/exec/command/9"
  }
]'
```

- Check if the DaemonSet still contains --use-fqdn

```bash
kubectl -n openstack get daemonset nova-compute-default \
-o jsonpath='{.spec.template.spec.containers[0].startupProbe.exec.command}{"\n"}'
```

- Wait for all Nova Compute Pods to be recreated:

```bash
kubectl -n openstack rollout status daemonset/nova-compute-default --timeout=15m
kubectl -n openstack get pods -l application=nova,component=compute
```

- Verify that the new configuration has been applied within the container:

```bash
kubectl -n openstack exec \
$(kubectl -n openstack get pod -l application=nova,component=compute \
  -o jsonpath='{.items[0].metadata.name}') \
-c nova-compute -- \
awk '/^\[libvirt\]/{p=1} p&&NF{print} /^\[/{if($0!="[libvirt]") p=0}' \
/etc/nova/nova.conf
```

```text
[libvirt]
connection_uri = qemu+unix:///system?socket=/run/libvirt/libvirt-sock
cpu_mode = custom
cpu_models = Haswell-noTSX-IBRS
disk_cachemodes = network=writeback
hw_disk_discard = unmap
images_rbd_ceph_conf = /etc/ceph/ceph.conf
images_rbd_pool = vms
images_type = qcow2
rbd_secret_uuid = 457eb676-33da-42ec-9a8c-9293d545c337
rbd_user = cinder
virt_type = kvm
[neutron]
```

####  3.7.2 Releasing version 1.0.6 of the site OCI artifact (optional)

- Based on version 1.0.5, the only modification is to `clusters/feng-ccc/kustomizations.yaml`, where the following persistent patches have been added:
  - For Nova: configured with `virt_type=kvm`, `cpu_mode=custom`, and `cpu_models=Haswell-noTSX-IBRS`.
  - A Helm post-render patch: removes `--use-fqdn` from the startup probe of `nova-compute-default`.


- Use `oras` to fetch the Flux compressed layer (version 1.0.5), then extract it using `tar`.

```bash
REPO="ip-10-129-29-27.iopscloud.cloudera.com:5000/awc-site/ccc-feng-ccc-flux-manifest"
CA="/opt/private-ca/ca.crt"
VERSION="1.0.5"
OUTPUT_DIR="/tmp/ccc-site-${VERSION}"

mkdir -p "$OUTPUT_DIR"

# Retrieve the digest for this version of the Flux artifact layer
LAYER_DIGEST="$(
  oras manifest fetch --ca-file "$CA" "$REPO:$VERSION" |
    jq -er '
      [.layers[] |
        select(.mediaType == "application/vnd.cncf.flux.content.v1.tar+gzip")
      ] |
      if length == 1 then .[0].digest
      else error("Expected exactly one Flux archive layer")
      end
    '
)"

echo "Layer digest: $LAYER_DIGEST"

# Download compressed layer
oras blob fetch --ca-file "$CA" \
  --output "/tmp/ccc-site-${VERSION}.tar.gz" \
  "$REPO@$LAYER_DIGEST"

tar -xzf "/tmp/ccc-site-${VERSION}.tar.gz" -C "$OUTPUT_DIR"
```bash


- Copy it to a new directory `/tmp/ccc-site-1.0.6-y2jvqiiq` and make changes only to clusters/feng-ccc/kustomizations.yaml

```bash
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: bootstrap
  namespace: flux-system
spec:
  # Retain existing configuration
  patches:
    - target:
        group: kustomize.toolkit.fluxcd.io
        version: v1
        kind: Kustomization
        name: platform-apps
        namespace: flux-system
      patch: |
        apiVersion: kustomize.toolkit.fluxcd.io/v1
        kind: Kustomization
        metadata:
          name: platform-apps
          namespace: flux-system
        spec:
          patches:
            - target:
                group: helm.toolkit.fluxcd.io
                version: v2
                kind: HelmRelease
                name: nova
                namespace: openstack
              patch: |
                apiVersion: helm.toolkit.fluxcd.io/v2
                kind: HelmRelease
                metadata:
                  name: nova
                  namespace: openstack
                spec:
                  values:
                    conf:
                      nova:
                        libvirt:
                          virt_type: kvm
                          cpu_mode: custom
                          cpu_models: Haswell-noTSX-IBRS
                          cpu_model_extra_flags: null
                  postRenderers:
                    - kustomize:
                        patches:
                          - target:
                              group: apps
                              version: v1
                              kind: DaemonSet
                              name: nova-compute-default
                            patch: |
                              - op: test
                                path: /spec/template/spec/containers/0/name
                                value: nova-compute
                              - op: test
                                path: /spec/template/spec/containers/0/startupProbe/exec/command/9
                                value: --use-fqdn
                              - op: remove
                                path: /spec/template/spec/containers/0/startupProbe/exec/command/9
```

- Create an archive and push it, using a Flux config that has had its creation timestamp updated based on the artifact from version 1.0.5:

```bash
REPO="ip-10-129-29-27.iopscloud.cloudera.com:5000/awc-site/ccc-feng-ccc-flux-manifest"
CA="/opt/private-ca/ca.crt"
STAGE="/tmp/ccc-site-1.0.6-y2jvqiiq"

# Check if the version already exists
oras repo tags --ca-file "$CA" "$REPO" | grep -Fx '1.0.6'

tar -C "$STAGE" -czf "$STAGE.tar.gz" .

cd /tmp

oras push \
  --ca-file "$CA" \
  --image-spec v1.0 \
  --config \
    "ccc-site-1.0.6-y2jvqiiq-config-new.json:application/vnd.cncf.flux.config.v1+json" \
  --annotation "org.opencontainers.image.revision=1.0.6" \
  --annotation "org.opencontainers.image.source=ccc-lcm" \
  "$REPO:1.0.6" \
  "ccc-site-1.0.6-y2jvqiiq.tar.gz:application/vnd.cncf.flux.content.v1.tar+gzip"
```

- The current OCIRepository uses semver: >=1.0.0, which should detect 1.0.6; then, check the following:

```bash
kubectl -n flux-system get ocirepository ccc-site-manifest
kubectl -n flux-system get kustomization flux-system bootstrap platform-apps
kubectl -n openstack get helmrelease nova
```


## 4. Post-installation steps

### 4.1 Create OpenStack admin RC file and build CLI wrappers

- Verify the certificate

```bash
openssl s_client \
  -connect keystone.ccc.ecscloud.iopscloud.cloudera.com:443 \
  -servername keystone.ccc.ecscloud.iopscloud.cloudera.com \
  -CAfile /etc/ssl/certs/ca-certificates.crt \
  -verify_return_error </dev/null
```

- Create OpenStack admin RC file

```bash
export OPENSTACK_PASSWORD="$(helm get values -n openstack openstack-keystone -o json | jq -r '.endpoints.identity.auth.admin.password')"
cat >/opt/ccc-installation/admin-openrc.sh <<EOF
export OS_AUTH_URL=https://keystone.ccc.ecscloud.iopscloud.cloudera.com/v3
export OS_PROJECT_DOMAIN_NAME=Default
export OS_USER_DOMAIN_NAME=Default
export OS_PROJECT_NAME=admin
export OS_USERNAME=admin
export OS_PASSWORD="${OPENSTACK_PASSWORD}"
export OS_REGION_NAME=RegionOne
export OS_INTERFACE=public
export OS_IDENTITY_API_VERSION=3
export OS_CACERT=/etc/ssl/certs/ca-certificates.crt
EOF
chmod 0600 /opt/ccc-installation/admin-openrc.sh
```

- Build the local OpenStack CLI image (tag `localhost/openstack-cli:3.11`) .
  
```bash
install -d -m 0755 /opt/ccc-installation/openstack-cli-image
cd /opt/ccc-installation/openstack-cli-image

cat >Containerfile <<'EOF'
FROM python:3.11-slim

RUN pip install --no-cache-dir \
    python-openstackclient \
    python-manilaclient \
    python-octaviaclient \
    python-heatclient \
    python-designateclient \
    python-barbicanclient \
    python-magnumclient

ENTRYPOINT ["openstack"]
EOF

podman build -t localhost/openstack-cli:3.11 .
podman run --rm localhost/openstack-cli:3.11 --version
```

- Create OpenStack CLI wrappers. Complete this before continuing to CCF; the CCF runbook expects `/opt/ccc-installation/openstack-cli-admin`.

```bash
cat >/opt/ccc-installation/openstack-cli-with-rc <<'EOF'
#!/usr/bin/env bash
set -euo pipefail

if [ "$#" -lt 2 ]; then
  echo "Usage: $0 <openrc-file> <openstack-args...>" >&2
  exit 2
fi

OPENRC_FILE="$1"
shift

OPENSTACK_CLI_IMAGE="${OPENSTACK_CLI_IMAGE:-localhost/openstack-cli:3.11}"

exec podman run --rm --network host \
  --entrypoint /bin/sh \
  -v "${OPENRC_FILE}:/opt/openstack/openrc.sh:ro" \
  -v /etc/ssl/certs:/etc/ssl/certs:ro \
  "${OPENSTACK_CLI_IMAGE}" \
  -c '. /opt/openstack/openrc.sh && exec openstack "$@"' \
  openstack "$@"
EOF

chmod 0755 /opt/ccc-installation/openstack-cli-with-rc

cat >/opt/ccc-installation/openstack-cli-admin <<'EOF'
#!/usr/bin/env bash
set -euo pipefail

exec /opt/ccc-installation/openstack-cli-with-rc /opt/ccc-installation/admin-openrc.sh "$@"
EOF

chmod 0755 /opt/ccc-installation/openstack-cli-admin
/opt/ccc-installation/openstack-cli-admin token issue
/opt/ccc-installation/openstack-cli-admin endpoint list
```

- Install the Flux CLI

```bash
mkdir -p /opt/ccc-installation/bin

if [ ! -x /opt/ccc-installation/bin/flux ]; then
  FLUX_VERSION=2.8.6
  curl -fsSL "https://github.com/fluxcd/flux2/releases/download/v${FLUX_VERSION}/flux_${FLUX_VERSION}_linux_amd64.tar.gz" \
    | tar -xz -C /opt/ccc-installation/bin flux
  chmod 0755 /opt/ccc-installation/bin/flux
fi
/opt/ccc-installation/bin/flux --version
```

### 4.2 Verify GitOps reconciliation

- Confirm that Flux reached both manifests and reconciled every release from the internal registry. Ensure that the Ready status is **True** for all resources.

```bash
/opt/ccc-installation/bin/flux get all
# Expected results:
#
# NAME                            REVISION                    SUSPENDED READY MESSAGE                                                  
# ocirepository/ccc-base-manifest 2.0.0-b.148@sha256:d5a9e40e False     True  stored artifact for digest '2.0.0-b.148@sha256:d5a9e40e'  
# ocirepository/ccc-site-manifest 1.0.7@sha256:d824c5e3       False     True  stored artifact for digest '1.0.7@sha256:d824c5e3'        
# 
# NAME                                                        REVISION  SUSPENDED READY MESSAGE                  
# helmrepository/cloudera-helm                                          False     True  Helm repository is Ready  
# helmrepository/cloudera-helm-ccc-charts                               False     True  Helm repository is Ready  
# helmrepository/cloudera-thirdparty-helm                               False     True  Helm repository is Ready  
# helmrepository/cloudera-thirdparty-helm-ccc-charts                    False     True  Helm repository is Ready  
# helmrepository/cloudera-thirdparty-helm-ccc-storage-charts            False     True  Helm repository is Ready  
# 
# NAME                                              REVISION                  SUSPENDED READY MESSAGE                                                                 
# helmchart/cert-manager-cert-manager               v1.21.1-fips              False     True  pulled 'hardened/cert-manager' chart with version 'v1.21.1-fips'        
# helmchart/default-helm-toolkit                    2026.1.30+a4d452157       False     True  pulled 'helm-toolkit' chart with version '2026.1.30+a4d452157'          
# helmchart/ingress-traefik-ingress-traefik         38.0.2                    False     True  pulled 'traefik' chart with version '38.0.2'                            
# helmchart/monitoring-alloy-logs-scraper           1.11.0                    False     True  pulled 'alloy' chart with version '1.11.0'                              
# helmchart/monitoring-alloy-metrics-scraper        1.11.0                    False     True  pulled 'alloy' chart with version '1.11.0'                              
# helmchart/monitoring-grafana-postgresql           18.4.0                    False     True  pulled 'postgresql' chart with version '18.4.0'                         
# helmchart/monitoring-kube-prometheus-stack        91.5.3                    False     True  pulled 'hardened/kube-prometheus-stack' chart with version '91.5.3'     
# helmchart/monitoring-loki                         6.29.0                    False     True  pulled 'loki' chart with version '6.29.0'                               
# helmchart/monitoring-mimir                        6.1.0                     False     True  pulled 'mimir-distributed' chart with version '6.1.0'                   
# helmchart/monitoring-prometheus-operator-crds     13.0.1                    False     True  pulled 'prometheus-operator-crds' chart with version '13.0.1'           
# helmchart/openstack-barbican                      2026.1.57+a43131a29       False     True  pulled 'barbican' chart with version '2026.1.57+a43131a29'              
# helmchart/openstack-cinder                        2026.1.73+a39ebbeb1       False     True  pulled 'cinder' chart with version '2026.1.73+a39ebbeb1'                
# helmchart/openstack-glance                        2026.1.67+a39ebbeb1       False     True  pulled 'glance' chart with version '2026.1.67+a39ebbeb1'                
# helmchart/openstack-horizon                       2026.1.46+0b20d4296       False     True  pulled 'horizon' chart with version '2026.1.46+0b20d4296'               
# helmchart/openstack-keystone                      2026.1.61+a39ebbeb1       False     True  pulled 'keystone' chart with version '2026.1.61+a39ebbeb1'              
# helmchart/openstack-libvirt                       2026.1.41+07a418eb6       False     True  pulled 'libvirt' chart with version '2026.1.41+07a418eb6'               
# helmchart/openstack-manila                        2026.1.55+1b5a344e2-cldr  False     True  pulled 'openstack/manila' chart with version '2026.1.55+1b5a344e2-cldr' 
# helmchart/openstack-mariadb                       2026.1.36+07a418eb6       False     True  pulled 'mariadb' chart with version '2026.1.36+07a418eb6'               
# helmchart/openstack-mariadb-backup                0.2.0                     False     True  pulled 'mariadb-backup' chart with version '0.2.0'                      
# helmchart/openstack-memcached                     2026.1.35+07a418eb6       False     True  pulled 'memcached' chart with version '2026.1.35+07a418eb6'             
# helmchart/openstack-neutron                       2026.1.107+a39ebbeb1      False     True  pulled 'neutron' chart with version '2026.1.107+a39ebbeb1'              
# helmchart/openstack-nova                          2026.1.88+f5785cd98       False     True  pulled 'nova' chart with version '2026.1.88+f5785cd98'                  
# helmchart/openstack-octavia                       2026.1.54+fff2b9ab5       False     True  pulled 'octavia' chart with version '2026.1.54+fff2b9ab5'               
# helmchart/openstack-openstack-billing-exporter    0.1.1                     False     True  pulled 'openstack-billing-exporter' chart with version '0.1.1'          
# helmchart/openstack-openvswitch                   2026.1.37+07a418eb6       False     True  pulled 'openvswitch' chart with version '2026.1.37+07a418eb6'           
# helmchart/openstack-placement                     2026.1.58+a39ebbeb1       False     True  pulled 'placement' chart with version '2026.1.58+a39ebbeb1'             
# helmchart/openstack-prometheus-openstack-exporter 2026.1.0                  False     True  pulled 'prometheus-openstack-exporter' chart with version '2026.1.0'    
# helmchart/openstack-rabbitmq                      2026.1.40+07a418eb6       False     True  pulled 'rabbitmq' chart with version '2026.1.40+07a418eb6'              
# helmchart/openstack-radosgw-openstack             2026.1.40+07a418eb6       False     True  pulled 'ceph-rgw' chart with version '2026.1.40+07a418eb6'              
# helmchart/openstack-redis                         2026.1.0                  False     True  pulled 'redis' chart with version '2026.1.0'                            
# helmchart/openstack-rook-ceph-client-config       1.1.2                     False     True  pulled 'rook-ceph-client-config' chart with version '1.1.2'             
# helmchart/reflector-system-helm-toolkit           6.1.47                    False     True  pulled 'reflector' chart with version '6.1.47'                          
# helmchart/rook-ceph-ceph-csi-drivers              1.0.4                     False     True  pulled 'ceph-csi-drivers' chart with version '1.0.4'                    
# helmchart/rook-ceph-rook-ceph-cluster             v1.20.7                   False     True  pulled 'rook-ceph-cluster' chart with version 'v1.20.7'                 
# helmchart/rook-ceph-rook-ceph-operator            v1.20.10                  False     True  pulled 'rook-ceph' chart with version 'v1.20.10'                        
# helmchart/rook-ceph-rook-ceph-services            1.0.0                     False     True  pulled 'rook-ceph-ext-mon-svc' chart with version '1.0.0'               
# 
# NAME                                REVISION                    SUSPENDED READY MESSAGE                                       
# kustomization/bootstrap             2.0.0-b.148@sha256:d5a9e40e False     True  Applied revision: 2.0.0-b.148@sha256:d5a9e40e 
# kustomization/cluster-vars          1.0.7@sha256:d824c5e3       False     True  Applied revision: 1.0.7@sha256:d824c5e3       
# kustomization/flux-system           1.0.7@sha256:d824c5e3       False     True  Applied revision: 1.0.7@sha256:d824c5e3       
# kustomization/infrastructure        2.0.0-b.148@sha256:d5a9e40e False     True  Applied revision: 2.0.0-b.148@sha256:d5a9e40e 
# kustomization/infrastructure-config 1.0.7@sha256:d824c5e3       False     True  Applied revision: 1.0.7@sha256:d824c5e3       
# kustomization/platform-apps         2.0.0-b.148@sha256:d5a9e40e False     True  Applied revision: 2.0.0-b.148@sha256:d5a9e40e 
# kustomization/storage-apps          2.0.0-b.148@sha256:d5a9e40e False     True  Applied revision: 2.0.0-b.148@sha256:d5a9e40e 
# kustomization/versions              2.0.0-b.148@sha256:d5a9e40e False     True  Applied revision: 2.0.0-b.148@sha256:d5a9e40e       
```

### 4.3 Confirm the service endpoints

- log in using the username "admin" and the password "OPENSTACK_PASSWORD".

![](../../assets/images/awc/ccc003.png)

- You can view the compute and volume summary.

![](../../assets/images/awc/ccc004.png)


### 4.4 Collect the generated credentials and the site encryption key

- Collect the credential files and the site encryption key that the installer writes into the data directory for the next installation phase, and store them securely.

|File  |Content|
|/opt/ccc-installation/credentials/ccf-app-credentials.yaml|Application credentials that Cloudera Cloud Factory and Cloudera Service for Kubernetes use|
|/opt/ccc-installation/credentials/ccf-s3-credentials.yaml|Object store bucket details for Cloudera Cloud Factory database backups|
|/opt/ccc-installation/kubeconfig/admin.conf|Cluster configuration file for administrative access|
|/opt/ccc-installation/keys/feng-ccc/age.txt|The site encryption key decrypts every service password in the site manifest|

## 5. Troubleshooting Reference

### issue 1. SSL: CERTIFICATE_VERIFY_FAILED

**Errors**

```text
[Deploy Cloud Stack:stderr] SSL exception connecting to https://keystone.ccc.ecscloud.iopscloud.cloudera.com/v3/auth/tokens: HTTPSConnectionPoohost='keystone.ccc.ecscloud.iopscloud.cloudera.com', port=443): Max retries exceeded with url: /v3/auth/tokens (Caused by SSLError(SSLCertVerificationError(1, '[SSLCERTIFICATE_VERIFY_FAILED] certificate verify failed: self-signed certificate (_ssl.c:1065)')))
```

**Root Cause**
- None of the OpenStack public endpoint certificates can be issued because the `ClusterIssuer/letsencrypt` they reference does not exist in the cluster. Consequently, Traefik cannot locate the `keystone-tls-public` Secret and defaults to returning a self-signed certificate.
- The issue is not related to the client CA configuration; rather, the `ClusterIssuer` required by `cert-manager` is missing from the cluster.

```text
Referenced "ClusterIssuer" not found:
clusterissuer.cert-manager.io "letsencrypt" not found
```

**Solution**
- Replace the Default Let's Encrypt Certificate with a Custom CA-Signed Certificate. Please see ["Create ClusterIssuer and Switch the OpenStack ingress"](https://fxu1024.github.io/docs/awc/ccc_nonairgap_installation/#36-create-clusterissuer-and-switch-the-openstack-ingress-during-the-reconcile_openstack-stage).


### issue 2. KVM: entry failed, hardware error 0x8

**Errors**

```text
kubectl -n openstack exec libvirt-libvirt-default-g2q79 \
  -c libvirt -- \
  tail -n 200 /var/log/libvirt/qemu/instance-00000008.log

KVM: entry failed, hardware error 0x8
EAX=00000000 EBX=00000000 ECX=00000000 EDX=000606a6
ESI=00000000 EDI=00000000 EBP=00000000 ESP=00000000
EIP=0000fff0 EFL=00000002 [-------] CPL=0 II=0 A20=1 SMM=0 HLT=0
ES =0000 00000000 0000ffff 00009300
CS =f000 ffff0000 0000ffff 00009b00
SS =0000 00000000 0000ffff 00009300
DS =0000 00000000 0000ffff 00009300
FS =0000 00000000 0000ffff 00009300
GS =0000 00000000 0000ffff 00009300
LDT=0000 00000000 0000ffff 00008200
TR =0000 00000000 0000ffff 00008b00
GDT=     00000000 0000ffff
IDT=     00000000 0000ffff
CR0=60000010 CR2=00000000 CR3=00000000 CR4=00000000
DR0=0000000000000000 DR1=0000000000000000 DR2=0000000000000000 DR3=0000000000000000 
DR6=00000000ffff0ff0 DR7=0000000000000400
EFER=0000000000000000
```

**Root Cause**
- The presence of `la57` in the host's `/proc/cpuinfo` indicates that its kernel is utilizing five-level paging. With five-level paging, the LA57 bit in the host's CR4 register is set to 1, and kernel addresses are 57-bit canonical addresses (e.g., `0xff11…`). If the KVM hypervisor (at the L0 level) handles the validation of these 57-bit canonical addresses—or the corresponding CR4 register checks—incorrectly, it can trigger "error 0x8." Upstream KVM has addressed such issues; around the time of the Linux 6.13 kernel release, a series of patches was introduced to correct canonical address checks related to LA57, including those involving VMX host-state fields.
- When the `no5lvl` parameter is applied, Ubuntu switches to four-level paging. In this configuration, the LA57 bit in the host's CR4 register becomes 0, and addresses revert to the 48-bit range—effectively bypassing the code paths where these problematic checks occur.

**Solution**
- Disable 5-level paging by adding no5lvl to the GRUB kernel boot parameters.
- Please see ["Set kernel sysctl settings on all nodes"](https://fxu1024.github.io/docs/awc/ccc_nonairgap_installation/#27-prerequisites---set-kernel-sysctl-settings-on-all-nodes).


### issue 3. pod nova-compute is running but not healthy

**Root Cause**

```text
socket.gethostname()
= ip-10-129-29-27.iopscloud.cloudera.com

socket.getfqdn()
= 10-129-29-27.ceph-mon.rook-ceph.svc.cluster.local
```

- However, the startup probe of pod nova-compute enforces the use of:

```text
--use-fqdn
```

- Consequently, the script sends RPC requests to:

```text
topic=compute
server=10-129-29-27.ceph-mon.rook-ceph.svc.cluster.local
```

- Meanwhile, Nova Compute typically registers its RPC queue using its hostname—most likely:

```text
compute.ip-10-129-29-27.iopscloud.cloudera.com
```

- When these do not match, the probe sends a `ping` to a queue that either does not exist or has no consumer, resulting in a timeout after 60 seconds.
  
**Solution**
- For this specific deployment, removing `--use-fqdn` is a more direct and reliable approach.

```bash
kubectl -n openstack get daemonset nova-compute-default -o json |
  jq -r '
    .spec.template.spec.containers[] |
    select(.name == "nova-compute") |
    .startupProbe.exec.command |
    to_entries[] |
    "\(.key)\t\(.value)"
  '
# Expected results:
# 0 python
# 1 /tmp/health-probe.py
# 2 --config-file
# 3 /etc/nova/nova.conf
# 4 --config-dir
# 5 /etc/nova/nova.conf.d
# 6 --service-queue-name
# 7 compute
# 8 --liveness-probe
# 9 --use-fqdn
```
- Please see ["remove --use-fqdn setting"](https://fxu1024.github.io/docs/awc/ccc_nonairgap_installation/#37--modify-the-libvirt-values-for-nova-and-remove---use-fqdn-setting-during-the-reconcile_openstack-stage).


### issue 4. Failed to import the required Python library

**Errors**

```text
root@ip-10-129-29-27:/opt/ccc-installation# grep -RniE 'fatal:|FAILED!|UNREACHABLE!|Task failed|PLAY RECAP' logs/installer-runtime-log-20261211-030229.log

6032:[Kubernetes Provisioning:stdout] fatal: [ip-10-129-29-27.iopscloud.cloudera.com]: FAILED! => {"changed": false, "msg": "Failed to import the required Python library (kubernetes) on ip-10-129-29-27.iopscloud.cloudera.com's Python /usr/bin/python3. Please read the module documentation and install it in the appropriate location. If the required library is installed, but Ansible is using the wrong Python interpreter, please consult the documentation on ansible_python_interpreter"}
```

**Root Cause**

- The key is to ensure that the following commands can run successfully:

```bash
sudo /usr/bin/python3 -c \
  "import kubernetes; print(kubernetes.__version__)"
```

**Solution**

```bash
sudo /usr/bin/python3 -m pip install \
  --break-system-packages \
  --ignore-installed \
  --no-deps \
  PyYAML

# Then, execute the following again:
sudo /usr/bin/python3 -m pip install \
  --break-system-packages \
  'kubernetes>=36.0.0,<37.0.0'
```

- Parameter list:
  - `--break-system-packages`: Allows pip to modify a Python environment managed by the system
  - `--ignore-installed`: Installs the package directly without attempting to uninstall any existing version
  - `--no-deps`: Does not install or upgrade other dependency packages
  - `>=36.0.0,<37.0.0`: Restricts the version range for the Kubernetes Client

### issue 5. Intermittent timeouts during Helm repository login

**Errors**

```text
ubuntu@ccf-cluster-control-plane-1:~$ for i in $(seq 1 10); do   curl --noproxy '*' -sS -o /dev/null     -w "attempt=$i HTTP=%{http_code} connect=%{time_connect}s TLS=%{time_appconnect}s\n"     --connect-timeout 10 --max-time 15     https://container.repository.cloudera.com/v2/; done
curl: (28) Connection timed out after 10002 milliseconds
attempt=1 HTTP=000 connect=0.000000s TLS=0.000000s
curl: (28) Connection timed out after 10003 milliseconds
attempt=2 HTTP=000 connect=0.000000s TLS=0.000000s
attempt=3 HTTP=401 connect=0.030763s TLS=0.068843s
attempt=4 HTTP=401 connect=0.033511s TLS=0.066643s
attempt=5 HTTP=401 connect=0.031197s TLS=0.064827s
attempt=6 HTTP=401 connect=0.031920s TLS=0.069029s
curl: (28) Connection timed out after 10001 milliseconds
attempt=7 HTTP=000 connect=0.000000s TLS=0.000000s
attempt=8 HTTP=401 connect=0.031975s TLS=0.067551s
attempt=9 HTTP=401 connect=0.030816s TLS=0.065290s
attempt=10 HTTP=401 connect=0.031608s TLS=0.071907s
```

**Root Cause**

- The MTU for the CCF tenant VXLAN network is configured as **8950**, while the underlying host network—which carries this VXLAN traffic—has an MTU of only **1500**. Larger TLS packets are being dropped on the return path from the router to `control-plane-1`, causing intermittent timeouts during Helm repository logins.

**Solution**

- Change **network_plugin_mtu** in `/opt/ccc-installation/config/inventory.ini` from **"8950"** to **"1450"**.


### issue 6. pod nova-conductor is running but not healthy

**Errors**

```console
root@ip-10-129-29-27:~# sudo kubectl --kubeconfig /etc/kubernetes/admin.conf get pod -A|grep nova-conductor
openstack          nova-conductor-0                                                  0/1     Running     774 (5m26s ago)   15d
openstack          nova-conductor-1                                                  1/1     Running     774 (4m18s ago)   15d
openstack          nova-conductor-2                                                  0/1     Running     2 (41m ago)       10h
openstack          nova-conductor-3                                                  0/1     Running     171 (4h51m ago)   15d
openstack          nova-conductor-4                                                  1/1     Running     774 (3m51s ago)   15d
```

**Root Cause**

- Six fixed-name queues used only by the conductor health probe were broken. Each had no leader, so they couldn't take messages. An example is `reply_nova-conductor-3:health-probe-readiness:1`. The failure went like this:
1. The probe pings the conductor and waits for the answer on that queue.
2. The conductor tries to send the answer there, but a queue with no leader never confirms it. While it waits, it blocks its own connection, so no heartbeats go out.
3. After about 3 minutes RabbitMQ closes the connection. That's where the Server unexpectedly closed connection errors came from.
4. The probe never gets an answer, times out, and the pod is marked not ready or restarted.

- Only conductor was affected, the connections dropped at almost exactly 3 minutes, and which pods were unhealthy matched which probe queues were broken. 

**Solution**

- Deleted the 6 broken queues. They only serve the probes, and the probes recreated them immediately. All of them now have a leader. This is what fixed it.

**1. Identify queues that lack a leader**

```bash
# Queues marked with `NO-LEADER` in the output are considered "bad" queues—specifically, those where all three members are followers.
KK="sudo kubectl --kubeconfig /etc/kubernetes/admin.conf -n openstack"
E="$KK exec openstack-rabbitmq-rabbitmq-0 -c rabbitmq --"

for q in $($E rabbitmqctl -q list_queues -p nova name 2>/dev/null | grep -E "^reply_nova-conductor"); do
  $E rabbitmq-queues -q quorum_status "$q" --vhost nova --formatter json 2>&1 \
    | grep -q '"Raft State":"leader"' || echo "NO-LEADER $q"
done
```

**2. Delete one by one**

```bash
# Upon success, it will output `Queue was successfully deleted with 0 ready messages`.
for q in \
  "reply_nova-conductor-0:health-probe-liveness:1" \
  "reply_nova-conductor-0:health-probe-readiness:1" \
  "reply_nova-conductor-1:health-probe-liveness:1" \
  "reply_nova-conductor-2:health-probe-readiness:1" \
  "reply_nova-conductor-3:health-probe-readiness:1" \
  "reply_nova-conductor-4:health-probe-liveness:1"; do
  $E rabbitmqctl delete_queue -p nova "$q" -t 60
done
```

**3. Verify that the reconstructed queue has a leader**

```bash
# The probe will automatically rebuild these queues the next time it runs (within a maximum of approximately 90 seconds), after which you can verify them as follows:
$E rabbitmq-queues quorum_status "reply_nova-conductor-3:health-probe-readiness:1" --vhost nova
```

- Seeing one member as `leader` and two as `followers` indicates that recovery is complete.


### issue 7. no space left on device

**Errors**

```console
kubectl get pod -A|grep -vi running |grep -vi complete
NAMESPACE          NAME                                                              READY   STATUS             RESTARTS          AGE
monitoring         kube-prometheus-stack-prometheus-node-exporter-qb4gl              0/1     CrashLoopBackOff   119 (118s ago)    11d
openstack          libvirt-libvirt-default-ppgfv                                     1/2     CrashLoopBackOff   101 (108s ago)    11d
```

- The two Pods failed for the same immediate reason: both were located on node `10.129.29.61`, and a bind mount operation during container startup returned the error **"no space left on device."**

**Root Cause**

- A large number of redundant mounts have been identified, with their origin traced back to this `libvirt` Pod:
  - In the host's mount table, the Pod's `projected` service-account directory appears **32,768 times**.
  - The host's `/run/secrets/kubernetes.io/serviceaccount` directory also appears **32,768 times**.
  - Spot checks reveal that these redundant entries belong to the same `tmpfs` instance and the same shared propagation group, `shared:996`.
  - The `libvirt-exporter` mounts the host's `/run` directory into the container using `Bidirectional` propagation. Since the service-account directory is located under `/var/run`  —which typically points to `/run` —  this creates a loop in the mount propagation, leading to repeated replication.

- In the `openstack/libvirt` HelmRelease, the `spec.values.libvirt.extraContainers` configuration for `libvirt-exporter` explicitly includes:

```yaml
volumeMounts:
- name: run
mountPath: /run
mountPropagation: Bidirectional
```

- This aligns closely with the recursive propagation of service-account mounts under the host's `/run` directory.

**Solution**

- Remove `mountPropagation: Bidirectional` from the exporter configuration.

```bash
kubectl -n openstack patch helmrelease libvirt --type=json \
  -p '[
    {"op":"test","path":"/metadata/resourceVersion","value":"6664233"},
    {"op":"test","path":"/spec/values/libvirt/extraContainers/0/name","value":"libvirt-exporter"},
    {"op":"test","path":"/spec/values/libvirt/extraContainers/0/volumeMounts/0/mountPropagation","value":"Bidirectional"},
    {"op":"remove","path":"/spec/values/libvirt/extraContainers/0/volumeMounts/0/mountPropagation"}
  ]'
```

- The first three `test` operations verify that the resource version, container name, and original values ​​match expectations; if any of these do not match, the patch will not be executed. This changes the configuration from:

```yaml
mountPath: /run
name: run
mountPropagation: Bidirectional
```

to:

```yaml
mountPath: /run
name: run
```

### issue 8. etcdserver: request timed out

**Errors** 

- Pod `kube-apiserver-feng-awc-2-1-cp` has restarted 92 times; the most recent occurrence was at 04:06:37 (due to a failed liveness probe, with exit code 137), approximately 9 hours after the previous restart.
- Around the same time, `ace-hub` reported "API server check failed ... context deadline exceeded," leading to a crash and subsequent restart.
- In the management cluster, the `controller-manager` has restarted 167 times, the `scheduler` 157 times, and the `cloud-controller-manager` 361 times.
- The disks for the two VMs (c16m32) in the management cluster are backed by Ceph volumes on HDD storage; the load on the host machine is not high (approx. 7/32 on `ip-10-129-31-43`).
- Inference: High disk I/O latency is slowing down the control plane, causing probes to time out. This is consistent with the "etcdserver: request timed out" symptoms previously observed in `feng-cos-2-68`.

**Root Cause**

- Currently, each OSD allows 3 concurrent scrub operations. Furthermore, `osd_scrub_sleep` is set to 0, meaning the scrubbing process performs continuous reads without yielding the disk.
- With 5 OSDs and 521 PGs, each PG is configured to undergo a "shallow" scrub at least once a day by default, and a "deep" scrub at least once every 7 days.
- A review of recent cluster logs reveals a concentration of scrub activity: 55 operations at 04:00 and 44 operations at 05:00, with the frequency dropping to single digits per hour thereafter.
- This timeframe aligns closely with the termination of the `apiserver` at 04:06, as well as reports of "slow operations" on `osd.3` between 04:26 and 04:29.
- There are currently 521 PGs in total (all in an "active+clean" state) distributed across 20 pools. Since each PG has 3 replicas, there are 1,563 PG replicas across the OSDs—averaging approximately 312 per OSD. This is the reason for the `TOO_MANY_PGS` warning (312 > the maximum of 250).

**Solution**

```bash
export KUBECONFIG=~/.kube/admin.conf
sudo kubectl -n rook-ceph exec -it deploy/rook-ceph-tools -- bash
```

- Since the Pod name changes every time it is recreated, using `deploy/rook-ceph-tools` is more reliable. Once inside, execute the following commands:

```bash
# New scrubs are only permitted to start during 0:00am ~ 6:00am Beijing Time
ceph config set osd osd_scrub_begin_hour 16
ceph config set osd osd_scrub_end_hour   22
ceph config set osd osd_max_scrubs       1
ceph config set osd osd_mclock_profile   high_client_ops
ceph config set osd osd_mclock_profile high_client_ops

# Adjust the PG count for these 5 pools, and set `pg_autoscale_mode` to `off` for each one to prevent the autoscaler from reverting your changes. The pools themselves, as well as the buckets and objects they contain, will remain unaffected.
ceph osd pool set default.rgw.buckets.data bulk false
for p in default.rgw.buckets.data default.rgw.log default.rgw.control default.rgw.meta default.rgw.buckets.index cinder.volumes; do
  ceph osd pool set $p pg_autoscale_mode off
  ceph osd pool set $p pg_num 8
done

# Verification Commands
ceph config dump | grep -E "scrub|mclock"            # Values in the configuration database
ceph tell osd.0 config get osd_mclock_profile        # Runtime value for a specific OSD
ceph config show osd.0 osd_mclock_profile            # Display value and its source

#Rollback Command
ceph config rm osd osd_mclock_profile
```