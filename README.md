# Junjie Pang · Carmin Lab

这是 [Junjie Pang](https://github.com/Carmin-Lab) 的个人主页，基于
[imsyy/home](https://github.com/imsyy/home) 修改，并通过 GitHub Pages 自动部署。

## 公开地址

合并部署分支后访问：<https://carmin-lab.github.io>

## 本地开发

需要 Node.js 20 与 pnpm 9：

```bash
Copy-Item site.config.env .env
pnpm install
pnpm dev
```

生产构建：

```bash
pnpm build
```

## 个性化配置

- 站点文案与公开配置：`site.config.env`
- 项目入口：`src/assets/siteLinks.json`
- 社交入口：`src/assets/socialLinks.json`
- 背景图：`public/images/background*.jpg`
- 头像：`public/images/icon/carmin-avatar.png`

天气和音乐默认关闭。天气 Key 等敏感配置不应提交到仓库；如后续启用，建议存放在
GitHub Actions Secrets 中并由工作流注入。

## 部署

`.github/workflows/pages.yml` 会在 `main` 分支更新后构建并部署 GitHub Pages。

## 许可与致谢

本项目保留原项目的 MIT License 与作者署名。感谢
[imsyy](https://github.com/imsyy) 提供开源主页模板。
