# 复古足球球衣

复古球衣产品库：423 款产品，2,961 张图片，每款 7 张视图。

- 来源：复古分类 423 个相册（2026-12-27 采集）。
- 视图（每款 7 张）：正面、背面、队徽特写、后领面料、胸前袖子、内领标、下摆标牌。
  实拍 2,504 张；457 张为缺失视图按原图补齐（hem-tag 238、crest 107、inner-label 97、
  collar-back 9、chest-sleeve 5、back 1），每张视图的 `inferred` 字段标明是否补齐。
- 图片：WebP，1200 宽，英文描述文件名（赛季-球队-主场/客场-复古-视图.webp），
  每张图一句英文 ALT；图片在 `webp/`（2,961 张，与产品信息配对）。
- 产品信息：`products-all.json`（423 款总表），`products-group-g1.json` … `products-group-g8.json`
  （8 个分组），`half-pages/page-1.json` … `page-4.json`（前半页，序号 1–211，与分组页共用同一批图）。
- 每款 6 行规格：型号年份、国家/联赛、颜色、材质、品牌标识类型、队徽类型；
  年份取标题年份代码，颜色与材质逐款按照片判定，品牌与队徽按针脚/平贴判定，
  看不清写“待确认”，不猜。
- 备注：seq 374 队名按 ALT 用“读卖贝尔迪”（Verdy Kawasaki），seq 383 队名按规格表与 ALT
  用“科尔多瓦-西乙B”；这两款的文件名仍保留原始英文名（kawasaki-frontale / kewaduoer），
  文件名与产品信息以本文件夹的 JSON 为准。

## 文件结构

```
复古足球球衣/
  webp/                  2,961 张 WebP
  products-all.json      423 款总表
  products-group-g1.json … products-group-g8.json
  half-pages/page-1.json … page-4.json
  README.md
```
