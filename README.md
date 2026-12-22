# 白勺的英雄分析助手

Windows 桌面工具 · 中文界面 · 永久免费试用 · v1.0 Build 69

白勺的英雄分析助手是一款英雄联盟数据分析工具。先看自己所在段位的对位表现，再从熟悉的英雄里挑人。也可以把对线和终局分开看，研究哪些英雄常在线上打出优势，哪些英雄更容易赢下比赛。

[软件下载官网](https://baishaoshiye.github.io/)　·　[B 站完整介绍](https://www.bilibili.com/video/BV1eQSNz2EwG/)　·　[抖音快速了解](https://www.douyin.com/video/7721980691650530598)

## 下载与运行

[蓝奏云下载 Windows 版](https://wwbhg.lanzouv.com/iT6Pp4kglsrc)，提取码 **hb06**。蓝奏云与 GitHub 提供同一版本，文件名不同，任选一个即可。

打开 [最新版下载页](https://github.com/baishaoshiye/Baishao-LoL-Analyzer/releases/latest)，在 Assets 中下载「Baishao-LoL-Analyzer_v1.0_B69.zip」。GitHub 自动生成的 Source code 压缩包只包含展示资料。

1. 将整个 ZIP 解压到有写入权限的文件夹，双击「白勺的英雄分析助手.exe」。请保留 resources 文件夹。
2. 选择全球或韩服、分路和段位。首次启动自动载入 16.22、16.23、16.24 的历史样本，可直接看梯度和查对位。
3. 查看新版本、14 分钟表现、出装符文或赛事资料时需要联网。主界面无法打开时可试用「低配置启动.cmd」。

更新前退出程序并备份 data。将同一个包解压到原目录，让 EXE 与原 data 并列。已有数据库不会被替换，缺少的版本可在数据管理中补齐。

## 从三个问题开始

### 盖伦打诺手，换个段位差多少？

打开英雄分析，选择盖伦、上路和诺手，切到段位轨迹。在全球 16.22 至 16.24 样本里，盖伦的双向胜率从黄金及以下的 51.29% 降到独立大师的 43.88%。看曲线时也要看每一档的场数。

![盖伦和诺手的段位轨迹](images/track.png)

### 对方选了加里奥，自己会玩的中单里谁更合适？

在对线分析里切换到对手视角，开启英雄池筛选。预计胜率用于比较终局，14 分钟领先率单独展示。两项数据来自不同来源，不能据此计算领先后的获胜概率。

![中路英雄池筛选](images/mine.png)

### 换个段位，练谁更合适？

梯度榜结合英雄表现与登场情况。选中英雄后可直接查看应对推荐。榜单的「大师及以上」包含宗师和王者。

![上路梯度榜](images/high122.png)

## 项目说明

截图来自 Build 68 的演示环境。统计与对位样本来自 [Lolalytics](https://lolalytics.com/)，对线参考来自 [OP.GG](https://op.gg/)。第三方网站的样本范围与更新时间可能不同。此仓库提供下载说明和版本记录，程序以编译后的 Windows 版本发布。

[更新记录](CHANGELOG.md) · [作者白勺士也](https://space.bilibili.com/28170957)

反馈问题请附上版本号、区服、段位、分路、英雄和复现步骤，截图请先遮挡私人信息。

白勺的英雄分析助手 was created under Riot Games’ "Legal Jibber Jabber" policy using assets owned by Riot Games. Riot Games does not endorse or sponsor this project.


