# 训练服

东山训练服产品库：718 款产品，2,154 张图片，每款 3 张视图（正面、背面、平铺）。

- 来源：东山训练服 718 个相册（Yupoo 分类 322331「长袖训练服」，2026-12-22 采集）；
  8 个分类展览页 2026-12-31 优化定稿（平铺图重编码 1200w WebP，20 张缺失视图按平铺图补齐）。
- 视图（每款 3 张）：正面、背面、平铺。
- 图片：WebP，1200 宽，英文描述文件名（B编号-球队-长袖训练服-视图.webp），
  每张图一句英文 ALT；图片在 `webp/`（2,154 张，与产品信息配对）。
  480w 小图（591 张）只在展览页上用，不进仓库。
- 产品信息：`products-all.json`（718 款总表），`products-category-1.json` …
  `products-category-8.json`（8 个分类）。
  每款信息包含 B 编号、标题、球队、联赛、分类、3 张图的文件名与 ALT、6 行规格，
  图片与信息一一配对，可直接按文件名取图、按 JSON 取信息。

## 分类

- 英超（ying-chao）：146 款、438 张图
- 西甲（xi-jia）：144 款、432 张图
- 意甲（yi-jia）：47 款、141 张图
- 德甲（de-jia）：43 款、129 张图
- 法甲（fa-jia）：90 款、270 张图
- 国家队（guo-jia-dui）：141 款、423 张图
- 南美俱乐部（nan-mei-ju-le-bu）：76 款、228 张图
- 其他俱乐部（qi-ta-ju-le-bu）：31 款、93 张图

## 6 行规格

型号年份、国家/联赛、颜色、材质、品牌标识类型、队徽类型。
年份取标题里的年份代码（B 编号不算）；颜色与材质逐款按照片判定；
品牌与队徽全部按刺绣（2026-12-28 定）；看不清写“待确认”，不猜。
版本一栏未填，等定下来再补。

## 备注

- 4 款“利物”产品（B2534、B2527、B2526、B1004）展览页上不显示规格，
  信息里 6 项规格为空（specs_available 为 false），不使用旧表里的热压值。
- B26056、B636 按展览页分组在国米名下（标题与规格是德国款，待定）。
- B 编号 B948 有两款（切尔西 B948-178881275 在英超、巴西 B948-178555667 在国家队），
  文件夹名与图片文件名都带相册号后缀区分，不重名。
- 标题一律按展览页原文，包括原有的双空格、缺字母等写法，不改。

## 取用方法

图片：`https://raw.githubusercontent.com/156890-sfr/jersey-cleaned-gallery/main/%E8%AE%AD%E7%BB%83%E6%9C%8D/webp/<文件名>.webp`
信息：`https://raw.githubusercontent.com/156890-sfr/jersey-cleaned-gallery/main/%E8%AE%AD%E7%BB%83%E6%9C%8D/products-all.json`
（分类表同理：`products-category-<1-8>.json`）

## 文件结构

```
训练服/
  webp/                       2,154 张 WebP
  products-all.json           718 款总表
  products-category-1.json … products-category-8.json
  README.md
```
