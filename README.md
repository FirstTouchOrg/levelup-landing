# levelup-landing

LevelUp Land 概念官网 / landing page —— 单页、零依赖、炫技向。

一个自包含的 `index.html`，无构建步骤。核心视觉：

- **WebGL 流体海洋着色器**（domain-warped fbm 噪声）作为全屏动态背景，随鼠标产生光晕；
- **Canvas 浮游粒子层**（生物荧光光点缓慢上浮）；
- **自定义光标**（青色光晕 + 光点，触屏自动禁用）；
- 大字号 Unbounded 动态排版、海洋渐变流动文字、进场揭示动画；
- 三大板块（Level / Quest / Arena）玻璃拟态卡片 + 鼠标聚光；
- 奖励概念双向跑马灯、数据带、结尾 CTA。

内容为概念宣传，不含具体规则数值，详情链接指向 docs 与 app。

## 本地预览

任意静态服务器即可，例如：

```bash
python3 -m http.server 4332
# 或
npx serve .
```

## 部署（Cloudflare Pages）

```bash
pnpm exec wrangler pages deploy . --project-name levelup-landing
```

建议绑定域名 `levelup.land`（或作为营销着陆页的独立子域）。
