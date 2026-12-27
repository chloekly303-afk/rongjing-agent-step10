# Step 10 升级说明 · 融境智航

> 版本：Step 10（2026-12-26）  
> 基线：Step 9 完整包（`融境智航_Step9_作品完整包_20261223.zip` 解压至独立工作目录 `RongJing_Agent_Step10`，未覆盖原 Step 9 包）。  
> 原则：向后兼容原有 10 个测试套件；不伪造实时数据、外部发布或真实 LLM；所有演示型证据继续 `is_live=false`。

## 0. Phase 0：基线体检

- 工作目录：`RongJing_Agent_Step10`（从 Step 9 完整包独立解压，运行时数据仅 `memory_seed.json` / `evidence_seed.json`，没有带入真实运行库）。
- Python：`Python 3.14.6`（借用已有虚拟环境 `first-overseas-order\.venv`）；`fastapi 0.168.1` / `pydantic 2.14.4` / `uvicorn 0.58.0`；Playwright + 本机 Chrome 可用。
- 基线命令：`python test_step9.py --timeout 180` → **83/83 PASS**。
- 基线 B 场景默认契约：**33 事件 / 10 工具调用 / 1 驳回 / 2 轮复核**（Step 10 保持不变）。

## 1. Phase 1：7 个 P0 缺陷修复

| # | 缺陷 | 修复 | 位置 |
| --- | --- | --- | --- |
| 1 | 记忆搜索 placeholder 对比度不足 | 显式设置 `.s9-search::placeholder` 为 `rgba(38,59,48,.58)`；统一 `.s9-paper` 下 input / textarea / select placeholder，保证奶油纸面深色高对比（≥0.5 alpha） | `frontend/step10.css` |
| 2 | 询盘管理表 1440 下 9 列挤压 / 截断 | 询盘卡改为全宽独占一行；表格 `min-width:1120px`、列宽与换行规则；1440 无截断，390 在卡片内横向滚动 | `frontend/step9.js`、`frontend/step10.css` |
| 3 | 审批卡证据标签重复（`ev-rule-us-ftc` / `cpsc`） | `build_approval_specs` 新增 `dedupe_specs()`，所有 `evidence_refs` 保序 `list(dict.fromkeys(...))`（含 HITL 早返回） | `backend/governance.py` |
| 4 | RunTrace 秒级耗时 0 / 1000ms 失真 | `RunTrace.begin()` 以 `time.perf_counter()` 记录 `_started_perf[task_id]`（内部不序列化）；`finish()` 计算真实耗时，精确到 0.1ms | `backend/governance.py` |
| 5 | Toast 遮挡 KPI / 按钮 / 表格末行 | 通知改为顶部居中紧凑样式、最多同时 2 条、可点击关闭、有 `role=status`；不覆盖 KPI 与命令栏 | `frontend/app.js`、`frontend/step10.css` |
| 6 | 旧命名残留 | `Basic realm` 改为 `RongJing Agent`；独立站生成页 `FIRST OVERSEAS ORDER` 改为 `RongJing Agent`；全量扫描前端 / 后端旧命名 0 命中 | `backend/main.py`、`backend/agents/localization_studio.py` |
| 7 | 顶栏标题过长 | 统一为「融境智航 · 全球跨境 OPC 智能决策与执行平台」；收紧顶栏与导航高度，保持 1440→360 响应式与 390 品牌可读性 | `frontend/index.html`、`frontend/app.js`、`frontend/step10.css` |

## 2. Phase 2：核心创新升级（P1）

### 2.1 v3 人工修订实时合规重扫 + 差异对照

- 新接口：`POST /api/compliance/scan-draft`（`text` 或 `html`，`target_country`，`category`，`product_context`，`channel`）。
- 复用 `scan_marketing_text` + `scan_platform_redlines` + 必填披露核对；复用 `EvidenceRegistry.evidence_for_rule` 回填官方证据 ID。
- 返回：`passed`、`risk_level`、`violations`（命中片段 / 规则代码 / 等级 / 原因 / 建议 / `evidence_id`）、`missing_disclosures`、`platform_gate`、`disclaimer`、`is_live=false`。
- 前端 `#/studio` v3 编辑区新增「重新合规扫描」：违规红字逐项列出原因与修复建议；通过绿标「规则扫描通过 · 仍须人工审批确认」。
- `#s10VersionDiff` 自动提取 v1 / v2 / v3 的 Hero 与 CTA，展示三版本关键文案、合规状态与修订说明。
- 真实测试：输入 `100% FDA Approved` → `passed=false`，命中 `ABS_100` / `CERT_MISUSE` + 平台红线 2 项；v2 合规 HTML → `passed=true`；UI 走通「违规 → 修复 → 重扫通过」。

