---
layout: default
title: Deploying Cloudera Cloud Core on Platform9
nav_order: 1
parent: Deployment
grand_parent: Anywhere Cloud
---

# Deploying Cloudera Cloud Core on Platform9
{: .no_toc }

- TOC
{:toc}

---

## 1. Introduction to the Platform9 environment

|Category|Item|Registry|
|Cloudera Cloud Core|ccc-lcm|container.repository.cloudera.com/awc/cloudera/ccc-lcm:1.1.0-b50|
|Cloudera Cloud Core|flux|container.repository.cloudera.com/awc/cloudera/ccc-flux-manifest:2.0.0-b.135|
|Cloudera Cloud Factory|ccf-install|container.repository.cloudera.com/cloudera/ccf-install:2.0.0-b.25|
|Cloudera Cloud Factory|ccf|container.repository.cloudera.com/awc/cloudera/taikun/ccf:2.0.0-b.344|
|Anywhere Cloud|anywhere-cloud|container.repository.cloudera.com/awc/cloudera-helm/awc-core/anywhere-cloud:2.0.0-b.421|
|Anywhere Cloud|Data Services Marketplace|container.repository.cloudera.com/awc/cloudera/awc-marketplace|

|IP addresss |hostname |OS |description|
|10.129.80.140|ip-10-129-80-140.iopscloud.cloudera.com |Centos 8.4|FREEIPA Server|
|10.129.80.144|ip-10-129-80-144.iopscloud.cloudera.com |Ubuntu 24.04|CCC Node 1|
|10.129.80.145|ip-10-129-80-145.iopscloud.cloudera.com |Ubuntu 24.04|CCC Node 2|
|10.129.80.146|ip-10-129-80-146.iopscloud.cloudera.com |Ubuntu 24.04|CCC Node 3|

## 2. Launch three OpenStack virtual machines

- Get environment variables directly from the OpenStack Dashboard (Horizon) under Access & Security > Openstack RC.

![](../../assets/images/awc/ccc001.png)

- Load the above variables into the current shell session.

- Lunch 3 instances (`feng-ccc1` ~ `feng-ccc3`) using the OpenStack CLI. Taking `feng-ccc1` as an example.
  - *--image*: Specifies the source operating system image (**Ubuntu 24.04**) used to boot the instance.
  - *--flavor*: Defines the hardware sizing profile (**32 CPU cores, 128GB RAM**).
  - *--security-group*: Attaches the default virtual firewall ruleset.
  - *--availability-zone*: Targets the specific CLOUD physical compute zone.
  - *--key-name*: Injects the public SSH key associated with feng-keypair.
  - *--property group*: Attaches custom metadata (key=value) to the instance.
  - *--boot-from-volume*: Instructs OpenStack (Cinder) to create a persistent **160 GB** block storage volume.
  - *--port*: Connects the instance to a pre-created Neutron network port (osft-nw-port-10-129-80-144).
  - *feng-ccc1*: Specify the display name of the new virtual machine.

  ```bash
  openstack server create \
    --image ubuntu-24-04-base \
    --flavor  r2.2xlarge \
    --security-group default \
    --availability-zone CLOUD \
    --key-name feng-keypair \
    --property group=602829f3-78eb-45e8-8cc2-e570f8be5378 \
    --boot-from-volume 160  \
    --port osft-nw-port-10-129-80-144 \
    feng-ccc1
  ```

- Create 3 Cinder block storage volumes (`feng-ccc1` ~ `feng-ccc3`) using the OpenStack CLI.

  ```bash
  openstack volume create \
    --size 1000 \
    --availability-zone nova \
    --non-bootable \
    --read-write \
    feng-ccc1
  ```

- Attache the volume (`feng-ccc1` ~ `feng-ccc3`) to the running instance (`feng-ccc1` ~ `feng-ccc3`).

  ```bash
  openstack server add volume \
    --device '/dev/vdb' \
    feng-ccc1   \
    feng-ccc1
  ```

- Attache an additional virtual network interface (NIC) to the running instance (`feng-ccc1` ~ `feng-ccc3`).

  ```bash
  openstack server add network feng-ccc1 COMPUTE_POOL_01_NET
  ```

- Get MAC Address of the additional virtual network interface (`feng-ccc1` ~ `feng-ccc3`).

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

## 3. Update the hostname and configure network interface

