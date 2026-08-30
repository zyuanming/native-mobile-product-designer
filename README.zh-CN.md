# Native Mobile Product Designer

一个面向 AI Agent 的开源移动端产品设计 Skill：**既遵循原生平台，又真正追求好看。**

核心原则：

> **平台拥有的 UI 必须像真正的原生 UI；产品拥有的内容层仍然应该有明确、独特、精致的视觉方向。**

## 为什么需要它

AI 设计移动端时经常走向两个极端：

1. 为了“好看”自己画假的 Navigation Bar、Tab Bar、iPhone 模具、状态栏、系统控件，把手机 App 做成 Web Dashboard。
2. 为了“遵循规范”全部套系统控件，最后每个 App 都像 Settings，没有产品气质。

这个 Skill 的目标就是解决这两个问题。

设计优先级：

1. 平台正确性
2. UX 清晰度
3. 产品身份
4. 视觉质量
5. 装饰

## Apple Native Mode

在 iOS / iPadOS / macOS 上，强制优先：

- Apple Human Interface Guidelines
- Apple Design Resources
- Apple 官方 UI Kit / Product Bezels
- SF Symbols
- 原生 Navigation / Tab / Sheet / Menu / Alert 等交互模式
- semantic system colors / materials
- Safe Area
- Dynamic Type
- Accessibility

Apple 已有的系统 UI，不应该由 AI 自己近似重画。

官方资源：

- HIG: https://developer.apple.com/design/human-interface-guidelines/
- Apple Design Resources: https://developer.apple.com/design/resources/
- Apple Design: https://developer.apple.com/design/

## Figma

本项目不是 Figma 官方 Skill 的 fork。

它负责“产品设计策略和调度”，具体操作应该复用官方 Skill：

- `figma-use`
- `figma-swiftui`
- `figma-code-connect`
- `figma-create-new-file`
- `figma-generate-design`
- `figma-generate-library`

这样 Figma 官方 Skill 更新时，本仓库不需要同步复制维护。

## 项目隔离

**Figma 已连接 ≠ 当前项目已经绑定这个 Figma 文件。**

AI 不允许因为另一个项目的 Figma 当前正好打开，就把它当作当前项目的 fallback。

建议每个 App 项目保存自己的：

```text
PROJECT_DESIGN_CONTEXT.md
```

模板见 [`templates/PROJECT_DESIGN_CONTEXT.md`](templates/PROJECT_DESIGN_CONTEXT.md)。

## 安装

把：

```text
skills/mobile-product-designer
```

安装或软链接到你当前 AI 客户端使用的全局 Skills 目录。

Figma Plugin / MCP 单独安装，本仓库不会复制官方 Skill。

## License

MIT。
