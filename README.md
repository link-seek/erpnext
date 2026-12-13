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

## 历史

2026-12-13 从 `k8s-platform/clusters/prod/apps-staged/erpnext` 迁出（逐字复制）。
