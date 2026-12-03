# 大地图游戏加载机制

无缝大世界（Seamless Open World）的流式加载参考实现：玩家一直走，**没有 Loading 屏、没有地形弹出、帧时间稳定**。

一个单文件、可直接运行的 Three.js 演示（`index.html`），配上可复用的工程说明与参数基线，同时打包成一个 [DeepSeek Harness](https://github.com/deepseek-ai) skill（`SKILL.md`）。

![演示截图](docs/screenshot.png)

> 仓库名「大地图游戏加载机制」含中文，GitHub 的仓库名只接受 ASCII，因此 slug 取 `seamless-world-streaming`；中文标题保留在此处与仓库描述中。

## 在线演示

- GitHub Pages：<https://zbw230-png.github.io/seamless-world-streaming/>
- 本地运行：直接双击 `index.html`（首次加载需要联网取 three.js CDN），或 `npx serve .` 后访问本地地址。

## 四支柱架构

```
                     ┌──────────────── 每帧 ────────────────┐
  输入 ── 角色/相机 ──┤ 锚点 + 2.5s 速度前瞻               │
                     │        │                            │
                     │        ▼                            │
                     │ 需求集合：d(锚点) ≤ 50m 或 d(预测) ≤ 50m
                     │        │            卸载：两者都 > 66m（16m 迟滞带）
                     │        ▼                            │
                     │ 建造队列（就近优先，4 阶段）         │
                     │        │  每帧只花 2ms，超出即让出    │
                     │        ▼                            │
                     │ stage0 地形 → stage1 水面           │
                     │        → stage2 植被 → stage3 细节   │
                     │        → stage4 READY               │
                     └───────────────┬─────────────────────┘
                                     ▼
                          渲染 + 雾（35~50m 遮住卸载边）
```

| 支柱 | 做法 | 收益 |
|---|---|---|
| ① 连续函数地形 | 世界坐标 → 纯函数高程，无状态、可重放 | 分块之间天然零接缝，回头地形不变 |
| ② 分页 + 迟滞装卸 | 32m chunk、128m page（4×4）、50m 加载 / 66m 卸载、2.5s 前瞻 | 不抖动、不重复构建、前进方向上提前就绪 |
| ③ 主线程 2ms 分帧 | 每块拆 4 阶段，时间片轮转，共享几何/材质 | 进入新区域不掉帧 |
| ④ 预测差分压缩 | 33×33 整数毫米高度图，`Δ = H − (L + T − TL)` | 纯高度 ~1.5 KB/块，全图压缩后约 330 MB（原始 float32 约 240 MB；面板宣传的 4.3 GB 已核对为夸张值，见 `reference/architecture.md` §6） |

## 参数基线

| 参数 | 值 | 说明 |
|---|---|---|
| `CHUNK_SIZE` | 32 m | 单网格边长，决定 draw call 密度 |
| `PAGE` | 128 m | 4×4 chunk，磁盘/网络读取与校验单位 |
| 网格分辨率 | 32×32 段（33×33 顶点） | 共享边，顶点数 = 段数 + 1 |
| 加载半径 | 50 m | 进入即建 |
| 卸载半径 | 66 m | 迟滞带 16 m，防边界抖动 |
| 速度前瞻 | 2.5 s，位移 clamp ±28 m | 全速前进时提前铺路 |
| 建造预算 | 2 ms / 帧（4 阶段） | 移动端建议 1–1.5 ms |
| 雾 | 35 → 50 m | 远端不超过卸载半径 |
| 实体 TTL | 120 s | 走出视野后延迟回收，回头即缓存命中 |
| 实体异步 | 60–120 ms | 模拟网络/IO，加载期显示 wireframe |

## 可以亲手验证的开关

演示右侧面板是实时的「流式引擎监控」：320 格战术雷达（chunk 状态与装卸环）、2 ms profiler、实体状态机、读页日志。配合底部按钮逐条验证：

- **雾只挡边：关** → 直接看到地形消失的边界，理解雾为什么必须 ≤ 卸载半径。
- **速度 8x** → 观察前瞻如何把地形提前铺到镜头前方；关掉前瞻再看虚空。
- **差分压缩透视** → 点热力图任意像素，看到 `P = L + T − TL`、`Δ` 以及 ±2 mm 残差占比。
- **加载中心：随角色（上帝视角）** → 理解「锚点选错会让镜头外的区块被加载」。
- **WASD 飞行 / 3D 投影环** → 加载环、卸载环、前瞻环贴地显示。

操作：左键拖拽旋转，右键拖拽平移，滚轮推拉，`WASD` 飞行，`E/Space` 上升，`Q/C` 下降，`Shift` 冲刺。

## 目录结构

```
.
├── index.html                # 单文件演示（Three.js r128，可直接打开）
├── SKILL.md                  # DeepSeek Harness skill：能力说明 + 实施步骤 + 验收清单
├── reference/
│   └── architecture.md       # 深入参考：接缝、LOD、迁移对照、预算推导、踩坑
├── docs/
│   └── screenshot.png
└── README.md
```

## 作为 DSH Skill 使用

[DeepSeek Harness](https://github.com/deepseek-ai) 会在 `<DSH_HOME>/skills` 下发现目录形式的 skill（`<name>/SKILL.md`）。安装：

```powershell
# 方式一：克隆
git clone https://github.com/zbw230-png/seamless-world-streaming.git "$env:USERPROFILE\.dsh\skills\seamless-world-streaming"

# 方式二：已有本地副本，直接拷
Copy-Item .\seamless-world-streaming "$env:USERPROFILE\.dsh\skills\seamless-world-streaming" -Recurse
```

之后在会话里提到「无缝大世界 / 流式加载 / 区块卡顿」，即可按名称 `seamless-world-streaming` 加载；`SKILL.md` 里的 `reference/architecture.md` 与 `index.html` 会作为相对资源一并可用。

## 移植对照

| 概念 | Web / Three.js | Unity | Unreal | Bevy |
|---|---|---|---|---|
| 分块地形实体 | `THREE.Group` + `PlaneGeometry` | Terrain / Mesh 子对象 | `ULevel` / Landscape Component | `Entity` + `Mesh` |
| 分页异步读 | `fetch` + Worker | `Addressables` / `AsyncGPUReadback` | `LevelStreaming` / `AsyncLoading` | `AssetServer` + task |
| 2 ms 时间片 | 手动时间检查 | `IEnumerator` + 每帧预算 | `FTickableGameObject` 预算 | `System` 分帧 |
| 迟滞装卸 | 距离判定集合 | `OnBecameVisible` + 距离 | World Partition 半径 | Query 距离 |
| 差分压缩 | varint + 预测器 | 自写 NativeArray 解码 | 自写 BulkData | 自写 asset loader |

## 说明

这是**教学/参考级**实现，为了让机制一眼可见做了刻意的简化，生产落地时注意：

- 地形高程用解析函数直接求值（演示的可信来源）；真实项目换成「离线烘焙的差分页 + Worker 解码」。
- 读页日志里的 SHA-256 是模拟值（`pseudoSha256`），用于演示缓存判重的位置；真实项目用真哈希做校验与热更新。
- 差分压缩面板展示的是真实计算的残差统计，但未真正走「序列化 → 传输 → 反序列化」链路。
- 单文件不含资源加载、碰撞、寻路；这些应在同一套 chunk/page 生命周期上扩展。

## 许可

本仓库内容可自由用于学习与工程参考。若需明确的开源许可，请自行添加 `LICENSE`。
