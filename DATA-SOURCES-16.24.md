# AramHex 16.24 数据说明

本期 seq 26，16.24 常规数据（目录 `patches/16.24/normal`）。

- 数据截至：2026-12-11T09:00:00+08:00。
- 完整游戏构建：16.24.845.8005。
- 样本：北京时间 2026-12-10 05:28 起开局、2026-12-11 09:00 前结束的对局，是版本更新后约一天的对局。
- 共 4,964,079 局，通过有效验证 4,769,761 局。
- 有效条件：对局时长240至14400秒、截止前正常结束（GameComplete）、非私人对局；10名不同真人、无电脑、两队各5人且队内胜负一致，共5胜5负；数据不全的对局不计。
- 七区直接合并，只有全体数据，不分段。
- 出场率为英雄参赛人次占全部参赛人次的比例。海克斯选中占比不等于候选池出现率。
- 统计的是部分对局，不是全服数据。样本只有约一天，24,052 个英雄×海克斯组合里有 10,779 个少于 3000 人次（`low_sample`）。

## 本期统计和沿用的部分

- 本期统计：英雄（heroes）、英雄×海克斯（hero_augments）、海克斯名称和稀有度（augments）、英雄×召唤师技能组合（hero_spells）。
- 沿用 16.23 常规（seq 25，截至 2026-12-08 08:00）：命运之武器装备参考（hero_augment_items.json）、三件套（core_builds.json）、装备持有和推荐表（hero_item_holdings、hero_items、hero_items_raw、hero_item_recommendations、equipment_heroes、equipment_recommendation_heroes、item_metadata）。这些文件与 seq 25 逐字节相同，`meta.json` 的 `components` 里标了 `updated_this_release: false` 和 `reused_from`。口径见 DATA-SOURCES-16.23.md。

## 技能加点

技能加点放在官方资料（不在本仓库）：每个英雄按出装类型给出最常见的点满顺序，只给主副（先点满哪个、其次哪个）和占比，不给胜率。数据来自 16.23 的对局。
