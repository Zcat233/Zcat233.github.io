# Twikoo 评论部署

博客继续由 GitHub Pages 构建和发布。Netlify 只部署 Twikoo 云函数，MongoDB Atlas 保存评论。

1. 按 [Twikoo 的 MongoDB Atlas 指南](https://twikoo.js.org/mongodb-atlas.html) 创建集群和专用数据库用户，配置 Atlas 网络访问，再取得连接字符串。若按指南允许 `0.0.0.0/0`，请使用强密码并限制数据库用户的权限。若手动填入连接字符串的密码，记得对特殊字符做 URL 编码。
2. Fork [官方 twikoo-netlify 仓库](https://github.com/twikoojs/twikoo-netlify)。在 Netlify 选择 **Add new site** → **Import an existing project** → **Deploy with GitHub**，导入这个 fork 并保留模板的构建设置。
3. 在 Netlify 的环境变量中添加 `MONGODB_URI`，填入 Atlas 连接字符串并部署。若在首次部署后才加变量，保存后重新部署。连接字符串含有数据库密码，只保存在 Netlify 环境变量中。
4. 打开 Netlify 站点链接，确认出现“Twikoo 云函数运行正常”。评论组件使用带函数路径的完整地址，例如 `https://你的站点.netlify.app/.netlify/functions/twikoo`。相关界面见 [Twikoo 的 Netlify 部署指南](https://twikoo.js.org/backend.html#netlify-部署)。
5. 在本博客的 `_config.yml` 中把 `twikoo.env_id` 从空字符串改成上一步的完整地址。前端脚本已随仓库放在 `assets/twikoo/twikoo.min.js`（当前为 2.0.22，不再依赖外部 CDN）；以后升级 Twikoo 时，请替换这个文件并以部署的后端版本为准。推送到 `master` 后，现有 GitHub Actions 会重新发布博客。
6. 发布完成后，打开[示例文章](https://zcat233.github.io/2026/11/26/journal19/)和 [About](https://zcat233.github.io/about/)，确认两页底部都能加载评论。点击评论框里的管理图标，按提示初始化管理员密码，再发送一条测试评论并刷新，确认能保存且不会出现在另一页。

评论按博客生成的页面路径区分。About 的两个语言版本共享留言。若某篇文章需要隐藏评论，在它的 YAML 前置配置中添加 `comments: false`。全站停用时清空 `twikoo.env_id` 即可。以后升级 Twikoo 时，请同时核对云函数和博客前端版本。
