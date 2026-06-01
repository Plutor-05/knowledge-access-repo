# knowledge-access

> 学术和知识检索专用 Claude Code Skill — 通过 CDP 浏览器直连学术平台

基于 [web-access](https://github.com/eze-is/web-access) by 一泽Eze (MIT) 改造，专注学术检索场景。

---

## 简介

| 能力 | 说明 |
|------|------|
| 学术平台搜索 | Google Scholar, PubMed, arXiv, CNKI, 百度学术, Semantic Scholar |
| CDP 浏览器直连 | 携带登录态，可访问需认证的学术资源 |
| 论文元数据提取 | 标题、作者、DOI、摘要、引用格式（APA/IEEE/Chicago/GB） |
| 多平台并行检索 | 子 Agent 分治策略，tab 级隔离 |
| 站点经验积累 | 按域名存储 DOM 选择器和操作模式 |

## 安装

```bash
# 方式一：直接 clone
git clone https://github.com/Plutor-05/knowledge-access ~/.claude/skills/knowledge-access

# 方式二：让 Claude Code Agent 帮你安装
# 对 Agent 说：帮我安装这个 skill：https://github.com/Plutor-05/knowledge-access
```

## 前置配置

### 1. Node.js 22+

```bash
node --version  # 需要 v22.0.0 或更高（使用原生 WebSocket）
```

### 2. 浏览器远程调试

以 `--remote-debugging-port=9222` 参数启动你的 Chromium 系浏览器：

```
# Windows
"C:\Program Files\Google\Chrome\Application\chrome.exe" --remote-debugging-port=9222
"C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe" --remote-debugging-port=9222

# macOS
/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --remote-debugging-port=9222

# Linux
google-chrome --remote-debugging-port=9222
```

或在浏览器地址栏打开 `chrome://inspect/#remote-debugging`，勾选 "Allow remote debugging"。

### 3. config.env（可选）

首次运行 `check-deps.mjs` 时自动从模板创建。可配置项：

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| `WEB_ACCESS_BROWSER` | (空) | 浏览器偏好：chrome / edge / open-browser |
| `CDP_DEBUG_PORT` | 9222 | 浏览器调试端口 |
| `CDP_PROXY_PORT` | 3457 | CDP Proxy 端口（与 web-access 的 3456 区分） |
| `SEARCH_LANG` | auto | 搜索语言：auto / en / zh |
| `CITE_FORMAT` | apa | 引用格式：apa / ieee / chicago / gb |

## 使用示例

在 Claude Code 中直接用自然语言：

- "帮我找关于 TIPA 助磨剂的最新论文"
- "在 Google Scholar 搜索 cement hydration kinetics，提取前 5 篇的引用信息"
- "查找某学者在 PubMed 上的发表记录"
- "对比知网和 Google Scholar 上关于某个主题的搜索结果"

## 支持的学术平台

| 平台 | 网址 | 说明 |
|------|------|------|
| Google Scholar | scholar.google.com | 综合学术搜索（首选） |
| Google 搜索 | google.com.hk | 综合信息搜索 |
| PubMed | pubmed.ncbi.nlm.nih.gov | 生物医学文献 |
| arXiv | arxiv.org | 预印本（物理、数学、CS 等） |
| Semantic Scholar | semanticscholar.org | AI 驱动学术搜索 |
| 百度学术 | xueshu.baidu.com | 中文论文、国内灰色文献 |
| 知网 CNKI | cnki.net | 中文核心期刊、学位论文 |
| 维基百科 | zh.wikipedia.org | 知识百科 |

## 技术架构

```
Claude Code Agent
    │
    ├── SKILL.md          检索决策框架 + 学术平台提取模式
    ├── scripts/
    │   ├── check-deps.mjs        环境检查 + Proxy 启动
    │   ├── cdp-proxy.mjs         HTTP → CDP WebSocket 代理 (port 3457)
    │   ├── browser-discovery.mjs 跨平台浏览器发现
    │   ├── find-url.mjs          浏览器书签/历史搜索
    │   └── match-site.mjs        站点模式匹配
    └── references/
        ├── cdp-api.md            CDP API 详细参考
        └── site-patterns/        按域名积累的学术平台经验
```

工作流程：Agent → curl 调用 CDP Proxy HTTP API → 代理转换为 Chrome DevTools Protocol WebSocket 命令 → 浏览器执行操作

## 与 web-access 的区别

| | knowledge-access | web-access |
|---|---|---|
| 定位 | 学术检索专用 | 通用网页访问 |
| 浏览器 | 任意 Chromium 系 | Chrome / Edge |
| 默认端口 | 3457 | 3456 |
| 站点模式 | 学术平台 DOM 提取 | 通用网页 |
| 可并行 | 两个 skill 同时使用 |

## 致谢 / Credits

本项目基于 [web-access](https://github.com/eze-is/web-access) by [一泽Eze](https://github.com/eze-is)（MIT License）改造。

web-access 提供了 CDP 浏览器自动化的核心架构（CDP Proxy、浏览器发现、站点经验积累机制）。knowledge-access 在此基础上专注学术检索场景，增加了：

- 学术平台专用 DOM 提取模式（Google Scholar、PubMed、arXiv、CNKI 等）
- 国内学术平台适配（百度学术、知网、万方）
- 学术检索策略和信息质量优先级体系

## License

MIT — 详见 [LICENSE](LICENSE)

---

## English

### What is this?

A Claude Code skill for academic and knowledge retrieval via CDP (Chrome DevTools Protocol). Connects to your local Chromium-based browser to search Google Scholar, PubMed, arXiv, CNKI, Baidu Scholar, Wikipedia, and more.

### Key Features

- Academic search across 8+ platforms with priority routing
- CDP browser automation (leverages your existing login sessions)
- Paper metadata extraction (title, author, DOI, abstract, citations)
- Multi-platform parallel retrieval via sub-agent strategy
- Site experience accumulation (DOM selectors, patterns per domain)

### Installation

```bash
git clone https://github.com/Plutor-05/knowledge-access ~/.claude/skills/knowledge-access
```

### Prerequisites

- Node.js 22+
- Any Chromium-based browser with remote debugging enabled (`--remote-debugging-port=9222`)

### Credits

Based on [web-access](https://github.com/eze-is/web-access) by 一泽Eze (MIT License).