- Use standardized hostnames(`ip-<ipv4 address>.iopscloud.cloudera.com`). Update `feng-ccc1` through `feng-ccc3` in sequence.

  ```bash
  ssh ubuntu@feng-ccc1
  ```

  ```bash    
  sudo -i
  hostnamectl set-hostname ip-10-129-80-144.iopscloud.cloudera.com
  ```

- Configure an additional network interface (using Netplan) and rename it predictably to `ens8` for VLAN trunks. Update `feng-ccc1` through `feng-ccc3` in sequence.

  ```bash
  ssh ubuntu@ip-10-129-80-144.iopscloud.cloudera.com
  ```
  
  ```bash   
  export MAC_ADDRESS="fa:16:3e:13:dd:26"
  cat > /etc/netplan/60-provider.yaml <<EOF
  network:
    version: 2
    renderer: networkd
    ethernets:
      provider-uplink:
        match:
          macaddress: "${MAC_ADDRESS}"
        set-name: ens8
        dhcp4: false
        dhcp6: false
        link-local: []
        mtu: 1500
        optional: true  
  EOF
  
  chmod 600 /etc/netplan/60-provider.yaml
  netplan generate
  netplan apply
  ```

## 4. Manually create CCC DNS records

- Log in to the FreeIPA Server and add A records using the `ipa` command

  ```bash
  ssh centos@ip-10-129-80-140.iopscloud.cloudera.com
  ```
  
  ```bash  
  ipa dnszone-del iopscloud.cloudera.com.
  ipa dnszone-del 80.129.10.in-addr.arpa.
  ipa dnszone-add iopscloud.cloudera.com.
  ipa dnszone-add --name-from-ip=10.129.80.0/24
  ipa dnsrecord-add iopscloud.cloudera.com. ip-10-129-80-144 --a-rec 10.129.80.144 --a-create-reverse
  ipa dnsrecord-add iopscloud.cloudera.com. ip-10-129-80-145 --a-rec 10.129.80.145 --a-create-reverse
  ipa dnsrecord-add iopscloud.cloudera.com. ip-10-129-80-146 --a-rec 10.129.80.146 --a-create-reverse
  ipa dnszone-add ccc.ecscloud.iopscloud.cloudera.com.
  ipa dnsrecord-add ccc.ecscloud.iopscloud.cloudera.com. '*' --a-rec={10.129.80.144,10.129.80.145,10.129.80.146}
  ```

- Wildcard covers all service hostnames (`keystone.ccc...`, `horizon.ccc...`, etc.). No
separate **`A`** record is required for the apex `ccc.ecscloud.iopscloud.cloudera.com`.


## 5. Enable Passwordless SSH

- Run on `feng-ccc1` as **`ubuntu`**. The key lives on node 1 instead of a laptop. The first `ssh-copy-id` to each host may ask for the **`ubuntu`** password.

  ```bash
  ssh ubuntu@ip-10-129-80-144.iopscloud.cloudera.com
  ```
  
  ```bash  
  SSH_OPTS=(-o StrictHostKeyChecking=accept-new)
  
  NODES=(
    ip-10-129-80-144.iopscloud.cloudera.com
    ip-10-129-80-145.iopscloud.cloudera.com
    ip-10-129-80-146.iopscloud.cloudera.com
  )
  
  if [ -f "${HOME}/.ssh/id_ed25519" ]; then
    SSH_KEY="${HOME}/.ssh/id_ed25519"
  elif [ -f "${HOME}/.ssh/id_rsa" ]; then
    SSH_KEY="${HOME}/.ssh/id_rsa"
  else
    SSH_KEY="${HOME}/.ssh/id_ed25519"
    ssh-keygen -t ed25519 -f "${SSH_KEY}" -N ""
  fi
  
  for node in "${NODES[@]}"; do
    echo "=== Copying SSH key to ${node} ==="
    ssh-copy-id -f -i "${SSH_KEY}.pub" "${SSH_OPTS[@]}" "ubuntu@${node}"
  done
  
  for node in "${NODES[@]}"; do
    echo "=== Verifying SSH to ${node} ==="
    ssh -i "${SSH_KEY}" "${SSH_OPTS[@]}" -o BatchMode=yes \
      "ubuntu@${node}" \
      "echo Successfully connected to \$(hostname -f 2>/dev/null || hostname)"
  done
  ```

