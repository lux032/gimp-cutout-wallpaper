---
name: gimp-cutout-wallpaper
description: 用 GIMP/Python 抠图拆层 + Wallpaper Engine 多层刚体/骨骼动画与 3 阶段眨眼制作人物动态壁纸的完整流水线：GIMP 3.x 脚本化抠图、支点居中多层拆件（发饰/流苏/外飘发束）、透け髪（半透明刘海）无瑕疵 3 阶段眨眼、scene.json 手写模板与 Shader/Workshop 避坑、openWallpaper 命令行应用与量化验收。当用户想把插画/动漫图做成会动的壁纸（头发/发饰摆动、眨眼、分层视差）、提到 GIMP 抠图、分层壁纸、骨骼动画、Puppet Warp、Wallpaper Engine 场景壁纸时使用。
---

# GIMP 抠图 + Wallpaper Engine 动态壁纸流水线

把一张人物插画变成 Live2D 级"活的"动态壁纸：**高精度拆层与底图修补 → 支点居中场景合成 → 多层轻风摆动 + 3 阶段平滑眨眼 → 量化与桌面验证**。全程脚本化，无需 GUI 操作。

## 流水线总览

```text
原图.png ──Python/GIMP 拆层与补丁──> layers/ (background / character_body_clean / 独立动态件 / eyes_half & closed)
         ──组装与校验───────────> myprojects/<项目>/{project.json, preview.gif, scene.json, models/, materials/}
         ──离线仿真 + 桌面验证───> 200–400% Alpha 目检 & 极限姿态图 → wallpaper64.exe -control openWallpaper
```

## 第一步：环境探测

> **若本会话可用 `mcp__gimp__execute_script_fu` 工具（本机已配置 GIMP MCP），优先用 MCP**
> 而不是命令行批处理：免启动等待、持久连接、错误自动转换。注意 TinyScheme 没有
> string-join 等过程，调用不存在的过程名会让服务器挂 2 分钟。

```bash
# GIMP（3.x 与 2.10 的 API 不同，见 references/gimp-scripting.md）
# 通过注册表 HKLM\...\Uninstall\GIMP-* 查 InstallLocation -> bin/gimp-console-3.2.exe
# Wallpaper Engine：先 reg query "HKCU\Software\Valve\Steam" //v SteamPath，再遍历 libraryfolders.vdf
# 项目目录 = <steam>/steamapps/common/wallpaper_engine/projects/myprojects/
# 主程序 = wallpaper_engine/wallpaper64.exe（注意在根目录不在 bin/）
python -c "import cv2, numpy, PIL"   # 辅助抠图、修补与验收库
```

## 第二步：高精度拆层、底图修补与眨眼合成

参考文档：
- GIMP 3.x 批处理 API 与抠图坑点 → [references/gimp-scripting.md](references/gimp-scripting.md)
- **Live2D 级多层拆件架构 + 透け髪 3 阶段眨眼 + 量化验收标准** → [references/advanced-cutout-and-blink.md](references/advanced-cutout-and-blink.md)

关键架构决策（全部来自 4K 实战避坑）：

1. **优先「静态本体 + 支点居中多层拆件」，避免对整张人物做大范围 UV 变形**：
   - 整图 `foliagesway` 含随机噪声易成水波纹/橡胶感；硬二值保护边界会撕裂下颌（$\det(I+\nabla D)\le 0$）；双端锚定细卷发（S 卷）易折角；单图 UV 无法显露流苏/花饰背后的头发。
   - **推荐方案**：保持 `character_body` **100% 静态**，把独立动态件（双流苏、刚体花饰与完整金属环、细金枝、外飘发束、独立道具）拆到**支点居中 RGBA 画布**，做 4× 超采样 Alpha + **3–6 px 透明区 RGB 外延**防止旋转黑/白边；外飘发束根部放本体**后方**、蝴蝶结/发扣放流苏根部**前方**实现无缝遮挡。
   - **非破坏性底图修补**：不覆盖原始 `character_body.png`，按子系统输出 `body_patch_*.png` + `mask` 并断言零重叠，在构建期合成 `character_body_clean.png`。
