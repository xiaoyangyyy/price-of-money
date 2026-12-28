# The Price of Money · 全球货币价格演变史（1900–2026）

这个数据集记录了 **190 个经济体**的利率与收益率，涵盖央行政策利率、银行存贷款、住房按揭、信用卡、货币市场和债券收益率等，并提供 CPI 同比数据，便于比较通胀调整前后的借贷成本。

**[下载完整 CSV 包（151 MB）](https://github.com/xiaoyangyyy/price-of-money/releases/download/v2026.12.26/Price_of_Money_1900-2026_Merged_CSV.zip)** · [版本说明与 SHA-256 校验值](https://github.com/xiaoyangyyy/price-of-money/releases/tag/v2026.12.26) · [各经济体覆盖情况](08_合并后覆盖与权重/01_各经济体合并前后覆盖.csv) · [来源文件索引](08_合并后覆盖与权重/03_来源文件与记录数.csv)

`v2026.12.26` 的合并主表汇集了 48 个数据集，共 **4,669,037 条观测**，其中利率与收益率 4,579,748 条，CPI 同比 89,289 条。190 个经济体按利率与收益率统计，另有 8 个经济体仅提供 CPI 数据，欧元区汇总项单列。

1900–2026 是全库的时间跨度。各经济体、产品和频率的起止时间不同，2026 年仅包含采集时已取得的数据。

## 从哪里开始

| 想研究的问题 | 建议使用 |
| --- | --- |
| 各国央行何时调整政策利率？ | [核心数据](01_核心数据/)中的 BIS 日度、月末序列，或[衍生数据](03_衍生数据/)中的日度变动表 |
| 各经济体的贷款利率比存款利率高多少？ | [2015–2024 年度存贷款配对表](07_均衡样本/01_存贷款_年度_2015-2024_89个经济体.csv)，直接读取 `spread_pp` |
| 考虑通胀后，存款的实际回报是多少？ | [同期 CPI 调整的年度样本](07_均衡样本/03_实际存贷款_同期CPI调整_年度_2015-2024_84个经济体.csv)中的 `real_deposit_pct` |
| 如何查找特定国家、银行或产品的历史报价？ | 先查[来源文件索引](08_合并后覆盖与权重/03_来源文件与记录数.csv)，再按 `dataset_id` 和 `series_id` 筛选[合并主表](00_合并主表_按年份分片/) |

## 用 Python 读取

安装 pandas 后，进入仓库根目录或解压后的数据根目录（应能看到 `00` 至 `08` 各目录）。下例用 `keep_default_na=False` 保留纳米比亚的国家代码 `NA`，空字段会读为空字符串。

### 计算 89 个经济体的年度平均存贷利差

```python
import pandas as pd

pairs = pd.read_csv(
    "07_均衡样本/01_存贷款_年度_2015-2024_89个经济体.csv",
    encoding="utf-8-sig", keep_default_na=False,
)
spread = pairs.groupby("period")["spread_pp"].mean()
print(spread.round(3))
```

这张表每个经济体每年一行，共 890 行。`spread_pp` 等于贷款利率减去存款利率，单位为百分点。按经济体等权计算，2024 年的样本平均利差为 **7.263 个百分点**。如需让每个地区的权重相同，可将每行的利差乘以 `region_balanced_weight`，再按年份求和。

### 从主表中提取美国月末政策利率

只需要 2024 年的数据时，读取最后一个分片即可。下面的代码兼容完整包中的 CSV 和仓库中的单表 ZIP。

```python
from pathlib import Path
import pandas as pd

path = Path("00_合并主表_按年份分片/06_合并主表_2024-2026.csv")
if not path.exists():
    path = path.with_suffix(".csv.zip")

df = pd.read_csv(
    path, encoding="utf-8-sig", keep_default_na=False,
    usecols=["dataset_id", "series_id", "period", "value", "unit"],
    dtype={"period": str},
)
us = df.loc[
    (df["dataset_id"] == "bis_monthly")
    & (df["series_id"] == "BIS.CBPOL.M.US")
    & df["period"].str.startswith("2024-"),
    ["period", "value", "unit"],
]
print(us.sort_values("period").tail(3).to_string(index=False))
```

最后三个月的月末值依次为 4.875%、4.625% 和 4.375%。主表中的百分数已按百分比记录，`4.375` 表示 4.375%。

## 主表字段与统计口径

每行是一条序列在一个时期的观测。`dataset_id`、`series_id` 和 `period` 组合在本版主表中唯一。一个经济体在同一天可能有不同机构、期限和产品的多条报价，按国家和日期去重会丢失数据。

| 字段 | 含义 |
| --- | --- |
| `dataset_id`、`series_id`、`file_key` | 数据集、序列和来源文件标识。用 `file_key` 关联[来源文件索引](08_合并后覆盖与权重/03_来源文件与记录数.csv)中的 `csv_path`，可查到对应明细表 |
| `country_code`、`iso3`、`area_zh`、`area_type` | 经济体代码与中文名。仅比较单个经济体时筛选 `area_type == "economy"`，排除欧元区汇总项 `XM` |
| `period`、`frequency` | 观测期与频率。D 日、W 周、M 月、Q 季、A 年、E 事件、S 快照。建议先按频率筛选，再解析日期 |
| `value`、`unit` | 数值与单位。`pct_pa` 为年化利率或收益率，`pct_real` 为实际利率，`pct_yoy` 为 CPI 同比变化率 |
| `module_id`、`product_type`、`rate_basis`、`currency`、`tenor` | 模块、产品、利率口径、币种与期限。跨来源比较前先核对这些字段 |
| `source_id`、`data_origin`、`quality_flag` | 来源标识、原始或补充数据标记、质量标记。来源链接和采集时间可在相应明细表中查看 |

**跨国比较。** 高频数据和分机构报价会让部分经济体占据更多行，直接对整张主表求均值会放大它们的影响。2015–2024 年的[均衡样本](07_均衡样本/)中，存贷款配对覆盖年度 89 个、月度 76 个经济体。加入同期 CPI 后分别为 84 个和 70 个。比较名义与实际利率时，使用同一张实际利率样本中的两组列即可保持样本一致。

**实际利率。** 均衡样本按 `(名义利率 − CPI 同比) / (1 + CPI 同比 / 100)` 计算实际利率，输入和结果均以百分数表示。主表的 `wdi_real` 使用 GDP 平减指数调整，和这里的 CPI 口径不同。

## 文件组织

完整包解压后有 110 张 CSV。直接克隆仓库时，较大的表保留为 `.csv.zip`，可以单独解压到原目录，也可以用 pandas 直接读取。

| 目录 | 内容 |
| --- | --- |
| [00 合并主表](00_合并主表_按年份分片/) | 按年份分成 6 份，按行纵向拼接即可还原主表 |
| [01 核心数据](01_核心数据/) | BIS 政策利率、世界银行 WDI 存贷款利率、英格兰银行利率变动、中国银行人民币存款报价 |
| [02 扩展数据](02_扩展数据/) | IMF、OECD、各国央行和金融机构等来源的市场利率、银行产品、债券收益率和 CPI |
| [03 衍生数据](03_衍生数据/) | 政策利率变动、同期 CPI 调整的实际利率、政策利率与银行产品的月度配对 |
| [04 配套数据](04_配套数据/) | 交易金额、样本数、费用、产品条款和实际利率计算明细 |
| [05 JST 独立数据](05_JST独立数据_仅限非商业_CC_BY-NC-SA_4.0/) | JST R6 长短期利率，1900–2020 年，单独授权，限非商业使用 |
| [06 补充数据原表](06_补充数据原表_含配对数据及合并前权重/) | 补充利率、同期存贷款配对、合并前权重 |
| [07 均衡样本](07_均衡样本/) | 按时期和产品固定经济体范围的比较样本，JST 子样本独立存放 |
| [08 合并后覆盖与权重](08_合并后覆盖与权重/) | 各经济体覆盖、合并后序列年度汇总与逐行权重、来源文件与记录数 |

**只拼接 `00` 目录的 6 个分片。** 其他目录包含已纳入主表的来源记录、配套信息或由主表计算的指标，全部拼接会重复计数。使用合并主表时，请选用 `08` 中的合并后权重。

## 数据来源与使用条件

各来源的使用条件分别适用。引用或再分发时，请查阅[本版发布说明](https://github.com/xiaoyangyyy/price-of-money/releases/tag/v2026.12.26)及来源表中的原始链接，并注明所用版本、序列和时间范围。

- **JST Macrohistory Database R6** 的长短期利率及其[均衡子样本](07_均衡样本/C_JST独立数据_仅限非商业_CC_BY-NC-SA_4.0/)独立存放于 `05` 和 `07/C`，未并入主表，适用 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)。原作者为 Òscar Jordà、Moritz Schularick 和 Alan M. Taylor。完整引文见 `attribution`，数据转换说明见原表的 `transformation` 或子样本的 `adaptation`。
- [哥伦比亚金融监管局](https://www.datos.gov.co/)数据经筛选和标准化，适用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)。巴西中央银行 SGS 数据经筛选和标准化，适用 [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/)。
- [温州指数](https://www.wenzhouindex.com/app/research.html)由温州大学经济与管理学院课题组编制，商用需另行授权。
- 美国住房抵押贷款调查数据来自 [Freddie Mac Primary Mortgage Market Survey](https://www.freddiemac.com/pmms)。