- Run on `feng-ccc1` as **`ubuntu`**. The first `ssh -t` to each node may ask for the **`ubuntu`** password.

  ```bash
  for node in "${NODES[@]}"; do
    echo "=== Enabling passwordless sudo on ${node} ==="
    ssh -t "ubuntu@${node}" "printf '%s\n' 'ubuntu ALL=(ALL) NOPASSWD:ALL' | sudo tee /etc/sudoers.d/ubuntu >/dev/null && sudo chmod 0440 /etc/sudoers.d/ubuntu && sudo visudo -cf /  etc/sudoers.d/ubuntu"
  
    echo "=== Verifying passwordless sudo on ${node} ==="
    ssh "ubuntu@${node}" "sudo -n true && echo \"PASS passwordless sudo works on \$(hostname -f 2>/dev/null || hostname)\""
  done
  ```

## 6. Prepare data disks for Rook Ceph OSD discovery

- Each node has 1TB data disks. Use the `/dev/vdb` (kernel names differ per node).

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

## 7. Set kernel sysctl settings on all nodes

- update sysctl parameters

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

- Apply KVM device permissions udev rule

  ```bash
  for node in "${NODES[@]}"; do
    echo "=== ${node} ==="
    ssh "ubuntu@${node}" "sudo tee /etc/udev/rules.d/99-cldr-udev.rules >/dev/null <<'EOF'
  KERNEL==\"kvm\", OWNER=\"root\", GROUP=\"103\", MODE=\"0660\"
  EOF
  sudo udevadm control --reload-rules && sudo udevadm trigger --sysname-match=kvm && echo applied"
  done
  ```

- Disable 5-level paging by adding `no5lvl` to the GRUB kernel boot parameters. Update `feng-ccc1` through `feng-ccc3` in sequence. This change **requires a host reboot to take effect**. 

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

## 8. Reboot all nodes

- Reboot all three nodes **one at a time**. Wait for each node to come back before.
- After rebooting, verify that the running kernel has loaded the parameter:

  ```bash
  for node in "${NODES[@]}"; do
    echo "=== ${node} ==="
    ssh "ubuntu@${node}" \
      "cat /proc/cmdline"
  done
  ```

- The output should include `no5lvl`. You can also verify that 5-level paging (`la57`) is no longer active by running:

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


## 9. Set DNS setting on all nodes

- Modify DNS to point to the FreeIPA server.

```bash
for node in "${NODES[@]}"; do
  echo "=== ${node} ==="
  ssh "ubuntu@${node}" "sudo resolvectl dns ens3 10.129.80.140 && nslookup *.ccc.ecscloud.iopscloud.cloudera.com"
done
```

## 10. Log in to the installation node `feng-ccc1`, switch to `root`, and create the base directory

- On node `feng-ccc1` as **`ubuntu`**, switch to **`root`**. All subsequent commands run as
**`root`** on node `feng-ccc1` unless noted. SSH to other nodes stays **`ubuntu@`**.

  ```bash
  sudo -i
  mkdir -p /opt/ccc-installation
  cd /opt/ccc-installation
  ```

## 11. Distribute installer SSH key to all nodes

- Run as **`root`** on node `feng-ccc1`. Uses `/root/.ssh/id_ed25519` for the CCC installer
and for **`ubuntu@`** SSH to cluster nodes (create the key only if missing).

  ```bash
  SSH_KEY=/root/.ssh/id_ed25519
  KNOWN_HOSTS=/root/.ssh/known_hosts
  
  if [ ! -f "${SSH_KEY}" ]; then
    ssh-keygen -t ed25519 -f "${SSH_KEY}" -N ""
  fi
  
  for node in "${NODES[@]}"; do
    ssh-keygen -R "${node}" -f "${KNOWN_HOSTS}" 2>/dev/null || true
    echo "=== Copying ${SSH_KEY}.pub to ${node} ==="
    ssh-copy-id -f -i "${SSH_KEY}.pub" "${SSH_OPTS[@]}" "ubuntu@${node}"
  done
  ```

## 12. Install Podman on the installation node

  ```bash
  apt update
  apt install -y podman
  podman --version
  ```

## 13. Log in to Cloudera container registry and pull the CCC LCM installer image

  ```bash
  PAYWALL_CREDS=/opt/ccc-installation/creds/paywall.txt
  CLDR_REGISTRY="container.repository.cloudera.com"
  CLDR_USERNAME="$(sed -n '1p' "${PAYWALL_CREDS}")"
  CLDR_PASSWORD="$(sed -n '2p' "${PAYWALL_CREDS}")"
  IMAGE="${CLDR_REGISTRY}/ccc-lcm/ccc-lcm:1.1.0-b50"
  
  echo "${CLDR_PASSWORD}" | podman login --compat-auth-file /root/.docker/config.json \
    "${CLDR_REGISTRY}" -u "${CLDR_USERNAME}" --password-stdin
  podman pull "${IMAGE}"
  podman image exists "${IMAGE}" && echo "PASS ${IMAGE}"
  ```

