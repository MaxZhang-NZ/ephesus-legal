# Ephesus Guide 法务页托管说明

本目录就是一个可直接部署的静态站点，共 4 个页面 + 1 个占位文件，无脚本、无外链字体、无 Cookie。

| 文件 | 用途 | 填到 App Store Connect 的位置 |
| --- | --- | --- |
| `index.html` | 站点首页，三个入口 | 可作 Support URL |
| `privacy.html` | 隐私政策（简体中文，9 节） | Privacy Policy URL |
| `privacy-en.html` | 隐私政策（英文全文，与中文同义） | 同上（供英文区用户） |
| `support.html` | 支持页：恢复购买、家人共享、退款、素材出处、联系方式 | Support URL |
| `.nojekyll` | 阻止 GitHub Pages 走 Jekyll 处理，避免下划线文件被忽略 | — |

## 方案 A：GitHub Pages（免费，推荐先用）

1. 注册/登录 GitHub，右上角 **+ → New repository**，仓库名随意（如 `ephesus-legal`），选 **Public**，勾选 Add a README。
   - 仓库必须是 Public，否则 Pages 地址无法公开访问，苹果审核打不开。
2. 进入仓库页 → **Add file → Upload files**，把本目录里 5 个文件全部拖进去 → Commit。
3. 仓库 **Settings → Pages**：
   - Source 选 **Deploy from a branch**
   - Branch 选 `main`，目录选 `/ (root)` → Save
4. 等 1–3 分钟，页面顶部会出现 `https://<用户名>.github.io/ephesus-legal/`。
5. 最终要填的两个地址：
   - Privacy Policy URL：`https://<用户名>.github.io/ephesus-legal/privacy.html`
   - Support URL：`https://<用户名>.github.io/ephesus-legal/support.html`
6. 提交审核前用手机 4G（不连 Wi-Fi）打开这两个地址，确认不需要登录就能看到。

## 方案 B：Cloudflare Pages（免费，可绑自有域名，国内访问比 GitHub 稳）

1. 登录 Cloudflare → Workers & Pages → Create → Pages → **Upload assets**。
2. 把本目录整体拖入，项目名 `ephesus-legal`，Deploy。
3. 得到 `https://ephesus-legal.pages.dev/...`；要绑自有域名就在 Custom domains 里加，Cloudflare 会自动配好 HTTPS。
4. 地址规则同方案 A。

## 方案 C：自有域名（约 60 元/年）

- 域名商买域名（`.com` 首年通常 60–80 元）→ 在 Cloudflare 添加站点 → 把域名 DNS 指过去 → 用方案 B 挂上。
- 只用香港/海外节点，**不需要 ICP 备案**；如果以后解析到大陆服务器，则必须备案。
- 好处是以后换托管商地址不变，且 `support@你的域名` 更像正式产品。

## 换地址前要同步的三处

1. App Store Connect 的 Privacy Policy URL 与 Support URL。
2. 应用内如果有指向网页版隐私政策的入口（目前 `CreditsView` 只有本地说明，未挂链接），加链接时用新地址。
3. 隐私政策正文若改日期，记得同时改 `privacy.html`、`privacy-en.html` 顶部与 `CreditsView` 内的生效日期，三处保持一致。

## 内容维护提醒

- 页面里只有两个外部跳转（`mailto:` 邮箱、`reportaproblem.apple.com`），都是用户主动点击才发生，不影响“无第三方请求”的表述。
- 若以后接入统计工具、崩溃收集或任何联网服务，必须先改隐私政策再发版，否则与实际行为不符。
