# Holtwood Arena

个人维护者：[@holtwood](https://github.com/holtwood) · competitions / benchmarks / performance engineering

比赛与 benchmark 归档：CANN Ascend 算子题、FlagOS、Kunpeng HPC、Muse kernel，以及性能工程练习。这里保留题面来源、实现、测量记录与赛后复盘；公开入口只链接已脱敏、可复现的材料。

> **状态（2026-11-06）**：CANN 2026 电力行业算子专场、十月天梯赛与 CANN 挑战赛均已结束；
> 15 个赛题仓已设为 GitHub Archive，`submit_allowed=false`。赛后复用层（case package kit、
> 跨题终局台账、方法论知识库）保留为私有仓库；榜单监视已下线并归档，本页不列举其名称。
> 下面只保留公开、可复核的入口；私有赛事仓不因比赛结束自动公开。

## 公开入口

| 仓库 | 内容 | 状态 |
|------|------|------|
| [perf-race-lab](https://github.com/holtwood-arena/perf-race-lab) | 性能工程竞赛实验室：Speed Demon / 1BRC / PPC / DIMACS / AHC；数字绑定硬件与证据 | public |
| [kunpeng-s2-conv](https://github.com/holtwood-arena/kunpeng-s2-conv) | Kunpeng HPC S2：FP32 2D convolution 优化、基线分析、先验调研与分阶段路线 | public |
| [gpumode-vectorsum](https://github.com/holtwood-arena/gpumode-vectorsum) | GPU MODE vectorsum 解题记录：Triton 两阶段归约，成绩绑定 A100 | public |
| [tensortonic-solutions](https://github.com/holtwood-arena/tensortonic-solutions) | TensorTonic 题解（NumPy / Python） | public |
| [kunpeng-s3-openfoam](https://github.com/holtwood-arena/kunpeng-s3-openfoam) | Kunpeng S3：OpenFOAM v2606 `simpleFoam` 静态研究，未参赛 | public · 已归档 |

## 赛事归档结构

| 类别 | 内容 | 可见性 |
|------|------|--------|
| 公开赛道 | `race`、`kunpeng-*` 等可复现练习与研究 | public |
| 私有赛事工作区 | CANN / FlagOS / Muse 的赛期实现、构建脚本与提交记录 | private，不列举具体仓库名 |
| 私有工具层 | 设备调度、提交校验、技能快照与跨题规范 | private |
| 私有台账与知识库 | 题目状态、账号映射、成绩快照与赛后复盘 | private |

私有赛事仓只用于个人与协作团队的赛事记录；公开主页不复制账号、提交记录、榜单快照或未脱敏题面。

## 仓库检索

组织仓库在 GitHub 上平铺展示，分组由命名与元数据表达：

- 命名：`{赛事}-{年份}-{分组}-{序号}-{题目}`
- 全组织标签 `arena`；分组标签 `arena-<group>`，如 `arena-perf-race`、`arena-kunpeng`、
  `arena-gpumode`、`arena-tensortonic`、`arena-meta`
- 已结束赛事的赛题仓转归档；分组标签只在有公开仓库时出现，不预先占位
- 组织级属性：`arena_group`、`arena_event`、`arena_status`、`arena_hardware`
  （组织 Repositories 页搜索框输入 `prop` 过滤）

topic 检索示例（只返回当前账号有权限的仓库）：

`https://github.com/search?q=org%3Aholtwood-arena+topic%3Aarena-kunpeng&type=repositories`

属性检索示例：`https://github.com/orgs/holtwood-arena/repositories?q=props.arena_group%3Akunpeng`

完整分组索引在私有索引仓维护；本页不列举私有仓库名。

## 每个赛题仓库包含

- 题面来源与约束
- 实现与构建脚本
- 正确性测试与边界用例
- 性能记录（绑定具体硬件、编译器/运行时版本与提交号）
- 赛后复盘：哪些尝试有效、哪些无效

已完成赛事使用 GitHub Archive 标记：2026 CANN 三场赛事的 15 个赛题仓均已归档；
`kunpeng-s3-openfoam` 等历史仓库按同样规则处理。归档仓库只读，保留题面来源、实现、
测量记录与赛后复盘，不再接受提交。

## 证据边界

性能数字只在记录的硬件与软件版本下成立，不跨平台外推。赛事期间的账号、提交记录与成绩只在私有台账中维护；公开页面只呈现可以复核的结论和脱敏证据。

---

维护者：[holtwood](https://github.com/holtwood) · 原创系统：[holtwood-systems](https://github.com/holtwood-systems) · 项目总览：[imshane.site/projects](https://imshane.site/projects)