## 14. Create local Site OCI registry

- Download and run the Docker Registry version 2 container on the node `feng-ccc1`.

  ```bash
  sudo mkdir -p /opt/site-registry/{data,auth,tls}
  
  sudo apt update
  sudo apt install -y apache2-utils
  sudo htpasswd -Bc /opt/site-registry/auth/htpasswd admin
  
  sudo openssl req -newkey rsa:4096 \
    -nodes -sha256 -x509 -days 3650 \
    -keyout /opt/site-registry/tls/registry.key \
    -out /opt/site-registry/tls/registry.crt \
    -subj "/CN=ip-10-129-80-144.iopscloud.cloudera.com" \
    -addext "subjectAltName=DNS:ip-10-129-80-144.iopscloud.cloudera.com,IP:10.129.80.144"
  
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
  
  
  sudo chmod 600 /opt/site-registry/tls/registry.key
  sudo chmod 600 /opt/site-registry/auth/htpasswd
  sudo chmod 644 /opt/site-registry/tls/registry.crt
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
  
  # Installing CA into the system certificate store on Ubuntu
  install -m 0644 \
    /opt/site-registry/tls/registry.crt \
    /usr/local/share/ca-certificates/site-registry-ca.crt
  
  update-ca-certificates
  
  # CA trust check
  curl -v https://10.129.80.144:5000/v2/

  ```

- Login and read/write test (credentials from file; no copy-paste)

  ```bash
  HARBOR_CREDS=/opt/ccc-installation/creds/harbor.txt
  OCI_REGISTRY="10.129.80.144:5000"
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

## 15. Run the CCC LCM installer (unattended)

- Use tmux. During stage **`flux`**, run [Pre-create OpenStack TLS secrets](#pre-create-openstack-tls-secrets-during-the-flux-stage)
in a second terminal.

- Prepare installer config files (inventory.ini, inventory.yaml, site.yaml)

  ```bash
