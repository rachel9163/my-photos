# 我的摄影网站

纯静态站点，不需要安装任何东西，双击 `index.html` 就能在浏览器里预览。

## 文件说明

| 文件 | 作用 | 要改吗 |
|---|---|---|
| `index.html` | 页面结构 | 改名字、邮箱 |
| `style.css` | 配色、排版 | 基本不用动 |
| `photos.js` | 作品清单 | 每加一张照片改这里 |
| `images/` | 放照片 | 放你自己的 JPG |

## 三步上线

1. 把 `images/` 里的示例图删掉，换成你的照片，改 `photos.js` 里的清单
2. 用 GitHub Desktop 把这个文件夹发布成一个 GitHub 仓库
3. Cloudflare Pages 里 Import 这个仓库：分支 `main`，构建命令留空，输出目录填 `/`

详细步骤见聊天里发的操作手册。
