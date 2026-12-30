<p align="center">
  <img src="assets/marquee-promo-1400x560.png" alt="SnapCloak — 100% 本地网页隐私脱敏、仿真演示与截屏插件" width="100%" />
</p>

# SnapCloak · 网页实时隐私脱敏与仿真演示扩展

> **100% 本地运行的 Chrome Manifest V3 隐私保护与演示工具**——在共享屏幕、录屏演示或截取业务页面时，本地自动识别并遮挡 / 仿真替换邮箱、金额、银行卡号、手机号、API 密钥等敏感信息，支持一键无损还原与带相框截屏导出。

[在线交互演示](https://snapcloak.link/#demo) · [Chrome 应用商店](https://chromewebstore.google.com/detail/snapcloak-%E2%80%94-screen-blur-d/paaenbheldbgpmnjnfcaecepkhllelfn) · [产品官网](https://snapcloak.link/) · [隐私政策](https://snapcloak.link/privacy.html)

---

## 项目概览

日常共享业务后台、数据看板或客户列表时，页面滚动或动态刷新很容易意外暴露客户手机号、账户金额、银行卡号或接口密钥。传统方案要么依赖手工打码，要么在 SPA（单页应用）动态加载新行时失效。

**SnapCloak** 采用零外部依赖、纯浏览器本地执行的 Manifest V3 架构：

- **纯本地执行**：敏感数据识别、DOM 脱敏、确定性仿真生成与 Canvas 截屏渲染全部在本地浏览器完成，不上传任何网页内容或截图。
- **双模式保护**：除常规高斯模糊 / 实色遮挡条 / 毛玻璃外，提供 **Realistic Demo Mock Swap（确定性仿真替换）**，将真实金额、邮箱、卡号与密钥替换为格式逼真的演示数据，并支持一键无损还原。
- **SPA 增量监听**：针对动态渲染列表与后台表格，使用合并防抖的 `MutationObserver` 增量扫描机制，仅处理新增或发生显隐变化的节点，避免整页重复扫描导致的卡顿或重排闪烁。
- **开箱即用**：已公开发布至 [Chrome 应用商店](https://chromewebstore.google.com/detail/snapcloak-%E2%80%94-screen-blur-d/paaenbheldbgpmnjnfcaecepkhllelfn)，并通过 [snapcloak.link/#demo](https://snapcloak.link/#demo) 提供免安装的网页交互演示。

---

## 核心界面与功能预览

### 1. 一键仿真数据替换（Demo Mock Mode）与无损还原
将真实营收、客户邮箱、手机号、银行卡尾号和 API Token 替换为风格统一、格式逼真的演示数据，演示完毕可一键还原原文。

![SnapCloak 仿真数据替换演示](assets/screenshot-1-demo-mock-1280x800.png)

### 2. 7 类本地敏感数据检测 + 点选元素遮罩
自动识别邮箱、多币种金额、API 密钥 / JWT、Luhn 校验银行卡号、手机号、IPv4 地址与自定义关键词；同时支持 `Alt+Shift+P` 点选任意 DOM 元素遮罩及 `Alt+Shift+B` 全局紧急开关。

![SnapCloak 7 类敏感数据自动识别](assets/screenshot-2-smart-detectors-1280x800.png)

### 3. 内置 Studio 截屏导出与标签页伪装
脱敏后可直接截取当前标签页，叠加 macOS 窗口框、渐变背景与常见宽高比预设（16:9 / 4:3 / 1280×800）一键复制到剪贴板；全屏演示时还可同步伪装标签页标题与图标。

![SnapCloak 内置 Studio 截屏导出](assets/screenshot-3-studio-exporter-1280x800.png)

### 4. 轻量级本地特性一览

![SnapCloak 功能与本地隐私特性对比](assets/screenshot-4-compare-privacy-1280x800.png)

---

## 技术栈与系统架构

- **核心技术**：JavaScript（ES 零外部依赖）、Chrome Extensions Manifest V3、`MutationObserver`、`TreeWalker`、HTML5 Canvas、`chrome.storage`

```mermaid
flowchart TD
    A["网页 DOM 与 SPA 动态更新"] --> B["MutationObserver 变更合并与防抖"]
    B --> C["增量节点筛选<br/>仅遍历新增/显隐变更子树"]
    C --> D["本地 7 类检测引擎<br/>Luhn 校验 · 前缀/边界隔离 · 重叠排序"]
    D --> E{"脱敏模式"}
    E -->|遮挡模式| F["模糊 / 实色遮挡 / 毛玻璃<br/>保留原文本用于无损还原"]
    E -->|仿真模式| G["FNV-1a 确定性仿真生成器<br/>保持货币符号、精度与分隔符"]
    F --> H["页面实时脱敏状态"]
    G --> H
    P["元素点选器 & 按域名持久化规则"] --> H
    H --> I["一键无损还原 / 标签页伪装"]
    H --> J["Studio Canvas 本地截屏与相框导出"]
```

---

## 工程设计亮点与自动化测试

项目内置 **33 项本地自动化测试**（在 JavaScriptCore 环境下执行），覆盖检测准确性、抗回溯压力、确定性替换、DOM 显隐边界与大规模列表增量性能，全部 **33/33（100%）通过**：

| 验证维度 | 关键设计要点 | 实测验证结果 |
|---|---|---|
| **银行卡号与手机号抗误报** | 卡号通过 Luhn 校验与长度约束；中美及国际手机号与日期、订单号、银行卡号显式隔离 | 边界负例（全零串、无效校验位、日期、订单号）零误报 |
| **密钥、金额与 IP 边界识别** | 识别 Stripe / GitHub / AWS / JWT / Bearer 嵌套密钥、多币种金额与合法 IPv4（排除软件版本号） | 10 组病理输入压力测试总耗时 **2.96 ms**（阈值 `< 200 ms`）；长逗号序列耗时 **0.28 ms** |
| **确定性替换与无损还原** | 基于 FNV-1a 哈希保证同一字段映射一致，保留货币精度与分隔符 | `blur → mock → repeat → restore` 混合 Unicode、标点与空白字符 100% 还原 |
| **大规模 SPA 增量性能** | 合并嵌套变更、按需读取 `getComputedStyle`、跳过已卸载与隐藏子树 | **5,000 行**模拟列表（50 处分散敏感信息）首次脱敏 **10.36 ms**（52 次样式读取）；追加 **5 行**增量更新仅访问新增 5 行，耗时 **1.92 ms**（7 次样式读取），原有 50 处遮挡节点保持不变 |
| **复杂 DOM 与显隐边界** | 兼容 `display: contents`、`hidden` / `class` / `style` 切换、节点卸载重插与输入控件/SVG 保护 | 仅重扫发生变化的目标区域，不破坏用户输入与扩展自身 HUD |

---

## 仓库说明

SnapCloak 为已上架 Chrome 应用商店的商业化个人产品（基础功能免费，Pro 版一次性买断）。为保护核心商业源码与授权计费配置，本公开仓库仅用于展示产品能力、系统架构、截图预览与工程测试成果，不包含扩展构建源码及计费模块。

- 体验在线演示：https://snapcloak.link/#demo
- 安装 Chrome 扩展：https://chromewebstore.google.com/detail/snapcloak-%E2%80%94-screen-blur-d/paaenbheldbgpmnjnfcaecepkhllelfn
- 查看其他作品：https://github.com/Yu-learnner
