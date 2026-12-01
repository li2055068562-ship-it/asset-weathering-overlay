# 资产风化叠加 · Asset Weathering Overlay

给 3D 资产一键叠加风化效果，并导出可直接用于 UE / Unity 的贴图。

Layer weathering onto 3D assets — rain, snow, rust, dust, sun bleaching, moss and more — and export texture sets for Unreal Engine and Unity.

![原始模型](images/original.webp)

## 效果展示

| 雨后湿润 | 底部泥污 + 积水 |
|---|---|
| ![雨后湿润](images/rain-wet.webp) | ![底部泥污](images/mud-wet.jpg) |

| 苔藓 | 灰尘 |
|---|---|
| ![苔藓](images/moss.jpg) | ![灰尘](images/dust.jpg) |

| 积雪 | 积雪（凹凸强度 3.0） |
|---|---|
| ![积雪](images/snow.jpg) | ![积雪加强凹凸](images/snow-bump.jpg) |

## 下载

前往 [Releases](../../releases) 下载 `asset-weathering-overlay-v1.0.exe`，Windows 64 位直接运行。

## 风化图层

每个图层都能单独开关、调参数，并用 **笔 / 橡皮** 在模型上局部加减。

| 图层 | 效果 |
|---|---|
| 日晒褪色 | 朝天的面发白、掉饱和 |
| 边缘磨损 | 棱角处掉漆、露底 |
| 锈蚀 | 成片锈斑，可限定只锈金属 |
| 缝隙污垢 | 凹槽和夹角里积黑 |
| 雨水流痕 | 立面上往下淌的水渍 |
| 底部泥污 | 贴地一圈的泥溅 |
| 苔藓 | 长在缝隙和朝上的面 |
| 灰尘 | 薄薄一层落灰 |
| 湿润表面 | 雨后发暗反光、平面积水 |
| 积雪 | 只落在露天、朝上的面 |

**预设：** 沙漠积尘 · 锈蚀废土 · 雨林潮湿 · 雨后

## 使用方法

1. 运行 exe，导入模型（如 `.glb`）
2. 点一个预设，或手动勾选图层并调参数
3. 用笔 / 橡皮在模型上局部修整
4. 用「按住对比」查看风化前后的差别
5. 选择贴图尺寸和目标引擎，导出

## 全局设置

- **模型朝向**：Y 轴朝上 / Z 轴朝上
- **随机种子**：换一个就能得到不同的分布
- **纹理尺度、凹凸强度、预览精度**
- 把烘焙的遮蔽写进 AO 通道（原模型没有 AO 贴图时建议开）
- 原法线贴图是 DirectX 方向（从 UE 导出的 FBX 通常是）

## 导出格式

| 目标 | 贴图 |
|---|---|
| Unreal Engine | BaseColor、Normal（DirectX）、ORM |
| Unity URP / 内置管线 | BaseMap、Normal、MetallicSmoothness、Occlusion |
| Unity HDRP | 支持 |

贴图尺寸可选，默认 2048。

## 视图操作

中键旋转 · Shift + 中键平移 · Ctrl + 中键或滚轮缩放 · 小键盘 1 / 3 / 7 切换正面、侧面、顶部 · Home 复位。没有中键时按住 Alt 用左键代替；双击设为旋转中心。也可以切换成 Blender 的操作方式。

## 系统要求

- Windows 10 / 11（64 位）
