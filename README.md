# 回收价 · 东莞旧手机上门回收

> 线上地址：**https://12hellop.github.io/**

东莞本地上门回收旧手机 / iPad 的服务展示站（静态站，Astro 7 + Tailwind CSS 4 构建；**本仓库只存放构建产物 `dist/`**，源码在站长本机）。

## 页面结构（14 页）

| 路径 | 内容 |
|---|---|
| `/` | 首页：Hero + 在线估价器 + 今日回收价（29 款）+ 四路对比 + 四步流程 + 12 项验机扣减 + 数据清除 + 32 镇街 + FAQ + JSON-LD（WebSite / LocalBusiness / FAQPage） |
| `/huishou/` | 各品牌回收入口（8 品牌卡片） |
| `/huishou/iphone/` `/huawei/` `/xiaomi/` `/honor/` `/oppo/` `/vivo/` `/oneplus/` `/ipad/` | 品牌页：该品牌价格表 + 预选品牌的估价器 + 验机注意点 + 建议 |
| `/guize/` | 验机扣减与估价规则：算法、成色系数、电池系数、12 项扣减表、数据清除 3 步、数据来源 |
| `/zhinan/` | 旧手机回收指南（长文：何时卖 / 四渠道 / 卖前 6 件事 / 读懂最高价 / 5 种压价套路） |
| `/guanyu/` | 关于本站、价格来源、更新方式、联系方式 |
| `/404.html` | 中文 404 |

`sitemap-index.xml` / `robots.txt` 已指向本域名；`public/.nojekyll` 保证 `_astro/` 目录不被 Jekyll 忽略。

## 数据口径（2026-12-31）

- 29 款机型的「最高参考回收价」来自公开平台：九机回收（9ji.com/huiShou）、乐回收（lehuiso.com），逐行标注来源。
- 到手价 ≈ 参考价 × 成色系数 × 电池系数 × Π(1 − 验机扣减项)；估价器显示区间：上限 = B×C×D（向下取整到 10），下限 = 上限 × 0.92。
- 价格会随行情变动，更新价格需改 `src/data/quote.ts` 后重新构建发布。

## 更新发布（站长本机）

```powershell
$env:PATH = "<node24 目录>;$env:PATH"
cd site\bases\astrowind
npm run build          # = tailwindcss CLI → public/site.css + astro build → dist/
pwsh -File ..\..\tools\gh_publish.ps1 -Dist .\dist -Message "deploy: ..."
```

`gh_publish.ps1` 用本机 Windows 凭据管理器里的 GitHub token、走 `api.github.com` 的 git data API 直接提交 dist（适用于本机 hosts 屏蔽 github.com、无法 `git push` 的环境）。

## 待办

- [ ] 填真实电话 / 微信（`src/data/site.ts` 的 `SITE.contact`，填完全站自动出现「打电话」按钮与页码信息）
- [ ] 绑定正式域名（仓库 Settings → Pages → Custom domain，并在 `src/config.yaml` 的 `site` 与页面 canonical 同步改）
- [ ] 价格定期更新
- [ ] 预约表单后端（Formspree / Web3Forms）