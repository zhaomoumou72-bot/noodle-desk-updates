# 面掌柜 Noodle Desk · 在线更新仓库

本仓库用于存放「面掌柜 Noodle Desk」本地面馆记账工作台的**在线更新清单**和**更新包**，供已安装的软件自动检查更新、一键下载升级。仓库是公开的、免费的，不包含任何商户的经营数据。

- 软件定位：装在自己电脑上的本地面馆记账工作台；不做云端、不商业化、不接大模型、不需要服务器和域名，全部免费。
- 软件主页/仓库：本仓库只放更新文件，不放完整源码。

## 文件说明

| 文件 | 用途 |
| --- | --- |
| `update.json` | 更新清单：最新版本号、发布日期、更新说明、更新包下载地址、SHA256、大小 |
| `noodle-desk-<版本>.zip` | 对应版本的更新包（由开发者用 `生成更新包.bat` 生成，安装/升级时会校验 SHA256） |

## 软件如何检查更新

安装好的面掌柜工作台打开约 1.5 秒后，会读取本仓库 `main` 分支的 `update.json`（通过 `raw.githubusercontent.com` 的 Raw 地址）：

- 清单里的 `version` 比本机版本高 → 页面顶部出现绿色提示条 → 点「查看更新」→「立即一键更新」全自动升级（关旧服务 → 下载校验 → 备份账本 → 替换程序 → 重启 → 页面自动刷新）；
- 版本相同或更低 → 静默不打扰；
- 读不到（没网/被墙）→ 静默忽略，不影响记账，也可以用离线更新包升级。

在线检查只读这个公开清单，**不会上传任何商户数据**。

## 当前清单地址

```
https://raw.githubusercontent.com/zhaomoumou72-bot/noodle-desk-updates/main/update.json
```

## 后续发版怎么更新（给开发者）

1. 改 `dist\domain.js` 里的版本号 `APP_VERSION`（比旧版高）与构建日期 `APP_BUILD`，把本次更新内容写进 `tools\release-notes.txt`。
2. 双击 `生成更新包.bat`，得到 `更新包\noodle-desk-<版本>.zip` 和 `更新包\update.json`（`url` 已自动填成 `main` 分支下的 zip 地址，`sha256` / `size` 自动算好）。
3. 打开 GitHub 本仓库 → Add file → Upload files → 上传新的 zip 和 `update.json`（同名覆盖）→ Commit changes。
4. 已装软件的商户下次打开或点「检查更新」就会看到新版本提示。
