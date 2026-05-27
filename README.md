# history-econ-explorer v2

历史经济学知识库查询网站——从历史年表与经济学学习中提取的结构化事件数据库。

**v2 升级：100 条事件 · 多维筛选 · 关键词高亮 · 详情弹窗 · 数据校验工具**

## 项目用途

- 展示我从《自然选择·东西诸国年表》和经济学学习中整理出的 100 条历史事件数据
- 每条事件附带经济学机制解释、思维账号角度、数学账号角度、英文/中文关键词
- 可用于：复习历史、自媒体选题参考（思维账号 + 数学账号）、英语学习素材取用

## 技术栈

| 技术 | 说明 |
|------|------|
| HTML5 + CSS3 | 页面结构与样式 |
| JavaScript (ES6+) | 搜索、筛选、渲染、弹窗逻辑 |
| Font Awesome 6 | 图标库 |
| Python 3 | 数据生成、校验、格式转换工具 |
| GitHub Pages | 部署平台 |

零构建工具、零框架、零后端依赖。

## 功能特性

### v2 新功能

- **数据规模**：从 10 条扩展至 100 条事件
- **多维度筛选**：分类、地区、世纪、年份范围（起止年份输入）
- **增强搜索**：覆盖事件名称、描述、地区、国家、经济学机制、思维角度、数学角度、英文关键词、中文关键词
- **关键词高亮**：搜索词在结果中自动标黄显示
- **详情弹窗**：点击卡片或"查看详情"按钮打开弹窗，完整展示所有字段，含数学账号角度和置信度标记
- **新数据字段**：每条事件包含 `math_account_angle`（数学账号角度）、`keywords`（中文关键词数组）、`needs_manual_check`（需人工校验标记）
- **数据校验工具**：`python tools/validate_events.py` 自动检查数据完整性

### 搜索与筛选

1. **关键词搜索**：实时过滤事件名称、描述、经济学机制、思维角度、数学角度、英文关键词、中文关键词
2. **分类筛选**：战争、制度、技术、贸易、金融、思想、工业、农业、法律、文化、人口、经济危机、自然灾害
3. **地区筛选**：中国、欧洲、中东、南亚、东亚、美洲、中亚、跨区域、东南亚
4. **世纪筛选**：从公元前 3 世纪到 19 世纪
5. **年份范围**：输入起止年份，精确筛选时间段内的事件

### 详情弹窗

点击任意事件卡片，打开弹窗显示完整信息，包括：
- 事件名称、年份、地区、国家
- 事件简介
- 经济学机制（左侧高亮栏）
- 思维账号角度
- **数学账号角度**（新字段）
- 英文关键词标签
- 数据来源和置信度标记

## 快速开始

### 本地运行

因为页面使用 `fetch` 加载本地 JSON，**需要 HTTP 服务器**（直接双击打开 HTML 会因为 CORS 限制而无法加载数据）：

```bash
# 在项目根目录执行
python -m http.server 8000
# 然后浏览器打开 http://localhost:8000
```

### 数据校验

```bash
python tools/validate_events.py
```

### Excel 批量导入

```bash
# 将 Excel 数据转换为 events.json
python tools/convert_xlsx_to_json.py path/to/your/history_events.xlsx

# 指定输出路径
python tools/convert_xlsx_to_json.py path/to/your/history_events.xlsx data/events.json
```

## 项目结构

```
history-econ-explorer/
├── index.html              # 主页面
├── css/
│   └── style.css           # 样式表（含弹窗、高亮、筛选控件样式）
├── js/
│   └── app.js              # v2：搜索/筛选/高亮/弹窗逻辑
├── data/
│   └── events.json         # 100 条历史事件数据（完整字段）
├── tools/
│   ├── generate_events.py  # 事件数据生成脚本
│   ├── validate_events.py  # 数据校验脚本
│   └── convert_xlsx_to_json.py  # Excel → JSON 转换脚本
└── README.md                # 本文件
```

## 事件字段说明

| 字段 | 类型 | 说明 |
|------|------|------|
| id | int | 唯一标识 |
| start_year | int/null | 开始年份 |
| end_year | int/null | 结束年份（=开始年=单年，null=无结束年） |
| century | string | 所属世纪（如"19世纪"、"前3世纪"） |
| region | string | 地区（中国、欧洲、中东等） |
| country | string | 国家/政权 |
| event_name | string | 事件名称 |
| description | string | 事件简介 |
| category | string | 分类英文标识（war, institution 等） |
| category_cn | string | 分类中文名 |
| economic_mechanism | string | 经济学机制解释 |
| thinking_angle | string | 思维账号角度 |
| math_account_angle | string | **数学账号角度**（v2 新增） |
| english_keywords | string[] | 英文关键词列表 |
| keywords | string[] | **中文关键词列表**（v2 新增） |
| source_page | string | 来源页码或出处 |
| confidence | string | 置信度（high/medium/low） |
| needs_manual_check | bool | **需人工校验标记**（v2 新增） |

## 分类体系

| 英文 | 中文 | 说明 |
|------|------|------|
| war | 战争 | 军事冲突、征服、革命 |
| institution | 制度 | 制度变迁、税制改革、法律框架 |
| technology | 技术 | 技术创新、基础设施 |
| trade | 贸易 | 国际贸易、商业网络、殖民贸易 |
| finance | 金融 | 货币、银行、证券、会计 |
| thought | 思想 | 经济思想、理论、意识形态 |
| industry | 工业 | 工业化、制造业 |
| agriculture | 农业 | 农业技术、土地制度 |
| law | 法律 | 法律对经济的影响 |
| culture | 文化 | 文化交流、知识传播 |
| population | 人口 | 人口变迁、迁移、劳动力 |
| economic_crisis | 经济危机 | 泡沫、危机、萧条 |
| natural_disaster | 自然灾害 | 灾害对经济的影响 |

## 部署到 GitHub Pages

1. 在 GitHub 上创建仓库（如 `history-econ-explorer`）
2. 将本项目所有文件推送到仓库（保持 `index.html` 在根目录）
3. 进入仓库 Settings → Pages
4. Source 选择 `Deploy from a branch` → `main` → `/ (root)` → Save
5. 等待 1-2 分钟，访问 `https://<你的用户名>.github.io/history-econ-explorer/`

> ⚠️ 注意：因为是纯前端项目，确保 `index.html` 在仓库根目录下。

## 许可

MIT — 可自由使用和修改。
