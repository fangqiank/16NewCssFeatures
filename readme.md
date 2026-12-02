# 16 个全新 CSS 特性

来源：[16 brand new CSS features you need to know in 2026](https://youtu.be/mUdAoSwJ8Uw)（Kevin Powell 风格盘点）。

本仓库包含一个单文件 demo（`index.html`，无依赖），**覆盖全部 16 个特性**，可直接浏览器打开，或访问线上版：
**https://fangqiank.github.io/16NewCssFeatures/**

## 特性总览

| # | 特性 | 一句话用途 | 浏览器支持 |
|---|------|-----------|-----------|
| 1 | `margin-trim` | 去掉列表首尾元素的多余外边距 | Safari 完整，Chrome/Edge 部分，Firefox 无 |
| 2 | `symbols()` | 自定义列表编号/项目符号 | 除 Safari 外均支持 |
| 3 | `progress()` | 把值映射到 min–max 区间，返回 0–1 数值 | 较新，各浏览器陆续支持 |
| 4 | `light-dark()` | 按主题切换颜色，现支持图片/渐变 | 全浏览器 |
| 5 | `alpha()` | 从任意颜色派生指定透明度 | 较新 |
| 6 | `random()` | 在 CSS 中直接生成随机值 | Chrome/Edge，Firefox Beta |
| 7 | `text-overflow` 自定义字符串 | 溢出省略可用任意字符串，双值可首尾同时省略 | 除 Safari 外（双值仅 Firefox） |
| 8 | `scroll-snap-type: pair` | X/Y 两轴同时吸附到同一个元素 | 实验性 |
| 9 | `sibling-index()` / `sibling-count()` | 在 CSS 中获取元素索引与兄弟总数 | Chrome/Edge 138+ |
| 10 | gap 装饰线 `rule()` | 在 grid/flex 的 gap 里画网格线 | Chrome/Edge |
| 11 | `contrast-color()` | 自动选择黑/白以保证对比度 | 全浏览器 |
| 12 | `shape()` | 用 CSS 语法写可缩放的 SVG 形状 | 全浏览器 |
| 13 | `corner-shape` | 圆角形状：squircle/bevel/scoop/notch/super-ellipse | Chrome/Edge，Firefox/Safari Beta |
| 14 | Anchor Positioning | 纯 CSS 定位工具提示/下拉，自动翻转与避让 | 全浏览器（约一年） |
| 15 | 视频状态伪类 | `:paused` `:playing` `:seeking` `:buffering` `:muted` | 除 Edge 外（即将支持） |
| 16 | `text-decoration-inset` | 控制下划线的起止位置，可动画 | 除 Safari 外（Beta） |

## 重点特性速览

### margin-trim

```css
ul { margin-trim: block; }  /* block | block-start | block-end | inline */
ul li { margin-block: 18px; }
```

不用 flex gap 也能让纵向堆叠只有元素间距、没有首尾多余 margin。

### symbols()

```css
ul { list-style: symbols(cyclic "★" "◆" "●"); }
```

五种类型：`cyclic` 循环 / `fixed` 用尽回退默认编号 / `symbolic` 叠加（★, ★★…）/ `alphabetic` 字母进位 / `numeric` 数字进位（跳过首位）。

### progress()

```css
.fill {
  width: calc(progress(var(--val), 0, 100) * 100%);
  background: hsl(calc(progress(var(--val), 0, 100) * 140) 75% 45%);
}
```

值低于 min 返回 0，高于 max 返回 1。配合 `round()` 可以在纯 CSS 里做阈值判断（如"满 $75 免运费"提示）。

### light-dark()

```css
:root { color-scheme: light dark; }
.bg { background-image: light-dark(浅色渐变, 深色渐变); }
```

 gradients 也是 image，所以背景图/渐变可随主题自动切换。

### alpha()

```css
.chip { background: alpha(from var(--accent) / 75%); }
```

设计系统只维护一个主色，文字/边框/背景/hover 各取所需透明度。

### random()

```css
.note {
  width: random(38px, 80px);
  transform: rotate(random(-22deg, 22deg));
  background: hsl(random(0, 360) 72% 58%);
}
```

第三参数为步进：`random(0, 240, 60)` 只会得到 0/60/120/180/240。刷新页面即得新结果，无需 JS。

### text-overflow 自定义字符串

```css
.box { white-space: nowrap; overflow: hidden;
  text-overflow: " …（阅读全文）"; }
```

双值 `"…" "…"` 可在滚动容器首尾同时显示省略号（目前仅 Firefox）。

### scroll-snap-type: pair

```css
.map { scroll-snap-type: pair mandatory; }
.pin { scroll-snap-align: start; }
```

`both` 会分别在 X、Y 各自吸附，元素错位时会"吸到中间"；`pair` 强制两轴配对吸附到同一个元素。

### sibling-index() / sibling-count()

```css
.bar {
  height: calc(sibling-index() * 22px);
  background: hsl(calc(sibling-index() * 360 / sibling-count()) 72% 56%);
}
.menu li { transition-delay: calc((sibling-index() - 1) * 60ms); }
```

典型场景：错峰菜单动画（关闭时用 `sibling-count() - sibling-index()` 反向延迟）、卡片扇形排列、头像堆叠 z-index 反转。

### gap 装饰线 rule()

```css
.grid {
  rule: 1px solid gray;          /* 行列同时 */
  column-rule: 3px solid gray;   /* 仅列间 */
  rule-inset: overlap join;      /* 交叉处连接 */
  rule-break: intersection;      /* 遇跨行元素处断开 */
  rule-visibility: around;       /* 只画有元素的区域 */
}
```

日历、分隔线场景几行 CSS 搞定，不再需要 border 技巧。

### contrast-color()

```css
.label { color: contrast-color(var(--user-picked-color), black, white); }
```

用户自选颜色时自动选黑或白文字，免手写对比度计算。

### shape()

```css
.wavy {
  clip-path: shape(from 0 0, line to 100% 0, ...);
}
```

用 CSS 语法（可用变量、百分比、calc）写 SVG path，随容器缩放且可动画——聊天气泡尾巴、波浪边框等。

### corner-shape

```css
.ticket {
  corner-shape: scoop;
  border-radius: 24px;   /* round | squircle | bevel | scoop | notch | square | super-ellipse() */
}
```

还能与 border-radius 一起动画（notch 按钮 hover 变圆角）。

### Anchor Positioning

```css
.button { anchor-name: --btn; }
.popover {
  position: absolute;
  position-anchor: --btn;
  position-area: top;
  position-try-fallbacks: flip-block;   /* 上方放不下自动翻到下方 */
}
```

配合 popover API，下拉菜单/工具提示/滚动跟随全部零 JS。作者认为是本列表第一名的特性。

### 视频状态伪类

```css
video:playing { border-color: green; }
video:seeking { border-color: blue; }
body:has(video:paused) .hint { display: block; }
```

无需 JS 即可感知播放/暂停/拖动/缓冲/静音状态。

### text-decoration-inset

```css
a {
  text-underline-offset: -0.5em;      /* 配合使用 */
  text-decoration-inset: 50% 0;       /* 起点/终点内缩，负值外扩 */
  transition: text-decoration-inset .3s;
}
a:hover { text-decoration-inset: 0; } /* 下划线从中间展开动画 */
```

`auto` 值可在相邻链接的下划线之间自动留缝。

## 本地运行

直接双击 `index.html`，或：

```bash
npx serve .
```

实验性特性在不支持的浏览器中会回退到声明在前的基础值，页面不会崩。
