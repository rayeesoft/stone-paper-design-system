# Stone Paper Design System v3.2

> **暖石对称三栏嵌纸工作台（Warm Inset Paper Admin Design System）**  
> 一套专为 **内容 / 课程运营后台** 与 **创作者 AI 工具控制台** 打造的温润纸感 UI/UX 设计规范、三层 CSS Design Tokens 与零构建可交互双模式工作台原型。

---

## 核心特性

- **对称三栏嵌纸骨架（Symmetric 3-Column Inset Paper）**：
  - 外层 `100dvh` 暖石底座（`--bg-desk: #F1EFEA` / 暖深色 `#121110`）承托左侧无竖向硬边框的悬浮导航；
  - 右侧是一整张 `18px` 圆角浮纸（`--bg-sheet: #FFFFFF` / `#1B1A18`），内部在 `>= 1280px` 形成「左 `336px` 羊皮纸列表队列 (`--bg-list`) — 中 `1fr` 纯白聚焦区 (内层锁定 `max-width: 920px` 居中) — 右 `280px` 羊皮纸上下文属性栏 (贴边通高停靠)」，超宽屏下无右侧空洞，视觉重心均衡。
- **温润三层双主题 Tokens（`tokens.css`）**：
  - Primitive → Semantic → Component 三层解耦，零裸 `#RRGGBB` 渗透组件样式；
  - **零紫色、零冷蓝灰**：以浓缩咖啡炭黑 (`#1C1917`)、暖羊皮纸 (`#FAF9F6`)、森林绿 (`#16A34A`) 与暖意式深色 (`#121110` / `#1B1A18`) 塑造温润耐看的阅读与操作体验。
- **定制控件与微交互契约**：
  - 禁用裸原生 `<select>`，内置支持键盘导航（`↑ / ↓ / Enter / Esc`）的暖石浮层选择器 `.stone-select`（附 `appearance: base-select` 渐进增强）；
  - 全站统一 `15px` (`stroke-width: 1.75`) 线性 SVG 图标、`tabular-nums` 等宽数字、标准化 `.empty-state` 空态与 `.skeleton` 暖石微光骨架屏；
  - 内置 `linear()` 物理弹簧缓动（含 `@supports` 回退）与 `prefers-reduced-motion` 无障碍支持。
- **全响应式与移动端钻取流**：
  - `1280px – 1439px` 自动收紧边栏为 `304px / 256px`；
  - `< 1280px` 右侧属性栏折至底部紧凑横向条；
  - `< 960px` 切换 `master ↔ detail` 单层钻取（`← 返回` 仅在移动端进入详情态时显示）。
- **零依赖 · 100% 离线可运行**：
  - 纯原生 HTML + CSS + JavaScript，无任何外部 CDN 字体、脚本或图片请求，可直接本地双击打开或一键托管 GitHub Pages。

---

## 仓库结构

```text
.
├── index.html          # 交互式双模式门户（「工作台」8 个完整 Master-Detail 视图 + 「设计规范」文档页）
├── tokens.css          # v3.2 三层暖石双主题 Design Tokens（Light Warm Stone & Dark Warm Espresso）
├── DESIGN_SYSTEM.md    # 完整设计规范说明书（空间拓扑、Token 契约、微交互准则与 AI 开发提示词）
├── CHANGELOG.md        # 版本发布记录
├── LICENSE             # MIT 开源协议
└── .gitignore          # 系统与编辑器临时文件忽略规则
```

---

## 快速开始

### 1. 本地零依赖预览

直接双击打开 [index.html](index.html)，或使用任意静态服务器预览：

```bash
python3 -m http.server 8080
```

随后在浏览器访问 `http://127.0.0.1:8080/`。

### 2. 部署至 GitHub Pages

本仓库根目录即为纯静态入口 `index.html`，无需构建步骤：

1. 将仓库推送到 GitHub；
2. 打开仓库 **Settings → Pages**；
3. **Build and deployment** 选择 `Deploy from a branch`，分支选 `main`、目录选 `/ (root)`，保存即可生效。

### 3. 在新项目中复用本设计规范

1. 复制 [tokens.css](tokens.css) 并在应用全局样式顶部引入；
2. 遵循组件样式禁止硬编码 `#RRGGBB` 原则，全部消费 `--bg-*`、`--ink-*`、`--border-*`、`--shadow-*` 等语义 Token；
3. 将 [DESIGN_SYSTEM.md](DESIGN_SYSTEM.md) 第 6 节的 **AI 系统提示词** 粘贴到你的项目 `AGENTS.md` 或 `CLAUDE.md` 中，即可让 AI 编码助手稳定产出一致风格的界面。

---

## 内置业务视图与快捷键

| 所属分区 | 视图名称 | 核心交互特性 |
| :--- | :--- | :--- |
| 内容与课程运营 | **运营总览** | 4 个核心经营队列、5 段式上线检查清单圆环、KPI 营收分条与图例 |
| 内容与课程运营 | **课程与内容库** | 状态分段筛选、搜索空态、`.stone-select` 定制下拉、封面即时导入器 |
| 内容与课程运营 | **文案 AI 审校** | 原文 / 精简对比 Diff（删繁就简 + 关键数据事实核验清单） |
| 内容与课程运营 | **素材目录** | 多选原地变形工具栏、批量删除与深色悬浮 `Undo` 撤回条 |
| AI 工具控制台 | **AI 用量与监控** | 大气色温 24h SVG 延迟/吞吐拖拽探针（随时间切换晨/午/夜天空色） |
| AI 工具控制台 | **Prompt / RAG 调试台** | 点击回答引用胶囊，右侧停靠属性栏实时预览对应知识库原文切片 |
| AI 工具控制台 | **API Keys 与 SDK** | 一次性明文密钥折叠脱敏、悬停显露吊销、SDK 代码选区闪烁复制反馈 |
| AI 工具控制台 | **订阅与配额** | 暂停月份推演日历、结算卡片切换与原生折叠 FAQ 列表 |

- **全局快捷键**：`⌘K` / `Ctrl+K` 打开快速跳转面板；支持底部按键提示 `G` / `D` / `S` / `R` / `E` / `A` / `P`（在输入框、弹窗或下拉菜单打开时自动静默防误触）。

---

## 设计规范参考

详见 [DESIGN_SYSTEM.md](DESIGN_SYSTEM.md)，或在在线工作台右上角点击切换 **「工作台 | 设计规范」** 查看实时色卡、图标契约、空态/骨架屏与弹簧动效测试器。

## License

[MIT](LICENSE)