2. **GIMP 3 批处理铁律**：必须加 `--batch-interpreter=plug-in-script-fu-eval`；`gimp-image-select-item` 按 RGBA 图层 alpha 选区；源层先 `gimp-layer-add-alpha`。
3. **3 阶段眨眼与透け髪（半透明刘海）**：
   - 拆成三语义掩码 `M_eye` / `M_hair_opaque` / `M_overlap`，禁止单一超大眼眶多边形砍断额头粉色阴影或原生发束；
   - 头发去睫毛污染用色度保留深色发纹 + 沿发流 LF/HF 分离 + 真距离 `smoothstep` 羽化（**严禁** `np.maximum(feather, 0.88)` 硬阶跃）；
   - 半透明刘海用单一连续 C1 曲线 + SDF 一次性重建并静态复用于 half/closed（互补混合 + 固定透射率，绝不随睫毛改头发透明度）；
   - 校准 ~50–55% 半闭眼曲线，全 `float32` 合成单次量化，统一 `patch_alpha` 外羽化落在未改动底图像素上以消除 WE 双图层边缘闪烁。

## 第三步：组装 `scene.json` 与避坑（→ [references/scene-format.md](references/scene-format.md)）

核心实测铁律（细节与公式见 reference）：

- **坐标与父子顺序**：`origin` 为图层中心，y 轴向上翻转（`world_y = H - py`）。`objects[]` 必须严格**父先于子**——用无贴图的空容器（`character_root`、`ornament_root`）置于子层之前，同时维持由后到前的绘制顺序。
- **`angles` 单位是度（`°`），不是弧度**：与 `rotateObjectSpace()` 相差 57.3 倍！按摆臂长度 $d \approx L \cdot \theta_{\text{rad}}$ 标定摆幅（流苏 6–10 px、刚体花饰 1.5–3 px、外飘发 3–6 px），用 `engine.runtime` 驱动多谐波轻风脚本。
- **若使用局部 `shake` 数据贴图**：流场图与相位图必须成对配同名 `.tex-json`（`format: "rgba8888", nomip: true, nonpoweroftwo: true, clampuvs: true`），否则被编译成 DXT5 毁掉中性 `127`；按 $\Delta x = W \cdot \text{strength}^2 \cdot \text{flow}$ 精确算 `strength`；相位从根到梢**递减**（递增会导致发梢领先发根）。
- **眨眼时序**：半闭/全闭共用时间源，所有 smoothstep 过渡段 **≥ 20 ms**（避免 30/60 FPS 跳帧）。
- **发布与更新保护**：开发态构建前移走/清理过期 `scene.pkg`；重写 `project.json` 时**必须保留已有 `"workshopid"`** 避免 Workshop 重复建条目；动态 `preview.gif` 用共享 255 色调色板 + `disposal=1` 增量透明编码严格压到 **`< 1 MB`**。

## 第四步：量化验收与桌面验证

1. **离线量化验收**（先于上屏）：200–400% 三色底（品红/深灰/奶油白）Alpha 检边、极限姿态三连图仿真、脸/眼/耳/下颌/S 卷 `0.00 px` 隔离差分、金属环直径变化 ≤ 0.5%、不透明原生发丝三帧 RGB 差 == 0。
2. **应用并目检**：
   ```bash
   "<WE>/wallpaper64.exe" -control openWallpaper -file "<项目>/project.json"
   ```
   截取桌面做帧差和 100%/200% 目检，有瑕疵直接调参数/脚本重跑热替换。

## 开发原则

1. 项目放 `<WE>/projects/myprojects/<项目名>/`，资源命名用 ASCII 更稳。
2. 单张纹理边长 ≤ 4096（常用 2560×1440 或 3840×2160），超限会黑屏。
3. 未发布工程直接读 `materials/` 下的 PNG/JPG；构建只清理受管纹理的旧 `.tex`，不误删手工资产。
4. 动画参数全部参数化并先做离线运动学极限校验，再上 WE 实机截图迭代。
