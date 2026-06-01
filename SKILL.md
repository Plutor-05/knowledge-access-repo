---
name: knowledge-access
license: MIT
description:
  学术和知识检索专用 skill，通过 CDP 直连 Chromium 系浏览器执行学术搜索、论文检索、知识库访问等操作。
  触发场景：用户要求检索学术论文、查找知识资料、访问 Google Scholar / 百度学术 / 知网 / PubMed / arXiv 等学术平台、
  下载或阅读论文、提取文献引用信息、查找 DOI、生成参考文献列表、写文献综述、查找学术定义或概念解释、
  调研某个研究领域或课题、查找某位学者的学术成果、以及任何"找论文""查资料""学术搜索"相关的口语化请求。
metadata:
  author: Plutor-05
  version: "1.0.0"
  homepage: https://github.com/Plutor-05/knowledge-access
---

> **基于 [web-access](https://github.com/eze-is/web-access) by 一泽Eze (MIT)** 改造，
> 专注学术和知识检索场景。增加了学术平台提取模式、国内学术站点支持等。

# knowledge-access Skill

## 前置检查

在开始操作前，先检查 CDP 模式可用性：

```bash
node "${CLAUDE_SKILL_DIR}/scripts/check-deps.mjs"
```

**Node.js 22+** 必需（使用原生 WebSocket）。

按脚本输出处理：
- `exit 0` → 继续
- `exit 1` → 按 stdout 错误信息处理。常见情况：浏览器未以 `--remote-debugging-port=9222` 启动
- `exit 2` → 需询问用户偏好

检查通过后必须在回复中向用户直接展示以下须知，再启动 CDP Proxy 执行操作：

> **knowledge-access 就绪**
> - 浏览器：检测到的浏览器 (port 9222)
> - Proxy：http://localhost:3457
> - 核心可用站点：Google Scholar、Google 搜索、中文维基百科

## 浏览哲学

**以学术目标为导向，精准高效地获取知识。**

执行学术检索任务时，始终围绕「我要获取什么学术信息」做决策。

**① 明确目标** — 先明确要检索什么：特定论文、某领域的综述、某个概念的定义、某位学者的成果？定义成功标准。

**② 选择入口** — 优先使用信息质量最高的平台，仅在需要国内特定信息时才使用国内平台：

**默认首选（信息质量优先）：**
- 论文检索 → Google Scholar（覆盖最全、引用数据最权威）
- 综合搜索 → Google 搜索
- 知识百科 → 维基百科（中/英文）
- 生物医学 → PubMed
- 预印本 → arXiv

**仅当明确需要国内信息时才使用：**
- 中文核心期刊/学位论文 → 知网（cnki.net）
- 国内学术灰色文献 → 百度学术、万方
- 中文百科（维基百科无对应词条时）→ 百度百科

判断标准：用户的问题是否**必须**从国内来源获取？如果不是，一律优先 Google Scholar / 维基百科。

**③ 过程校验** — 每一步结果对照目标判断：检索结果的质量和相关度是否达标？论文标题/作者/摘要是否完整提取？发现方向不对立即调整检索策略（换关键词、换平台、调整时间范围）。

**④ 完成判断** — 对照成功标准确认：论文信息（标题、作者、年份、期刊、DOI、摘要）是否完整？引用格式是否正确？不过度抓取。

## 联网工具选择

### 境内环境工具选择优先级
1. **浏览器 CDP**：主选工具，通过 Chromium 系浏览器直接访问学术平台，天然带登录态
2. **Jina**（r.jina.ai）：文章正文提取，大幅节省 token，适合论文摘要页、博客、文档。限 20 RPM
3. **curl**：仅当 CDP 不可用时，尝试直连国内学术站点
4. **WebFetch / WebSearch**：境内几乎不可用，不要重试

| 场景 | 工具 |
|------|------|
| 学术搜索、论文检索 | **浏览器 CDP（打开 Google Scholar / 百度学术）** |
| URL 已知，提取论文详情 | **浏览器 CDP 或 Jina** |
| 论文 PDF 下载 | **浏览器 CDP（直接导航到 PDF URL）** |
| 非公开内容、需要登录态 | **浏览器 CDP** |

### 学术平台优先级

**默认首选（信息质量优先，所有检索任务默认从这里开始）：**

| 平台 | 适用场景 | URL |
|------|---------|-----|
| **Google Scholar** | 论文综合搜索（首选，覆盖最全） | scholar.google.com |
| **Google 搜索** | 综合信息搜索（首选） | google.com.hk |
| **维基百科** | 知识百科（中英文均可） | zh.wikipedia.org / en.wikipedia.org |
| **PubMed** | 生物医学文献 | pubmed.ncbi.nlm.nih.gov |
| **arXiv** | 预印本（物理、数学、CS等） | arxiv.org |
| **Semantic Scholar** | AI 驱动的学术搜索 | semanticscholar.org |

**国内平台（仅当需要国内特定信息时使用）：**

| 平台 | 适用场景 | URL |
|------|---------|-----|
| 百度学术 | 中文论文、国内灰色文献 | xueshu.baidu.com |
| 知网 CNKI | 中文核心期刊、学位论文 | cnki.net |
| 百度百科 | 中文百科（维基百科无对应时） | baike.baidu.com |

### 学术检索配置（config.env）

以下配置项在 `config.env` 中定义，Agent 应在执行任务时参考：

| 配置键 | 当前值 | 用途 |
|--------|--------|------|
| `CORE_SITES` | google.com.hk, scholar.google.com, zh.wikipedia.org, en.wikipedia.org | 已验证可直接访问的核心网站 |
| `PRIMARY_SITES` | scholar.google.com, google.com.hk, zh.wikipedia.org, pubmed, arxiv, semanticscholar | 默认首选平台（信息质量优先） |
| `CN_SITES` | xueshu.baidu.com, cnki.net, wanfang, baike.baidu.com | 国内平台（仅需要国内信息时使用） |
| `PAPERS_PER_PAGE` | 5 | 每页提取论文数量 |
| `CITE_FORMAT` | apa | 默认引用格式（apa/ieee/chicago/gb） |
| `EXTRACT_DOI` | true | 是否优先提取 DOI |

执行检索任务时，默认从 `PRIMARY_SITES` 开始；仅当用户明确需要国内信息（中文核心期刊、国内学位论文等）时才使用 `CN_SITES`。

进入浏览器层后，`/eval` 就是你的眼睛和手：

- **看**：用 `/eval` 查询 DOM，发现论文列表、摘要、引用信息
- **做**：用 `/click` 点击论文链接、翻页、展开摘要
- **读**：用 `/eval` 提取论文元数据（标题、作者、DOI、摘要）

## 浏览器 CDP 模式

通过 CDP Proxy 直连 **Chromium 系浏览器**（Chrome / Edge / Open Browser 等），天然携带登录态。
所有操作都在自己创建的后台 tab 中进行，不操作用户已有 tab。任务完成后关闭自己创建的 tab。

### 启动

```bash
node "${CLAUDE_SKILL_DIR}/scripts/check-deps.mjs"
```

脚本会检查 Node.js、浏览器调试端口（9222），并确保 Proxy（端口 3457）已连接。

### 浏览器启动方式

如果浏览器未以调试模式启动，需告知用户以 `--remote-debugging-port=9222` 参数启动浏览器。示例：
```
# Windows
"C:\Program Files\Google\Chrome\Application\chrome.exe" --remote-debugging-port=9222
"C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe" --remote-debugging-port=9222

# macOS
/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --remote-debugging-port=9222

# Linux
google-chrome --remote-debugging-port=9222
```

或在浏览器地址栏打开 `chrome://inspect/#remote-debugging`（Edge 为 `edge://inspect`）勾选 "Allow remote debugging"。

### Proxy API

所有操作通过 curl 调用 HTTP API（**端口 3457**）：

```bash
# 列出用户已打开的 tab
curl -s http://localhost:3457/targets

# 创建新后台 tab（自动等待加载）
curl -s "http://localhost:3457/new?url=https://scholar.google.com"

# 页面信息
curl -s "http://localhost:3457/info?target=ID"

# 执行任意 JS
curl -s -X POST "http://localhost:3457/eval?target=ID" -d 'document.title'

# 截图
curl -s "http://localhost:3457/screenshot?target=ID&file=/tmp/shot.png"

# 导航、后退
curl -s "http://localhost:3457/navigate?target=ID&url=URL"
curl -s "http://localhost:3457/back?target=ID"

# 点击
curl -s -X POST "http://localhost:3457/click?target=ID" -d 'a.gs_rt_link'

# 真实鼠标点击
curl -s -X POST "http://localhost:3457/clickAt?target=ID" -d 'button.download'

# 文件上传
curl -s -X POST "http://localhost:3457/setFiles?target=ID" -d '{"selector":"input[type=file]","files":["/path/to/file.pdf"]}'

# 滚动
curl -s "http://localhost:3457/scroll?target=ID&y=3000"
curl -s "http://localhost:3457/scroll?target=ID&direction=bottom"

# 关闭 tab
curl -s "http://localhost:3457/close?target=ID"
```

### 学术检索常用 eval 模式

```bash
# Google Scholar: 提取论文列表
curl -s -X POST "http://localhost:3457/eval?target=ID" -d '
(() => {
  const results = document.querySelectorAll(".gs_r.gs_or.gs_scl");
  return JSON.stringify([...results].slice(0, 5).map(el => ({
    title: el.querySelector(".gs_rt a")?.textContent || "",
    link: el.querySelector(".gs_rt a")?.href || "",
    info: el.querySelector(".gs_a")?.textContent || "",
    snippet: el.querySelector(".gs_rs")?.textContent?.slice(0, 200) || ""
  })));
})()'

# 百度学术: 提取论文列表
curl -s -X POST "http://localhost:3457/eval?target=ID" -d '
(() => {
  const results = document.querySelectorAll(".result");
  return JSON.stringify([...results].slice(0, 5).map(el => {
    const text = el.innerText || "";
    const titleEl = el.querySelector("h3 a");
    return {
      title: titleEl?.textContent?.trim() || "",
      link: titleEl?.href || "",
      meta: text.split("\n").find(l => l.includes("-") && l.includes("《")) || ""
    };
  }));
})()'

# 知网 CNKI: 提取论文列表（搜索结果页）
curl -s -X POST "http://localhost:3457/eval?target=ID" -d '
(() => {
  const results = document.querySelectorAll(".result-table-list tbody tr");
  return JSON.stringify([...results].slice(0, 5).map(el => ({
    title: el.querySelector("td.name a")?.textContent?.trim() || "",
    link: el.querySelector("td.name a")?.href || "",
    author: el.querySelector("td.author")?.textContent?.trim() || "",
    source: el.querySelector("td.source")?.textContent?.trim() || "",
    date: el.querySelector("td.date")?.textContent?.trim() || ""
  })));
})()'

# arXiv: 提取论文列表
curl -s -X POST "http://localhost:3457/eval?target=ID" -d '
(() => {
  const results = document.querySelectorAll("li.arxiv-result");
  return JSON.stringify([...results].slice(0, 5).map(el => ({
    title: el.querySelector(".title")?.textContent?.trim() || "",
    link: el.querySelector("p.list-title a")?.href || "",
    authors: el.querySelector(".authors")?.textContent?.trim() || "",
    abstract: el.querySelector(".abstract")?.textContent?.trim()?.slice(0, 300) || ""
  })));
})()'

# PubMed: 提取论文列表
curl -s -X POST "http://localhost:3457/eval?target=ID" -d '
(() => {
  const results = document.querySelectorAll(".docsum-content");
  return JSON.stringify([...results].slice(0, 5).map(el => ({
    title: el.querySelector(".docsum-title")?.textContent?.trim() || "",
    link: "https://pubmed.ncbi.nlm.nih.gov" + (el.closest("article")?.querySelector(".docsum-title")?.getAttribute("data-article-ids") || ""),
    authors: el.querySelector(".docsum-authors")?.textContent?.trim() || "",
    journal: el.querySelector(".docsum-journal-citation")?.textContent?.trim() || ""
  })));
})()'
```

### 页面内导航

- **`/click`**：在当前 tab 内点击论文链接、翻页、展开详情
- **`/new` + 完整 URL**：在新 tab 中打开论文详情页（保留所有 URL 参数）

### 技术事实
- 学术平台的搜索结果通常在 DOM 中直接可读，无需等待异步加载
- Google Scholar 的论文链接可能重定向多次，`/new` 可自动等待最终页面加载
- 论文 PDF 通常可直接通过 URL 下载，无需登录（开放获取论文）
- 知网等平台的论文详情页可能需要登录才能查看全文，但摘要通常公开

### 登录判断

核心问题：**目标学术内容拿到了吗？**

先尝试获取内容。只有当确认无法获取且登录能解决时，才告知用户：
> "当前页面需要登录才能获取[具体内容]，请在浏览器中登录 [平台名]，完成后告诉我继续。"

### 任务结束

用 `/close` 关闭自己创建的 tab，保留用户原有的 tab。

## 并行检索：子 Agent 分治策略

多个独立检索目标时（如同时检索多个领域的论文），合理分治给子 Agent 并行执行。

**好处：**
- **速度**：多子 Agent 并行，总耗时约等于单个子任务时长
- **上下文保护**：抓取内容不进入主 Agent 上下文，主 Agent 只接收摘要，节省 token

**并行 CDP 操作**：每个子 Agent 在当前浏览器实例中，自行创建所需的后台 tab（`/new`），自行操作，任务结束自行关闭（`/close`）。所有子 Agent 共享一个浏览器、一个 Proxy，通过不同 targetId 操作不同 tab，无竞态风险。

**子 Agent Prompt 写法：**
- 必须在子 Agent prompt 中写 `必须加载 knowledge-access skill 并遵循指引`
- 描述目标（「检索」「获取」「调研」），避免暗示具体手段（避免「搜索」会把子 Agent 锚定到 WebSearch）

**分治判断标准：**

| 适合分治 | 不适合分治 |
|----------|-----------|
| 目标相互独立，结果互不依赖 | 目标有依赖关系，下一个需要上一个的结果 |
| 每个子任务量足够大（多页抓取、多平台检索） | 简单单页查询，分治开销大于收益 |
| 需要 CDP 浏览器或长时间运行的任务 | 几次 curl 就能完成的轻量查询 |

## 站点经验

操作中积累的特定网站经验，按域名存储在 `references/site-patterns/` 下。

确定目标网站后，如果前置检查输出的 site-patterns 列表中有匹配的站点，必须读取对应文件获取先验知识（平台特征、有效模式、已知陷阱）。

CDP 操作成功完成后，如果发现了有必要记录经验的新站点或新模式（URL 结构、学术平台特征、DOM 选择器），主动写入对应的站点经验文件。只写经过验证的事实，不写未确认的猜测。

文件格式：
```markdown
---
domain: example.com
aliases: [示例, Example]
updated: YYYY-MM-DD
---
## 平台特征
架构、登录需求、内容加载方式等事实

## 有效模式
已验证的 URL 模式、DOM 选择器、操作策略

## 已知陷阱
什么会失败以及为什么
```

## 信息核实

学术信息核实的目标是**原始论文**，而非二手引用。

| 信息类型 | 一手来源 |
|----------|---------|
| 论文内容 | 原始论文 PDF/HTML |
| 期刊影响因子 | JCR / 官方期刊网站 |
| 学者信息 | Google Scholar 个人主页 / ORCID |
| 引用数据 | Web of Science / Scopus |

## 与 deep-research 集成

当 deep-research skill 执行 Phase 2（文献检索）和来源验证时，本 skill 提供 CDP 浏览器能力：

| deep-research Agent | 本 skill 提供的能力 |
|---------------------|-------------------|
| bibliography_agent | 通过 CDP 访问 Google Scholar / PubMed / arXiv / CNKI 执行文献检索 |
| source_verification_agent | 通过 CDP 访问 doi.org / Google / Semantic Scholar 验证来源 |
| monitoring_agent | 通过 CDP 操作 Google Scholar Alerts 设置文献监控 |

deep-research 的子 Agent 在 prompt 中写"必须加载 knowledge-access skill 并遵循指引"即可获取 CDP 能力。详见 `deep-research/references/cdp_literature_access.md`。

## References 索引

| 文件 | 何时加载 |
|------|---------|
| `references/cdp-api.md` | 需要 CDP API 详细参考、JS 提取模式、错误处理时 |
| `references/site-patterns/{domain}.md` | 确定目标网站后，读取对应站点经验 |
