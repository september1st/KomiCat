# KomiCat

在桌面上养一只陪你敲键盘的小猫。你动鼠标，它会转头看。打字快了，它连尾巴都用上。等你去休息，它也会自己找点乐子，或者揣起小爪子睡一会儿。

[下载最新版](https://github.com/september1st/KomiCat-Releases/releases/latest) · [官网与安装说明](https://www.sept1st.com/KomiCat/) · [意见反馈](https://www.sept1st.com/KomiCat/#ops-write)

## 让 AI 帮我安装

在想养猫的电脑上打开豆包工作、WorkBuddy 等能操作本机的助手，选择本机执行，复制下面这句话发给它。

```text
请按 https://github.com/september1st/KomiCat-Releases 的说明帮我安装并打开适合本机的最新版 KomiCat，先核对 SHA-256，安全提示和权限申请由我确认。
```

如果助手只能聊天，可以让它帮你选包，再按下面的步骤安装。

## 选哪个文件？

从[最新正式版的附件](https://github.com/september1st/KomiCat-Releases/releases/latest)里选一个，文件名中间是版本号。

| 电脑 | 文件名结尾 | 开始使用 |
| --- | --- | --- |
| macOS 13 及以上，Apple 芯片或 Intel | `-universal.zip` | 解压后将 KomiCat.app 拖入「应用程序」并打开 |
| Windows x64，推荐安装版 | `-x64.msi` | 双击安装，完成后从开始菜单打开 |
| Windows x64，需要便携版时 | `-x64.zip` | 完整解压到新文件夹，保留全部文件后运行 KomiCat.exe |

Windows 版需要 Windows 10（系统版本 19041）或更高版本，显卡需支持 Direct3D 功能级别 11_0。

第一次打开时，Mac 可能会提示无法验证，Windows 可能会提示发布者未知。Mac 版暂未通过 Apple 公证，Windows 版暂未做代码签名。请从本发行页或官网下载，并用同名的 `.sha256` 文件核对下载内容。校验不一致或系统报告威胁时，请勿运行。

### 给本机 AI 助手的安装说明

1. 先确认用户授权、系统版本、架构和已有安装。已安装最新版就直接打开，旧版优先用猫咪右键菜单的「检查更新」。保留原有设置和皮肤，不降级。无法操作本机时，请提供对应的下载链接和手动步骤。
2. 读取[最新正式版](https://github.com/september1st/KomiCat-Releases/releases/latest)或 [GitHub 发行信息](https://api.github.com/repos/september1st/KomiCat-Releases/releases/latest)。只用本仓库同一正式版本的附件。Mac 选通用 ZIP，Windows 默认选 MSI，用户指定便携版时才选 Windows ZIP。不要下载 Source code。
3. 优先使用[官网](https://www.sept1st.com/KomiCat/#download)的同版文件。官网提供 `https://www.sept1st.com/KomiCat/install.md` 和 `https://www.sept1st.com/KomiCat/latest.json` 时，可按指引和清单选包。官网未提供这些文件、超时或无法访问时，直接使用本仓库该版本的附件和同名 `.sha256`。不要从第三方下载或执行远程脚本。
4. 安装前核对完整文件名、字节数和 SHA-256，与同版 `.sha256` 及发行信息中的可用摘要比对。Mac 可用 `shasum -a 256`，Windows 可用 `Get-FileHash -Algorithm SHA256`。系统不兼容、版本或校验不一致、无法核验或系统报告威胁时请停止并说明原因。
5. 按上表安装。安全提示和权限申请由用户本人确认，不关闭安全防护或移除隔离标记。Mac 上只有想跟随其他应用打字时，才需要用户自行开启输入监控。确认看到桌面小猫、菜单栏或通知区图标后，再报告安装结果和位置。

## KomiCat 1.0

- 从 32 款预设皮肤中挑一只，捏捏脸、调调眼睛，还能保存自己的造型。
- 摸摸头、碰一碰小爪子，看看它怎么回应你。闲下来，它也会踩奶、喝奶茶、打盹和做梦。
- 右键点击猫咪，或在「关于 KomiCat」里检查更新。

这里提供安装包和更新记录。GitHub 自动生成的 Source code 压缩包只包含本仓库的说明文档。
