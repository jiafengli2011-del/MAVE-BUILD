# MAVE 网站更新包 — 2026-12-01（重新打包）

## 上传步骤
1. 解压 ZIP。GitHub 切换至 TEST 分支。
2. 在仓库根目录选择 Add file → Upload files，同时上传 src、scripts 两个文件夹及 vercel.json。
3. 不要上传 ZIP 或外层文件夹；不要删除原仓库其余文件。
4. 提交后等待 GitHub Actions 构建、DOM、浏览器检查全部通过。
5. 在 TEST 验收桌面和手机：首页、新 model、下拉/手机导航、询盘弹窗、图库和图纸。
6. 验收通过后 base: main ← compare: TEST，创建并合并 PR。

## 更新内容
- 新增 Hearth Two Bedroom：/models/hearth-two-bedroom，750 sq ft，起价 USD 130,550。
- 更新首页的新户型展示、图片、局部内容和排序；所有 11 页桌面和手机导航同步。
- 全站询盘及初步评估表单加入 Hearth Two Bedroom，沿用原表单接收地址。
- 用户已确认 Hearth Pod 保持 120 sq ft，修正导出首页的 167 sq ft。
- 新页面纳入原有静态构建、正式路由、canonical、Product JSON-LD、sitemap.xml 和 llms.txt。
- 保留原产品页验收过的灰墙、米色背景、平面图和完整显示方式；新页面使用 Two Bedroom floor-plan-v2。
- 保留许可服务仅在部分州提供、运费另报、税费不含和 Grove Pod panelized 交付范围等已确认说明。
- 保留正式文章链接、原生文章封面、首页 #plans 锚点和 Pod 价格动画初始化修复。
- 使用本地资源映射，采用新版导出中的图片和保存的图片槽内容，平面图不做生成式重绘。

## 保留原架构
main 和 TEST 提供的快照完全一致。以下原文件逐字节保持不变：
scripts/build-static.mjs、src/runtime.js、src/mobile.css、package.json、package-lock.json、.github/workflows/prerender.yml。
vercel.json 仅新增新页面 rewrite；没有采用 Claude 独立 HTML 或另一个预渲染方案。

## 已完成检查
- npm run build：11 页构建和静态审计通过。
- npm run test:dom：11 页交互、菜单、弹窗、模拟询盘成功/失败、Escape、首页 FAQ 通过。
- 所有页面桌面/手机导航有新 model；表单可选择并模拟提交新 model；新页面图库切换通过。
- 全部 6 个 model 的图纸 contain、运费/税费范围和首页起价一致性通过。
- Pod 价格动画及 reduced-motion 回归通过。
- 新 URL 存在于 sitemap.xml / llms.txt；11 页静态 HTML 已包含正文和图片链接。
- 本环境无法完成真实浏览器视觉验收；系统 Chromium 缺少实际可执行文件。上传 TEST 后仍需等待原 GitHub Actions 浏览器检查并人工验收。

未提交 GitHub、未修改正式站点。

