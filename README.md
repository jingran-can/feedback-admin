# 反馈与客服请求 - GitHub Pages 管理页

此页面通过浏览器直接调用你的后端管理员接口：
- `/api/admin/feedbacks`
- `/api/admin/support-requests`

使用方法：
1. 打开页面后在顶部输入你的后端基础地址（例如 `https://your-domain.com` 或 `http://IP:端口`），点击“保存”。
2. 页面会自动拉取数据并显示，支持搜索与每60秒自动刷新。

注意：
- 如果本页面通过 HTTPS 打开，而你的后端是 HTTP，将被浏览器拦截（混合内容）。
  - 你可以直接访问后端同源的管理页：`/admin/feedback-dashboard`（同源，无混合内容）。
  - 或者为后端配置 HTTPS / 反向代理到 HTTPS 域名。 