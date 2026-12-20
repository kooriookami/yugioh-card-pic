# 游戏王卡图库

本仓库收录游戏王 OCG / TCG 和超速决斗（Rush Duel）的卡片插画及异画。原图来自 [Yugipedia](https://yugipedia.com/)，卡片与插画的对应关系依据 [YAML Yugi](https://github.com/DawnbrandBots/yaml-yugi) 和 Yugipedia 的文件信息生成。

## 目录与命名

| 路径 | 内容 |
| --- | --- |
| [card-pic/yugioh/](card-pic/yugioh/) | 游戏王 OCG / TCG 插画 |
| [card-pic/rush-duel/](card-pic/rush-duel/) | 超速决斗插画 |
| [card-pic/artwork-index.json](card-pic/artwork-index.json) | 卡图索引，记录卡密、CID、页面编号、插画序号、原图文件名、来源地址和 SHA-1 |

文件名遵循 YAML Yugi 的[游戏王](https://github.com/DawnbrandBots/yaml-yugi/blob/master/src/job_ocgtcg.py)和[超速决斗](https://github.com/DawnbrandBots/yaml-yugi/blob/master/src/job_rush.py)单卡命名规则，保留原图扩展名。

| 卡种 | 命名规则 | 示例 |
| --- | --- | --- |
| 游戏王 | 优先使用八位卡密，保留前导零 | [97698279.png](card-pic/yugioh/97698279.png) |
| 游戏王 | 没有卡密时使用 `kdb` 加科乐美卡片编号 CID | [kdb4998.png](card-pic/yugioh/kdb4998.png) |
| 超速决斗 | 使用 CID | [15150.png](card-pic/rush-duel/15150.png) |
| 两种卡 | 以上编号均缺失时使用 `yugipedia` 加页面编号 | [yugipedia1240052.png](card-pic/yugioh/yugipedia1240052.png) |

## 查找插画

在索引中选择 `yugioh` 或 `rush-duel`，按 `password`、`cid` 或 `yugipediaPageId` 查找卡片。`images` 中的 `filename` 是 Yugipedia 上的原始文件名。

每张卡的插画独立编号。`index` 为 1 的默认图省略序号，其余异画依次加上 `-2`、`-3` 等后缀。例如 [29301450.png](card-pic/yugioh/29301450.png) 和 [29301450-2.png](card-pic/yugioh/29301450-2.png) 是同一张卡的两幅画。共用 CID 的不同卡密各自保留默认图，例如黑魔导的 [46986414.png](card-pic/yugioh/46986414.png) 和 [36996508.png](card-pic/yugioh/36996508.png)。
