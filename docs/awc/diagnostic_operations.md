---
layout: default
title: Diagnostic operations
nav_order: 10
parent: Deployment
grand_parent: Anywhere Cloud
---

# Diagnostic operations
{: .no_toc }

- TOC
{:toc}

---

## Openstack Command List

```bash
OS=/opt/ccc-installation/openstack-cli-admin
```

后面的 `<VM_ID>`、`<PROJECT_ID>` 等请替换成实际 ID。不同 OpenStack 客户端版本支持的参数可能略有差异，可使用 `$OS help <命令>` 查看本环境的帮助。

### 1. 虚拟机（Nova）

```bash
# 当前项目中的虚拟机
$OS server list

# 所有项目中的虚拟机和宿主机信息
$OS server list --all-projects --long

# 按名称过滤
$OS server list --all-projects --name feng-ozone --long

# 查看指定虚拟机详情，包括故障、宿主机和挂载卷
$OS server show <VM_ID>

# 只看故障信息
$OS server show <VM_ID> -c fault -f json

# 查看虚拟机的创建、删除等操作历史
$OS server event list <VM_ID>

# 查看某次操作详情
$OS server event show <VM_ID> <REQUEST_ID>

# 查看控制台日志
$OS console log show <VM_ID>

# 查看虚拟机挂载的卷
$OS server volume list <VM_ID>
```

常用操作：

```bash
# 启动、停止、重启
$OS server start <VM_ID>
$OS server stop <VM_ID>
$OS server reboot --soft <VM_ID>
$OS server reboot --hard <VM_ID>

# 删除并等待完成
$OS server delete --wait <VM_ID>
```

删除前应确认虚拟机归属和卷的 `delete_on_termination` 配置；删除 VM 不一定会删除启动卷。

### 2. 计算服务和宿主机

```bash
# 查看 Nova 各服务状态
$OS compute service list

# 只看 nova-compute
$OS compute service list --service nova-compute

# 查看计算节点
$OS hypervisor list

# 查看指定计算节点详情
$OS hypervisor show <HYPERVISOR_NAME_OR_ID>

# 查看 hypervisor 汇总资源
$OS hypervisor stats show

# 查看可用区
$OS availability zone list --compute
```

### 3. 网络、子网和端口（Neutron）

```bash
# 网络
$OS network list
$OS network show <NETWORK_ID>

# 子网
$OS subnet list
$OS subnet show <SUBNET_ID>

# 路由器
$OS router list
$OS router show <ROUTER_ID>

# 端口
$OS port list
$OS port show <PORT_ID>

# 查看某台虚拟机的端口
$OS port list --server <VM_ID>

# 查看某个项目的端口
$OS port list --project <PROJECT_ID> --long

# 查看某个网络中的端口
$OS port list --network <NETWORK_ID>
```

浮动 IP：

```bash
$OS floating ip list
$OS floating ip show <FLOATING_IP_ID>
```

例如查看之前发现的 bastion 浮动 IP：

```bash
$OS floating ip show 59415816-ea33-4871-b467-b1600b645b35 \
  -c floating_ip_address -c port_id -f json
```

安全组：

```bash
$OS security group list
$OS security group show <SECURITY_GROUP_ID>
$OS security group rule list <SECURITY_GROUP_ID>
```

### 4. 云硬盘和快照（Cinder）

```bash
# 当前项目中的卷
$OS volume list

# 所有项目中的卷
$OS volume list --all-projects --long

# 查看卷状态和附件
$OS volume show <VOLUME_ID>

# 查看卷快照
$OS volume snapshot list
$OS volume snapshot show <SNAPSHOT_ID>

# 查看卷服务
$OS volume service list
```

挂载与卸载：

```bash
# 挂载卷到虚拟机
$OS server add volume <VM_ID> <VOLUME_ID>

# 从虚拟机卸载卷
$OS server remove volume <VM_ID> <VOLUME_ID>
```

对于 `in-use` 的卷，先用 `volume show` 确认附件和实际使用情况，再决定是否卸载；不要仅通过修改数据库状态清理附件。

### 5. 镜像、规格和项目

```bash
# 镜像
$OS image list
$OS image show <IMAGE_ID>

# 实例规格
$OS flavor list
$OS flavor show <FLAVOR_NAME_OR_ID>

# 项目
$OS project list
$OS project show <PROJECT_ID>

# 项目配额
$OS quota show <PROJECT_ID>

# 服务和 API endpoint
$OS service list
$OS endpoint list
```

### 6. 过滤和输出格式

```bash
# JSON 输出，便于 jq 处理
$OS server list --all-projects -f json

# 只显示指定列
$OS server list --all-projects \
  -c ID -c Name -c Status -f table

# 只输出值，适合脚本
$OS server show <VM_ID> -c status -f value

# 查看某条命令的本地帮助
$OS help server list
$OS help server event
$OS help port list
$OS help volume show
```

完整命令参考：[OpenStackClient 官方命令列表](https://docs.openstack.org/python-openstackclient/latest/cli/command-list.html)。



