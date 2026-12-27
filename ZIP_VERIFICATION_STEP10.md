# ZIP_VERIFICATION_STEP10 · 干净发布包校验

- 生成时间：2026-12-26T21:11:45+08:00
- 发布包：`融境智航_Step10_作品完整包_20261226.zip`（工作区根目录）
- 大小：**60,810,276 bytes**（57.99 MiB）
- SHA-256：`9f25617a0c8faa2083d906e6ed086acbcb53855b7fe1043c6f341548fe47b9b4`
- 校验文件：`融境智航_Step10_作品完整包_20261226.sha256.txt`
- 文件数：**202**
- 根目录：`RongJing_Agent_Step10/`
- ZIP CRC：**PASS**（`zipfile.testzip()`）
- 文本成员扫描：**111** 个；违规身份 / 赛事词命中：**0**；个人标识命中：**0**
- 二进制文本扫描：parsed 6 binary docs with bundled pypdf/pptx/docx

## 1. 解压冒烟（在临时目录真实执行）

| 冒烟项 | 状态 | 摘要 |
| --- | --- | --- |
| 解压后 Step 2 端到端（--temp-memory） | **PASS** | 验收通过：113 项检查全部通过 |
| 解压后 Step 10 后端验收 | **PASS** | Step 10 验收通过：65 项检查全部通过 |
| 解压后 JS 语法 · `frontend/step10.js` | **PASS** | — |
| 解压后 JS 语法 · `frontend/step9.js` | **PASS** | — |
| 解压后 JS 语法 · `frontend/app.js` | **PASS** | — |

## 2. 排除项与隐私

- 已排除：`.venv`、`__pycache__`、`.env`、`*.log`（验收日志除外）、运行库 `memory_db.json` / `leads.json` / `assets.json` / `approvals.json` / `runs.json` / `tasks.json`、`backend/data/uploads/`、`backend/data/bundles/`、历史 ZIP、`.sha256.txt`、demo 逐页预览。
- 仅保留 `backend/data/memory_seed.json` 与 `evidence_seed.json` 作为种子；真实运行数据与运行态 bundles 不入包。
- 隐私扫描覆盖文本成员与 PDF/PPTX/DOCX 可提取文本；个人身份标识扫描包含账号名、机器用户名等 token（结果见上）。
- 诚实边界：Docker 实机、真实 LLM、公网完整交互部署、真实数据源 / 外部发布仍为 **NOT RUN**；本包不包含 `.env`、密钥、真实线索、上传原件或运行库。

## 3. 完整性判定

- 结论：**PASS**（问题 0 项）
