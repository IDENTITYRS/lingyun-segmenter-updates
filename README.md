# 凌云·分集 正式版发布与自动更新仓库

本仓库仅用于发布 **凌云·分集** 的正式安装程序与客户端自动更新清单，**不包含源码、授权私钥或任何客户数据**。

## 下载与首次安装

前往 [最新正式版 Release](https://github.com/IDENTITYRS/lingyun-segmenter-updates/releases/latest)：

- **首次安装**：下载 `lingyun-segmenter-3.0.0-full.zip`，完整解压后保持目录结构不变，双击 `凌云·批量分集.exe` 使用。
- **在线更新**　打开软件后，在更新提示中点击“立即更新”。程序会保留本机设置。

## 当前最新版本：V3.0.0

- 批量分集和手动分集共用在线授权。首次使用时，粘贴以 LYFJ 开头的分集激活码，点击“联网激活”即可绑定本机。
- 续费或恢复授权后，可在授权窗口点击“刷新授权”。程序也会在启动后和运行期间自动核验。临时断网时，已激活的电脑可在授权有效期内继续使用。
- 简化授权窗口，可直接查看有效期。授权核验通过 HTTPS 向凌云授权服务发送授权凭据和设备标识，不涉及视频和草稿内容。

## 自动更新安全说明

- 客户端内置 RSA-4096 公钥，更新前强制校验 `update.json` 与 `update.sig` 数字签名以及全部文件 SHA-256。
- 更新时由内置独立更新助手执行事务替换与失败自动回滚，并保留 `%LOCALAPPDATA%\Lingyun\lingyun_segmenter` 下的授权与配置。

## Release 附件说明

- `lingyun-segmenter-版本-full.zip`：首次安装使用的完整客户包（含草稿兼容组件）。
- `lingyun-segmenter-版本.zip`：客户端自动更新使用的增量程序包。
- `update.json`：版本信息、更新日志与文件 SHA-256 校验清单。
- `update.sig`：更新清单的 RSA-4096 数字签名。

完整更新记录见 [CHANGELOG.md](CHANGELOG.md)。
