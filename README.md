<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/logo-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/logo-light.svg">
  <img alt="Ouroboros Logo" src="docs/assets/logo-light.svg" width="60" height="60" align="left">
</picture>

# Ouroboros

**让 AI 自己做科研、自己查漏、自己进化——在真实盲测赛场跑出可复现的硬成绩。**

<br clear="left">

大多数 AI Agent 要么把步骤写死成流水线，要么跑完一轮就忘。Ouroboros 只给 AI 一个断网、摸不到答案的干净沙盒，外加一位独立盲测裁判：**怎么解题让模型自己决定，跨轮怎么少走弯路、系统怎么越改越强，交给双速自进化闭环。**

![Ouroboros 真实外部盲测成绩一览](docs/assets/hero-results.svg)

---

## 一眼看懂：它强在哪？

![为什么 Ouroboros 和常见 AI Agent 不一样](docs/assets/why-ouroboros.svg)

---

## 三个真实案例的硬亮点

### 1. 稳步爬坡 · 零过拟合（ROGII 2，已结赛）

6 天 16 次提交，从铜牌线以下一路推进到**银牌 #24 / 725（前 3.31%）**。最难得的是**公榜涨 `+0.0255`、私榜涨 `+0.0220`**，两条线几乎贴着平行往上走（增益差仅 `0.0035`），靠的是稳健泛化而不是刷可见分。

![Case 1 ROGII 2 盲测演化曲线](docs/assets/rogii2-progression.svg)

### 2. 大洗牌中稳进前 0.88%，并揪出自己的“守旧 bug”（Enveda，已结赛）

这场 7,425 队的大赛里，**公榜和私榜前 24 名只重合了 6 队**，56 次双分提交里 49 次私榜低于公榜（中位落差 `-0.124`）。我们最终拿到**银牌 #65（前 0.88%）**；更重要的是，赛后对抗复盘把“挑提交”和“换范式”的差距算清楚了，直接推动系统做减法升级：

![Case 2 Enveda 代差拆解与系统减法进化](docs/assets/enveda-evolution.svg)

### 3. 赛场越卷，名次越往前冲（Google Quantum AI，进行中快照）

一个月里参赛规模暴涨 **+1,750 队（+48%）**，我们的公开榜分数反而涨了 **`+0.717`**，名次前移 **595 位**进入银牌区（**前 2.07%**）。

![Case 3 Google Quantum AI 公开榜跃升](docs/assets/quantum-climb.svg)

> 注：以上仅展示官方回执与公开榜快照，不包含任何在跑赛题配方、内部成本或生产源码。

---

## 自进化怎么运转？

![双速自进化闭环](docs/assets/rsi-evolution-loop.svg)

| 系统自身演化记录 | 状态 | 一句话结果 |
| --- | --- | --- |
| 四层对称单仓 + 静态依赖门禁 | `Adopted` | 204 个文件、15 条契约，实测 `0` 循环依赖、`0` 越权导入 |
| Enveda 赛后反守旧减法 | `Adopted` | 拆掉两处锁死探索的保守锚定，拒绝领域特例污染底座 |
| 起点归因反事实诊断 | `Mechanism verified` | `5/5` 轮次一致揪出平均 `+0.0040` 的虚假增量 |
| 外部五赛跨题盲区体检 | `Verified findings` | 对照 29 篇公开金牌复盘，抓出 3 处确定性信息漏口 |
| “样本重加权修代理” / “本地最高分 = 私榜最优” | `Rejected` | 都被真实数据证伪，诚实写进账本、绝不混进底座 |

---

<details>
<summary><b>展开查看：工程架构细节、四层隔离拓扑与设计哲学</b></summary>

### 端到端系统架构

![Ouroboros 端到端系统架构与信息流转](docs/assets/architecture.png)

### 四层对称隔离拓扑

![Ouroboros 四层对称隔离拓扑](docs/assets/layer-isolation.svg)

- **四个核心角色**：**科研员**（Solver，沙盒内长程探索）、**裁判员**（Evaluator，物理隔离盲测）、**单题记忆**（Task Memory，题内精炼经验树）、**系统进化**（System Evo，跨题复盘并人工签批升级）。
- **宿主机只管四件事**：预算与路由风控、独立裁判与保底交付、轮内资产合规核验与热交付、受控外联与深度调研桥。
- 延伸阅读：[设计哲学与边界取舍](docs/design-philosophy.md)

</details>

---

<sub>本仓库为对外展示页，不包含生产业务源码、评测数据集或内部环境信息。</sub>
