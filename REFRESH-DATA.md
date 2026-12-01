# 刷新本周末报名数据

> 面向在本仓库做「本周末班期」刷新的 Agent 或人。读完 [AGENTS.md](./AGENTS.md) 的「全站本周末班期快照」和「周末快照规则」两节再动手——这里的步骤是照着那两条规则落地的操作手册。
> 最近一次实际执行：2026-12-01，目标周末 2026-12-05/06，提交 `1257523`。

## 产出物

一次刷新动这两个数据文件 + 四类静态文案：

| 文件 | 改什么 |
|---|---|
| `data/weekend-availability.json` | 全部路线（当前 38 条）本周六/日的班期状态与价格 |
| `data/weekend-preview.json` | 只覆盖 56151 大树王国，含 Open-Meteo 天气 |
| `data/routes.json`、`data/advanced-routes.json` | 顶层 `weather.date`（周六日期） |
| `beginner.html`、`advanced.html`、`app.js` | 表头「本周末 MM/DD–DD」、快照时间、天气链接兜底日期 |
| `README.md`、`CHANGELOG.md` | 条数、可报名名单、版本记录 |

## 0. 准备

- Python 3.7+（只用标准库）、Node 18+
- `youxiake-go` 的团期查询脚本：上游 <https://github.com/vanawaker/youxiake-go>，
  用到的就一个文件 `scripts/scan.py`。把它复制到仓库外的工作目录跑，别提交进本仓库
- 不需要任何 token、cookie 或登录态：`/lines/calendar` 是公开接口

## 1. 定目标周末

「本周末」= 最近的周六 + 周日。今天是周二，目标就是 5 天后的周六。
先算出来再动手，别拿旧快照的日期改：

```powershell
$today = Get-Date
$offset = (6 - [int]$today.DayOfWeek + 7) % 7   # 0=周日 … 6=周六
if ($offset -eq 0) { $offset = 7 }               # 今天就是周六的话取下一个周六
$sat = $today.Date.AddDays($offset)
$sun = $sat.AddDays(1)
$sat.ToString("yyyy-MM-dd"); $sun.ToString("yyyy-MM-dd")
```

## 2. 取全部活动 ID

顺序必须与两份数据集一致（先入门、后进阶），快照里的 key 顺序就照这个来：

```powershell
cd <仓库根目录>
node -e "const fs=require('fs');const a=JSON.parse(fs.readFileSync('data/routes.json','utf8'));const b=JSON.parse(fs.readFileSync('data/advanced-routes.json','utf8'));console.log([...a.routes,...b.routes].map(r=>r.id).join(','))"
```

当前是 22 + 16 = 38 条。数据集变了这里自动跟着变，不要手抄。

## 3. 查团期

```powershell
$env:PYTHONIOENCODING = "utf-8"    # 必须：Windows 控制台默认 cp1252，汇总打印会崩
python <工作目录>\scan.py --ids <上一步的 38 个 ID> `
  --date-from 2026-12-05 --date-to 2026-12-06 `
  --out weekend-raw.json
```

要点：

- **`PYTHONIOENCODING=utf-8` 不能省**。不设的话脚本最后在打印中文摘要时抛 `UnicodeEncodeError`，
  退出码 1，但 `--out` 的 JSON 其实已经写好了——别看退出码就以为没数据
- 输出摘要里核对三样：`扫描 N 条`、`完整性 complete=True`、`失败活动 0 条`。
  `complete=false` 说明有活动没查到，必须重跑或如实说明数据不全
- 只传 `--ids` 时不需要 `--site`（分站只影响列表搜索，不影响按 ID 查团期）

单条结果的形状：

```json
"56151": {
  "dates": {
    "2026-12-05": {"status": 1, "label": "可报名", "price": 185, "remark": ""},
    "2026-12-06": {"status": 1, "label": "可报名", "price": 185, "remark": ""}
  }
}
```

## 4. 状态码怎么落

| 接口 status | 快照 `status_code` | `status` | `status_label` | 算不算可报名 |
|---|---|---|---|---|
| 1 | 1 | `available` | 可报名 | 是 |
| 3 | 3 | `confirmed` | 确定成行 | 是 |
| 2 | 2 | `full` | 暂满 | 否 |
| 4 | 4 | `unknown` | 待确认 | 否 |

**status 4 是坑**：接口只给价格，没有「可报名/成行/暂满」任何标注，页面语义不明。
处理方式（沿用 2026-11-26 的结论）：

- 照实记 `status_code: 4` / `status_label: 待确认`，不猜
- 在 `source_method` 里写明这次的 4 是哪些 ID、哪一天、有没有做官方页面核实
- 如果做了页面核实，把核实结论写进 `source_method`；没做就直说没做，别写成已核实

价格取 `price`（成人价），备注取 `remark`（就是页面上那行小字，比如「水杉观赏期」）。

## 5. 写 `data/weekend-availability.json`

结构固定，`tests/test_weekend_availability.mjs` 会逐条校验：

