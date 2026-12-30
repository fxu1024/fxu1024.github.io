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

- 完整命令参考：[OpenStackClient 官方命令列表](https://docs.openstack.org/python-openstackclient/latest/cli/command-list.html)。
- 后面的 `<VM_ID>`、`<PROJECT_ID>` 等请替换成实际 ID。不同 OpenStack 客户端版本支持的参数可能略有差异，可使用 `$OS help <命令>` 查看本环境的帮助。

```bash
OS=/opt/ccc-installation/openstack-cli-admin
```

### 1. 虚拟机（Nova）

```bash
# 当前项目中的虚拟机
$OS server list

# 所有项目中的虚拟机和宿主机信息
$OS server list --all-projects --long

# 按名称过滤
$OS server list --all-projects --name feng-cos --long

# 查看所有集群的宿主机信息
$OS server list --all-projects -f value -c ID -c Name -c Status -c Networks 2>&1 | sort -k2 | cut -c1-200; echo; for id in $($O server list --all-projects -f value -c ID); do $OS server show $id -f json | python3 -c '
import json,sys
d=json.load(sys.stdin)
print("%-32s %-8s %-18s %s"%(d["name"],d["status"],d["flavor"]["name"] if isinstance(d["flavor"],dict) else d["flavor"],d["OS-EXT-SRV-ATTR:hypervisor_hostname"]))'; done | sort

# 查看CCF集群的宿主机信息
$OS server list --all-projects --name '^ccf-cluster-' -f value -c ID -c Name -c Status -c Networks 2>&1 | sort -k2 | cut -c1-200; echo; for id in $($O server list --all-projects --name '^ccf-cluster-' -f value -c ID); do $OS server show $id -f json | python3 -c '
import json,sys
d=json.load(sys.stdin)
print("%-32s %-8s %-18s %s"%(d["name"],d["status"],d["flavor"]["name"] if isinstance(d["flavor"],dict) else d["flavor"],d["OS-EXT-SRV-ATTR:hypervisor_hostname"]))'; done | sort

# 查看DS集群的宿主机信息
$OS server list --all-projects --name feng-cos -f value -c ID -c Name -c Status -c Networks 2>&1 | sort -k2 | cut -c1-200; echo; for id in $($O server list --all-projects --name feng-cos -f value -c ID); do $OS server show $id -f json | python3 -c '
import json,sys
d=json.load(sys.stdin)
print("%-32s %-8s %-18s %s"%(d["name"],d["status"],d["flavor"]["name"] if isinstance(d["flavor"],dict) else d["flavor"],d["OS-EXT-SRV-ATTR:hypervisor_hostname"]))'; done | sort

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

# 启动、停止、重启
$OS server start <VM_ID>
$OS server stop <VM_ID>
$OS server reboot --soft <VM_ID>
$OS server reboot --hard <VM_ID>

# 删除并等待完成
# 删除前应确认虚拟机归属和卷的 `delete_on_termination` 配置；删除 VM 不一定会删除启动卷。
$OS server delete --wait <VM_ID>
```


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

# 浮动 IP：
$OS floating ip list
$OS floating ip show <FLOATING_IP_ID>

# 例如查看之前发现的 bastion 浮动 IP：
$OS floating ip show 59415816-ea33-4871-b467-b1600b645b35 \
  -c floating_ip_address -c port_id -f json

# 安全组：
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

# 挂载卷到虚拟机
$OS server add volume <VM_ID> <VOLUME_ID>

# 从虚拟机卸载卷
# 对于 `in-use` 的卷，先用 `volume show` 确认附件和实际使用情况，再决定是否卸载；不要仅通过修改数据库状态清理附件。
$OS server remove volume <VM_ID> <VOLUME_ID>
```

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

## kubectl Command List

### 1. pods

```bash
kubectl get pod -A|grep -vi running|grep -vi completed

kubectl -n cnpg-system exec awc-core-postgres-1 -- \
  psql -U postgres -d awc_console \
  -c '\d public.clusters' \
  -c "SELECT id, name, status, status_reason, taikun_project_id
      FROM public.clusters
      WHERE id = 2;"
```

### 2. reconcile

```bash
kubectl -n awc-core patch helmrelease knox \
  --type=merge -p '{"spec":{"upgrade":{"timeout":"10m"}}}'

TOKEN=$(date +%s)
kubectl annotate helmrelease knox -n awc-core \
  reconcile.fluxcd.io/requestedAt="$TOKEN" \
  reconcile.fluxcd.io/resetAt="$TOKEN" \
  --overwrite


flux reconcile helmrelease knox \
  -n awc-core \
  --reset \
  --timeout=15m  

kubectl logs -n flux-system \
  deployment/helm-controller -f --since=1m \
  | grep --line-buffered '"name":"knox"'

kubectl get pods -n knox -w  

kubectl get hr knox -n awc-core -o json | jq '{
  values: .spec.values,
  valuesFrom: .spec.valuesFrom,
  chart: .spec.chart,
  chartRef: .spec.chartRef
}'
```

### 3. rabbitmq

```bash
kubectl exec openstack-rabbitmq-rabbitmq-0 -- \
  rabbitmqctl list_queues -p nova name state online --timeout 30 \
  | grep 'reply_nova-conductor'

