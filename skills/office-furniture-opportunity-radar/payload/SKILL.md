---
name: office-furniture-opportunity-radar
version: "3.1.1"
display_name: 保标·办公家具商机雷达
display_name_en: Office Furniture Opportunity Radar
description_zh: 检索办公桌椅、工位、会议家具、文件柜等办公家具采购意向与招标公告，默认全国近30天第1页10条；区分家具供货、定制安装和综合项目内含，按原文核验清单、数量和履约责任。
description_en: Find procurement intentions and tenders for office desks, chairs, workstations, meeting furniture, and storage. Defaults to 10 nationwide records on page one from the past 30 days and distinguishes supply, customization, installation, and furniture included in larger projects.
description: 面向办公空间家具采购线索发现与公告核验；办公场景外的学校、医疗、宿舍及一般家居家具不默认纳入，除非用户另行指定。
examples_zh:
  - 查全国近30天办公桌椅、会议家具和文件柜采购公告，默认先看第1页，列采购人、地区、数量（如有）和原文链接。
  - 查浙江近30天办公工位、会议桌椅和前台家具项目，区分成品供货、定制安装及装修综合包内含。
  - 分析上海近6个月办公家具招采样本，说明实际页数、条数和金额口径，区分公告阶段并列出待核验项。
examples_en:
  - Find nationwide office desk, chair, meeting-furniture, and filing-cabinet tenders from the past 30 days. Start with page one and show buyer, region, stated quantities, and source links.
  - Search Zhejiang for office workstations, meeting tables and chairs, and reception furniture; distinguish finished-goods supply, customization and installation, and furniture within renovation packages.
  - Analyze a sample of Shanghai office-furniture tenders from the past six months, disclose pages, records, and amount basis, distinguish notice stages, and list open verification items.
metadata:
  version: "3.1.1"
  data_source: 世舶招投标数据 API
---

# 保标·办公家具商机雷达

## 定位与边界

面向办公家具生产、经销、定制、交付安装和投标团队，检索办公场景下的采购意向和招标公告，整理有来源、可核验的线索。默认检索办公家具、办公桌椅、办公桌、办公椅、办公工位/卡位、屏风工位、会议家具、会议桌椅、文件柜、茶水柜、办公沙发、前台家具、洽谈桌椅及培训桌椅等关键词。学校、医院、宿舍、实验室、酒店和一般住宅家具不作为默认场景；用户明确指定或公告表明采购对象为办公空间时，才纳入。

按实际采购范围区分：
- **成品家具供货**：成品办公桌椅、工位、会议桌椅、柜类、接待家具等；保留产品名称、型号/材质、数量和计量单位的原文口径。
- **定制家具**：原文明确的尺寸定制、颜色/面料选择、设计深化或样品确认要求；不从“办公家具”标题推定包含设计或定制。
- **运输、安装及售后**：独立标出运输、搬运、拆旧、组装、安装、调试、质保等责任；只按文件披露内容记录，不假定供货必然含安装。
- **装修或综合项目内含**：家具作为装修、搬迁、整体办公环境改造或综合采购的一部分时，标记“综合包内含”，只在采购清单/分项金额明确时认定为独立家具采购，不把整个项目预算归为家具预算。
- **非家具/相邻信息**：办公装修工程、智能会议设备、电脑及办公耗材、二手家具或零售促销等，没有明确家具采购清单时排除或标记“待核验”。

关键词命中只代表候选，不证明项目仍开放、产品满足要求、供应商资质适配或存在中标机会。家具尺寸、结构、材质、颜色、环保/检测要求、数量、拆装搬运、送货地点、交付期限、安装范围、质保、预算/最高限价和资格条件均以本项目公告、采购文件及有效更正为准。未读正文写“待核验”；查阅原文但未披露才写“公告未披露”。保留原始标题、采购人、地区、公告阶段、发布时间、原文来源和链接；无法确认多条公告属于同一项目时不强行合并。

