---
domain: cnki.net
aliases: [知网, CNKI, 中国知网]
updated: 2026-05-31
---
## 平台特征
- 中国知网（CNKI），中文核心学术论文数据库
- 页面编码：UTF-8（document.characterSet 返回 "UTF-8"）
- 使用 jQuery 前端框架
- 搜索结果页 URL: kns.cnki.net/kns8s/defaultresult/index?crossids=...&korder=SU&kw=...

## 有效模式
- 首页搜索框: `#txt_SearchText`
- 结果页搜索框: `#txt_search`（class=search-input）
- 搜索按钮: `input.search-btn`
- 结果表格: `.result-table-list tbody tr`
- 论文标题/链接: `td.name a`
- 论文作者: `td.author`
- 来源期刊: `td.source`
- 发表日期: `td.date`

## 搜索 URL 构造
- 直接导航到搜索结果页需要正确编码关键词
- crossids 参数为固定的数据库 ID 列表
- korder=SU 表示按主题检索
- kw 参数为 URL 编码的关键词（UTF-8）

## 已知陷阱
- **CDP eval 中文编码损坏**: 通过 CDP eval API 传输中文字符串时，中文字符可能被错误编码。解决方法：使用 Python 生成正确的 UTF-8 percent-encoding，然后通过 double-encode 方式传给 navigate API
- **Double-encode 导航**: 将整个 URL 进行 percent-encode 后传给 navigate API，CDP 会解码一次，浏览器再解码一次，确保中文字符正确
- **搜索框 id 变化**: 首页搜索框 id 为 `txt_SearchText`，结果页为 `txt_search`
- **jQuery 事件触发**: 知网使用 jQuery，设置搜索值后需用 jQuery 的 `.val().trigger()` 方式
