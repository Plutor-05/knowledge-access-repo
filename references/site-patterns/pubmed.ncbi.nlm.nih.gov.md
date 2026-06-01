---
domain: pubmed.ncbi.nlm.nih.gov
aliases: [PubMed, pubmed, PM]
updated: 2026-05-31
---
## 平台特征
- 美国国家医学图书馆生物医学文献数据库，免费访问
- 搜索结果使用客户端渲染，但 docsum 区域在 DOM 中直接可读
- 支持 MeSH 主题词搜索和高级筛选
- 每页默认显示 10 条结果，支持 10/20/50/100/200 条每页设置

## 有效模式
- 搜索 URL：`https://pubmed.ncbi.nlm.nih.gov/?term={keyword}`
- 结果容器：`.docsum-content`
- 标题：`.docsum-title`（文本内容 + `data-article-ids` 属性含 DOI/PMID）
- 作者：`.docsum-authors`
- 期刊引用：`.docsum-journal-citation`
- 论文链接构造：`https://pubmed.ncbi.nlm.nih.gov` + `data-article-ids` 值
- 翻页：`.page-num` 按钮，或 URL 参数 `page=N`

```javascript
// PubMed 论文列表提取
(() => {
  const results = document.querySelectorAll(".docsum-content");
  return JSON.stringify([...results].slice(0, 5).map(el => ({
    title: el.querySelector(".docsum-title")?.textContent?.trim() || "",
    link: "https://pubmed.ncbi.nlm.nih.gov" + (el.closest("article")?.querySelector(".docsum-title")?.getAttribute("data-article-ids") || ""),
    authors: el.querySelector(".docsum-authors")?.textContent?.trim() || "",
    journal: el.querySelector(".docsum-journal-citation")?.textContent?.trim() || ""
  })));
})()
```

## 已知陷阱
- (2026-05-31) `data-article-ids` 值可能包含多个 ID（PMID 和 DOI），构造链接时取第一个即可
- 论文详情页需要单独加载才能获取完整摘要，搜索结果页只显示 snippet
