# Cadence-Component-Lib

Cadence Capture CIS 与 Allegro PCB Editor 的本地元器件库。当前包含用 Allegro 24.1 P001 创建的 0402 电阻封装。

## 库目录

| 目录 | 文件 |
| --- | --- |
| `footprints/` | `.dra` 为可编辑的封装源文件，`.psm` 供 PCB Editor 放置 |
| `padstacks/` | `.pad` 为焊盘和过孔定义 |
| `schematic/` | 存放 Capture 原理图库 `.olb`，当前预留 |

## 使用方法

1. 克隆或下载仓库。在 PCB Editor 打开 **Setup → User Preferences → Paths → Library**。
2. 将本地的 `footprints/` 加入 **psmpath**，将 `padstacks/` 加入 **padpath**。保留已有路径。
3. 在 Capture 中将两脚电阻的 **PCB Footprint** 属性填为 `R_0402`，省略扩展名。库中加入 `.olb` 后，可用 **Place → Part → Add Library** 加载。

## 封装清单

| 封装 | 规格 | 焊盘定义 | 状态 |
| --- | --- | --- | --- |
| `R_0402` | 英制 0402 / 公制 1005，焊盘中心距 1.00 mm | `SMD_RECT_050x050.pad` | 已生成 `.psm`，待验证原理图到 PCB 的引脚映射 |

## 命名与提交

- 封装采用 `类型_规格`，例如 `R_0402`、`C_0603`。同一规格有不同焊盘布局时，用后缀区分。Capture 属性使用约定的封装主名，同时保留 Allegro 生成的文件名大小写。
- 焊盘文件名描述类型、形状和铜尺寸。比如 `SMD_RECT_050x050` 表示 0.50 × 0.50 mm 矩形贴片焊盘。铜尺寸相同而阻焊或钢网定义不同时，用后缀区分。
- 修改封装时，一起提交 `.dra` 和重新生成的 `.psm`，并提交引用的新增或更新 `.pad`。原理图库可按器件类别组织，如 `Passives.olb`。
- 新封装完成后，在测试板上检查封装加载、引脚编号和网络对应关系，再更新清单状态。