mkdir -p /opt/ccc-installation/config

  cat >/opt/ccc-installation/config/inventory.ini <<EOF
  [all]
  ip-10-129-80-144.iopscloud.cloudera.com ansible_host=10.129.80.144 ip=10.129.80.144
  ip-10-129-80-145.iopscloud.cloudera.com ansible_host=10.129.80.145 ip=10.129.80.145
  ip-10-129-80-146.iopscloud.cloudera.com ansible_host=10.129.80.146 ip=10.129.80.146
  
  [kube_control_plane]
  ip-10-129-80-144.iopscloud.cloudera.com
  ip-10-129-80-145.iopscloud.cloudera.com
  ip-10-129-80-146.iopscloud.cloudera.com
  
  [etcd]
  ip-10-129-80-144.iopscloud.cloudera.com
  ip-10-129-80-145.iopscloud.cloudera.com
  ip-10-129-80-146.iopscloud.cloudera.com
  
  [kube_node]
  ip-10-129-80-144.iopscloud.cloudera.com
  ip-10-129-80-145.iopscloud.cloudera.com
  ip-10-129-80-146.iopscloud.cloudera.com
  
  [k8s_cluster:children]
  kube_node
  kube_control_plane
  EOF
  
  
  PAYWALL_CREDS=/opt/ccc-installation/creds/paywall.txt
  HARBOR_CREDS=/opt/ccc-installation/creds/harbor.txt
  
  export CLDR_USERNAME="$(sed -n '1p' "${PAYWALL_CREDS}")"
  export SITE_REGISTRY_BASE='10.129.80.144:5000/awc-site'
  export SITE_REGISTRY_USERNAME="$(sed -n '1p' "${HARBOR_CREDS}")"
  
  cat >/opt/ccc-installation/config/inventory.yaml <<EOF
  kubernetes_inventory_file: config/inventory.ini
  kubernetes_ssh_user: ubuntu
  kubernetes_ssh_private_key_path: /root/.ssh/id_ed25519
  
  # The underlying interface has an MTU of 1500; VXLAN introduces an encapsulation overhead of 50 bytes.
  network_plugin_mtu: "1450"
  calico_vxlan_mode: Always
  calico_ipip_mode: Never
  oci_registry_base: container.repository.cloudera.com/ccc-lcm
  oci_registry_username: ${CLDR_USERNAME}
  oci_site_registry_base: ${SITE_REGISTRY_BASE}
  oci_site_registry_username: ${SITE_REGISTRY_USERNAME}
  
  node_label_storage_daemon_nodes:
    - ip-10-129-80-144.iopscloud.cloudera.com
    - ip-10-129-80-145.iopscloud.cloudera.com
    - ip-10-129-80-146.iopscloud.cloudera.com
  node_label_storage_osd_nodes:
    - ip-10-129-80-144.iopscloud.cloudera.com
    - ip-10-129-80-145.iopscloud.cloudera.com
    - ip-10-129-80-146.iopscloud.cloudera.com
  node_label_control_plane_nodes:
    - ip-10-129-80-144.iopscloud.cloudera.com
    - ip-10-129-80-145.iopscloud.cloudera.com
    - ip-10-129-80-146.iopscloud.cloudera.com
  node_label_compute_nodes:
    - ip-10-129-80-144.iopscloud.cloudera.com
    - ip-10-129-80-145.iopscloud.cloudera.com
    - ip-10-129-80-146.iopscloud.cloudera.com
  node_label_octavia_nodes:
    - ip-10-129-80-144.iopscloud.cloudera.com
    - ip-10-129-80-145.iopscloud.cloudera.com
    - ip-10-129-80-146.iopscloud.cloudera.com
  
  storage_disk_selection:
    ip-10-129-80-144.iopscloud.cloudera.com:
      - /dev/vdb
    ip-10-129-80-145.iopscloud.cloudera.com:
      - /dev/vdb
    ip-10-129-80-146.iopscloud.cloudera.com:
      - /dev/vdb
  EOF
  
  
  cat >/opt/ccc-installation/config/site.yaml <<EOF
  base_domain: ccc.ecscloud.iopscloud.cloudera.com
  tunnel_interface: ens3
  bridge_interface: ens8
  ceph_mons_raw:
    - 10.129.80.144
    - 10.129.80.145
    - 10.129.80.146
  ceph_public: 10.129.80.0/22
  ceph_cluster: 10.129.80.0/22
  cinder_default_volume_type: hdd
  base_manifest_version: 1.1.0-b50
  
  ext_net_vlan_id: ""
  ext_net_mtu: "1500"
  ext_net_cidr: 10.129.28.0/22
  ext_net_gateway: 10.129.28.1
  ext_net_pool: 10.129.29.100,10.129.31.250
  EOF
  ```


- Start unattended install

  ```bash
  tmux new-session -A -s ccc-install
  
  PAYWALL_CREDS=/opt/ccc-installation/creds/paywall.txt
  HARBOR_CREDS=/opt/ccc-installation/creds/harbor.txt
  export LCM_SECRET_OCI_REGISTRY_TOKEN="$(sed -n '2p' "${PAYWALL_CREDS}")"
  export LCM_SECRET_OCI_SITE_REGISTRY_TOKEN="$(sed -n '2p' "${HARBOR_CREDS}")"
  export IMAGE='container.repository.cloudera.com/ccc-lcm/ccc-lcm:1.1.0-b50'
  
  podman run --rm --name ccc-lcm --network host \
    -v /opt/ccc-installation:/opt/ccc-lcm \
    -v /root/.ssh:/root/.ssh:ro \
    -v /etc/ssl/certs:/etc/ssl/certs:ro \
    -e LCM_SECRET_OCI_REGISTRY_TOKEN \
    -e LCM_SECRET_OCI_SITE_REGISTRY_TOKEN \
    "${IMAGE}" \
    --site-id feng-ccc \
    --config config/inventory.yaml \
    --config config/site.yaml \
    --unattended
  ```

 - Resume after a failed stage

  ```bash
  podman run --rm --name ccc-lcm --network host \
    -v /opt/ccc-installation:/opt/ccc-lcm \
    -v /root/.ssh:/root/.ssh:ro \
    -v /etc/ssl/certs:/etc/ssl/certs:ro \
    -e LCM_SECRET_OCI_REGISTRY_TOKEN \
    -e LCM_SECRET_OCI_SITE_REGISTRY_TOKEN \
    "${IMAGE}" \
    --site-id feng-ccc \
    --config config/inventory.yaml \
    --config config/site.yaml \
    --profile-mode merge \
    --from-stage ccf_resources \
    --unattended
  ```

- Tail the log in another terminal:

  ```bash
  sudo tail -f /opt/ccc-installation/logs/installer-runtime-log-*.log
  ```





