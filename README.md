# 丝之歌存档分析

**[打开网页版](https://starryxk-509.github.io/silksong-save-analyzer/)　·　[下载离线版](https://github.com/StarryXK-509/silksong-save-analyzer/releases/latest/download/silksong-save-analyzer.zip)　·　[反馈问题](https://github.com/StarryXK-509/silksong-save-analyzer/issues)**

最后一片面具碎片在哪儿？猎人日志里还有哪些虫子没见过？把《空洞骑士：丝之歌》的角色存档拖进网页，就能按这份存档查缺漏、看获取方法、在地图上定位。

**简体中文 · 浏览器本地解析 · 无需登录 · 支持离线使用**

[![演示存档的进度总览，显示游戏完成度、关键收集和下一步建议](docs/overview.jpg)](https://starryxk-509.github.io/silksong-save-analyzer/)

> 以下截图均使用模拟存档。页面包含后期地点、任务与结局信息，介意剧透时请按需查看。

## 打开自己的存档

1. 打开[网页版](https://starryxk-509.github.io/silksong-save-analyzer/)。离线使用时，先解压[离线版 ZIP](https://github.com/StarryXK-509/silksong-save-analyzer/releases/latest/download/silksong-save-analyzer.zip)，再用浏览器打开 `index.html`。
2. Windows Steam 玩家可以按 `Win + R`，粘贴下面的路径，回车后进入数字账号文件夹。

   ```text
   %USERPROFILE%\AppData\LocalLow\Team Cherry\Hollow Knight Silksong
   ```

3. 把 `user1.dat` 到 `user4.dat` 中想查看的文件拖进网页，也可以点击「导入存档」。一次导入多份可点「对比」。已碎的钢铁之魂存档会自动跳过。

支持 `.dat.bak1` 等备份、`Restore_Points` 内的单个还原点及完整角色 JSON。请等游戏保存完毕再导入。`shared.dat` 只记录全局信息。

## 跟着一片面具碎片走

在「关键收集」选择「面具碎片」，筛选「未取得」。演示档收集了 8/20 片，余下 12 片里有一片在阿特拉织巢。点开「面具碎片 · 织巢东墙」就能看到所需能力、可敲碎的墙和进入小室的方法。

<p align="center">
  <img src="docs/detail.jpg" alt="织巢东墙的面具碎片，需要织忆弦针，可追踪或转到地图" width="540">
</p>

点「在地图查看」，金色圆圈会标出目标附近的位置。先看房间，再对照文字找入口。顺路想去的地方可以点星标，最后从「追踪清单」导出 CSV。

![在纺络地图上查看目标房间和附近的碎片](docs/map.jpg)

## 按这次的目标查进度

| 想做什么 | 去哪里看 |
| --- | --- |
| 找出还差的几个百分点 | 「进度总览」列出计分项目和缺口，区分本篇与「悲恸之海」。 |
| 收齐古董、忆痕和灵丝轴碎片 | 「关键收集」可按种类、地区和取得状态筛选。古董可查交付情况，忆痕可查陈列及主线消耗。 |
| 补齐猎人日志 | 「猎人日志」区分未录入、研究中和已完成。筛选必需条目，查看地点与还需记录的次数。 |
| 确认下一趟去哪儿 | 「补全路线」提示可交付的祈愿、阶段限定内容和建议目标，可导出路线。 |
| 去钓水生虫 | 在「关键收集」里查看水生虫，结合已有饵具筛选水域和目标种类。 |
| 找一件叫不全名字的东西 | 按 `/` 搜索名称或地点，按 `Esc` 关闭详情。 |

<details>
<summary><b>查看补全路线和猎人日志截图</b></summary>

![按当前进度整理的交付建议和进入下一幕前的提醒](docs/guide-desktop.jpg)

![示例中的猎人日志已录入 128 项，研究完成 81 项](docs/journal.jpg)

</details>

<details>
<summary><b>查看手机布局</b></summary>

<p align="center">
  <img src="docs/phone.jpg" width="30%" alt="手机上的进度总览">
  <img src="docs/phone-map.jpg" width="30%" alt="手机上的地图定位">
  <img src="docs/phone-log.jpg" width="30%" alt="手机上的猎人日志">
</p>

</details>

## 统计范围与隐私

- 共整理 **931 个条目**，其中 925 个带主地点地图标记。按存档版本、模式和剧情显示适用内容。散落的念珠与普通碎片包不逐点列出。
- 名称优先采用游戏本体的简体中文译名。地图标记为估算位置，部分指向房间、入口或路线起点。旧版本范围含推算，详见[版本、精度与参考资料](docs/版本与精度.md)。
- 存档只在当前页面读取，页面不会上传或改写存档。刷新后清除本次导入和星标，想保留路线请先导出。详见[隐私说明](docs/隐私说明.md)。

有条目对不上？欢迎在 [Issues](https://github.com/StarryXK-509/silksong-save-analyzer/issues) 留下游戏版本、模式、条目名称和实际情况。**请勿上传角色文件、备份或还原点。**

这是玩家制作的非官方工具，与 Team Cherry 无隶属关系。《空洞骑士：丝之歌》的名称、图标、地图及美术归各自权利人所有。
