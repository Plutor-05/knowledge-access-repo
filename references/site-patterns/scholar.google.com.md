---
domain: scholar.google.com
aliases: [Google Scholar, 谷歌学术, Google 学术搜索]
updated: 2026-05-31
---
## 平台特征
- Google Scholar 是最全面的英文学术搜索引擎
- 境内需要代理/VPN 才能访问
- Open Browser 可直接访问（用户已配置代理）

## 有效模式
- 搜索 URL：`https://scholar.google.com/scholar?q=关键词&hl=zh-CN`
- 论文列表选择器：`.gs_r.gs_or.gs_scl`
- 标题链接选择器：`.gs_rt a`
- 作者/期刊信息：`.gs_a`
- 摘要文本：`.gs_rs`
- 点击论文标题可跳转到论文详情页

## 已知陷阱
- [2026-05-31] 批量快速打开多个 Scholar 页面可能触发验证码
- [2026-05-31] 部分论文链接会重定向多次，需等待最终页面加载
