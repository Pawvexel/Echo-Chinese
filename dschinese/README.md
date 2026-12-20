# 《Echo》简英对照脚本 · 1.01-r1

[项目首页](../README.md)　·　[下载安卓版](https://github.com/Pawvexel/Echo-Chinese/releases/tag/v1.01-r1)　·　[提交译文反馈](https://github.com/Pawvexel/Echo-Chinese/issues/new?template=01-translation.yml)

> **18+ · 含完整剧情与结局剧透。** 同一文件里可能紧接着出现另一条分支的内容。只想核对眼前的一句台词时，可以先在游戏内切换到「设置 → 语言 → 简英对照」。

这里收录 Android `1.01-r1` 简英对照模式使用的 14 份 Ren’Py 翻译脚本。已逐项核对正式 APK 中的编译结果。脚本供查阅和校对，单独下载无法运行游戏，安装 APK 后也无需另装这些文件。

## 怎样查一句台词

1. 在下表按路线或篇名打开脚本。文件较大时，可直接点「纯文本」，用浏览器的页内查找搜索连续几个字。带有字体或停顿标记的句子可以分段搜。
2. 多数对白和旁白在同一行，`\n` 表示换行，通常前面是英文，后面是简中。相同的标点或停顿有时只写一次。选项、短信等请查 `pv_strings.rpy`，其中 `old` 是查找用的原文，`new` 是游戏中显示的内容。
3. 反馈时可附版本、文件名和台词上一行的编号。例如，在共通剧情开头找到「我就知道你会回来」，就可以写成 `1.01-r1 · pv_common.rpy · saturday_53ff9b18`。没有编号时，提供路线和原句也可以。

## 共通剧情和五条路线

| 内容 | 脚本 | 查看全文 | 正文块数 |
| --- | --- | --- | ---: |
| 共通剧情 | [pv_common.rpy](pv_common.rpy) | [纯文本](https://raw.githubusercontent.com/Pawvexel/Echo-Chinese/main/dschinese/pv_common.rpy) | 1,416 |
| Carl | [pv_carl.rpy](pv_carl.rpy) | [纯文本](https://raw.githubusercontent.com/Pawvexel/Echo-Chinese/main/dschinese/pv_carl.rpy) | 7,878 |
| Leo | [pv_leo.rpy](pv_leo.rpy) | [纯文本](https://raw.githubusercontent.com/Pawvexel/Echo-Chinese/main/dschinese/pv_leo.rpy) | 8,514 |
| TJ | [pv_tj.rpy](pv_tj.rpy) | [纯文本](https://raw.githubusercontent.com/Pawvexel/Echo-Chinese/main/dschinese/pv_tj.rpy) | 5,639 |
| Flynn | [pv_flynn.rpy](pv_flynn.rpy) | [纯文本](https://raw.githubusercontent.com/Pawvexel/Echo-Chinese/main/dschinese/pv_flynn.rpy) | 12,061 |
| Jenna | [pv_jenna.rpy](pv_jenna.rpy) | [纯文本](https://raw.githubusercontent.com/Pawvexel/Echo-Chinese/main/dschinese/pv_jenna.rpy) | 9,641 |

## 七篇番外

| 故事时间与篇名 | 脚本 | 查看全文 | 正文块数 |
| --- | --- | --- | ---: |
| 2010.01 · Date | [pv_date.rpy](pv_date.rpy) | [纯文本](https://raw.githubusercontent.com/Pawvexel/Echo-Chinese/main/dschinese/pv_date.rpy) | 175 |
| 2010.05 · Runaway | [pv_runaway.rpy](pv_runaway.rpy) | [纯文本](https://raw.githubusercontent.com/Pawvexel/Echo-Chinese/main/dschinese/pv_runaway.rpy) | 385 |
| 2010.11 · Lights | [pv_lights.rpy](pv_lights.rpy) | [纯文本](https://raw.githubusercontent.com/Pawvexel/Echo-Chinese/main/dschinese/pv_lights.rpy) | 279 |
| 2012.05 · Phone | [pv_phone.rpy](pv_phone.rpy) | [纯文本](https://raw.githubusercontent.com/Pawvexel/Echo-Chinese/main/dschinese/pv_phone.rpy) | 215 |
| 2012.10 · Party | [pv_party.rpy](pv_party.rpy) | [纯文本](https://raw.githubusercontent.com/Pawvexel/Echo-Chinese/main/dschinese/pv_party.rpy) | 351 |
| 2014.09 · Metaphor | [pv_metaphor.rpy](pv_metaphor.rpy) | [纯文本](https://raw.githubusercontent.com/Pawvexel/Echo-Chinese/main/dschinese/pv_metaphor.rpy) | 99 |
| 2014.10 · Trip | [pv_trip.rpy](pv_trip.rpy) | [纯文本](https://raw.githubusercontent.com/Pawvexel/Echo-Chinese/main/dschinese/pv_trip.rpy) | 238 |

## 其他文本

| 内容 | 脚本 | 查看全文 | 原文与译文 |
| --- | --- | --- | ---: |
| 选项、短信、日期与部分界面文字 | [pv_strings.rpy](pv_strings.rpy) | [纯文本](https://raw.githubusercontent.com/Pawvexel/Echo-Chinese/main/dschinese/pv_strings.rpy) | 308 组 |

前 13 份脚本共含 **46,891 个正文块**，涵盖各条分支。最后一份按原文键组织，多个剧情位置可以共用一组译文，所以条目数与游戏中的出现次数不同。

## 反馈与署名

欢迎通过[译文反馈表](https://github.com/Pawvexel/Echo-Chinese/issues/new?template=01-translation.yml)报告错译、漏译、错别字或说话人标记问题。公开标题请避开剧透。涉及关键剧情、成人画面或个人信息时，请发至 [pawvexel404@gmail.com](mailto:pawvexel404@gmail.com)。

英文原作出自 [Echo Project](https://echoproject.itch.io/echo)。中文重译版由 Pawvexel 统筹与维护，GPT-6.3 Astra（AI）负责翻译、审校和技术实现。沿用并修订了[回音汉化组](https://lupei.itch.io/echo-chinese)的部分译文，复核时参考了 [Dynamice 繁中补丁](https://dynamice.itch.io/echvntc)。本项目为非官方、非营利汉化，原作及既有译文的权利归各自权利人所有。