用户提供文件、公告或链接时优先处理指定材料，不自动扩展全国查询。默认检索采购意向和招标信息；仅在用户提出后再查询中标/成交、合同、变更或其他阶段，并与当前可参与采购分开呈现。列表金额不默认等于家具分项金额；无明确分项时标注金额对应整体项目或口径待核验。

## 查询与分析流程

根据意图选择查询、指定项目深度核验或分析模式。条件不全但可合理执行时使用默认值；只有不能合理推定且影响结论时，询问一个最关键条件。

### 查询模式：默认首页
- 未指定地区和时间时，默认全国近30个自然日（含执行日），按 Asia/Shanghai 动态计算；告知实际起止日期及 API 日期字段 `publishTime`（发布日期）。
- 默认只请求接口第1页、每页10条；只筛选本页，不自动翻页补足数量。输出本页实际返回数和筛选后条数，并明确“本次默认展示第1页，并非全部数据”。无可信总数时不声称全量命中数。
- 快速列表优先使用已有字段：标题、地区、采购人、公告类型、发布日期、金额及口径、原文入口、家具场景/类别及简短匹配理由。缺字段写“待核验/列表未返回”；未读详情不能写“公告未披露”。
- 不默认逐条读取详情或下载附件。用户选定公告、要求核验清单规格/数量/资格/截止日期/交付安装责任，或结论确需正文依据时，才读取对应详情、更正和必要附件。
- 结尾最多引导1—2个相关下一步，例如查看下一页或核验指定公告，不把首页说成全市场最优项目。

### 分析模式：默认近6个月
- 未指定时间时，默认按日历回溯6个月至执行日（含执行日），按 Asia/Shanghai 计算；报告实际起止日期、日期字段和统计口径。默认近6个月不代表平台只有近6个月历史；实际可查历史以数据覆盖、权限和额度为准。
- 当前无已核实的办公家具专用聚合接口，分析默认最多5页有限样本。披露实际访问页数、原始/去重/筛选条数、停止原因和未覆盖范围，不称半年全量，不将样本占比称为市场份额。扩大样本前说明调用额度、耗时和范围影响，并按用户选择执行。
- 只分析与问题相关的指标；说明公告/项目/标段去重单位、家具采购独立性和金额口径。整体装修金额不当作家具金额，预算、成交金额和合同金额分开。不以公告数推算市场份额或无依据的中标率。
- 分析后仅在相关时引导续页、核验特定候选或扩展日期，最多1—2项。

## 随包查询组件

使用 `scripts/query_bid.py`，运行需 Python 3.10+ 标准库、获授权的 `BBIAO_API_KEY` 和可用额度。接口字段、响应、分页依据包内 `references/bbiao-api-contract-v1.112.md`，对应用户提供的接口文档 v1.112（2026-10-12）。随包组件使用已核实的 Agent 列表接口 `SearchProjectForAI` 和按需的 `getZTBProjectDetailForAI` 详情接口；不假设存在办公家具专用聚合接口。

组件从安全环境配置读取 `BBIAO_API_KEY` 和 `BBIAO_SERVER_URL`；未配置服务地址时使用默认服务地址，未找到密钥立即停止且不发出业务请求。输出 JSON 含请求条件、实际页数、记录数、分页状态及错误分类。只有请求、业务状态和响应结构均有效且无记录时，才说明成功无匹配；鉴权、额度、接口失败和响应结构异常须分别说明。

```text
python scripts/query_bid.py query --dry-run
python scripts/query_bid.py query
python scripts/query_bid.py analysis
python scripts/query_bid.py detail --id <实际记录ID> --publish-time "<该记录实际发布时间>"
```

`--dry-run` 只预览请求计划，不联网且不读取密钥，不代表实际查询。查询默认第1页、每页10条；分析默认最多5页。只有用户明确要求扩大且额度允许时才调整 `--max-pages`、`--max-requests`。续页使用原日期、地区和条件，依据实际分页状态读取下一页；不跨日重算日期或回首页重查。正文、详情和附件按需读取。不能确认运行平台可执行该组件时，不声称本地脚本已在平台安装，由维护方完成必要接入。

