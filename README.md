# gimp-cutout-wallpaper

[中文](#简介) | [English](#english)

## 简介

一个让 AI 编码助手（ZCode / Claude Code / Antigravity 等）把**单张人物插画变成 Live2D 级动态壁纸**的完整流水线技能：

```text
插画.png ──> GIMP/Python 多层拆件与底图修补 ──> Wallpaper Engine 场景壁纸（刚体发饰/双流苏/外飘发/3阶段透け髪眨眼）
```

- **高精度拆层与非破坏性补丁**：GIMP 3.x 批处理（Script-Fu / Python-Fu）+ OpenCV 蒙版与 4× 超采样抠图，静态本体 + 支点居中独立动态件（3–6 px RGB 外延防黑/白边 + 零重叠底图补丁）
- **无瑕疵 3 阶段眨眼（含透け髪）**：三语义掩码分离、色度保线稿去睫毛污染、单次静态连续曲线 + SDF 半透明刘海、全 `float32` 合成与 ≥20 ms 平滑过渡
- **WE 工程与发布实战避坑**：`angles` 角度制单位标定、严格父先于子空容器层级、`shake` 无损 RGBA8888 `.tex-json` 与相位符号、过期 `scene.pkg` / `workshopid` 保护、`< 1 MB` 增量透明 `preview.gif`
- **量化与命令行验证闭环**：200–400% 三色底检边 + 极限姿态仿真 + `wallpaper64.exe -control openWallpaper` 桌面截图目检迭代，全程不开 GUI

## 安装

```bash
git clone https://github.com/lux032/gimp-cutout-wallpaper.git "$HOME/.agents/skills/gimp-cutout-wallpaper"
```

依赖：GIMP 3.x、Wallpaper Engine（Steam）、Python 3 + OpenCV/Pillow/numpy。

## 使用示例

- 「把这张动漫插画做成 4K 动态壁纸，发饰、双流苏和外侧发丝随轻风摆动，眼睛自然 3 阶段眨眼」
- 「用 GIMP 把人物抠出来分层，背景修补并加视差」
- 「这个壁纸的头发摆动像水波纹/流苏把耳朵拉歪了，改成独立拆件刚体摆动」

## 目录结构

```text
gimp-cutout-wallpaper/
├── SKILL.md                               # 流水线主文档
├── references/
│   ├── gimp-scripting.md                  # GIMP 3.x 批处理 API + 抠图流程（含 2.10 差异）
│   ├── advanced-cutout-and-blink.md       # 4K 多层拆件架构 + 透け髪 3 阶段眨眼 + 量化验收清单
│   └── scene-format.md                    # WE scene.json / angles 标定 / shake .tex-json / 发布避坑
└── scripts/
    └── make_masks.py                      # OpenCV 蒙版预计算模板
```

## English

A coding-agent skill that turns a single character illustration into a Live2D-grade Wallpaper Engine scene wallpaper: GIMP 3.x / OpenCV scripted multi-layer cutout onto pivot-centered RGBA canvases (rigid ornaments, independent tassels, outer hair locks behind a 100% static body with non-destructive body patches), artifact-free 3-stage eye blinking with translucent bangs (`透け髪`), hand-authored `scene.json` with verified WE engineering rules (`angles` in degrees, strict parent-before-child group containers, lossless RGBA8888 `.tex-json` for data maps, stale `scene.pkg` & `workshopid` guards, `< 1 MB` delta-encoded `preview.gif`), and a full offline + `wallpaper64.exe -control openWallpaper` verification loop.

## 参考

- GIMP 官方文档：https://docs.gimp.org/3.2/en/
- Wallpaper Engine 设计文档：https://docs.wallpaperengine.io
- 配套技能：[wallpaper-engine-editor](https://github.com/laoye666-6/wallpaper-engine-editor)（WE 编辑器通用用法）

## License

[MIT](LICENSE)
