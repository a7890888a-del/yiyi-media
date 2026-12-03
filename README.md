# YiYi Media v3（DISTRIBUTED · 四角色）一键部署

镜像已预构建推送到 GHCR，目标机只拉镜像，不构建。

## 一键

```bash
# 包默认为 private，先登录一次（用你自己的 GitHub PAT，需 read:packages）
echo "<你的PAT>" | docker login ghcr.io -u a7890888a-del --password-stdin

git clone https://github.com/a7890888a-del/yiyi-media.git
cd yiyi-media
bash install.sh
```

跑完访问 `http://<机器IP>:18080`，账号 `admin` / `admin`。

## 角色与端口

| 角色 | 服务 | 端口 |
|---|---|---|
| control | postgres / redis / license-agent / config | 18085（+18089 relay） |
| user | user + license-sync | 18082 |
| media | media + license-sync | 18083 |
| edge | gateway + frontend + license-sync | 18080 / 18086 |

## 镜像（GHCR）

```
ghcr.io/a7890888a-del/yiyi-media-config:2026.11.29
ghcr.io/a7890888a-del/yiyi-media-user:2026.11.29
ghcr.io/a7890888a-del/yiyi-media-media:2026.11.29
ghcr.io/a7890888a-del/yiyi-media-gateway:2026.11.29
ghcr.io/a7890888a-del/yiyi-media-frontend:2026.11.29
ghcr.io/a7890888a-del/yiyi-media-license-agent:2026.11.29
ghcr.io/a7890888a-del/yiyi-media-license-center:2026.11.29
```

## 说明

- `patch/` 是替换过授权信任根的 `libyiyi_license_native.so` ×4 与 `yiyi-license-agent`，
  各角色 `compose.lab.yaml` 会挂回容器；
- `license-center/` 是自签授权中心（纯标准库 Ed25519，无 pip 依赖），以 DISTRIBUTED 模式签发租约；
- `keys/lic_priv.pem` + `config/license-public.runtime.jwk` + `patch/` 三者必须配套，换其一就要全部重做；
- 若想整套公开拉取，把 GHCR 里 7 个 package 的 visibility 改成 Public。
