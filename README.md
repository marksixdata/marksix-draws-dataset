---
datapackage:
  title: "Mark Six Draw Dataset (Macau & Hong Kong Lottery Draw Results)"
  description: "Complete historical public draw records for Macau Mark Six (2454 draws, 2020-03-07 to 2026-12-05) and Hong Kong Mark Six (812 draws, 2020-01-02 to 2026-12-05), in CSV and JSON. Each record contains issue number, date, six main numbers, special number, and per-number zodiac, colour wave and five-element attributes. Updated after each draw. Homepage https://marksixdata.github.io/marksix-draws-dataset/ Statistics https://369777.cc/statistics.html"
  created: 2026-12-06
  updated: 2026-12-06
  licenses:
    - path: https://creativecommons.org/licenses/by/4.0/
      title: Creative Commons Attribution 4.0 International (CC BY 4.0)
  sources:
    - path: https://cyq369.com
      title: CaiYouQuan (cyq369.com) - Macau & Hong Kong Mark Six draw records source
    - path: https://369777.cc/statistics.html
      title: Mark Six draw statistics page
    - path: https://marksixdata.github.io/marksix-draws-dataset/
      title: Mark Six Draw Dataset homepage
  resources:
    - name: macau-csv
      title: Macau Mark Six draw results (CSV)
      description: "2454 Macau draws, 2020-03-07 to 2026-12-05. Fields issue, date, n1-n6, special, zodiac, colour wave, five elements."
      path: data/macau.csv
    - name: macau-json
      title: Macau Mark Six draw results (JSON)
      description: "2454 Macau draws, 2020-03-07 to 2026-12-05, JSON version of macau.csv."
      path: data/macau.json
    - name: hkjc-csv
      title: Hong Kong Mark Six draw results (CSV)
      description: "812 Hong Kong draws, 2020-01-02 to 2026-12-05. Fields issue, date, n1-n6, special, zodiac, colour wave, five elements."
      path: data/hkjc.csv
    - name: hkjc-json
      title: Hong Kong Mark Six draw results (JSON)
      description: "812 Hong Kong draws, 2020-01-02 to 2026-12-05, JSON version of hkjc.csv."
      path: data/hkjc.json
---

# Mark Six Draw Dataset 六合彩开奖数据集

澳门六合彩与香港六合彩历史开奖数据集：每期开奖号码与号码属性（生肖/波色/五行），CSV 与 JSON 两种格式，每期开奖后更新。
Macau & Hong Kong Mark Six historical draw results: numbers and per-number attributes (zodiac / wave colour / five elements) in CSV and JSON, updated after each draw.

## 数据内容 / Contents

| 文件 File | 内容 Content | 记录 Records |
|---|---|---|
| `data/macau.csv` / `data/macau.json` | 澳门六合彩开奖记录 Macau draws | 2,454 期 (2020-03-07 ~ 2026-12-05) |
| `data/hkjc.csv` / `data/hkjc.json` | 香港六合彩开奖记录 Hong Kong draws | 812 期 (2020-01-02 ~ 2026-12-05) |

## 在线预览 / Preview

- 数据集主页 Dataset homepage: https://marksixdata.github.io/marksix-draws-dataset/
- 开奖统计 Statistics: https://369777.cc/statistics.html

## 下载 / Download

- macau.csv: https://raw.githubusercontent.com/marksixdata/marksix-draws-dataset/main/data/macau.csv
- macau.json: https://raw.githubusercontent.com/marksixdata/marksix-draws-dataset/main/data/macau.json
- hkjc.csv: https://raw.githubusercontent.com/marksixdata/marksix-draws-dataset/main/data/hkjc.csv
- hkjc.json: https://raw.githubusercontent.com/marksixdata/marksix-draws-dataset/main/data/hkjc.json

## 字段说明 / Fields

| 字段 Field | 说明 Description |
|---|---|
| `issue` | 期号 Issue number |
| `date` | 开奖日期 Draw date (YYYY-MM-DD) |
| `draw_time` | 开奖时间 Draw time (Asia/Shanghai) |
| `numbers` | 6 个正码（开奖顺序）Six main numbers, in draw order |
| `special` | 特码 Special number |
| `zodiac` | 7 个号码对应生肖（按开奖当年农历生肖年）Zodiac for each of the 7 numbers, by lunar year of the draw |
| `wave` | 7 个号码波色 `red`/`blue`/`green` Wave colour of each number |
| `wave_zh` | 波色中文：红波/蓝波/绿波 Wave colour in Chinese |
| `element` | 7 个号码五行：金/木/水/火/土 Five-element of each number |

CSV 列：`issue,date,n1..n6,special,z1..z6,z_special,w1..w6,w_special,e1..e6,e_special`
（n=号码，z=生肖，w=波色，e=五行；special 为特码对应列）

## 号码属性对照 / Number attributes

- 波色 Wave: 红波 Red 17 个、蓝波 Blue 16 个、绿波 Green 16 个（32 号为绿波）
- 生肖按农历年轮换，数据集中每期生肖均为开奖当年的实际对应生肖
- 五行 Five elements: 金 10 / 木 10 / 水 9 / 火 12 / 土 8

## 使用示例 / Usage

```python
import json, urllib.request
# 本地文件 / local file
data = json.load(open('data/macau.json', encoding='utf-8'))
latest = data[-1]
print(latest['issue'], latest['numbers'], '+', latest['special'])
```

## 引用 / Citation

使用本数据集时请注明来源：

Please cite the source when using this dataset:

> 数据来源：彩友圈 https://cyq369.com

## 许可 / License

[CC BY 4.0](LICENSE) — 可自由使用、修改、分发（含商业用途），须注明来源。
Free to use, modify and redistribute (including commercially) with attribution.

## 免责声明 / Disclaimer

本数据集为历史开奖记录整理，仅供数据分析与学习研究，不构成任何投注建议。开奖结果以官方公布为准。
Historical records for analysis and research only. Not betting advice. Official results prevail.