```json
{
  "schema_version": 1,
  "kind": "nearest_weekend_availability",
  "checked_at": "2026-12-01T09:20:00+08:00",
  "weekend": {"label": "本周末", "start": "2026-12-05", "end": "2026-12-06"},
  "complete": true,
  "scope": "入门 22 条与进阶 16 条，共 38 条路线的本周末班期快照",
  "source_method": "youxiake-go 团期查询（--ids）；status 1=可报名，3=确定成行，2=不可报名（暂满/受限）。status 4 为接口返回的未知状态（本次涉及 54485 12-05、20005 12-06、30146 12-05、50935 12-05），标「待确认」，以官方页面实时显示为准。",
  "routes": {
    "55996": {"days": [
      {"date": "2026-12-05", "weekday": "周六", "status_code": 1, "status": "available", "status_label": "可报名", "price_cny": 188, "remark": ""}
    ]}
  }
}
```

硬规则：

- `routes` 覆盖**全部**活动 ID，顺序与 `routes.json` + `advanced-routes.json` 一致
- `days` 只允许 `weekend.start` / `weekend.end` 两个日期，升序、不重复
- 本周末没有班期 → `days: []`，不要伪造日期，也不要写 0
- `checked_at` 用真实抓取时间，带 `+08:00`，精确到秒
- 不记录余位、报名人数、`joined`

## 6. 写 `data/weekend-preview.json`

只覆盖 56151 大树王国。天气来自 Open-Meteo 网格预报：

```powershell
https://api.open-meteo.com/v1/forecast?latitude=30.39431&longitude=119.43292
  &daily=weather_code,temperature_2m_max,temperature_2m_min,precipitation_probability_max,precipitation_sum,wind_speed_10m_max
  &timezone=Asia%2FShanghai&start_date=<周六>&end_date=<周日>
```

- 返回的 `latitude/longitude/elevation` 是**网格点**（约 30.404217, 119.47183, 1478m），
  要原样写进 `grid_*` 字段，和请求坐标分开记
- `location` 必须写「天目山附近网格，非景区入口精确预报」
- 只有 `available` / `confirmed` 的日期带 `weather`；其他日期 `weather: null` + `weather_note`
- `participant_count` **永远 `null`**，不能拿活动历史累计报名数冒充
- `fetched_at`、`source_url`、`source_method` 都要有

天气码用 WMO：`0 晴 / 1 晴间多云 / 2 多云 / 3 阴 / 45 雾 / 51 毛毛雨 / 61 小雨`。

## 7. 同步静态文案（最容易漏）

| 位置 | 改什么 |
|---|---|
| `data/routes.json`、`data/advanced-routes.json` | `weather.date` → 新周六 |
| `beginner.html`、`advanced.html` | 表头 `本周末 MM/DD–DD`（**零填充**，如 `12/05–06`）；`#weekend-note` 和正文里的快照时间 |
| `app.js` | `state.weatherDate \|\| "YYYY-MM-DD"` 兜底日期 |
| `README.md` | 「本周末班期」小节的条数、可报名名单、无班期名单、日期 |
| `CHANGELOG.md` | 新增一个版本小节，写清条数、status 4 情况、天气 |

日期格式统一零填充：页面显示 `12/05–06`，`tests/test_pages.mjs` 会按
`padStart(2,"0")` 拼出 `本周末 12/05–06` 去比对。写成 `12/5–6` 会红。

## 8. 验收

```powershell
node tests/test_weekend_availability.mjs
node tests/test_weekend.mjs
node tests/test_weather.mjs
node tests/test_pages.mjs
node tests/test_data.mjs
node tests/test_advanced_data.mjs
node --check app.js
node --check weekend.js
python scripts/export_csv.py   # 只动班期时 routes.csv 不应有变化
```

能读到的验收点：

- 班期测试会打印 `covers 38 routes; N beginner + M advanced bookable, K without departures`
- `routes.csv` 有 diff 说明动了路线主数据，只刷班期时不该出现
- 最后 `git diff --stat` 应该只有上面那几张表里的文件

## 9. 提交推送

署名用 `pipi`，作者和 committer 都是：

```powershell
$env:GIT_AUTHOR_NAME="pipi"; $env:GIT_AUTHOR_EMAIL="pipi@local.test"
$env:GIT_COMMITTER_NAME="pipi"; $env:GIT_COMMITTER_EMAIL="pipi@local.test"
git commit -m "Refresh weekend availability for 2026-12-05/06"
git push origin main
```

推送后确认 `git status --short --branch` 没有 `[ahead N]`；
GitHub Pages 重新构建要一两分钟，线上页面不是立刻变。

## 10. 常见坑

- **别把 `joined` 当报名人数**：那是活动历史累计报名数，不是当期余位
- **status 4 不是「可报名」**：接口没给 badge，标待确认；要下结论必须人工看官方页面
- **完整性说谎最危险**：`complete=false` 时先修查询，别照着一半数据刷新
- **日期格式**：数据里 `YYYY-MM-DD`，页面里零填充 `MM/DD`，测试按零填充比对
- **别建定时任务**：快照是手动触发的一次性动作，仓库也要求纯静态
- **只改与刷新有关的文件**：别顺手重构页面或改数据口径