### 2.2 多国首单 PK 决策矩阵

- 新接口：`POST /api/markets/compare`（产品、描述、成本、重量、渠道、2–5 个国家、可选品类与目标净利率）。
- 同一口径：100 件、CIF、目标净利率 30%；复用 `calculate_cross_border_quote` + `lookup_compliance_rules` + `build_market_score`（25 / 20 / 20 / 15 / 20）。
- 每国输出：评分 / 等级 / 5 因素明细、规则数 / 高风险数 / 披露数、计费重、EXW / FOB / CIF / 到门参考（原币 + 折合 CNY）、净利率、单件净利、数据新鲜度、证据引用、排序与建议。
- 预检口径：未生成各国 landing v2 时，合规因素按「尚无 v2 复检」计分；不冒充市场调研。
- 前端 `#/workbench`「多国首单 PK 台」：2–5 国勾选、SVG 综合评分对比条、横向决策矩阵、一键「设为当前主市场」回填表单并跳转任务页。

### 2.3 利润-汇率-运费-成本-账期动态沙盘

- 后端在 `workflow_complete` 返回 `simulation_basis`：从当前报价工具 100 / 500 / 1,000 件档出参拆出货值、物流、关税、平台/支付、营销预留、其他、净利；基准净利率、18% 底线、12% 年化资金占用公式。
- 前端 `#/deals` 新增滑块：FX -10%~+10%、运费 -30%~+30%、出厂成本 -15%~+15%、账期 0/30/60/90 天、数量 100 / 500 / 1000。
- 实时输出：模拟净利率、单件净利、相对基准 pp、18% 底线警告、SVG 成本结构堆叠条与图例；低于底线明确提示将触发 `low_margin_quote` 阻断审批；「重置为基准」。
- 明确标注：**情景模拟 · 非正式报价**；不回写正式报价、审批记录或记忆。

### 2.4 Agent 协作拓扑图 + 本轮事件回放器

- `#/workbench` 新增可交互 SVG 拓扑：5 个 Agent 节点 + 6 条真实数据边，含 `本地化 v1 → 合规批判官 ↺ 驳回回环 → 本地化 v2` 与记忆→市场反馈边。
- 节点可点击 / 键盘 Enter / Space 打开 Step 9 Agent 详情抽屉；节点显示本轮真实执行次数与运行态。
- 回放控制：播放 / 暂停 / 单步 / 1x–2x / 重置；仅读取本轮 `state.agentEvents` 中 5 Agent 真实事件（31 条，不含总控），按事件流高亮节点与数据边；`prefers-reduced-motion` 下自动切换单步。
- 回放器不是预录动画；不写入业务状态。

### 2.5 证据五维雷达

- 治理层证据库评分卡新增 SVG 五维雷达（价格 25 / 合规 20 / 证据 20 / 市场 15 / 平台 20），与可解释因素条使用同一份 `market_score.factors`；自动标出当前相对短板。
- B 场景实测：90.0 / A，价格 25、合规 12、证据 18、市场 15、平台 20；短板：合规可满足性。

## 3. Phase 3：闭环深化与执行包导出（P2）

### 3.1 资料关联核验槽位

- 资料上传新增可选 `rule_slot`：无 / FCC Part 15 / 宠物接触材料 / 加州 Prop 65 / 德国 WEEE / 欧盟 GPSR / CE·RED / UKCA / 日本 PSE / 澳洲 RCM。
- `AssetStore` 保存 `rule_slot` 与标签；非法槽位 400；资料继续标记「待人工核验（上传不等于认证通过）」。
- 运行完成时风险中心出现 `risk-evidence-pending`：「已关联待人工核验文件 X 份（上传不等于认证通过）：宠物接触材料 ×1；……」并保存 `doc_uploads` 汇总。
- 实测：上传 `qa-pet-report.txt`（test_report + 宠物接触材料）→ 重跑仍 33 / 10 / 1 / 2 → 风险中心提示 1 份，未宣称认证通过。

### 3.2 一键导出「首单执行档案包 ZIP」

- `GET /api/runs/{run_id}/export-bundle`：基于 `runs.json` 旁的 `bundles/<run_id>.json` 持久化运行账本 + 当前审批记录动态打包；刷新 / 重启后仍可导出。
- ZIP 文件名前缀 `RongJing_Agent_Execution_Bundle_<run_id>.zip`；成员：
  `market_radar.md`、`landing_v2.html`、`marketing_pack.md`、`quotation_sheet.md`、`compliance_evidence.json`、`approvals_audit.json`、`memory_insight.md`、`README_DISCLAIMER.md`、`manifest.json`。
