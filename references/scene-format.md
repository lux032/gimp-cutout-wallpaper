# Wallpaper Engine scene.json 场景格式、Shader 与发布避坑参考

来源：官方文档 [docs.wallpaperengine.io](https://docs.wallpaperengine.io) + 本机安装目录官方样例逆向验证（`assets/effects/*/preview/scene.json`、`.tex` 二进制头、`shake.frag` / `foliagesway.frag` 源码）。

---

## 一、项目结构

```text
myprojects/<项目>/
├── project.json          # 项目元数据（更新旧创意工坊条目必须保留 "workshopid"！）
├── preview.gif           # 动态预览图（Steam Workshop 严格限制 < 1 MB）
├── scene.json            # 场景本体（开发态务必清除过期 scene.pkg）
├── models/<层名>.json    # {"autosize":true,"material":"materials/<层名>.json"}
├── materials/<层名>.json # genericimage4 材质定义
├── materials/<层名>.png  # 图片本体（未发布工程直接读源图；.tex 是编译缓存）
├── materials/<数据图>.tex-json  # 流场/相位/掩码等数据贴图必备的无损编译配置！
└── scripts/*.js          # SceneScript（也可内联写在 scene.json 里）
```

---

## 二、scene.json 骨架、坐标系与严格父先于子规则

```json
{
    "camera": { "center": "0 0 -1", "eye": "0 0 0", "up": "0 1 0" },
    "general": {
        "orthogonalprojection": { "width": 3840, "height": 2160 },
        "clearenabled": true, "clearcolor": "0 0 0",
        "cameraparallax": true, "bloom": false
    },
    "objects": [ /* 必须同时满足：父对象严格在所有子对象之前 + 自底向上绘制顺序 */ ],
    "version": 5
}
```

### 2.1 坐标系与局部 origin 换算（实测验证）

- 世界尺寸 = `orthogonalprojection`（如 `3840 × 2160`），**`origin` 是图层中心（也是旋转/缩放支点）**。
- **x 与屏幕像素同向（左 → 右），y 轴向上翻转**：屏幕像素 `(px, py)` 对应的世界坐标为 `(px, H - py, 0)`。
- **子图层局部坐标**：挂在父支点 `(parent_px, parent_py)` 下时：
  ```python
  origin_x = child_pivot_x - parent_px
  origin_y = parent_py - child_pivot_y
  origin = f"{origin_x:.2f} {origin_y:.2f} 0"
  ```
- **校准技巧**：拿不准坐标语义时，放两个纯色小方块在 `(W/4, H/4)` 和 `(3W/4, 3H/4)` 截图对照即可确认（`size` 为全宽高，不是半宽）。

### 2.2 严格「父先于子」排序 + 空容器（Transform/Group）模式

**关键陷阱**：WE 解析 `scene.json` 的 `objects[]` 时，如果某个子图层出现在其 `parent` 之前（例如想把 `hair_outer` 画在 `character_body` **后面**，同时又想让 `hair_outer` 的 `parent` 指向 `character_body`），父子继承会失效或层级错乱。

**标准解法**：使用无 `image` 字段的**空 WE Transform/Group 容器**（如 `character_root`、`ornament_root`）承担公共变换（视差、缩放、父级摆动），把空容器放在所有子图层**之前**，同时按精确的由后到前绘制顺序排列视觉图层：

```json
{
    "id": 3,
    "name": "character_root",
    "visible": true,
    "origin": "1920 1080 0",
    "scale": "1.04 1.04 1",
    "angles": "0 0 0",
    "parallaxDepth": "0.85 0.25"
}
```

构建脚本写入 `scene.json` 前应加一道断言：

```python
seen_ids = set()
for idx, obj in enumerate(scene_objects):
    par = obj.get("parent")
    if par is not None:
        assert par in seen_ids, f"Parent ordering violation at {idx} ({obj['name']}): parent {par}"
    seen_ids.add(obj["id"])
```

---

## 三、`angles` 单位陷阱与运动学标定（重大纠偏）

> **⚠️ 极易踩坑（57.3× 差距）**：根据 WE 官方 [ILayer 文档](https://docs.wallpaperengine.io/en/scene/scenescript/reference/class/ILayer.html)：
> - 图层的 **`angles` 属性（包括 `angles.z`）单位是角度制（DEGREES `°`）**，**不是弧度**！
> - 只有 `rotateObjectSpace()` 方法使用弧度。
> - 如果误按弧度填 `0.02`，实际旋转只有 `0.02°`（几乎完全静止）；反之如果把 1 弧度当角度写进去，摆幅会直接炸裂 57.3 倍！

### 按摆臂长度反推目标角度（推荐做法）

先定末端像素目标摆幅 $d$，再按支点到末端的摆臂长度 $L$ 反推角度：

$$d \approx L \cdot \theta_{\text{rad}} = L \cdot \theta_{\text{deg}} \cdot \frac{\pi}{180}$$

4K 人物插画的实测舒适参考范围（单侧末端位移）：

| 部件类型 | 推荐末端单侧位移 | 说明 |
|---|---:|---|
| 悬挂流苏 / 丝带 | **6–10 px** | 主视觉轻风重点；双流苏共用主频、微错相位、不同次级频率 |
| 独立外飘发束 | **3–6 px** | 放在本体后方，根部延长隐藏 |
| 刚体花饰 / 金属环 | **1.5–3 px** | 整体极轻摆动，保持金属环绝对不形变 |
| 细金枝 / 发簪子件 | **1–3 px** | 挂在 `ornament_root` 下叠加错峰颤动（注意父子角度会叠加！） |

### 推荐多谐波轻风 SceneScript（使用 `engine.runtime`）

```js
'use strict';
export function update(value) {
    const t = engine.runtime;
    const breeze = 1.40 * Math.sin(1.30 * t - 0.15);
    const secondary = 0.26 * Math.sin(2.17 * t + 0.55);
    const envelope = 0.85 + 0.15 * Math.sin(0.36 * t);
    value.z = (breeze + secondary) * envelope;   // 单位：度 (°)
    return value;
}
```

---

## 四、内置特效与 `shake` 数据贴图陷阱

### 4.1 特效资源必须复制进项目

把 `<WE>/assets/effects/<名>/` 下的 `effect.json`、`materials/effects/*.json`、`shaders/effects/*` 复制到项目根目录对应的同名相对路径（注意 `materials/` 和 `shaders/` 在**项目根**下，不在 `effects/<名>/` 内），否则报 `Failed opening: materials/effects/<名>.json` 且特效静默失效。

> 架构建议：精细动漫人物（尤其带花饰、金属环、流苏、细 S 卷）优先用「静态本体 + 支点居中多层拆件 + `angles.z`」，见 [advanced-cutout-and-blink.md](advanced-cutout-and-blink.md)。整图 `foliagesway` 易产生水波纹/橡胶拉伸，仅适合远景草木或已独立拆出的柔软飘带。

### 4.2 `shake` 数据贴图三大致命坑

当对局部柔软部件（如独立拆出的流苏末端、宽发片）使用 `effects/shake` 时，必须同时处理以下三点：

1. **必须为流场图与相位图配同名 `.tex-json`（否则被编译成 DXT5 毁掉数据）**：
   没有 `.tex-json` 时，WE 会把 `flow_map.png` / `phase_map.png` 当普通彩色图编译成 **有损 DXT5/BC3（格式号 4）+ 10 层 Mipmap + POT 填充**，4×4 块压缩会直接破坏中性值 `127` 与 RG 方向向量，导致静止区抖动和块状畸变。
   官方 `assets/effects/shake/preview/materials/masks/` 所有数据图均配同名 `.tex-json`：
   ```json
   {
       "clampuvs": true,
       "format": "rgba8888",
       "nomip": true,
       "nonpoweroftwo": true
   }
   ```
   > 注意：`shake.frag` 中流场图（`g_Texture1`）与相位图（`g_Texture2`）**共用 `v_TexCoord.zw`**（按 `g_Texture1Resolution` 做 POT 校正）。如果只给流场图加了 `nonpoweroftwo: true` 却漏了相位图，两张图 UV 比例会直接错位！**二者必须成对配置。**

2. **精确位移公式与拆层后重算 `strength`**：
   `shake.frag` 核心公式为 `texCoordOffset = offset * strength * strength * flowMask`，实际单侧水平像素位移为：
   $$\Delta x = W_{\text{effect}} \times \text{strength}^2 \times |\text{flow}_x|$$
   - 在 3840 px 整图上，`strength = 0.082` 会产生高达 **25.8 px** 单侧位移（峰峰 >50 px！）；整图安全起点仅约 `0.025–0.035`（2.4–4.7 px）。
   - 反之，拆成 160–384 px 宽的独立小图层后，必须按实际图层宽度反算：
     $$\text{strength} = \sqrt{\frac{\Delta x_{\text{target}}}{W_{\text{layer}} \times |\text{flow}_x|}}$$

3. **相位传播符号（根 → 梢必须递减）**：
   `shake.frag` 计算 `sin(g_Speed * g_Time + flowPhase)`，其中 `M_PI_2` 在 `common.h` 中等于 $2\pi$。对正速度而言，**相位越大越早到达同一状态**：
   - 若从根到梢相位递增，会导致**发梢领先发根**的诡异反向牵引！
   - 正确延迟模型必须**从根到梢递减**：$\phi(s) = \phi_0 - \omega \cdot \tau(s)$（典型根梢延迟 0.08–0.22 s，相位差 0.15–0.30 rad）。
   - 编码到 0–255 时避免跨越 `0 / 255` 环绕边界，防止双线性插值出错误中间相位。

---

## 五、3 阶段平滑眨眼 SceneScript（消除跳帧与边缘闪烁）

两阶段硬切换或 6–10 ms 极短渐变在 30 FPS（33.3 ms/帧）和 60 FPS（16.7 ms/帧）下会被直接跳过。标准做法：

- **半闭 + 全闭 3 阶段**：`open → half (~50–55%) → closed → half → open`，单次完整眨眼 ~220–240 ms。
- **所有渐变段 ≥ 20 ms**（`smoothstep` 曲线），保证 30/60/120 FPS 下均顺滑可见。
- **`eyes_half` 与 `eyes_closed` 共用完全一致的时间源与阶段常量**，且过渡期间 `eyes_half` 在下方保持 `1.0` 承托（配合统一 `patch_alpha` 外羽化落在未改动的底图像素上，彻底消除 `1-(1-A_half)(1-A_closed)` 双层边缘闪烁）：

```js
'use strict';
const CYCLE = 12.6;
const BLINKS = [2.8, 6.9, 10.6, 11.05]; // 单眨 + 偶尔自然连眨
const DUR = 0.230;
const T_H_IN = 0.022;     // 22ms: open -> half
const T_C_IN_0 = 0.046;   // 24ms hold half
const T_C_IN_1 = 0.068;   // 22ms: half -> closed
const T_C_OUT_0 = 0.162;  // 94ms hold closed
const T_C_OUT_1 = 0.184;  // 22ms: closed -> half
const T_H_OUT_0 = 0.208;  // 24ms hold half, 22ms: half -> open
function smooth(u) { const c = Math.max(0, Math.min(1, u)); return c * c * (3 - 2 * c); }

// eyes_half 的 update(value)：
export function update(value) {
    const t = (Date.now() * 0.001) % CYCLE;
    let a = 0.0;
    for (let i = 0; i < BLINKS.length; i++) {
        const dt = t - BLINKS[i];
        if (dt >= 0.0 && dt < DUR) {
            if (dt < T_H_IN) a = Math.max(a, smooth(dt / T_H_IN));
            else if (dt < T_C_IN_1) a = 1.0;
            else if (dt < T_C_OUT_0) a = Math.max(a, 0.0);
            else if (dt < T_H_OUT_0) a = 1.0;
            else a = Math.max(a, smooth((DUR - dt) / (DUR - T_H_OUT_0)));
        }
    }
    return a;
}
```
> `eyes_closed` 复用同一段头部常量，在 `[T_C_IN_0, T_C_IN_1]` 从 0 smoothstep 到 1、`[T_C_IN_1, T_C_OUT_0]` 保持 1、`[T_C_OUT_0, T_C_OUT_1]` 从 1 smoothstep 到 0。

---

## 六、构建、热更新与 Steam Workshop 发布避坑

1. **过期 `scene.pkg` 幽灵缓存陷阱**：
   - 在编辑器里打包或发布过一次后，项目目录会残留 `scene.pkg`。如果后续只改了 `scene.json` 和贴图却没清理旧 `scene.pkg`，运行时可能继续加载旧包内容，导致调试完全失真！
   - **开发态重建规则**：构建脚本启动时应先将已有的 `scene.pkg` 备份移出或删除，确保 WE 始终加载最新未打包的 `scene.json`；同时只清理脚本自己管理的纹理对应的旧 `.tex` 缓存，切勿暴力清空 `materials/*.tex` 误删手工资产。
2. **更新已发布 Workshop 必须保留 `workshopid`**：
   - 首次发布到 Steam Workshop 后，WE 编辑器会自动在 `project.json` 中写入 `"workshopid": "<数字ID>"`。
   - 如果构建脚本每次覆盖重写 `project.json` 且丢掉了 `"workshopid"`，下次发布会被 Workshop 当成**全新条目重复上架**！务必在写 `project.json` 前读取并回填已有 `workshopid`。
3. **动态 `preview.gif` 严格控制 `< 1 MB`**：
   - Steam Workshop 拒绝 ≥ 1 MB 的 `preview.gif`（且残留旧 `preview.jpg` 时建议移除）。
   - 480×480 清晰多帧动图压缩到 < 1 MB 的最佳策略：
     1. 采样代表帧生成**全局共享的 255 色最优调色板**（保留索引 `255` 作为透明色）；
     2. 用 `dither=Image.Dither.NONE` 将每帧量化到同一调色板；
     3. **增量透明编码（`disposal=1, transparency=255`）**：第 0 帧存完整图，后续每帧把与上一帧完全相同的像素置为 `255`，静止区域被 LZW 压缩到几乎 0 字节；构建脚本末尾断言 `os.path.getsize(gif_path) < 1024 * 1024`。

---

## 七、验证闭环、Puppet Warp 与排错

### 命令行应用与桌面帧差检查

```bash
"<WE>/wallpaper64.exe" -control openWallpaper -file "<项目>/project.json"
# 可选 -location "0,0,3840,2160"；其他控制：closeWallpaper / pause / play / stop
```

```python
from PIL import ImageGrab
import time, numpy as np
a = np.array(ImageGrab.grab()); time.sleep(1.5); b = np.array(ImageGrab.grab())
d = np.abs(a.astype(int) - b.astype(int)).sum(axis=2)
print((d[y0:y1, x0:x1] > 25).sum())   # 动画区域应 >0；脸部/眼睛/下颌/S卷等禁动区对照应为 0
```

- 离线量化验收标准（200–400% 三色底检查、极限姿态仿真、0.00 px 隔离、金属环直径 ≤ 0.5% 等）见 [advanced-cutout-and-blink.md](advanced-cutout-and-blink.md#三防翻车量化验收清单verification-rubric)。
- WE「安全启动」勾选「防止播放」时壁纸完全静止——需先确认恢复播放，别误判特效失效。
- 查日志 `%WE%/log.txt`：SceneScript 报错形如 `Uncaught TypeError: ... (line N, col M)`；特效缺失报 `Failed opening: materials/effects/xxx.json`。

### Puppet Warp（真骨骼，GUI 操作，进阶）

对长 S 卷等需要沿中心线柔顺弯曲的部件：先用 Python 完成独立拆层与背景/头发底图修补，再在 WE 编辑器内对单层加 **Puppet Warp** 沿中心线布 5–7 节骨骼（根部 ~15% 固定、弯曲处加密网格、相邻骨骼平滑混权）。`.puppet` 无法纯脚本创建，但建好后可用 SceneScript 的 `thisLayer.getBoneCount() / getLocalBoneAngles() / setLocalBoneAngles(...)` 做程序驱动。

### 常见排错速查

- **壁纸黑屏 / 空白**：单边超 4096（GPU 上限）→ 降采样；shader 名拼错；JSON 尾逗号语法错。
- **改了 `scene.json` 却完全没变化**：检查项目目录是否残留旧 `scene.pkg` 或旧 `.tex` 缓存。
- **旋转完全不动或疯狂乱飞**：检查 `angles.z` 是否把弧度和角度搞混（相差 57.3 倍）。
- **流场静止区抖动 / 块状失真**：检查流场和相位图是否缺少 `.tex-json` 被编译成了 DXT5。
- **图层父子继承失效 / 错位**：检查 `objects[]` 中 `parent` 是否严格排在子对象之前，以及 `origin` 是否已减父支点并做 y 轴翻转。