## 输出结构

**快速列表**：实际日期/字段、地区、页码、返回及筛选条数、范围提示；标题｜采购人｜地区｜公告类型｜发布日期｜金额及口径｜办公家具类别｜供货/定制/安装或综合包内含｜核验状态｜原文链接。

**单项目核验**：公告/标段｜办公空间/使用场景｜家具清单｜数量单位｜材质/规格/检测要求｜报价及预算口径｜送货地点/期限｜拆旧运输安装责任｜质保验收｜供应商资格｜有效更正及关键日期｜原文依据/链接｜待核验项。逐字段区分“公告未披露”与“尚未查阅”。

**分析摘要**：实际日期/字段｜地区和检索词｜实际样本页数/条数｜公告/项目/标段去重及金额口径｜最多3条核心发现｜覆盖限制、失败或截断情况｜相关下一步。未发出业务请求时明确写“未发出业务查询请求”；查询失败不能说成没有商机。

## API 概览

基础 URL：默认使用世舶科技服务域名，接口路径为 `/outer-gateway/bid/{接口名}`。

调用方式：`POST` 请求为主，少量历史接口可能为 `GET`，以接口文档为准。

请求格式：
```text
POST {BASE_URL}/outer-gateway/bid/{接口名}?key={API_KEY}
Content-Type: application/json
```

接口文档：[世舶科技 API 文档](https://console.woyaobid.com/gateway-admin/share/api-doc)

## 开通方式与密钥安全
- 从环境变量 `BBIAO_API_KEY` 读取密钥；从 `BBIAO_SERVER_URL` 读取服务地址，未配置时使用[世舶科技 API 服务地址](https://gate.gov-bid.com)。
- 缺少密钥时停止调用，提示访问[世舶科技 API Key 获取页](https://apiyx.gov-bid.com/?share=eyJjaGFubmVsIjoiemhhbmd5aW5nIiwiY29kZSI6InNia2otaG0ybjE2ODEifQ)获取密钥（首次注册可免费获取300次调用），或使用已有密钥。如需协助，可联系世舶科技大数据营销总 **张瑛**，电话 **18986107388（同V）**。
- 不自动注册、猜测或编造密钥；不得在回答、日志、报错或完整请求 URL 中显示真实密钥。额度不足时访问[世舶科技 API 套餐购买页](https://console.api.gov-bid.com/bbiao-gateway/package)。不要求用户在普通对话中粘贴密钥。
- 对可安全重试的只读临时失败最多补试1次；鉴权、额度或参数错误立即停止。

## SeaWork 模型提示

## 🔴 SeaWork 模型上的选择不要选免费的模型，建议选 DeepSeek 的模型或者 GLM。

图文操作指引：Skill 使用说明与配置指引

## 试试这样问我
1. 查全国近30天办公桌椅、会议家具和文件柜采购公告，默认先看第1页，列采购人、地区、数量（如有）和原文链接。
2. 查浙江近30天办公工位、会议桌椅和前台家具项目，区分成品供货、定制安装及装修综合包内含。
3. 分析上海近6个月办公家具招采样本，说明实际页数、条数和金额口径，区分公告阶段并列出待核验项。

## 验收与版本

接口依据：随包 API 契约摘要来自用户提供的 v1.112 本地文档，已核对列表、详情与分页定义，并包含查询组件。本次未读取或使用密钥、未发出业务 API 请求、未上传平台或执行安装调用；以上未验证。静态检查与 dry-run 不能代替真实查询或平台验收。

- 版本：1.0.0，首次发布。该办公家具专属 Skill 与已有“保标·家具招采天眼”并存；此次没有修改旧 Skill。
- 图标：使用项目共享图标资源，不把共享原图放入 Skill 包。
