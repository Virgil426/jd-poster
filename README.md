# jd-poster · 招聘文本里的技能演化

数据可视化课程 · 数据海报 A 方向（招聘 JD → 技能需求结构）。

一条命令跑完整条流水线，产出三张 SVG 主图 + 一条工程量数字条 + 海报要引用的全部数字。

---

## 5 分钟上手

只有一个依赖：pandas（Python 3.10+）。

```bash
cd jd-poster
python run.py all
```

没放真实数据时，`run.py` 会自动生成一份带技能捆绑结构的合成数据，让你先把流程跑通。

跑完看这三样：

| 文件 | 用途 |
|---|---|
| `out/metrics.json` | 海报左侧数字条的所有数字（条数、覆盖率、准确率…） |
| `out/movers.json` | 涨跌最大的技能，写标题用 |
| `out/figures/*.svg` | 直接拖进 Figma / Illustrator 的三张图 |

想要 PNG 预览（不用开设计软件）：

```bash
python tools/preview.py          # 需要 Pillow；会把 out/figures/*.svg 转成同名 png
```

整张海报也能一条命令拼出来（A1，图内联在 SVG 里，自包含）：

```bash
python run.py poster             # -> poster/poster.svg
```

---

## 目录

```
jd-poster/
├── run.py                 # 唯一入口，按步骤跑
├── src/
│   ├── config.py          # ★ 列名映射、阈值都在这里改
│   ├── load.py            # 外部 CSV → 规范字段
│   ├── clean.py           # 去 HTML / 去重 / 日期 / 薪资 / 城市 / 职级
│   ├── skills.py          # 技能词典匹配（别名归一 + 词边界）
│   ├── aggregate.py       # 技能×年份、×职级、×薪资、共现
│   ├── validate.py        # 抽 200 条人工核，算准确率
│   ├── figures.py         # 三张图 + 数字条
│   └── svgkit.py          # 零依赖 SVG 底座
├── dict/skills.csv        # ★ 技能词典，往里加词条
├── tools/preview.py       # SVG → PNG 预览
├── poster/
│   ├── layout.md          # A1 版式规格与文案模板
│   └── wireframe.svg      # 可直接改的版式线框
├── data/raw/              # 放下载的数据（postings.csv）
├── data/interim/          # 清洗中间产物
└── out/                   # 指标、聚合表、图
```

---

## 接真实数据（10 分钟）

1. 把下载的 CSV 放到 `data/raw/postings.csv`。
2. **先探一眼**：

   ```bash
   python run.py inspect
   ```

   打印每列的非空率和样例值、当前映射能否对上、日期与薪资的解析覆盖率，
   最后给出一份可以直接粘贴的 `COLUMNS`。

3. 把建议的 `COLUMNS` 复制进 `src/config.py`。若 `inspect` 猜错了，手工调：

   ```python
   "description": ["job_description", "description", "job_desc"],
   ```

4. `python run.py clean` 会打印列映射结果和缺失字段，照着改。
5. 再 `python run.py all`。

> **没有日期列也没关系**：流水线会自动切到横截面模式，主图从「技能 × 年份」换成「技能 × 职级」，
> 变化图换成「技能薪资溢价」。判断依据是 `metrics.json` 里的 `n_years`。

### 扩词典（这是决定成败的一步）

现成词典是给技术岗写的，换一份语料大概率对不上。先从语料里挖候选词：

```bash
python run.py terms
```

输出 `out/candidate_terms.csv`（400 条，按出现的岗位数排序），挑出真正的技能补进
`dict/skills.csv`，再重跑 `skills → aggregate → figures`。

判断标准：技能标注后的 `coverage` 应 ≥ 0.85、`avg_skills` ≥ 2.5；太低说明词典没覆盖住语料。

### 扩词典的循环

词典是纯文本 CSV，没有编译或安装步骤，改完重跑一次匹配就行：

```bash
# 1. 编辑 dict/skills.csv（Excel 或 VSCode 都行，注意存成 UTF-8）
# 2. 重标注 + 聚合 + 出图，约 30 秒
python run.py retag
```

看两行输出就够判断：

```
覆盖率：74.8% -> 86.2%              ← 有涨就是对的
出现最多的技能：customer service(...), ...   ← 有没有荒谬的误匹配
```

**不要每轮都跑 `run.py all`**：`clean` 只跟原始数据和清洗规则有关，跟词典无关，重跑纯属浪费时间。
一次改 30–50 条、迭代 2–3 轮，通常就收敛，不必追求 100%（总有文本确实没提任何技能）。

