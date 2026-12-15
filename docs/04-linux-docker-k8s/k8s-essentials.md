# Kubernetes 核心原语入门与排障

## 三个常见问题

1. **Pod 重启之后文件全没了，怀疑集群丢数据**：忽略了 Pod 本身就是随时会被销毁重建的，把结果或状态写进了容器本地目录，而不是 PVC 或对象存储。
2. **忘记配探针和资源限制，或者 `limits` 乱填**：服务刚起来要花 40 秒加载大模型，K8s 没配就绪探针就把流量打进去了；或者没限内存，一个请求泄漏就把同宿主机上其他人的服务一起拖垮。
3. **线上服务挂了只会问运维“帮我看下为啥起不来”**：自己不会用 `kubectl` 看事件和崩溃前的日志。

---

## 要看懂的六个对象

算法工程师不必从零搭建和维护 K8s 集群，但要看懂发布 YAML 里的 6 个核心对象，并且能独立做日常 Pod 排障。

```mermaid
flowchart LR
    Ext["外部流量"] --> Ing["Ingress<br/>(域名与HTTPS路由)"]
    Ing --> Svc["Service<br/>(稳定内部虚拟IP与负载均衡)"]
    Svc --> P1["Pod 1 (算法容器 + GPU)"]
    Svc --> P2["Pod 2 (算法容器 + GPU)"]
    Dep["Deployment<br/>(维持副本数 + 滚动升级)"] -. "管理" .-> P1
    Dep -. "管理" .-> P2
    CM["ConfigMap / Secret<br/>(配置与密钥注入)"] --> P1
    PVC["PVC 持久卷<br/>(共享模型权重只读挂载)"] --> P1
```

| 核心概念 | 通俗解释 |
|---|---|
| Pod | 最小调度单元（里面通常就跑 1 个业务容器）；无状态、用完即弃、IP 每次重建都会变 |
| Deployment | 管 Pod 的管家：规定“永远保持 3 个副本活着”，发版时负责平滑滚动替换旧 Pod |
| Service | Pod 的固定门牌号：不管后面 Pod 怎么重启换 IP，上游永远访问固定的服务名（如 `http://reranker-svc:8000`） |
| Ingress | 集群对外的七层大门：把域名路径（`api.example.com/v1/rerank`）路由到对应 Service |
| ConfigMap / Secret | 把配置文件和敏感密码从镜像里剥离出来，以环境变量或文件形式注入容器 |
| PVC | 持久化磁盘申请单：常用来给多个推理 Pod 挂载同一份只读的模型权重目录 |

---

## Deployment 示例、排障命令与报错速查

### 算法推理 Deployment 关键片段

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: reranker-api
spec:
  replicas: 2
  template:
    spec:
      containers:
        - name: app
          image: registry.example.com/ml/reranker:v0.4.1
          ports:
            - containerPort: 8000
          resources:
            requests:              # 调度时向集群申请的保底资源
              cpu: "2"
              memory: "8Gi"
              nvidia.com/gpu: "1"
            limits:                # 硬上限：超了内存会被直接 OOMKilled
              cpu: "4"
              memory: "12Gi"
              nvidia.com/gpu: "1"
          startupProbe:            # 大模型加载慢：最多给 5 分钟加载时间
            httpGet: { path: /healthz, port: 8000 }
            failureThreshold: 30
            periodSeconds: 10
          readinessProbe:          # 加载完毕才放真实流量进来，避免发版期间 502
            httpGet: { path: /readyz, port: 8000 }
            periodSeconds: 5
          livenessProbe:           # 确实死锁时才重启 Pod
            httpGet: { path: /healthz, port: 8000 }
            periodSeconds: 15
```

### kubectl 排障三步

```bash
# 1) 看所有 Pod 当前状态和重启次数
kubectl get pods -n ml-prod -l app=reranker-api

# 2) 状态不是 Running（比如 Pending / CrashLoopBackOff）时看详细事件
kubectl describe pod <pod-name> -n ml-prod

# 3) 看标准输出日志；刚崩溃重启过的，加 --previous 看崩溃前那次的输出
kubectl logs <pod-name> -n ml-prod --tail=200
kubectl logs <pod-name> -n ml-prod --previous --tail=200

# 进阶调试：临时进容器看文件、测下游连通性（只读排查，不要直接改线上代码）
kubectl exec -it <pod-name> -n ml-prod -- /bin/bash
```

### 四种常见 Pod 状态

| 状态名 | 含义 | 首要排查动作 |
|---|---|---|
| `Pending` | 集群资源不够，卡在排队分配机器 | `describe pod` 看 Events，常见是 GPU 不够、CPU/内存 `requests` 要太大 |
| `ImagePullBackOff` | 镜像拉不下来 | 镜像 Tag 拼错、私有仓库拉取凭证（imagePullSecret）过期或网络不通 |
| `CrashLoopBackOff` | 容器起来就挂，挂了又拉起 | `kubectl logs --previous` 看启动报错（缺环境变量、模型路径错、代码语法错误） |
| `OOMKilled` (Exit 137) | 内存超过 `limits.memory` 被强杀 | 调大内存 Limit，排查推理/批处理是否把大对象全读进了内存或有泄漏 |

---

## 自查

- 推理服务 Deployment 是否配置了 `startupProbe`（容忍模型加载耗时）和 `readinessProbe`（就绪后才接流量）？
- `resources.requests` 与 `limits` 是否按实际压测值填写（既不因为写太大一直 `Pending`，也不因为写太小频繁 `OOMKilled`）？
- 容器启动即重启时，是否先用 `kubectl logs --previous` 和 `kubectl describe` 自己查第一手信息？
- 容器内需要写入的结果、日志、产物是否都送往持久化存储或日志收集器，不依赖 Pod 本地临时磁盘？
