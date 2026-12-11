# 我的摄影网站

纯静态站点，不需要安装任何东西，双击 `index.html` 就能在浏览器里预览。

## 文件说明

| 文件 | 作用 | 要改吗 |
|---|---|---|
| `index.html` | 页面结构 | 改名字、邮箱 |
| `style.css` | 配色、排版 | 基本不用动 |
| `photos.js` | 作品清单 | 每加一张照片改这里 |
| `images/` | 放照片 | 放你自己的 JPG |

## 已上线

GitHub 仓库 `rachel9163/my-photos` + Cloudflare Pages 自动部署，线上地址：
https://my-photos-co5.pages.dev

## 加照片（一键）

交给 AI 时说一句「把这几张照片发布到我的摄影站，分类：街拍」即可，或自己跑：

```bash
bash "$HOME/Library/Application Support/Doubao/Default/.doubao/agent_mode/workspace/.user_skills/photo-publish/scripts/publish-photos.sh" \
  照片1.jpg 照片2.HEIC --series 街拍 --place "北京 · 望京"
```

脚本会自动：压缩到长边 2000px、去掉 GPS 等元数据、重命名、写入 `photos.js`、提交推送，Cloudflare 约 30 秒后自动更新。

手动方式：把照片放进 `images/`，在 `photos.js` 加一行，然后 commit + push。
