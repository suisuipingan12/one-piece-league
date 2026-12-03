# MMW 战力排行项目状态

更新时间：2026-12-03
版本：迁移基线 2026-12-03

## 已确认

- 原仓库：suisuipingan12/lol-intramural-data（main，源树 SHA `337acd04980432fbdcc140fa613187b6eb666a7f`）。
- 新仓库：suisuipingan12/one-piece-league（main）。
- 新站：https://suisuipingan12.github.io/one-piece-league/
- 新仓库根目录的 index.html、avatars/avatars.js、roster.json 与原 voyage/ 三个文件 Git blob SHA 完全一致，已核实迁移无差异；旧仓库未修改。
- GitHub Pages 已有成功部署记录（run 47112097142）。本次状态文档更新触发的部署待验收。
- 原页面包含内嵌比赛数据、头像脚本和开场新闻 iframe；roster.json 记录 65 位已确认定费。

## 待处理

1. 验收新站 PC、手机端以及缺失头像。
2. 核对并导入最新版战队分组 Excel：咕咕电竞第四届四群联赛战队分组(3).xlsx。
3. 确认新闻鸟开场、取消长按印刷、四皇下方伟大航路、固定排行榜和字体布局。
4. 补齐分路（此前确认 265/800，待重新核对）。原比赛入库目录为用户桌面新建文件夹 (3)；数据包 MMW_LOL_Data_Update_20261203.zip。
5. 每次更新后记录版本、数据来源、验证结果、GitHub 发布状态；未核验事项不标记完成。
