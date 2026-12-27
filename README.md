# 融境智航 · Step 10 作品展示站

**永久展示地址**：<https://chloekly303-afk.github.io/rongjing-agent-step10/>

这是《融境智航 · 全球跨境 OPC 智能决策与执行平台》Step 10 的 GitHub Pages 静态展示页：作品定位、四条闭环、Step 10 核心创新、实机截图、三张 16:9 展板、14 页作品演示 PDF、真实验收与 NOT RUN 边界。

> **重要边界**：GitHub Pages 只能托管静态页面，**不能运行 FastAPI 后端**。完整可交互版需要下载发布包后在本地或独立服务器启动；本页不宣称完整交互版已公网托管。

## 页面包含

- `index.html` — 单页展示（本地字体、响应式 1440→390、无外部 CDN）
- `media/融境智航_Step10_作品演示.pdf` — 14 页 16:9 作品演示
- `boards/` — 3 张 1920×1080 展板 + 合并长图
- `screenshots/78–87` — Step 10 实机截图
- `preview/` — 演示 PDF 关键页预览
- `ACCEPTANCE.md` / `Step10_升级说明.md` / `ZIP_VERIFICATION_STEP10.md` — 真实验收、升级说明、发布包校验
- `site-fonts/` — 本地字体（Noto Serif/Sans SC、Instrument Serif、Manrope、IBM Plex Mono）

## 发布包

完整发布包（源码、测试、文档、展板、演示 PDF、视频分镜、干净 ZIP 校验）在 GitHub Releases：

<https://github.com/chloekly303-afk/rongjing-agent-step10/releases/latest>

## 真实验收摘要

- 12 个测试套件：**12 PASS / 0 FAIL / 0 NOT RUN**
- 共 **849 项检查**通过
- Step 10 新增：后端 **65/65**、浏览器 **42/42**
- 正常 B 场景：**33 事件 / 10 工具 / 1 驳回 / 2 轮复核**
- 1440 / 768 / 390 / 360 五页无横向溢出；0 console error / pageerror / 失败响应
- NOT RUN：Docker 实机 build/run、真实 LLM API、完整交互后端公网部署、真实汇率/物流/关税/认证数据源、外部建站/广告/SMTP/CRM 接入

## 本地查看

```powershell
# 任意静态服务器即可（不需要 Node 构建）
python -m http.server 8080
# 打开 http://127.0.0.1:8080/
```

或者在完整发布包中启动 FastAPI：

```powershell
python -m uvicorn backend.main:app --host 127.0.0.1 --port 8000
# 打开 http://127.0.0.1:8000/
```
