---
domain: zh.wikipedia.org
aliases: [维基百科中文, 中文维基, Wikipedia 中文]
updated: 2026-05-31
---
## 平台特征
- 中文维基百科是最权威的中文开放知识库之一
- 境内需要代理/VPN 找能访问
- Open Browser 可直接访问（用户已配置代理）
- 页面结构清晰，正文内容在 #mw-content-text 中

## 有效模式
- 词条 URL：`https://zh.wikipedia.org/wiki/词条名`
- 正文内容选择器：`#mw-content-text .mw-parser-output`
- 目录选择器：`#toc`
- 可用 Jina（r.jina.ai）提取正文，大幅节省 token

## 已知陷阱
- [2026-05-31] 境内环境 WebFetch 不可用，必须通过 CDP 或 Jina 访问
- [2026-05-31] 部分词条可能被保护或存在编辑争议，内容需交叉验证
