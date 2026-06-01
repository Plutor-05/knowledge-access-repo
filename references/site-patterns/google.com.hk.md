---
domain: google.com.hk
aliases: [Google, 谷歌, Google 搜索]
updated: 2026-05-31
---
## 平台特征
- Google 搜索是全球最广泛使用的搜索引擎
- 境内需要代理/VPN 才能访问
- Open Browser 可直接访问（用户已配置代理）

## 有效模式
- 搜索 URL：`https://www.google.com.hk/search?q=关键词`
- 搜索结果选择器：`#search .g`
- 标题链接选择器：`.g a[href]`
- 摘要文本：`.VwiC3b`

## 已知陷阱
- [2026-05-31] 境内环境不可用 WebSearch/WebFetch，必须通过 CDP 浏览器访问
