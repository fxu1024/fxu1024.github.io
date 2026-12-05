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
|Cloudera Cloud Core|ccc-lcm|container.repository.cloudera.com/awc/cloudera/ccc-lcm:2.0.0-b.56|
|Cloudera Cloud Core|flux|container.repository.cloudera.com/awc/cloudera/ccc-flux-manifest:2.0.0-b.135|
|Cloudera Cloud Factory|ccf-install|container.repository.cloudera.com/cloudera/ccf-install:2.0.0-b.25|
|Cloudera Cloud Factory|ccf|container.repository.cloudera.com/awc/cloudera/taikun/ccf:2.0.0-b.344|
|Anywhere Cloud|anywhere-cloud|container.repository.cloudera.com/awc/cloudera-helm/awc-core/anywhere-cloud:2.0.0-b.421|
|Anywhere Cloud|Data Services Marketplace|container.repository.cloudera.com/awc/cloudera/awc-marketplace|

|IP addresss |hostname |OS |description|
|10.129.80.140|ip-10-129-80-140.iopscloud.cloudera.com |Centos 8.4|DNS Server|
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

## 3. Update the host configuration before installing CCC

- Use standardized hostnames(ip-<ipv4 address>.iopscloud.cloudera.com).

  ```bash
  ssh ubuntu@feng-ccc1
  sudo -i
  hostnamectl set-hostname ip-10-129-80-140.iopscloud.cloudera.com
  ```

- Allow direct SSH logins as the root user using a password.

  ```bash
  echo "PermitRootLogin yes
  PasswordAuthentication yes" > /etc/ssh/sshd_config.d/00-root-login.conf
  sed -i '1d' /root/.ssh/authorized_keys
  systemctl restart ssh
  ```

- Configure an additional network interface (using Netplan) and rename it predictably to `ens8` for VLAN trunks.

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

- Disable 5-level paging by adding `no5lvl` to the GRUB kernel boot parameters. This change **requires a host reboot to take effect**.
  - Back up and edit the GRUB configuration file:

  ```bash
  sudo cp -a /etc/default/grub /etc/default/grub.before-no5lvl
  sudo vi /etc/default/grub
  ```

  - Locate `GRUB_CMDLINE_LINUX` and **append `no5lvl` inside the quotation marks** of the existing parameters. For example, if it currently looks like this:
  
  ```bash
  GRUB_CMDLINE_LINUX="console=tty1 console=ttyS0"
  ```
  
  - Change it to:

  ```bash
  GRUB_CMDLINE_LINUX="console=tty1 console=ttyS0 no5lvl"
  ```

  - If it is currently empty, change it to:

  ```bash
  GRUB_CMDLINE_LINUX="no5lvl"
  ```

  - Keep all other parameters in the file intact. After saving the file, regenerate the GRUB configuration:

  ```bash
  sudo update-grub
  ```

  - Confirm the command succeeds, then reboot the host during a maintenance window:

  ```bash
  sudo reboot
  ```

  - After rebooting, verify that the running kernel has loaded the parameter:

  ```bash
  cat /proc/cmdline
  ```

  - The output should include `no5lvl`. You can also verify that 5-level paging (`la57`) is no longer active by running:

  ```bash
  grep -m1 '^flags' /proc/cpuinfo | grep -o '\bla57\b' || echo "la57 not shown"
  ```



