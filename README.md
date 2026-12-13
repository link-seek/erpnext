# erpnext 部署清单

ERPNext（frappe/erpnext）生产清单：gunicorn/nginx/worker/scheduler/socketio + MariaDB/Redis。

## 定位

**本仓是该应用部署清单的唯一真源**（catalog 模式，与 `link-seek/go-proxy` 同构）：

```
本仓 push deploy/**  → publish workflow → OCI: swr.../link-seek/erpnext-manifests:latest
                                       → k8s-platform/clusters/prod/catalog/erpnext.yaml（只写 URL + path）
                                       → Flux OCIRepository → Kustomization(path ./deploy) → 滚动
```

镜像构建**不在本仓**：`link-seek/docker-images` 的 `bake-erpnext` 线（产出 `erpnext-cn`，派生 CJK 字体/zh_CN；当前线上仍用官方 base digest，派生线待转正）。

## 结构

```
deploy/kustomization.yaml   # 唯一入口
deploy/*.yaml               # Deployment/Service/StatefulSet/IngressRoute/PVC...
```

## 约定

- 镜像以 **digest** pin（`@sha256:`），禁 tag-only；tag 漂移不可审计。
- Secret 不落库：只写 `secretKeyRef`/`secretName`，真值在集群 Secret。
- 变更流程：PR → CI → 合并 main → Flux 拉取自动滚动；回滚 = revert 提交。
- 从 k8s-platform 迁入时的逐字副本；任何后续改动只在本仓进行。

## 纳入与排除

| 文件 | 状态 | 理由 |
|---|---|---|
| `namespace.yaml` / `pvc.yaml` / `serviceaccount.yaml` | **纳入** | Pod 实际引用 `serviceAccountName: erpnext` 与 PVC `erpnext`，缺任一都起不来（2026-12-13 实测） |
| `ingressroute-erp.yaml` | 纳入 | HTTP 路由 |
| `ingressroute-tls.yaml` | 排除 | TLS 路由由集群侧 / DNS-01 管理，纳入会出现双 `erp.xieyucheng.top` 路由 |
| `jobs.yaml` | 排除 | 模板钉着旧 k3s 主机名（`nodeSelector` 已不存在）；初始化需去掉 selector 后单独 apply，见下 |

PVC 线上规格是 `longhorn` / `ReadWriteMany`（`docs/runbooks/prod-docker-images-audit.md` 审计），
不再是旧注释里的 `local-path` / `RWO`。

### 新环境初始化（手动一次）

`jobs.yaml` 里的两个 Job 需先去掉 `nodeSelector: kubernetes.io/hostname: ecs-ies-euleros-jmupervm-zhangzhirui`
（旧 k3s 节点名），并按当前集群改名后缀（Job 模板不可变），然后：

1. `kubectl apply -f` configure bench job，等它完成；
2. 等 MariaDB `erpnext-mariadb-sts-0` Ready；
3. apply create-site job（admin 密码来自 Secret `erpnext/admin-password`）。

完成后不要把 Job 加回 kustomization；它是一次性对象，留着会阻塞 `wait: true`。

## 历史

2026-12-13 从 `k8s-platform/clusters/prod/apps-staged/erpnext` 迁出（逐字复制）。
