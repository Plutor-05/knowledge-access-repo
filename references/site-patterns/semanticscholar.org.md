---
domain: semanticscholar.org
aliases: [Semantic Scholar, S2, 语义学者]
updated: 2026-05-31
---
## 平台特征
- AI 驱动的学术搜索引擎，由 Allen Institute for AI 运营
- 覆盖 2 亿+ 论文，提供引用图谱、影响力评分、相关论文推荐
- 搜索结果使用客户端渲染（React），需等待页面加载完成
- 免费使用，无需登录；提供 REST API（api.semanticscholar.org）

## 有效模式
- 搜索 URL：`https://www.semanticscholar.org/search?q={keyword}`
- 结果容器：`[data-test-id="result"]`
- 标题：`h3 a`
- 作者：`.author-list`
- 摘要：`.cl-paper-abstract`
- 年份：`.pub-date`
- 期刊/会议：`.venue-metadata`
- DOI 链接：`[data-test-id="paper-link-DOI"]`

```javascript
// Semantic Scholar 论文列表提取
(() => {
  const results = document.querySelectorAll("[data-test-id=\"result\"]");
  return JSON.stringify([...results].slice(0, 5).map(el => ({
    title: el.querySelector("h3 a")?.textContent?.trim() || "",
    link: el.querySelector("h3 a")?.href || "",
    authors: el.querySelector(".author-list")?.textContent?.trim() || "",
    snippet: el.querySelector(".cl-paper-abstract")?.textContent?.trim()?.slice(0, 300) || ""
  })));
})()
```

- API 替代（优先）：`GET https://api.semanticscholar.org/graph/v1/paper/search?query={keyword}&fields=title,authors,year,externalIds,venue,publicationDate,citationCount&limit=5`
- DOI 查询 API：`GET https://api.semanticscholar.org/graph/v1/paper/DOI:{doi}?fields=title,authors,year,externalIds,venue`

## 已知陷阱
- (2026-05-31) 搜索结果是客户端渲染，`/new` 打开后需等待约 2-3 秒才能 /eval 提取到内容
- (2026-05-31) DOM 选择器使用 `data-test-id` 属性，可能随前端更新而变化
- API 有速率限制：100 请求/5 分钟（无 API key）；1 请求/秒（推荐速率）
- API 在境内通常可直连（不被 GFW 封锁），优先用 API 而非 CDP 浏览器操作