> 数据越脏越好讲——去重比、字段缺失率、薪资解析覆盖率，都是海报上「工程量」的素材。

---

## 四个人怎么分

接口先定死：所有人围着 `data/interim/clean.csv` 和 `dict/skills.csv` 干活。

| 角色 | 关键词 | 交付物 | 验收 |
|---|---|---|---|
| **P1 数据** | 采集/清洗/入库 | `data/interim/clean.csv`、`out/metrics.json` 里的规模数字 | 清洗脚本能重跑，去重前后条数对得上 |
| **P2 词典** | 词表/归一/抽检 | `dict/skills.csv` 扩到 150–250 条、`out/review_sample.csv` 标注完 | 抽检准确率 ≥ 0.85，写进 metrics |
| **P3 分析** | 聚合/出图 | `out/figures/fig1~3.svg` | 三张图数据口径一致，图注齐全 |
| **P4 设计** | 版式/文案/拼版 | `poster/poster.pdf` | A1 竖版、300dpi、出血 3mm |

**关键一条：P4 第一小时就用假数据把版排出来**（`poster/wireframe.svg` 可以直接开工），不要等图。P3 同理，先用合成数据跑通图表代码，真数据到位只做替换。

### 并行时间表

| 时间 | P1 | P2 | P3 | P4 | 检查点 |
|---|---|---|---|---|---|
| 0:00–0:30 | 定数据集、建仓库 | 定词典范围 | 定三张图 | 定三个标题候选 | 全员对齐 |
| 0:30–2:00 | 清洗入库、规模统计 | 扩词典、写匹配 | 假数据出图骨架 | 版式灰模定稿 | **G1** |
| 2:00–3:30 | 产出干净表 | 抽检 200 条、算准确率 | 真数据重跑、调图 | 配色与图注 | **G2** |
| 3:30–5:00 | 补数字、写方法框 | 写验证结论 | 图定稿导出 | 拼版、写结论句 | 版面完整 |
| 5:00–6:00 | 复现脚本、二维码 | 校对数字 | 校对图 | 导出 PDF、查出血 | **送印** |
| 6:00–6:30 | 备份 | — | — | 备份 | 收工 |

**G1 硬闸门**：2 小时时干净表和第一张图必须出来，否则立刻砍掉第三张图，只保两张。

---

## 数字从哪来

海报上每个数字都能追溯到具体命令，答辩时照着说即可：

| 海报上的数字 | 来源命令 | 出处 |
|---|---|---|
| 原始 N 条 / 去重后 N 条 | `run.py clean` | `metrics.json` |
| 技能词条数、覆盖率 | `run.py skills` | `metrics.json` |
| 抽检准确率 | `run.py score` | `metrics.json` |
| 各年占比 | `run.py aggregate` | `out/skill_year.csv` |
| 涨跌最大技能 | `run.py aggregate` | `out/movers.json` |
| 技能捆绑（提升度） | `run.py figures` | `out/cooccur_edges.csv` |

---

## 人工抽检（唯一需要动手的环节）

```bash
python run.py review     # 抽 200 条，已填好模型预测，写到 out/review_sample.csv
# 在 hit 列填 1（对）/ 0（错）
python run.py score      # 算准确率，写入 metrics.json
```

两人各标一半、再核对分歧条目，顺手能报一个 Cohen's Kappa——这是海报「验证」小图的核心数字。

---

## 降级预案

| 情况 | 动作 |
|---|---|
| 数据下载不下来 | 换 15k 小数据集，故事从「演化」改「分层」（职级/城市 × 技能），版式不动 |
| 模型跑不动 | 不上 BERT，纯词典法 + 抽检验证，把时间留给版面 |
| 薪资覆盖率 < 40% | 别用薪资分层，`clean.py` 会自动提示，改用职级分层 |
| 图出不来 | CSV 直接传 Flourish / Datawrapper，十分钟一张 |
| 打印来不及 | 交 PDF 电子版 + 二维码 + 一句「可现场演示」，别硬等 |

---

## 常见坑

- **词边界**：`java` 会命中 `javascript`，`r` 会命中满屏。`skills.py` 里纯 ASCII 别名一律加边界，别关掉。
- **词云**：只做词云几乎必被扣分，信息量为零。
- **口径**：`share` 是「当年岗位中提及该技能的比例」，不是「该技能在所有提及中的占比」。海报图注要写清楚。
- **去重**：同一 JD 被多个平台转载很常见，按描述正文哈希去重，否则热门岗位会被放大。
- **样本偏差**：只抓热评/首页岗位会让结论偏，方法框里要写清采集范围。
