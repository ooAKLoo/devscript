# devscript

可复用的 CI/CD 工作流，适用于 Electron 桌面应用的自动构建、发版、OSS 分发。

## 快速接入

在你的项目中创建 `.github/workflows/build.yml`：

```yaml
name: Build and Release

on:
  push:
    tags:
      - 'v*'

jobs:
  release:
    uses: ooAKLoo/devscript/.github/workflows/electron-release.yml@main
    with:
      app-name: MyApp           # 产物文件名前缀（如 MyApp.Setup.0.1.0.exe）
      oss-path: releases/myapp  # OSS 上传目录
    secrets: inherit
```

完成。推 tag 即触发三平台构建 + GitHub Release + OSS 上传 + download.md 生成。

## 参数一览

### inputs（均在 `with:` 下配置）

| 参数 | 必填 | 默认值 | 说明 |
|------|------|--------|------|
| `app-name` | **是** | — | 应用名称，用于产物文件名和 download.md |
| `oss-path` | **是** | — | OSS 目录前缀（如 `releases/clawbox`） |
| `node-version` | 否 | `22` | Node.js 版本 |
| `build-linux` | 否 | `false` | 是否构建 Linux 版本 |
| `mac-arch` | 否 | `both` | macOS 架构：`both` / `arm64` / `x64` |
| `pre-build-script` | 否 | `""` | 构建前执行的脚本（如 `node scripts/download-openclaw.js`） |
| `github-repo` | 否 | 自动检测 | GitHub 仓库（`owner/repo`），用于 download.md 链接 |
| `oss-bucket-domain` | 否 | 自动拼接 | OSS Bucket 完整域名 |

### secrets（通过 `secrets: inherit` 传递）

| Secret | 用途 |
|--------|------|
| `APPLE_CERTIFICATE_BASE64` | macOS 签名证书 |
| `APPLE_CERTIFICATE_PASSWORD` | 证书密码 |
| `APPLE_ID` | Apple 公证账号 |
| `APPLE_APP_SPECIFIC_PASSWORD` | App 专用密码 |
| `APPLE_TEAM_ID` | Apple Team ID |
| `OSS_ENDPOINT` | 阿里云 OSS Endpoint |
| `OSS_ACCESS_KEY_ID` | OSS AccessKey |
| `OSS_ACCESS_KEY_SECRET` | OSS Secret |
| `OSS_BUCKET` | OSS Bucket 名称 |

> 不配置 OSS secrets 则跳过 OSS 上传步骤，仅发 GitHub Release。

## 实际项目示例

### ClawBox（含构建前脚本）

```yaml
name: Build and Release
on:
  push:
    tags: ['v*']

jobs:
  release:
    uses: ooAKLoo/devscript/.github/workflows/electron-release.yml@main
    with:
      app-name: ClawBox
      oss-path: releases/clawbox
      pre-build-script: "node scripts/download-openclaw.js"
    secrets: inherit
```

### Verboo（含 Linux 构建）

```yaml
name: Build and Release
on:
  push:
    tags: ['v*']

jobs:
  release:
    uses: ooAKLoo/devscript/.github/workflows/electron-release.yml@main
    with:
      app-name: Verboo
      oss-path: releases/verboo
      build-linux: true
    secrets: inherit
```

## 产物说明

每次发版自动生成：

- **GitHub Release** — 包含所有平台安装包 + `latest*.yml`（供 electron-updater 自动更新）
- **OSS 目录结构**：
  ```
  releases/myapp/
  ├── v0.1.0/          # 版本归档
  │   ├── MyApp.Setup.0.1.0.exe
  │   ├── MyApp-0.1.0-arm64.dmg
  │   ├── latest.yml
  │   ├── latest-mac.yml
  │   └── download.md
  └── latest/          # 始终指向最新版（自动更新用）
      └── ...（同上）
  ```
- **download.md** — 包含国内 OSS 和 GitHub 双通道下载链接
