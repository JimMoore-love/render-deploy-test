# render-deploy-test

用来验证 **GitHub 仓库 → Render 静态站点 → 公网可访问** 这条链路的最小测试页。

页面本身零依赖：单个 `index.html`，内联 CSS/JS，不加载任何外部资源。

## 目录

```
render-deploy-test/
├── public/
│   └── index.html      # 测试页面（唯一发布内容）
├── render.yaml         # Render Blueprint 配置
└── README.md
```

## 部署方式 A：Blueprint（推荐，自动读 render.yaml）

1. 打开 <https://dashboard.render.com/blueprint/new>
2. 选择 **Public Git repository**，填入：
   `https://github.com/JimMoore-love/render-deploy-test`
3. Render 会自动读到 `render.yaml`，点 **Apply / Deploy** 即可。
4. 首次部署约 30–60 秒，完成后地址形如：
   `https://render-deploy-test-xxxx.onrender.com`

一键入口：

```
https://render.com/deploy?repo=https://github.com/JimMoore-love/render-deploy-test
```

## 部署方式 B：手动建 Static Site

1. <https://dashboard.render.com/> → **New +** → **Static Site**
2. 连接本仓库，分支 `main`
3. 配置：
   - **Build Command**：留空
   - **Publish Directory**：`public`
4. **Create Static Site**

## 验证清单

- [ ] 公网 URL 能打开页面，标题显示 `Render 部署测试`
- [ ] `JavaScript` 一栏显示 `已启用 ✓`，`页面停留` 每秒 +1
- [ ] 随便访问一个不存在的路径（如 `/abc`），仍返回本页（rewrite 规则生效）
- [ ] 在 GitHub 改一行再 push，Render 自动重新发布

## 说明

- 静态站点在 Render 免费额度内，不需要信用卡（以 Render 当期政策为准）。
- `render.yaml` 里只写了 `staticPublishPath: ./public`，因此 `README.md` 和 `render.yaml` 不会被打包发布。