kubectl exec openstack-rabbitmq-rabbitmq-0 -- \
  rabbitmqctl delete_queue -p nova \
  'reply_nova-conductor-1:health-probe-readiness:1'  

```

### 4. tekton tasks

- 检查 Flux 镜像及 Chart 来源：

```bash
kubectl get ocirepositories,helmrepositories -A
```

- 检查 Tekton Pipeline：

```bash
kubectl get pipelinerun,taskrun -n tekton
```

```bash
kubectl logs -n tekton-pipelines \
  deployment/tekton-pipelines-controller \
  --since=3h |
  grep -Ei 'affinity-assistant|ff61967780|7vsl4|skncs'


kubectl logs -n tekton \
  create-feng-awc-2-1-skncs-kubernetes-install-pod-retry2 \
  --all-containers=true \
  --prefix=true \
  --tail=200

kubectl delete pod -n tekton --field-selector=status.phase=Failed

kubectl get pod create-feng-cos-2-67-sfght-kubernetes-install-pod -n tekton -o json | jq '.spec.affinity'

kubectl -n tekton patch taskrun \
  create-feng-awc-2-1-skncs-bootstrap \
  --type merge \
  -p '{"spec":{"status":"TaskRunCancelled"}}'
```

## bao Command List

```bash
sudo -E kubectl -n taikun exec -it ccf-openbao-0 -c openbao -- sh

bao kv get -format=json pipelines/feng-cai-2-74 | grep -oE '^ {6}"[^"]+":'

bao kv get -field=result pipelines/feng-cai-2-74 | base64 -d
```

### 1. 用 SSH CA 签你自己的公钥

- 每个集群在 OpenBao 里都有一个 SSH 引擎，挂载点就是集群名，角色是 `itera-role`：
  - 挂载点：`feng-cai-2-74`
  - 角色：`itera-role`，只允许签发给用户 `ubuntu`，证书有效期 24 小时

- 在 OpenBao 的 pod 里把公钥内容贴进去，公钥不是机密。下面用 root 的 ed25519 公钥：

```sh
# 这里贴 /root/.ssh/id_ed25519.pub 的完整内容
bao write -field=signed_key feng-cai-2-74/sign/itera-role \
  valid_principals=ubuntu \
  public_key='ssh-ed25519 AAAAC3...'
```

- 输出是一行证书，在 29-27 上保存到 root 密钥的同名目录。OpenSSH 会自动使用 `<密钥名>-cert.pub`：

```bash
sudo tee /root/.ssh/id_ed25519-cert.pub >/dev/null   # 粘贴上一步的输出，然后按 Ctrl-D
sudo chmod 600 /root/.ssh/id_ed25519-cert.pub
```

- 用你原来的命令登录。证书会同时用于跳板机和 master-1：

```bash
ssh -i /root/.ssh/id_ed25519 \
  -o 'ProxyCommand=ssh -i /root/.ssh/id_ed25519 -W %h:%p ubuntu@10.129.81.95' \
  ubuntu@192.168.101.238
```

- 注意
1. 证书 24 小时后失效，到时候重新签一次。
2. 你的 token 要有权限对这个挂载点执行 `sign`。如果提示 permission denied，就用管理员 token。
3. 如果登录失败，加上 `-v` 看服务器接受的是不是证书。