- 缺省产物如实写入 `missing`，不补写、不伪造（如无 v2 时不含 `landing_v2.html`）；旧运行 / 不存在运行返回 404。
- 安全：固定成员名（无路径穿越）、ZIP < 24MB、原子写盘、`Cache-Control:no-store`、`X-Content-Type-Options:nosniff`；不包含密钥、环境变量文件、真实线索或上传原件。
- 测试：CRC 正常、9 文件完整、`missing=0`、重启后仍可导出；前端点击真实下载。

### 3.3 真实模型联调（可选）

- 本环境未配置 `LLM_API_KEY` → **NOT RUN**；产品演示继续使用高保真沙箱 `engine_mode=sandbox`；未写入任何假 Key，也未声称真实模型已联调。

## 4. Phase 4：新增测试与全量回归

- 新增 `test_step10.py`：**65/65 PASS**（缺陷修复、v3 重扫、多国 PK、沙盘基准、槽位、档案包、Basic realm、持久化、边界）。
- 新增 `test_step10_ui.py`：**42/42 PASS**（拓扑回放、多国 PK、动态沙盘、v3 双路径重扫、雷达、Toast、询盘布局、占位符对比度、槽位、下载、1440/768/390/360 五页无横向溢出、0 console error / warning / pageerror / 失败响应）。
- 更新 `scripts/verify_release.py`：纳入 Step 10 两套；生成 `docs/ACCEPTANCE.md` 与 `docs/acceptance_step10.json`。
- 全量结果（`verify_release.py` 实际运行）：**12 PASS / 0 FAIL / 0 NOT RUN**；共 849 项检查通过。
  - 后端：Step 2 **113**、Step 4 **182**、Step 5 **125**、Step 6 **45**、Step 9 **83**、Step 10 **65**。
  - UI：多页面 **68**、Step 5 **36**、Step 6 **26**、Step 3 **17**、Step 9 **47**、Step 10 **42**。
- 未运行 / 未验证：Docker 实机 build/run、真实 LLM API、公网完整交互部署、真实汇率 / 物流 / 关税 / 认证数据源、外部建站 / 广告 / SMTP / CRM 接入（均如实标注 NOT RUN，见验收报告）。

## 5. Phase 5：提交物料与干净打包

- 展板：`docs/huacan_submit/boards.html` + `build_boards.py` → 3 张 1920×1080 JPG（quality=92）+ `展板_合并长图.jpg`（1920×3292）；使用 Step 10 新截图 78–87，无测试 Toast、无旧命名、无个人身份信息。
- 3 分钟演示视频分镜脚本：`docs/huacan_submit/演示视频分镜脚本_3分钟.md`（精确到秒、操作步骤、口播字幕、高亮镜头；视频本体未录，NOT RUN）。
- 演示 PDF：`docs/融境智航_Step10_作品演示.pdf`（由 `docs/demo/作品演示_Step10.html` + `build_demo_pdf.py` 重建）。
- 文档：README、CHANGELOG、PITCH、本说明、3 分钟视频脚本。
- 干净发布包：`scripts/build_release_zip.py` 排除 bundles / 运行库 / .venv / 环境变量 / 历史 ZIP / 缓存；生成 `融境智航_Step10_作品完整包_<YYYYMMDD>.zip` 与 `.sha256.txt`、`ZIP_VERIFICATION_STEP10.md`；完整性 + 隐私文本扫描 + 解压冒烟。

## 6. 已知边界（务必保留）

- 证据是离线索引 / 快照（`is_live=false`）；规则、汇率、运费、关税、平台费率均为演示用静态数据，不构成法律、税务或投资意见。
- v3 重扫通过只代表规则扫描通过，仍须人工审批；平台审核与法规审核是两道独立闸门。
- 多国 PK 为预检口径，未生成各国 landing v2；沙盘为情景模拟，均不写回正式报价 / 审批 / 记忆。
- 审批只做本地留存与 `released_local`，`external_publish=false`；系统未连接外部建站 / 广告 / 邮件 / CRM / 认证机构。
- 未在本机验证 Docker build/run、公网 HTTPS、真实 LLM 调用与真实用户账号隔离。
- 发布包不包含真实运行库（`memory_db.json`、审批、运行、任务、线索、素材、`bundles/`）、上传原件或任何密钥。