## 文件清单
- scripts/audit-static.mjs
- scripts/site-metadata.mjs
- scripts/test-dom.mjs
- scripts/test-regressions.mjs
- src/assets/0a8675ec2123c53f52b8-960.webp
- src/assets/0a8675ec2123c53f52b8.webp
- src/assets/0c2b65cec0d502d46cab.webp
- src/assets/15920c922a44216635ca-960.webp
- src/assets/15920c922a44216635ca.webp
- src/assets/16f6b910a01aec530fc8-960.webp
- src/assets/16f6b910a01aec530fc8.webp
- src/assets/19c87ffa88050158bff3-960.webp
- src/assets/19c87ffa88050158bff3.webp
- src/assets/2172784d969a42b1c4bc-960.webp
- src/assets/2172784d969a42b1c4bc.webp
- src/assets/2384a655a55c1c3c0e5d-960.webp
- src/assets/2384a655a55c1c3c0e5d.webp
- src/assets/279365b14d4a6e54904e-960.webp
- src/assets/279365b14d4a6e54904e.webp
- src/assets/2e5a92014f3934e7e240-960.webp
- src/assets/2e5a92014f3934e7e240.webp
- src/assets/35a9a3a04164c5e23ff9-960.webp
- src/assets/35a9a3a04164c5e23ff9.webp
- src/assets/374fd335ae632cc10762-960.webp
- src/assets/374fd335ae632cc10762.webp
- src/assets/3c22534767a792edf398.webp
- src/assets/42a7261d7273f2fdb726-960.webp
- src/assets/42a7261d7273f2fdb726.webp
- src/assets/467cd0abe191ad8aca36-960.webp
- src/assets/467cd0abe191ad8aca36.webp
- src/assets/4752395d1ac53b039ac7-960.webp
- src/assets/4752395d1ac53b039ac7.webp
- src/assets/4e731bf24695e7da4f1a-960.webp
- src/assets/4e731bf24695e7da4f1a.webp
- src/assets/5435714bdb7fc747ad6b-960.webp
- src/assets/5435714bdb7fc747ad6b.webp
- src/assets/5673914408cc1556a032-960.webp
- src/assets/5673914408cc1556a032.webp
- src/assets/5faafbc2ca8efb8325d6.webp
- src/assets/6c47626dc588145a7307-960.webp
- src/assets/6c47626dc588145a7307.webp
- src/assets/70920c3ca51b74611cd7-960.webp
- src/assets/70920c3ca51b74611cd7.webp
- src/assets/7f427f40918c9eb9f090-960.webp
- src/assets/7f427f40918c9eb9f090.webp
- src/assets/879772723071afe32817-960.webp
- src/assets/879772723071afe32817.webp
- src/assets/942210f976f0da396c97-960.webp
- src/assets/942210f976f0da396c97.webp
- src/assets/947f9a5ea433bb8fa731-960.webp
- src/assets/947f9a5ea433bb8fa731.webp
- src/assets/9693ab9596eafc969cdb-960.webp
- src/assets/9693ab9596eafc969cdb.webp
- src/assets/a2e0753ab046d767e732-960.webp
- src/assets/a2e0753ab046d767e732.webp
- src/assets/a38f4a8ed6a81ee8c2fb-960.webp
- src/assets/a38f4a8ed6a81ee8c2fb.webp
- src/assets/a55b67bf2591a0875cab.webp
- src/assets/ab5361e5763ad95d188e-960.webp
- src/assets/ab5361e5763ad95d188e.webp
- src/assets/aee18714780a54176fa4-960.webp
- src/assets/aee18714780a54176fa4.webp
- src/assets/b74783dfdef9324cdb6a-960.webp
- src/assets/b74783dfdef9324cdb6a.webp
- src/assets/c2d62271707125229579-960.webp
- src/assets/c2d62271707125229579.webp
- src/assets/c65ec007036055307a8c-960.webp
- src/assets/c65ec007036055307a8c.webp
- src/assets/c8ff619f3d5ff7931052-960.webp
- src/assets/c8ff619f3d5ff7931052.webp
- src/assets/cb340a79f2f40d64430a.webp
- src/assets/cf0e6a890bdb0d45f7a6-960.webp
- src/assets/cf0e6a890bdb0d45f7a6.webp
- src/assets/d3c2f04e0fc78b836b54-960.webp
- src/assets/d3c2f04e0fc78b836b54.webp
- src/assets/ed89db2387fc77a04fb8-960.webp
- src/assets/ed89db2387fc77a04fb8.webp
- src/assets/f5ad851d5bd198419143-960.webp
- src/assets/f5ad851d5bd198419143.webp
- src/assets/f93661ec77cdd57272f8-960.webp
- src/assets/f93661ec77cdd57272f8.webp
- src/assets/fb214a8f48bee61adfed-960.webp
- src/assets/fb214a8f48bee61adfed.webp
- src/assets/fb41afb962c7246804fb-960.webp
- src/assets/fb41afb962c7246804fb.webp
- src/assets/fb793feb0465711e4589-960.webp
- src/assets/fb793feb0465711e4589.webp
- src/assets/ff7467977d8e20f327f9-960.webp
- src/assets/ff7467977d8e20f327f9.webp
- src/assets.json
- src/pages/about.dc.html
- src/pages/grove-pod.dc.html
- src/pages/grove-studio.dc.html
- src/pages/hearth-one-bedroom.dc.html
- src/pages/hearth-pod.dc.html
- src/pages/hearth-studio.dc.html
- src/pages/hearth-two-bedroom.dc.html
- src/pages/home.dc.html
- src/pages/modular-adu-cost.dc.html
- src/pages/modular-vs-traditional.dc.html
- src/pages/resources.dc.html
- src/routes.json
- src/site-info.json
- vercel.json
