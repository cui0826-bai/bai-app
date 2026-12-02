# 研隙 · 公开演示原型（GitHub Pages）

这个目录是**静态演示包**，用于把交互原型放到 GitHub Pages 上给其他人打开。

## 这是什么

- `index.html`：由 `prototype.html` 复制而来，单文件、无外部依赖。
- `.nojekyll`：告诉 GitHub Pages 不要用 Jekyll 处理。
- 只演示交互流程：建课题、文献卡、缺口、复核、选题、评估、报告。
- **不是真实 MVP**：不解析真实 PDF、不调用后端、不执行真实证据抽取。
- 数据只存在每个访客自己的浏览器 `localStorage`；不同人之间不共享、不协作。
- 请勿填入未发表论文、个人材料或敏感信息；演示数据均为合成/占位内容。

## 部署到 GitHub Pages

1. 新建一个**独立仓库**，例如 `yanxi-demo`。不要直接公开整个 `paper/` 目录（里面有访谈记录、PRD、测试报告等）。
2. 把本目录的 `index.html` 和 `.nojekyll` 放到仓库根目录。
3. 提交并推送到 `main`：
   ```bash
   git add index.html .nojekyll README.md
   git commit -m "Add public demo prototype"
   git push origin main
   ```
4. GitHub 仓库 → **Settings → Pages**。
5. **Build and deployment → Source** 选 **Deploy from a branch**。
6. Branch 选 `main`，目录选 `/ (root)`，点 **Save**。
7. 等 1–2 分钟，访问：
   ```text
   https://<你的用户名>.github.io/<仓库名>/
   ```

> 如果仓库名是 `<用户名>.github.io`，地址就是 `https://<用户名>.github.io/`。

## 更新页面

修改本目录的 `index.html`，复制到仓库根目录，提交推送即可。GitHub Pages 通常 1 分钟内更新；如未更新，等缓存或强制刷新。

## 访问控制说明

GitHub Pages 默认是公开站点：知道链接的人都能打开，没有登录/密码/权限控制。若需要限制访问，不要用 GitHub Pages，改用带 SSO 的私有部署或 Tailscale / Cloudflare Access 等受控访问。

## 与真实 MVP 的区别

| 项 | 本演示包 | 真实 MVP |
| --- | --- | --- |
| 运行方式 | 纯静态 HTML | Python + SQLite 本地服务 |
| 数据 | 浏览器 localStorage | 本机 SQLite / 上传目录 |
| PDF | 只登记文件名，不解析 | 真实解析页文本/证据 |
| 多人 | 各自独立，不共享 | 单用户，无账号 |
| 适合 | 公网展示/答辩演示 | 本机真实使用 |

真实 MVP 的启动方式见项目本地的 `mvp/README.md`（不随本演示包发布）；公网多用户使用需要先做账号、权限、HTTPS、加密和备份等改造，当前版本不具备。
