# slowbyte's Scoop Bucket

个人维护的 [Scoop](https://scoop.sh/) bucket，收录一些常见 bucket 中没有、但自己常用的开源 Windows 应用。

仓库结构参考了 [t8y2/scoop-bucket](https://github.com/t8y2/scoop-bucket) 和 [chawyehsu/dorado](https://github.com/chawyehsu/dorado)，并使用
[ScoopInstaller/BucketTemplate](https://github.com/ScoopInstaller/BucketTemplate) 的 CI 与 Excavator 自动更新流程。

## 添加 bucket

```powershell
scoop bucket add slowbyte https://github.com/slowbyte-run/scoop-bucket
```

## 收录的应用

| 应用 | 说明 | 架构 | 上游 |
| --- | --- | --- | --- |
| `simple-live` | 简简单单的看直播：支持哔哩哔哩、斗鱼、虎牙、抖音、快手等平台的直播客户端 | x64 | [June6699/dart_simple_live](https://github.com/June6699/dart_simple_live) |
| `splayer-next` | 跨平台桌面音乐播放器，支持丰富歌词与多种音频格式 | x64 | [SPlayer-Dev/SPlayer-Next](https://github.com/SPlayer-Dev/SPlayer-Next) |
| `ecopaste` | 跨平台剪贴板管理工具 | x64 | [EcoPasteHub/EcoPaste](https://github.com/EcoPasteHub/EcoPaste) |

## 安装

```powershell
scoop install slowbyte/simple-live
scoop install slowbyte/splayer-next
scoop install slowbyte/ecopaste
```

## 更新

```powershell
scoop update
scoop update simple-live splayer-next ecopaste
```

Scoop 的 `scoop update` 会先拉取本 bucket 的最新清单，再根据清单里的版本号更新应用。

## 卸载

```powershell
scoop uninstall simple-live
scoop uninstall splayer-next
scoop uninstall ecopaste
```

## 自动同步上游版本

仓库包含两个 GitHub Actions 工作流：

- `.github/workflows/excavator.yml`：每 4 小时运行一次
  [ScoopInstaller/GithubActions](https://github.com/ScoopInstaller/GithubActions) 的 Excavator。
  它会执行 `checkver` / `autoupdate`，发现上游新版本后自动修改 `bucket/` 下的清单，
  校验并更新 hash，然后提交到 `main` 分支。
- `.github/workflows/ci.yml`：在 push / PR 时使用 Scoop 官方的 bucket 测试检查清单格式和哈希。

因此日常只需要：

```powershell
scoop update
scoop update *
```

> 定时任务仅在仓库默认分支为 `main` 时运行。若修改过默认分支，请同步调整
> `excavator.yml`。也可以在 GitHub Actions 页面手动触发 `Excavator`。

## 手动维护

新增一个应用时：

1. 在 `bucket/` 下创建 `<app>.json`，按 [Scoop App Manifests](https://github.com/ScoopInstaller/Scoop/wiki/App-Manifests) 编写。
2. 至少包含 `version`、`description`、`homepage`、`license`、`url`、`hash`，并尽量提供 `checkver` 和 `autoupdate`。
3. 本地校验：

   ```powershell
   .\bin\checkver.ps1 -App <app> -Update
   .\bin\checkhashes.ps1 -App <app>
   .\bin\formatjson.ps1 -App <app>
   .\bin\test.ps1
   ```

4. 提交并 push 到 `main`。

## 说明

- 本 bucket 中的清单只使用应用官方发布的可执行文件或压缩包，不重新打包。
- `splayer-next` 从 Electron 安装包中提取 `app-64.7z` 后以便携方式安装，不会运行安装器或写入注册表。
- `ecopaste` 的 Tauri NSIS 安装器是 per-machine 模式，会忽略 `/D` 并安装到 `Program Files`，因此清单改为直接解包其中的便携文件，不运行安装器、不写入注册表。
- 所有应用均安装在用户目录，不需要管理员权限。
