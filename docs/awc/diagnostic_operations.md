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

## AWC 2.0 排查流程

![](../../assets/images/awc/dig001.png)

### 1. CCF Management Cluster

- 首先检查 CCF 中的 Tekton PipelineRun。

```bash
export KUBECONFIG=~/.kube/ccf.conf

kubectl get pipelineruns -A
kubectl get taskruns -A
```

- 查看 TaskRun 的执行结果：

```bash
kubectl get taskruns -A \
  -o custom-columns='NAMESPACE:.metadata.namespace,NAME:.metadata.name,STATUS:.status.conditions[0].status,REASON:.status.conditions[0].reason'
```

- 检查失败的 TaskRun：

```bash
kubectl -n <NAMESPACE> describe taskrun <TASKRUN_NAME>
```

```bash
kubectl -n <NAMESPACE> get taskrun <TASKRUN_NAME> \
  -o jsonpath='{.status.podName}'
```

- 然后查看对应 Pod 日志：

```bash
kubectl -n <NAMESPACE> logs <POD_NAME> \
  --all-containers=true \
  --prefix=true
```

### 2. AWC Console Cluster

- 切换到 AWC Console Cluster 对应的 Kubeconfig。

```bash
export KUBECONFIG=~/.kube/awc.conf
```

- 首先发现 AWC 的 CRD：

```bash
kubectl get crd | grep -Ei \
  'remotecluster|blueprint|enginedeployment|manifestbundle|ace'

kubectl api-resources | grep -Ei \
  'remotecluster|blueprint|enginedeployment|manifestbundle'
```

- 如果这些资源存在，执行：

```bash
kubectl get remoteclusters -A
```

```bash
kubectl get blueprintdeployments -A
```

```bash
kubectl get enginedeployments -A
```

- 进一步查看：

```bash
kubectl describe remotecluster \
  <REMOTE_CLUSTER_NAME> -n <NAMESPACE>
```

```bash
kubectl describe blueprintdeployment \
  <BLUEPRINT_NAME> -n <NAMESPACE>
```

```bash
kubectl describe enginedeployment \
  <ENGINE_NAME> -n <NAMESPACE>
```

- 查看相关 Controller：

```bash
kubectl get deployments,pods -A | grep -Ei \
  'ace-hub|ace-operator|awc-console|deployer'
```

- 检查 ACE Hub 日志：

```bash
kubectl logs -n <NAMESPACE> \
  deployment/<ACE_HUB_DEPLOYMENT> \
  --all-containers=true \
  --since=2h
```

- 以下是值得关注的 Condition Reason：

| Condition Reason          | 含义                             |
| ------------------------- | ------------------------------ |
| `BootstrapFailed`         | Workload Cluster 初始化失败         |
| `CoreServicesApplyFailed` | Core Services HelmRelease 应用失败 |
| `CoreServicesNotReady`    | Core Services 尚未就绪             |
| `CoreServicesRegressed`   | 集群就绪状态检查失败                     |
| `SecretsSyncFailed`       | Secret 同步失败                    |
| `SecretsSourceMissing`    | 缺少依赖的 Secret                   |
| `DependencyFailed`        | Engine 依赖组件部署失败                |

- 其中部分错误在修复根本原因后，可以由 Controller 继续 Reconcile。


### 3. CAI Workload Cluster

- 切换到已经安装完成的 CAI Kubernetes Cluster。

```bash
export KUBECONFIG=~/.kube/cai.conf
```

```bash
kubectl get nodes -o wide
kubectl get pods -A
kubectl get pvc -A
kubectl get storageclass
kubectl get svc -A
```

- 检查 Flux：

```bash
kubectl get helmreleases -A
kubectl get helmrepositories -A
kubectl get kustomizations -A
```

- 检查证书：

```bash
kubectl get certificates -A
kubectl get certificaterequests -A
kubectl get clusterissuers
kubectl get issuers -A
```

- 检查事件：

```bash
kubectl get events -A \
  --sort-by='.metadata.creationTimestamp' | tail -100
```

- 重点关注以下方面：

| 检查项                             | 优先级 |
| ------------------------------- | --- |
| CCF Project 最终状态                | P0  |
| ACE Hub RemoteCluster 注册状态      | P0  |
| Workload Cluster Core Services  | P0  |
| Flux HelmRelease 状态             | P0  |
| LoadBalancer External IP        | P0  |
| PVC / Cinder CSI                | P0  |
| DNS Resolution                  | P0  |
| TLS / CA / cert-manager         | P0  |
| Container Registry Connectivity | P1  |
| Vault / Secret Service          | P1  |
| Ozone S3 Gateway Connectivity   | P1  |
| CAI Engine Dependencies         | P1  |

### 4. 重新安装失败的 HelmRelease

- 如果最终确认是 Workload Cluster 中某个 Flux HelmRelease 失败，可以先修复对应问题，再尝试：

```bash
flux reconcile helmrelease <RELEASE_NAME> \
  -n <NAMESPACE> \
  --with-source
```

- 如果没有 Flux CLI：

```bash
kubectl annotate helmrelease <RELEASE_NAME> \
  -n <NAMESPACE> \
  reconcile.fluxcd.io/requestedAt="$(date +%s)" \
  --overwrite
```

- 如果已经耗尽了 HelmRelease 的重试次数，并且确认当前 Flux 版本支持 Reset，可以执行：

```bash
flux reconcile helmrelease <RELEASE_NAME> \
  -n <NAMESPACE> \
  --reset \
  --with-source
```

