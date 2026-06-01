---
domain: xueshu.baidu.com
aliases: [百度学术, Baidu Scholar, Baidu Xueshu]
updated: 2026-05-31
---
## 平台特征
- 百度学术是国内可用的中文学术搜索平台，无需代理
- 搜索结果页返回约 10 条结果（共 164112 条相关结果 for "混凝土耐久性"）
- 页面可能有初始加载状态（SVG 图标），需等待实际内容渲染

## 有效模式
- 搜索 URL：`https://xueshu.baidu.com/s?wd=关键词`
- 论文列表选择器：`.result`（匹配约 10 个元素）
- 标题链接选择器：`h3 a`（注意：不是 `.t a`，旧版选择器已失效）
- 论文详情 URL：`https://xueshu.baidu.com/usercenter/paper/show?paperid=...&site=xueshu_se`
- 作者信息在 innerText 中，格式为 "作者名 - 《期刊名》 - 被引量：N - 年份"
- 摘要/描述文本直接在结果元素内
- 页面标题格式：`关键词 - 百度学术`

## 已知陷阱
- [2026-05-31] `.t a` 选择器不再有效，标题在 `h3 a` 中
- [2026-05-31] `.desc` 和 `.author_text a` 选择器返回空值，需通过 innerText 解析作者和期刊信息
- [2026-05-31] 页面初始可能显示加载动画，需等待搜索结果渲染完成
