# 鹈鹕骑自行车 · 海风慢骑

一个零依赖、打开即玩的动态 HTML 创意页面：黄昏海边的木栈道旁，一只戴珊瑚色骑行帽、系青色围巾的鹈鹕，骑着红色复古自行车慢行。纯 SVG + CSS + 原生 JS 实现，无框架、无外部资源、无构建步骤。

- **在线预览（GitHub Pages）**：[海风慢骑版](https://azlove2021.github.io/pelican-bicycle/) · [蓝调黄昏导演版（电脑宽屏）](https://azlove2021.github.io/pelican-bicycle/desktop.html)
- **GitHub 仓库**：[azlove2021/pelican-bicycle](https://github.com/azlove2021/pelican-bicycle)

## 两种版本入口

| 版本 | 入口文件 | 定位 | 主要特点 |
| --- | --- | --- | --- |
| **海风慢骑版（默认）** | [`index.html`](./index.html) | 全端自适应 / 移动端友好 | 黄金时刻暖色海天；速度滑杆、按铃、喂小鱼；`prefers-reduced-motion` 完整降级；覆盖窄屏竖屏、矮横屏、近方形窗口的自适应取景 |
| **蓝调黄昏导演版（PC 宽屏）** | [`desktop.html`](./desktop.html) | 桌面宽屏 / 演示展示 | 蓝调黄昏配色（星野、弯月、蓝紫海面、暖光路灯）；左侧标题 + 中央舞台 + 右侧骑行仪表盘；速度弧表、里程、按铃次数、投喂数；五档速度预设；静音、全屏、沉浸模式；鼠标分层视差 |

直接用浏览器打开对应 HTML 文件即可，无需构建或本地服务器。

## 效果预览

### 海风慢骑版 `index.html`

| 手机竖屏 | 桌面宽屏 |
| --- | --- |
| <img src="screenshots/index-mobile.jpg" width="260" alt="海风慢骑版手机竖屏"> | <img src="screenshots/index-desktop.jpg" width="560" alt="海风慢骑版桌面效果"> |
| **按铃** | **喂小鱼** |
| <img src="screenshots/index-bell.jpg" width="560" alt="按铃反馈"> | <img src="screenshots/index-fed.jpg" width="560" alt="喂鱼完成与计数"> |
| **矮横屏 / 手机横屏** | **近方形小窗（400×400）** |
| <img src="screenshots/index-landscape.jpg" width="560" alt="手机横屏紧凑布局"> | <img src="screenshots/index-400x400.jpg" width="240" alt="400x400 小窗适配"> |

### 蓝调黄昏导演版 `desktop.html`

| 1440×900 | 1920×1080 |
| --- | --- |
| <img src="screenshots/desktop-home.jpg" width="560" alt="蓝调黄昏导演版 1440×900"> | <img src="screenshots/desktop-1080.jpg" width="560" alt="蓝调黄昏导演版 1920×1080"> |
| **喂小鱼与仪表盘计数** | **沉浸模式（H / Esc 切换）** |
| <img src="screenshots/desktop-fed.jpg" width="560" alt="喂鱼与仪表盘计数"> | <img src="screenshots/desktop-immersive.jpg" width="560" alt="沉浸模式"> |

## 操作方式

### 通用操作（两个版本）

| 操作 | 说明 |
| --- | --- |
| 速度滑杆 | 拖动调节骑行速度（`0` 为「停一停」，车轮、链条、踏板、围巾随之联动） |
| 按铃 / `Space` | 车铃摆动 + 铃声波纹 + 气泡「叮铃～」+ WebAudio 铃声 |
| 喂小鱼 / `F` | 小鱼沿抛物线飞向喙尖，鹈鹕张嘴、吞咽、喉囊鼓起、气泡反馈与计数 +1 |
| `←` / `→` | 未聚焦滑杆时微调速度（按住 `Shift` 步长更大） |

> 焦点在按钮上时按 `Space` 保留按钮自身触发，不会重复响铃；连续喂鱼有防抖，不会叠加重复计数。

### 电脑宽屏导演版额外操作（`desktop.html`）

| 操作 | 说明 |
| --- | --- |
| 五档速度预设 / `1`–`5` | 停一停 / 慢悠悠 / 兜海风 / 轻快 / 追日落（同步滑杆与表盘） |
| 静音 / `M` | 切换 WebAudio 静音状态并更新按钮与无障碍播报 |
| 全屏 | 调用 Fullscreen API，进入/退出全屏时同步按钮状态与取景 |
| 沉浸 / `H` | 上下电影黑边 + HUD 淡出；按 `Esc`、`H` 或点击任意处退出 |
| 鼠标移动 | 天空、云、海面、远岬、栈道、主体六层按深度产生平缓视差 |

## 目录结构

```text
.
├── index.html          # 海风慢骑版（全端自适应单文件页面）
├── desktop.html        # 蓝调黄昏导演版（PC 宽屏单文件页面）
├── README.md           # 项目说明与预览
├── docs/
│   └── DEVLOG.md       # 开发时间线、QA 覆盖、复核修复与发布记录
└── screenshots/        # 两个版本的最终效果截图（.jpg）
```

## 开发记录与 QA

完整开发过程（需求 → 单文件初版 → 无头浏览器测试 → 独立复核与修复 → 蓝调黄昏导演版 → 独立复测 → GitHub 同步与 Pages 发布）、QA 覆盖尺寸与复核发现的问题，见 [`docs/DEVLOG.md`](./docs/DEVLOG.md)。

## 仓库与在线地址

- GitHub：<https://github.com/azlove2021/pelican-bicycle>
- GitHub Pages：<https://azlove2021.github.io/pelican-bicycle/>
- 电脑宽屏版直达：<https://azlove2021.github.io/pelican-bicycle/desktop.html>