## Tekton tasks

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

kubectl delete pod -n tekton --field-selector=status.phase=Failed

kubectl get pod create-feng-cos-2-67-sfght-kubernetes-install-pod -n tekton -o json | jq '.spec.affinity'

kubectl -n tekton patch taskrun \
  create-feng-awc-2-1-skncs-bootstrap \
  --type merge \
  -p '{"spec":{"status":"TaskRunCancelled"}}'
```

## Bao Command List

```bash
sudo -E kubectl -n taikun exec -it ccf-openbao-0 -c openbao -- sh

bao kv get -format=json pipelines/feng-cai-2-74 | grep -oE '^ {6}"[^"]+":'

bao kv get -field=result pipelines/feng-cai-2-74 | base64 -d
```

### 获取登录VM的公钥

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

- 用原来的命令登录。证书会同时用于跳板机和 master-1：

```bash
ssh -i /root/.ssh/id_ed25519 \
  -o 'ProxyCommand=ssh -i /root/.ssh/id_ed25519 -W %h:%p ubuntu@10.129.81.95' \
  ubuntu@192.168.101.238
```

- 注意
1. 证书 24 小时后失效，到时候重新签一次。
2. token 要有权限对这个挂载点执行 `sign`。如果提示 permission denied，就用管理员 token。
3. 如果登录失败，加上 `-v` 看服务器接受的是不是证书。


## AWC console database

```bash
kubectl get pod -A|grep -vi running|grep -vi completed

kubectl -n cnpg-system exec awc-core-postgres-1 -- \
  psql -U postgres -d awc_console \
  -c '\d public.clusters' \
  -c "SELECT id, name, status, status_reason, taikun_project_id
      FROM public.clusters
      WHERE id = 2;"
```

## Rabbitmq Command List

```bash
kubectl exec openstack-rabbitmq-rabbitmq-0 -- \
  rabbitmqctl list_queues -p nova name state online --timeout 30 \
  | grep 'reply_nova-conductor'

kubectl exec openstack-rabbitmq-rabbitmq-0 -- \
  rabbitmqctl delete_queue -p nova \
  'reply_nova-conductor-1:health-probe-readiness:1'  
```

## Nova 和 Qemu 日志

- 查看nova配置

```bash
for p in $(kubectl -n openstack get pod -l application=nova,component=compute -o name); do
  echo "===== $p ====="
  kubectl -n openstack exec "$p" -c nova-compute -- \
    grep -E '^(virt_type|cpu_mode)[[:space:]]*=' /etc/nova/nova.conf
done

for p in $(kubectl -n openstack get pod -o name | grep nova-compute); do
  kubectl -n openstack exec $p -c nova-compute -- grep reserved_host_memory_mb /etc/nova/nova.conf
done
```

- 查看nova当前日志

```bash
# nova报`Instance shutdown by itself. Calling the stop API`，意思是 nova 发现虚机已经没在运行，就把状态同步成了关机。
kubectl -n openstack get pods -o wide | grep nova-compute | grep ip-10-129-28-82

for p in $(kubectl -n openstack get pod -l application=nova,component=compute -o name); do
  echo "===== $p ====="
  kubectl -n openstack logs "$p" -c nova-compute --since=48h | grep 'shutdown by itself'
done
```

- 查看nova历史日志

```bash
# 查已经被轮转的日志，要到宿主机上读文件
root@ip-10-129-28-82:/var/log/pods/openstack_nova-compute-default-slpk2_696cacd8-5388-4ef9-a725-d98486973278/nova-compute# ls
0.log  1.log  1.log.20261223-135522.gz  1.log.20261230-135613

root@ip-10-129-28-82:/var/log/pods/openstack_nova-compute-default-slpk2_696cacd8-5388-4ef9-a725-d98486973278/nova-compute# grep 'shutdown' 1.log.20261230-135613
2026-12-27T15:45:00.373206158Z stdout F 2026-12-27 15:45:00.371 39348 WARNING nova.compute.manager [None req-48e59f1c-620b-4253-852f-e6f2fcb7f75a - - - - - -] [instance: 431a3320-32ab-49b7-80cf-08517f982af9] Instance shutdown by itself. Calling the stop API. Current vm_state: active, current task_state: None, original DB power_state: 1, current VM power_state: 4
```

- 查看qemu日志

```bash
# qemu `instance-00000168.log`（也就是 worker-1-2）里有一行 `08:50:19 shutting down, reason=crashed`。
kubectl -n openstack get pods -o wide | grep libvirt

kubectl -n openstack exec libvirt-libvirt-default-84m8s \
  -c libvirt -- \
  sh -c "grep -Rl '761d8bef-c72c-47fb-a387-0c1931b92f87' \
  /var/log/libvirt/qemu /var/log/libvirt 2>/dev/null"

kubectl -n openstack exec libvirt-libvirt-default-84m8s \
  -c libvirt -- \
  tail -n 200 /var/log/libvirt/qemu/instance-00000168.log
```

## Flux Command List

```bash
# 1. 源头 ConfigMap 里有没有这个键
kubectl -n flux-system get cm cluster-vars -o jsonpath='{.data.nova_values_override}'

# 2. site manifest 是否是新版本（revision 或时间应该变了）
kubectl -n flux-system get ocirepository ccc-site-manifest \
  -o jsonpath='{.status.artifact.revision}  {.status.artifact.lastUpdateTime}{"\n"}'

# 3. HelmRelease 是否重新部署
kubectl -n openstack get hr nova
```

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



