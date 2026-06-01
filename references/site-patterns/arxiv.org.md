---
domain: arxiv.org
aliases: [arXiv, arxiv, 预印本]
updated: 2026-05-31
---
## 平台特征
- 开放获取预印本平台，覆盖物理、数学、计算机科学、定量生物学、定量金融、统计学、电气工程与系统科学、经济学
- 搜索结果服务端渲染，DOM 中直接可读
- 免费访问，无登录要求，无反爬机制
- 支持按时间、相关度排序

## 有效模式
- 搜索 URL：`https://arxiv.org/search/?query={keyword}&searchtype=all`
- 结果容器：`li.arxiv-result`
- 标题文本：`.title`
- 论文链接：`p.list-title a`
- 作者：`.authors`
- 摘要：`.abstract`（展开后可见完整摘要，默认截断显示）
- PDF 下载链接：结果页每条都有 "pdf" 链接，格式为 `https://arxiv.org/pdf/{arxiv_id}`

```javascript
// arXiv 论文列表提取
(() => {
  const results = document.querySelectorAll("li.arxiv-result");
  return JSON.stringify([...results].slice(0, 5).map(el => ({
    title: el.querySelector(".title")?.textContent?.trim() || "",
    link: el.querySelector("p.list-title a")?.href || "",
    authors: el.querySelector(".authors")?.textContent?.trim() || "",
    abstract: el.querySelector(".abstract")?.textContent?.trim()?.slice(0, 300) || ""
  })));
})()
```

- 翻页：URL 参数 `start=N`，每页 50 条（可设置），翻页通过 `/navigate` 导航到下一页 URL
- PDF 直接下载：`https://arxiv.org/pdf/{id}` 可直接通过 curl 下载

## 已知陷阱
- (2026-05-31) `.abstract` 默认截断显示，需要点击 "▽ More" 展开才能获取完整摘要；或直接从搜索结果页提取前 300 字符作为摘要概要
- 论文 ID 格式：新格式 `2301.12345`，旧格式 `hep-ph/0001001`，构造 PDF 链接时需保留完整 ID
