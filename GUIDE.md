# 安装与使用指南

[项目首页](README.md) · [更新日志](CHANGELOG.md) · [已知问题](KNOWN_ISSUES.md)

仅限年满 18 岁的玩家。以下说明适用于《Echo》中文重译版 Android 1.01-r1，不涉及剧情走向。

## 下载安装

1. 从 [GitHub Releases](https://github.com/Pawvexel/Echo-Chinese/releases/tag/v1.01-r1) 或 [itch.io](https://pawvexel.itch.io/echo-chinese) 下载 APK。两个渠道的文件名不同，内容相同。
2. 在安卓设备上打开下载完成的 `.apk` 文件，按系统提示安装。桌面图标名为 **Echo**，无需另装游戏或补丁。
3. 打开游戏，在「设置 → 语言」选择阅读模式。版本信息可在「关于 → 汉化说明」查看。

**GitHub 下载区里有几个文件，该选哪一个？**  
选择 [Echo-1.01-r1-Android.apk](https://github.com/Pawvexel/Echo-Chinese/releases/download/v1.01-r1/Echo-1.01-r1-Android.apk)。`SHA256SUMS.txt` 用于核对文件，GitHub 自动生成的 `Source code` 压缩包只含仓库资料。

## 更新与存档

**能和其他安卓版共存吗？**  
本版包名为 `com.pawvexel.echo.zh`。只要应用包名不同，就可以同时安装，各自保存进度。本版不会自动读取其他版本的存档。

**以后换下载渠道，是否要重装？**  
不用。可以在 GitHub 和 itch.io 之间切换下载渠道。更新本版时直接覆盖安装，保留原应用和数据。若系统提示签名不一致或无法安装，请先记录错误提示，并核对版本和文件完整性。不要为了重试而删除旧版或清除数据。

**为什么不能手动写入自动存档页？**  
自动存档由游戏管理。需要保留某个分支前的进度时，请在「保存」中选择普通数字页的空位。「读取存档」中的自动存档、快速存档与普通数字页分开显示。

## 语言、快进与跳过

「设置 → 语言」提供 English、简中、繁中、简英和繁英。两种对照模式均为上方英文、下方中文。反馈译文时，切到对照模式可同时查看两种文本。

「快进」会连续快速翻页。「跳过」需要确认，还会略过部分画面停顿。首次阅读建议在「设置 → 快进与跳过」选择**仅限已读**，以免错过新内容。

- **仅限已读**　遇到未读内容或选项就停止。
- **包括未读**　也会跳过未读内容，遇到选项停止。
- **选择之后**　控制做出选择后是否继续快进。

<a id="gallery"></a>
## 在哪里找章节、番外和画廊？

轻触**标题画面的水面**进入画廊，再点击画面中的物件。部分内容需随游戏进度解锁。

| 画面中的位置 | 功能 |
| --- | --- |
| 右侧破窗 | 章节选择与番外 |
| 小瓶 | 音乐室 |
| 信封 | CG 画廊 |
| 左下角路牌 | 返回标题画面 |

<a id="verify"></a>
## 如何核对下载的 APK？

用文件校验工具计算 APK 的 SHA-256，与[更新日志](CHANGELOG.md)中对应版本的完整校验值比较。文件名可以不同。

在 Windows 上，也可以在 APK 所在文件夹打开 PowerShell，按下载渠道运行对应的一行。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\Echo-1.01-r1-Android.apk'
Get-FileHash -Algorithm SHA256 -LiteralPath '.\Echo-中文重译版-1.01-r1.apk'
```

如果结果不一致，请先确认版本号和下载是否完整，再从本页列出的渠道重新下载。

## 如何反馈？

在游戏内打开「关于 → 汉化说明」，滑到底部即可找到下载、GitHub 与邮箱入口。手机没有配置邮件应用时，可以点「复制」后在常用邮箱里发信。

[选择反馈类型](https://github.com/Pawvexel/Echo-Chinese/issues/new/choose) · [pawvexel404@gmail.com](mailto:pawvexel404@gmail.com)
