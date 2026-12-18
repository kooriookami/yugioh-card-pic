# 游戏王卡图库

本仓库收录游戏王 OCG / TCG 和超速决斗（Rush Duel）的卡片插画及异画。原图来自 [Yugipedia](https://yugipedia.com/)，卡片与插画的对应关系依据 [YAML Yugi](https://github.com/DawnbrandBots/yaml-yugi) 和 Yugipedia 的文件信息生成。

## 目录与命名

| 路径 | 内容 |
| --- | --- |
| [card-pic/yugioh/](card-pic/yugioh/) | 游戏王 OCG / TCG 插画 |
| [card-pic/rush-duel/](card-pic/rush-duel/) | 超速决斗插画 |
| [card-pic/artwork-index.json](card-pic/artwork-index.json) | 本地卡图索引，记录卡片编号、默认插画、原图文件名、来源地址和 SHA-1 |

- 文件名使用科乐美官方卡片数据库的 CID。例如，卡密 `97698279` 对应 CID `19862`，图片为 [19862.png](card-pic/yugioh/19862.png)。
- 同一 CID 的第 1 幅插画省略序号，后续异画依次加上 `-2`、`-3` 等后缀。例如，超速决斗的 `15150.png`、`15150-2.png` 和 `15150-3.png` 属于同一张卡。默认显示哪一幅由索引中的 `defaultIndex` 指定。
- 暂无 CID 时使用 `wiki-页面编号`，例如 [wiki-1240052.png](card-pic/yugioh/wiki-1240052.png)。补充 CID 后，文件名改用 CID，异画序号保持不变。

## 查找插画

在卡图索引中选择 `yugioh` 或 `rush-duel`，按 `cid` 或 `yugipediaPageId` 查找卡片。`images` 列出该卡收录的全部插画，其中 `filename` 是 Yugipedia 上的原始文件名。查找仓库中的图片时，请按上面的命名规则使用卡片编号和插画序号 `index`。
