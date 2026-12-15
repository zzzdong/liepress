# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [0.2.6]

### Changed

- 升级 `liecharts` 0.3.3 → 0.3.5、`liemermaid` 0.3.1 → 0.3.2：两者均已迁移到
  `lievisual` 0.4。liepress 自身也已在 0.4 上，图表 / 图示代码块与文档主管线现在
  **统一使用同一份 `lievisual` 0.4 后端**。
- 移除跨版本渲染桥 `lievisual03`（`lievisual` 0.3.1 别名）：此前 `liecharts` 0.3.3
  的 Scene 仍基于 lievisual 0.3.x，须用同版本后端光栅化；上游迁移到 0.4 后该别名
  不再需要，`ext_render/liecharts.rs` 直接用 `lievisual::render::VelloPixmapRenderer`。
- 移除 `rust-version`（MSRV）声明：实际最低工具链版本由 `lievisual` 等上游决定。

## [0.2.5]

### Changed

- 升级 `liecharts` 0.3.2 → 0.3.3：取到横向条形图值标签位置修复与 `Bottom`/`Left`/`Right` 绝对方位语义扩展（label position 与 ECharts 对齐）；liepress 侧无需改动。
- 开发依赖 `lopdf` 0.45 → 0.46（仅测试使用，不影响产物）。

## [0.2.4]

### Changed

- 升级 `liecharts` 0.3 → 0.3.2、`liemermaid` 0.2.1 → 0.3.1、`lievisual` 0.3 → 0.3.1：取到栅格后端旋转文字修复、gauge/polar 双路径布局一致性与 `textStyle.fontSize`（rem 根）等上游修复；liepress 侧无需改动。

## [0.2.3]

### Added

- `liecharts` / `liemermaid` 位图渲染支持超采样（`scale`，默认 2×）：按「标称尺寸 × scale」光栅化，文档中仍按标称尺寸排版，有效 DPI 翻倍而不改变版式；可用 info string `scale=1..8` 调节，超过 `MAX_RENDER_PX` 自动降倍率。

### Changed

- **BREAKING (dependency):** 适配 `lievisual` 0.3，迁移依赖并改用 `NodeKind` 容器模型（`to_scene.rs` 通过 `SceneNode::new(el).with_z(z)` 构造，避免新增字段破坏编译）。
- 收敛转换入口为单一管线（`Source` + `prepare_styled` + `html_to_styled_node`），删除 PDF/DOCX 两条路径重复的 CSS 合并逻辑；`infer_font_family` 改为消费已解析的 `HtmlDocument`，删除手写 Markdown 状态机，并修正 CSS 优先级（字体兜底 < 文档 `style` 标签 < 用户 CSS）与严格模式顺序。
- 升级依赖并适配 `zip` 9 API。

### Fixed

- PDF 字体缓存：条目连同 `Arc<Vec<u8>>` 一起持有字体字节，消除指针键地址复用导致的错误命中；命中时 `debug_assert` 校验内容一致，未命中时按内容比对只注册一份 `krilla` 字体。

## [0.2.2]

- 完善页眉页脚排版与字体配置。
- 升级并锁定 `liecharts` 0.2.2、`liemermaid` 0.2.1。

## [0.2.1]

- 修复 base64 图片在行内、表格与非常见格式下被静默丢弃。
- 将 DOCX/HTML/SVG/PNG 输出改为生成器模式。
