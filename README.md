# 永世沙漏 · Aeonglass

**时间就是token**

用桌面上的流沙看 Codex 当前对话还剩多少上下文。上半瓶显示余量，下半瓶显示已用量。双击沙漏，还能切换到账号周额度。

[体验交互主页](https://hbs666.github.io/Aeonglass/)　·　**[下载 Windows 便携版 v1.8.3](https://github.com/HBS666/Aeonglass/releases/download/v1.8.3/Aeonglass-v1.8.3-win-x64.zip)**　·　[备用下载](https://github.com/HBS666/Aeonglass/raw/refs/heads/main/Aeonglass-v1.8.3-win-x64.zip)　·　[版本说明](https://github.com/HBS666/Aeonglass/releases/tag/v1.8.3)

[![永世沙漏主页与交互演示](desktop.png)](https://hbs666.github.io/Aeonglass/)

## 第一次使用

1. 下载 **Aeonglass-v1.8.3-win-x64.zip**，将整个压缩包解压到有写入权限的文件夹。
2. 双击 **Aeonglass.exe**。首次启动会显示使用引导，沙漏出现在主屏幕右下角。
3. 打开已有用量记录的本机 Codex 对话。便携包默认显示周额度，双击切换到对话余量。

需要 Windows 10 或 11 x64 和 .NET Framework 4.8。无需管理员权限或 API 密钥。没有可用读数时，沙漏会自动进入桌宠模式，此时流沙仅作装饰。

## 沙漏怎么用

| 操作 | 效果 |
| --- | --- |
| 悬停或单击 | 查看或固定详情，确认读数的上报时间 |
| 双击 | 切换对话余量和账号周额度 |
| 拖动或滚轮 | 移动沙漏或调整大小 |
| 右键 | 切换读数、调整转速、开关动画、置顶、鼠标穿透和开机自启动 |

金环默认每圈 30 秒，支持 1 至 60 秒。启用随用量加速后，消耗越快，金环转得越快，宝珠也越亮。当前对话压缩并更新用量后，瓶身会翻转一次。

## 数据与兼容性

桌面程序只在本机读取 Codex 的页面记录和会话日志中的用量与压缩事件，无需向模型发起请求。动画本身不消耗 token。主页使用模拟数据，不读取本机的对话。

读数随 Codex 上报更新。网页版、远程会话或部分桌面版本可能没有可用记录。反馈问题时请提供系统和 Codex 版本、现象及复现步骤，请勿上传对话日志、个人配置或密钥。

## 下载校验

本版本未进行数字签名。请核对来源及 [SHA-256 校验值](SHA256SUMS.txt)。请下载上方的 Windows 便携包。GitHub 自动生成的 Source code 压缩包只是本仓库的快照。

本项目为独立制作的非官方桌面工具，免费提供用于非商业使用。本仓库提供产品主页和 Windows 成品，桌面应用源码不公开。
