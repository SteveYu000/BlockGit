# BlockGit 产品与技术开发文档

> 面向 Minecraft 建筑、地图与红石工程的分布式版本控制和协作平台

| 项目 | 内容 |
| --- | --- |
| 文档版本 | v0.2 |
| 文档状态 | 讨论草案 / 已吸收首轮批注 |
| 整理日期 | 2026-08-20 |
| 目标读者 | 项目发起人、核心开发者、产品与设计协作者 |
| 用途 | 统一产品边界、技术方向与 MVP 开发顺序 |
| 首发基线 | Minecraft Java Edition 1.21.8 / Fabric |

> **一句话定义**  
> BlockGit 是“Git for Minecraft”：让世界内容能够像软件源码一样被提交、分支、比较、合并、推送和审查。

## 文档结论摘要

- 产品由 BlockGit 版本控制能力和 BlockHub Web 协作平台两部分组成；仓库使用 Git/JGit 管理提交图、分支和远程传输。
- 技术壁垒主要是面向方块、实体和方块实体的语义化 diff、三方合并、BlockHub 结构化文本审查与游戏内 3D 可视化。
- 首版只实现 Build 追踪配置，以 Java Edition 1.21.8 + Fabric 为第一适配目标；NeoForge、Forge 和 Paper 按顺序扩展。
- 用户默认通过游戏认证后的 UUID 建立 BlockGit 身份，并可在可信游戏会话中完成 BlockHub Web 登录凭据的注册或重置。
- 首个可交付版本应先证明数据可逆、Git 对象稳定、变更归属可靠和增量存储有效，再扩展完整的 PR、审查和贡献统计。

### 已确定与待确认

| 项目 | 当前结论 | 状态 |
| --- | --- | --- |
| 产品名称 | BlockGit | 已确定 |
| 核心定位 | Minecraft 原生分布式版本控制 | 已确定 |
| 协作平台 | 远程仓库、权限、PR、审查、贡献统计 | 已确定 |
| Web 名称 | BlockHub | 已确定 |
| 首发范围 | Java Edition 1.21.8 + Fabric | 已确定 |
| 后续适配顺序 | NeoForge → Forge → Paper | 已确定 |
| MVP 追踪配置 | Build | 已确定 |
| 版本库基础 | Git/JGit；兼容标准 Git 远程托管 | 已确定 |
| 默认用户身份 | 游戏认证身份与 UUID 绑定 | 已确定 |
| 开源许可 | GPL-3.0-or-later | 已确定 |
| 审查呈现边界 | BlockHub 只提供文本 diff；3D 只在游戏内渲染 | 已确定 |
| Web 与部署技术栈 | BlockHub 前端、服务端和文本差异索引 | 待选型 |

## 1. 项目背景与愿景

### 1.1 背景问题

Minecraft 世界通常以大型、结构复杂且频繁变化的二进制数据保存。传统网盘、压缩包备份和直接使用通用 Git，都很难支持多人长期协作。团队往往只能依赖人工约定、复制世界文件或在同一服务器上直接修改，导致历史不清、回滚困难、冲突不可见、贡献难以量化。

- 世界文件粒度过粗：一个小区域的改动也可能导致大文件整体变化。
- 缺少语义差异：通用文件 diff 无法解释“哪些方块、实体或红石组件发生了变化”。
- 缺少可靠合并：两名协作者修改同一世界时，文件级合并不能判断空间冲突。
- 缺少治理工具：权限、审查、保护分支、讨论与贡献统计分散在人工流程中。

### 1.2 产品愿景

> **愿景**  
> 为 Minecraft 建筑、地图制作和红石工程建立一套真正适合多人开发的分布式版本管理系统，并提供与之配套的 Web 协作平台。

BlockGit 的长期形态可以理解为三种能力的组合：Git 式分布式版本控制、GitHub/GitLab 式团队协作，以及 Minecraft 内的原生工作区与审查体验。

```text
Minecraft 世界 / 工作区
        ↓  status · diff · commit · branch · merge
BlockGit Git/JGit 本地仓库
        ↓  fetch · pull · push
标准 Git 远程（GitHub / Gitea / BlockHub）
        ↓  semantic diff · PR · Review · Permissions · Statistics
BlockHub Web 协作平台
```

### 1.3 目标

- G1 — 可靠历史：对支持范围内的世界内容进行确定性快照、提交、回滚和恢复。
- G2 — 分布式协作：每位协作者拥有完整或可用的本地历史，并可离线提交、在线同步。
- G3 — Minecraft 语义：按维度、区块、坐标、方块、方块实体和实体展示变化。
- G4 — 可合并开发：提供空间感知的三方合并、冲突检测和解决工作流。
- G5 — 团队治理：在 Web 端提供仓库权限、PR、审查、保护规则和贡献统计。
- G6 — 大世界可用：通过内容寻址、增量对象、去重和按需获取控制存储与网络成本。
- G7 — 身份一致：以游戏认证后的 UUID 作为默认身份根，使游戏内作者、提交者与 BlockHub 用户可追溯地关联。


## 2. 用户、角色与核心场景

### 2.1 目标用户

| 角色 | 主要任务 | 关键诉求 |
| --- | --- | --- |
| 仓库所有者 | 创建仓库、设置权限与保护规则 | 安全、可审计、成本可控 |
| 维护者 | 规划分支、评审 PR、处理冲突、发布版本 | 差异清晰、合并可靠 |
| 建筑师 / 地图作者 | 在个人分支完成区域或模块 | 提交简单、预览直观、可回滚 |
| 审查者 | 检查改动范围、质量与风险 | Web 文本 diff、游戏内 3D diff、讨论、审批 |
| 访客 / 玩家 | 浏览公开项目与发布版本 | 低门槛文本预览和下载 |

### 2.2 典型协作流程

1. 获取仓库：协作者 clone 远程仓库，或在现有世界中 init 一个本地仓库。
2. 创建分支：从受保护的主分支创建功能分支，例如 castle-west-wing 或 redstone-door-v2。
3. 进行修改：玩家在 Minecraft 内建造、测试；BlockGit 追踪受管区域的逻辑变化。
4. 检查、暂存与提交：通过 status、文本 diff 和游戏内 3D diff 确认范围，按人员、区域或事务 stage，再填写提交说明后 commit。
5. 同步并发起 PR：push 到远程仓库，在 Web 端填写目标、影响范围和验证说明。
6. 审查：维护者按区域、对象类型和风险级别查看 diff，评论、请求修改或批准。
7. 合并与发布：系统执行三方合并；无冲突则更新目标分支，有冲突则进入解决流程。

### 2.3 关键用户故事

- 作为建筑师，我希望只提交城堡西翼的变化，而不把其他正在施工的区域带入提交。
- 作为多人服务器中的协作者，我希望只暂存自己产生的事务，不把其他玩家尚未完成的变化带入提交。
- 作为维护者，我希望在浏览器中查看 PR 的空间范围、方块增删和关键 NBT 字段变化，再决定是否批准。
- 作为仓库所有者，我希望主分支必须经过审查，并限制谁可以推送和合并。
- 作为贡献者，我希望系统按已合并提交和实际变更量统计贡献，同时避免仅以方块数量评价工作质量。
- 作为玩家，我希望游戏登录已经验证的 UUID 自动对应我的 BlockGit 身份；完成一次可信绑定后，即使不启动游戏也能登录 BlockHub 审查 PR 和管理仓库。

## 3. 产品组成与功能范围

### 3.1 产品组件

| 组件 | 职责 | 主要交付物 |
| --- | --- | --- |
| BlockGit Core | 仓库模型、对象存储、暂存区、提交图、diff、merge、同步协议 | 核心库与仓库格式 |
| Minecraft Adapter | 读取/写入世界数据、脏区追踪、游戏内 3D diff 与交互 | Mod、插件或外部适配器 |
| Server Companion | Workspace 注册、ACL/Lock、事务与变更归属 | 服务端 Mod 或插件 |
| BlockGit CLI | 自动化、本地诊断、脚本与无界面操作 | init/status/diff/commit 等命令 |
| BlockHub Server | Git 远程托管、引用更新、身份认证、鉴权、任务和审计 | 自托管服务 / 云服务 |
| BlockHub Web | 仓库浏览、文本 diff、PR、审查、权限、Issue、贡献统计 | 浏览器协作平台 |
| Diff Index Worker | 生成结构化文本差异索引和统计 | 异步文本审查数据 |

### 3.2 本地版本控制功能

- **仓库：** init、clone、配置、完整性检查和垃圾回收。
- **工作区：** status、受管区域、忽略规则、变更分组和撤销。
- **暂存区：** 按操作者、区域、事务或单项变化 stage / unstage，并保持其他未暂存变化仍留在世界中。
- **历史：** commit、log、show、tag、checkout / restore。
- **并行开发：** branch、switch、merge、rebase（后续）、冲突解决。
- **差异：** 提交间、分支间、工作区与基线间的空间和语义 diff。
- **同步：** remote、fetch、pull、push，以及大对象按需获取。

### 3.3 Web 协作功能

- 仓库主页、分支 / 标签、提交历史、发布版本和下载。
- Pull Request：标题、说明、关联 Issue、目标分支、检查状态、审批和合并。
- 差异审查：以文本展示变化统计、空间边界、区块/坐标列表、方块/实体变化和 NBT 字段差异。
- 游戏内联动：Web 提供 Commit/PR 标识与“在 Minecraft 中打开”的入口，但自身不加载世界网格或执行 3D 渲染。
- 权限治理：组织、团队、角色、受保护分支、审批数和操作审计。
- 身份与账户：游戏 UUID 绑定、Web 凭据注册、会话管理、凭据重置和安全审计。
- 协作管理：Issue、评论、任务清单、里程碑和通知（可分阶段实现）。
- 贡献统计：提交、已合并 PR、审查、解决冲突、区域与变更类别；不使用单一排行榜替代质量评价。

### 3.4 建议的权限模型

| 角色 | 允许操作 | 默认限制 |
| --- | --- | --- |
| Owner | 组织、计费、仓库、成员和安全策略的全部管理 | 关键操作需二次确认 |
| Maintainer | 管理分支、PR、发布、成员权限（有限） | 不可更改所有权 |
| Developer | 读写代码/世界对象、创建分支和 PR | 不能绕过保护规则 |
| Reporter | 创建 Issue、评论、浏览内部仓库 | 不能推送或合并 |
| Guest | 浏览内容 | 只读 |

## 4. Minecraft 版本数据模型（建议草案）

> **关键原则**  
> 仓库保存的是可验证、可重建、适合比较的逻辑世界状态，而不是简单地把整个存档目录反复压缩。

### 4.1 核心概念

| 概念 | 定义 | 设计意义 |
| --- | --- | --- |
| Repository | 标准 Git 对象数据库、引用、配置和提交图的集合 | 可使用 JGit 操作，并与 GitHub、Gitea 等 Git 远程互通 |
| Workspace | 玩家当前可编辑的世界视图 | 承载未提交变化 |
| World Manifest | 世界级元数据、维度列表、兼容性和追踪策略 | 确定如何解释对象 |
| Semantic Tree | 以确定性路径组织的世界清单、维度、区域、区块和子对象 Git Tree | 支持局部复用、标准 Git 存储与快速比较 |
| Semantic Blob | 经过规范化编码的 Minecraft 语义对象，以 Git Blob 保存 | 由 Git 完成内容寻址、去重、校验和 Pack 传输 |
| Commit | 根 Tree 指向世界快照的标准 Git Commit，并附带 BlockGit 格式与审查元数据 | 连接 Git 历史和 Minecraft 协作语义 |
| Ref | 标准 Git 分支、标签或远程跟踪引用 | 与现有 Git 工具和托管平台接轨 |

### 4.2 推荐对象层级

```text
Git Commit
└─ Git Tree
   ├─ blockgit.toml                 # 格式、配置和依赖清单
   └─ world/
      ├─ manifest.*                 # 世界与维度索引
      └─ dimensions/<namespace>/<path>/
         └─ regions/<rx>/<rz>/
            └─ chunks/<cx>/<cz>/sections/<y>.*
               ├─ Block States
               ├─ Block Entities / NBT
               └─ Build Profile Entities
```

推荐以区块 Section 或相近的固定空间单元作为第一阶段的增量边界。对象在写入 Git Blob 前需要规范化：排序无关字段、统一编码、区分可重建缓存与必须保留的数据，并把兼容性信息写入清单。规范化规则本身必须版本化，否则同一世界可能因编码器版本不同而产生不同 Git Object ID。Core 优先通过 JGit 直接构造 Tree 和 Commit，避免为大型世界在操作系统工作目录中展开海量临时小文件。

### 4.3 追踪配置（Tracking Profile）

当前阶段只实现 Build 配置。追踪配置仍然版本化并写入仓库清单，但 Redstone 和 Full Map 不进入首版设计与验收范围。

| 数据类别 | Build 配置处理方式 |
| --- | --- |
| 方块 | 保存 Registry ID、BlockState 属性和逻辑坐标 |
| 方块实体 | 保存完整且规范化的 NBT；已知类型可提供字段级 diff |
| 装饰/展示实体 | 保存项目明确启用的盔甲架、物品展示框及 Display Entity 等静态实体 |
| 生物与玩家 | 默认不追踪；不得因 checkout 删除受管范围内未追踪对象 |
| 红石运行状态 | 不追踪计划刻、方块事件和瞬时信号传播；相关能力留给未来 Profile |
| 可重建缓存 | 光照、高度图等经验证可重建的数据不进入提交 |
| 项目元数据 | 保存格式版本、Minecraft 版本、依赖、维度和适配器信息 |

> **必须验证**  
> 任何被忽略的数据都需要证明能够安全重建；不能仅因为字段变化频繁就默认排除。

### 4.4 Mod 方块、自定义维度与未知类型策略

首版允许 Build 项目包含 Mod 方块和自定义维度，但采用“原样保真优先、语义理解渐进增强”的策略：

- Mod 方块以完整 Registry ID、BlockState 属性和原始 Block Entity NBT 保存；没有专用适配器时仍须往返保真，只是不提供类型专属 diff/merge。
- 自定义维度以完整维度 Registry Key 标识；只有目标服务器已经加载该维度并满足依赖清单时才允许写入。
- `blockgit.toml` 必须记录 Minecraft 数据版本、加载器、Mod/数据包依赖及必要的 Registry 指纹，提交和检出前均执行兼容性检查。
- 如果目标环境缺少 Registry 类型，BlockGit 必须停止 checkout/merge 的写入阶段，并提供只读 diff、依赖报告或原始对象导出；绝不能把未知内容静默替换为空气、默认方块或空 NBT。
- 如果当前世界中出现适配器无法解释但能够原样读取的数据，可以提交为 opaque payload，并标记 `SEMANTIC_SUPPORT=OPAQUE`；如果连原样往返都无法证明，则拒绝提交。
- 插件/Mod 可以注册语义适配器，为特定 Block Entity、批量编辑操作和自定义数据补充规范化、diff、merge 与 actor 归属能力。

### 4.5 Git 与 BlockGit 本地目录布局（提案）

```text
.git/                    # 标准 Git 对象、refs、HEAD、config 与 reflog
.blockgit/
├─ workspace.json        # 当前世界、维度、origin 与 Workspace 绑定
├─ index/                # Minecraft HEAD / Stage / Working Tree 增量索引
├─ transactions/         # 尚未固化到提交的变更归属元数据
├─ cache/                # 可重建 diff / preview 缓存
└─ locks/                # 崩溃恢复与并发操作锁
blockgit.toml             # 提交到 Git：格式、Profile、依赖与兼容声明
.blockgitignore           # 提交到 Git：项目级忽略/追踪规则
.gitattributes            # 注册 BlockGit diff/merge driver 与文件属性
```

`.git/` 是标准 Git 仓库，`.blockgit/` 是本机或当前服务器的易失运行状态，默认不提交。正式格式需要版本号、原子写入规则、损坏恢复、Git GC/Pack 策略、兼容迁移和跨平台路径规范。

### 4.6 Workspace：多人协作的一等概念

普通 Git 默认每位开发者拥有隔离的 Working Tree；Minecraft 多人服务器却让所有玩家同时修改同一个物理世界。如果仅在每名玩家本地保存仓库，提交前重新扫描受管区域，就可能把其他玩家尚未完成的改动一并记入当前作者的提交。

因此，BlockGit 必须把 Workspace 提升为服务端可识别、可授权、可审计的一等资源，而不是把它等同于一个选区。

```text
Workspace
├─ id / name
├─ repository
├─ branch
├─ world / dimension
├─ origin
├─ tracked area / tracked mask
├─ owner
├─ writers / readers
├─ lock mode
└─ dirty state
```

基本约束：

- 一个 Repository 可以映射多个 Workspace，每个 Workspace 可以绑定不同分支、维度、原点和访问控制列表。
- 同一仓库可以在同一世界的不同地点检出；版本数据使用相对坐标，Workspace 的 `origin` 负责映射到实际世界坐标。
- 受管范围不能只用包围盒表达；应支持 Region、掩码或其他可组合的空间选择，避免把范围内无关方块纳入项目。
- 在多人模式下，Workspace Registry、ACL、Lock 和当前绑定关系以 Server Companion 为权威来源。
- `checkout`、`restore`、`merge` 等大范围写入必须获得比普通放置/破坏更高的权限，并在执行前验证世界锁和玩家安全。

#### 4.6.1 Workspace 重叠规则

首版采用“单一可写所有者”规则，以消除 ACL、归属和暂存歧义：

- 同一世界、维度和物理坐标在同一时刻最多属于一个可写 Workspace；Server Companion 使用空间索引在创建、移动或扩展 Workspace 时检查重叠。
- 只读预览 Workspace 可以重叠，但不得接收 Dirty State、ChangeTransaction 或 Stage。
- 只有当两个 Workspace 指向同一 Repository、同一 Branch、相同坐标映射，并被显式声明为 alias 时，才可共享同一可写范围；系统内部仍视为一个写入所有者。
- 首版不提供“管理员强制创建两个独立可写重叠 Workspace”的逃生口。需要并行方案时，应使用不同物理 origin、不同世界副本或独立维度。
- 对导入旧配置时发现的重叠，采用 deny-overrides：任何一方无写权限即拒绝写入，`FREEZE > EDIT_LOCK > NONE`，变化标记为 `AMBIGUOUS_WORKSPACE` 且禁止暂存，直到管理员消除重叠。

示例：

```text
Castle Repository
├─ Workspace Main
│  ├─ branch: main
│  ├─ origin: 0,64,0
│  └─ writers: builders
├─ Workspace Roof
│  ├─ branch: feature/roof
│  ├─ origin: 500,64,0
│  └─ owner: Alice
└─ Workspace Interior
   ├─ branch: feature/interior
   ├─ origin: 1000,64,0
   └─ owner: Bob
```

### 4.7 ChangeTransaction：记录变化来源，而非永久归属

系统不应把某个方块永久标记为“属于 Alice”。同一位置可能被多人连续修改，正确的模型是记录每一次变化由谁、在何时、因何产生。

```text
ChangeTransaction
├─ id
├─ workspace
├─ actor
├─ timestamp
├─ cause
├─ parent transaction（可选）
└─ changes[]

SemanticChange
├─ target（坐标、实体或逻辑对象）
├─ before
├─ after
└─ metadata
```

`actor` 至少需要区分玩家、系统、命令、插件/Mod 与未知来源；无法可靠归属的爆炸、随机刻或外部修改应记录为 `SYSTEM` 或 `UNKNOWN`，不能伪造玩家贡献。对于 WorldEdit 等主流建筑 Mod/插件，优先通过专用集成读取发起玩家，并保留工具 ID，而不是把变化笼统归类为“插件/Mod”。

建议把归属拆成四个字段：

- `direct_actor`：直接执行本次变化的玩家、系统或扩展；
- `initiator`：因果链最初的玩家或命令来源，可为空；
- `source`：Vanilla、WorldEdit、命令、具体 Mod/插件 ID 等；
- `attribution_confidence`：`VERIFIED`、`PROPAGATED`、`INFERRED` 或 `UNKNOWN`。

只有 `VERIFIED` 和具备完整父链的 `PROPAGATED` 默认计入个人贡献；`INFERRED` 只用于审查提示，不自动计分。

`cause` 用于解释事务来源，例如 `PLACE`、`BREAK`、`INTERACTION`、`COMMAND`、`WORLDEDIT`、`PISTON`、`EXPLOSION`、`FLUID` 和 `EXTERNAL`。玩家按下按钮后引起的一系列红石、活塞和方块变化，可以通过因果窗口或父子事务归入一次交互事务；无法证明因果关系时宁可拆分，也不要错误归属。

#### 4.7.1 因果窗口、嵌套与跨 Tick 规则

首版不使用“某玩家操作后 N Tick 内的附近变化都属于该玩家”这类宽泛时间启发式。事务按以下优先级归组：

1. 玩家输入、命令或扩展 API 调用创建 Root Transaction，并把不可变的 `transaction_context` 放入当前服务端执行上下文。
2. 同一调用链和同一 Tick 内能够传递上下文的同步变化，确定性地挂到该 Root 下。
3. WorldEdit 等批量工具通过 BlockGit Integration API 显式传入 `actor`、`cause` 和 Root ID；一次命令可包含多个按区块分页的 Child Transaction。
4. 原版 Scheduled Tick、Block Event 等如果能在入队时保存父 Transaction ID，则在未来执行时创建新的 Child Transaction，并保留 `root_id`、`parent_id` 和 `scheduled_at_tick`。其溯源记录持续到事件执行或取消，不使用固定 Tick 超时。
5. 通用 Mod/插件异步任务必须显式携带一次性 context token；默认 30 秒失效，超过期限后以具体扩展 ID 或 `SYSTEM` 记账，不再归给原玩家。
6. 只有在缺少直接上下文时，系统才可使用“同 Tick、同 Workspace、相邻变化”的保守启发式，并标记为 `INFERRED`；跨 Tick 绝不靠空间或时间接近度推断玩家。

每个 Tick 或异步回调形成独立 Child Transaction，界面可以按 Root 折叠显示，但存储层不把长时间红石运行压成一个无限事务。父链最大深度首版限制为 32；检测到循环、过深链或失效 token 时切断父链并降级为 `UNKNOWN`，防止恶意扩展制造无界结构。

ChangeTransaction 主要服务于：

- 变更归属与审计；
- 按操作者或事务暂存；
- 工作区内的撤销和问题定位；
- Web 端贡献来源与活动记录；
- 生成更易理解的提交说明和审查分组。

长期 `blame` 应来自已经合并的 Commit History，而不是仍可能丢失或重建的临时 Change Log。

### 4.8 Workspace Lock 与 Freeze

Lock 必须由 Minecraft 服务端执行。仅在客户端显示“已锁定”无法阻止未安装客户端组件的玩家、命令或其他 Mod 修改世界。

| 模式 | 阻止内容 | 允许内容 | 典型场景 |
| --- | --- | --- | --- |
| NONE | 不额外阻止 | 按服务器原有权限运行 | 开放协作区 |
| EDIT_LOCK | 未授权玩家的直接编辑 | 被授权编辑者、红石、活塞、液体和自然更新 | 普通建筑协作 |
| FREEZE | 未经明确许可的玩家与环境状态变化 | 管理操作或受控测试步骤 | 红石归档、可重复测试、稳定快照 |

建议的 Workspace 权限至少包括：

- `WORKSPACE_CREATE`
- `WORKSPACE_READ`
- `WORKSPACE_WRITE`
- `WORKSPACE_LOCK` / `WORKSPACE_UNLOCK`
- `WORKSPACE_STAGE` / `WORKSPACE_COMMIT`
- `WORKSPACE_CHECKOUT` / `WORKSPACE_RESTORE`
- `WORKSPACE_MERGE`

FREEZE 不能只取消方块刻。它需要明确处理实体、爆炸、火、液体、活塞、计划刻、命令和第三方 Mod 写入，并记录哪些变化无法被可靠拦截。

#### 4.8.1 世界打开期间的 checkout / restore / merge

首版允许在线执行这些操作，但必须由 Server Companion 作为受控事务完成：

1. 先完成权限、依赖、Registry、目标 Commit、冲突和受影响范围的 dry-run；结果必须可供操作者确认。
2. 获取 Workspace Operation Lock，并对受影响范围临时进入 FREEZE；新的玩家编辑、批量命令和环境变化进入拒绝或延迟队列。
3. 如果目标状态会与玩家实体碰撞或删除其落脚点，默认中止；只有具备高权限的操作者明确指定安全疏散点后才允许继续。
4. 在服务端安全点保存 preimage、写前日志和目标对象清单，再按区块批次应用。全范围不是单次内存原子操作，但对外保持锁定，并可根据日志完整回滚。
5. 控制邻居更新、光照和计划刻的恢复顺序；每批完成后校验实际世界与目标 Semantic Snapshot。
6. 全部校验成功后刷新客户端区块、记录审计事件并解除 FREEZE；失败或服务器重启时，必须先执行回滚/继续恢复流程，不能直接恢复普通编辑。

该流程的性能预算、每 Tick 区块数量和玩家疏散策略需要通过 P0/P1 压测确定，但安全状态机和恢复日志属于首版必需能力。

### 4.9 Minecraft Staging Area

BlockGit 应实现真正的 `HEAD → Index → Working Tree` 三态模型，而不是把“保存一次快照”直接等同于提交。

```text
HEAD
├─ A = stone
└─ B = stone

Index（只暂存 Alice）
├─ A = gold
└─ B = stone

Working Tree
├─ A = gold       # Alice
└─ B = diamond    # Bob，仍未暂存
```

第一阶段需要支持：

- `stage by actor`：暂存某位操作者产生的可归属变化；
- `stage by area`：暂存某个空间范围；
- `stage by transaction`：暂存完整事务，避免只取走一半派生变化；
- `stage individual change`：逐项选择，形成 Minecraft 版的 `git add -p`；
- `unstage`：从 Index 移除，但不回滚当前世界。

提交只读取 Index。提交完成后，其他玩家或系统产生的未暂存变化仍然保留在 Working Tree，并相对于新的 HEAD 重新计算。若暂存后世界再次改变，提交前必须检测 Index 与当前世界的偏离，并要求用户重新确认或重新暂存。

游戏内状态建议采用空间化表达：绿色表示 staged，黄色表示 unstaged，紫色表示其他操作者，红色表示 conflict；颜色之外还必须提供文字、图标或过滤器，避免只依赖色觉区分。

### 4.10 Snapshot 与 Change Log 的真相边界

Change Log 可能因为事件钩子缺失、服务器崩溃、外部工具写入或第三方 Mod 绕过拦截而不完整，因此不能成为版本库的唯一事实来源。

> **事实来源约束**  
> Semantic Snapshot 是版本状态的 Source of Truth；Change Log 是 Attribution、Staging、Audit 和 Undo 的辅助元数据。

每次提交前至少执行以下校验：

1. 重新读取 Workspace 的受管范围并生成当前 Semantic Snapshot。
2. 将 HEAD、Index、当前快照和 Change Log 进行对账。
3. 把无法由日志解释的差异标记为 `UNATTRIBUTED`，而不是静默归给提交者。
4. 验证 Index 中每项变化的前置状态仍成立。
5. 只在快照可逆性、对象完整性和暂存一致性通过后创建 Commit。

## 5. 差异、合并与冲突

### 5.1 分层差异模型

差异结果应同时服务命令行、游戏内界面和 Web 审查。核心引擎输出稳定的结构化 diff；不同界面只负责聚合和可视化。

| 层级 | 输出内容 | 典型用途 |
| --- | --- | --- |
| 概要 | 新增/删除/修改对象数、维度、边界框、风险标签 | 提交前检查、PR 摘要 |
| 区域 / 区块 | 变化区块、空间范围、热力图 | 快速定位 |
| 方块 | 坐标、原状态、目标状态、属性变化 | 结构审查与自动合并 |
| 方块实体 | NBT 路径级新增、删除、替换 | 容器、命令方块等审查 |
| 实体 | 按稳定标识或匹配规则比较类型、位置和属性 | 生物、展示实体、盔甲架等 |
| 运行状态 | 计划刻、事件、红石相关状态及不确定性 | 风险识别和保守合并 |

### 5.2 三方合并规则

合并以共同祖先 Base、当前目标 Ours 和待合并分支 Theirs 为输入。第一阶段可以按坐标和逻辑对象执行确定性规则，复杂语义留给可插拔合并驱动。

| 情况 | 处理结果 | 说明 |
| --- | --- | --- |
| 仅一侧改变 | 自动采用改变侧 | 另一侧仍与 Base 一致 |
| 两侧得到相同结果 | 自动合并 | 即使操作过程不同，最终状态一致 |
| 两侧修改不同坐标 | 自动合并 | 需同时检查跨坐标依赖 |
| 同坐标不同结果 | 产生冲突 | 由用户选择 Ours / Theirs / 手工结果 |
| NBT 不同字段 | 字段级尝试合并 | 数组顺序、脚本与命令需特殊策略 |
| 红石时序或计划刻冲突 | 默认阻止自动合并 | 除非专用驱动可以证明安全 |

### 5.3 冲突解决体验

- 在游戏内加载隔离预览，不直接覆盖工作世界。
- 按冲突组显示空间边界、两侧版本和共同祖先。
- 提供“接受当前分支”“接受待合并分支”“手工编辑后标记已解决”。
- 解决完成后重新扫描受影响范围，生成可审查的 merge commit。
- Web 首版可以浏览冲突但不直接写世界；在线编辑应作为独立后续能力。

### 5.4 游戏内 3D 差异渲染

3D 能力只在 Minecraft 客户端内提供。BlockHub 不实现 WebGL/Canvas 世界渲染，也不生成可交互的三维模型；Web 与游戏内界面消费同一份结构化 diff，但分别采用文本和原生世界投影呈现。

- 新增方块：绿色或项目主题色；删除：红色轮廓；修改：黄色 / 橙色。
- 支持按维度、区块、作者、提交和对象类型过滤。
- 冲突以红色或高对比轮廓显示，并允许玩家在世界中选择 Base、Ours、Theirs 或手工结果。
- 对大范围变化先渲染边界框和统计，玩家靠近或缩小范围后再加载详细方块投影。
- 所有 3D 结果必须可追溯到 Core 输出的结构化 diff，渲染缓存不是事实来源。
- BlockHub 文本 diff 可以生成 Commit/PR 深链接或复制标识，客户端据此下载对象并在游戏内打开对应 3D 视图。

## 6. 系统架构（建议草案）

### 6.1 逻辑架构

```text
[Minecraft Client Mod / In-game UI]
             ↕ commands · 3D diff overlay · conflict resolution
[Minecraft Server Companion]
             │ UUID identity assertion · workspace registry · ACL/lock
             │ transactions · semantic snapshot · dirty-region tracking
             ▼
[BlockGit Core + JGit] ── index · Git tree/commit · diff · merge
             ├── [CLI]
             ├── Git smart protocol ──→ [GitHub / Gitea / other Git remote]
             └── Git + BlockHub API
                         ▼
               [BlockHub Services]
                         │ identity/auth · Git hosting · PR · jobs · audit
                         ├── [Relational Metadata Store]
                         ├── [Git/Object Storage]
                         └── [Diff Index Workers] → [BlockHub Text Diff]
```

架构边界建议保持清晰：Minecraft Adapter 负责理解 Java 1.21.8 及具体加载器格式，并在游戏内完成全部 3D 渲染；Server Companion 负责共享世界中的权威 UUID 身份、Workspace 状态、权限和变更归属；Core 负责暂存、语义 Tree、JGit Commit 与 Minecraft diff/merge；标准 Git 远程负责 Git Objects 和 Refs；BlockHub 叠加身份、结构化文本 diff 和协作元数据。BlockHub 不接收或渲染世界三维网格，也不直接修改在线世界文件。单机/离线模式可以不启动 Server Companion，但多人归属、Lock、共享 Workspace 和游戏身份绑定必须以可信服务端为准。

### 6.2 Minecraft 客户端与适配器职责

- 读取支持版本的世界数据并转换为版本化逻辑模型。
- 在写回前进行兼容性检查、备份和崩溃安全的原子替换。
- 提供 status overlay、3D diff、stage、commit 和 conflict resolver 的游戏内入口及渲染实现。
- 通过 Core 暴露的统一接口操作仓库，避免 CLI 与游戏内界面各自实现版本语义。
- 在本地模式扫描脏区；连接多人服务器时使用服务端提供的权威变更流并执行快照校验。

### 6.3 Minecraft Server Companion 职责

- 维护 Workspace Registry、分支绑定、相对原点、受管范围、ACL 和 Lock/Freeze 状态。
- 接受游戏服务端已经验证的玩家会话，将 Java UUID 映射到 BlockGit User，并签发短时、一次性的 BlockHub 绑定断言。
- 从玩家、命令、WorldEdit、方块更新和第三方扩展收集变化，并尽可能聚合为 ChangeTransaction。
- 对未经授权的编辑及高风险批量操作进行服务端拦截；对无法拦截的来源明确记录能力缺口。
- 生成或协助生成 Semantic Snapshot，并在提交前把当前世界与 Change Log、Index 对账。
- 为客户端提供最小权限的状态、结构化 diff 对象和操作接口，不把服务器文件系统直接暴露给客户端。

### 6.4 BlockHub Services 职责

- 提供或连接标准 Git 远程，验证 Git Object、Pack、仓库配额和 Ref 更新权限。
- 验证可信 Server Companion 的签名断言，维护 User、GameIdentity、WebCredential 与 Session。
- 保存仓库、分支、PR、审查、组织权限、保护规则和审计日志等协作元数据。
- 异步生成可分页、可筛选的文本 diff 索引和统计，失败不影响仓库对象的正确性。

### 6.5 Git 同步与 BlockHub 扩展能力

| 能力 | 最低要求 | 备注 |
| --- | --- | --- |
| Git 传输 | clone、fetch、push、Ref Discovery、Pack 协商与校验 | 优先复用 JGit 与标准 Git 服务能力 |
| 格式协商 | 从 `blockgit.toml` 读取格式、Minecraft、加载器、Profile 与依赖版本 | 不兼容时必须在写入世界前明确失败 |
| 引用更新 | fast-forward、force-push 策略和受保护分支检查 | 标准远程与 BlockHub 均不得并发覆盖 |
| 语义检查 | 对目标 Commit 生成完整性、兼容性和可合并性结果 | 以 Git Status Check / BlockHub Check 形式回写 |
| 事件通知 | push 后触发文本 diff 索引、身份映射和 PR 更新 | Webhook/任务异步执行、幂等重试 |
| 外部远程关联 | BlockHub 关联 GitHub/Gitea 仓库、Commit 与 PR | 凭据最小作用域，可随时撤销 |

### 6.6 技术选型原则

- 首发 Core、Fabric Adapter 与 Server Companion 采用 JVM 技术栈，并使用 JGit 管理 Git Object、Commit、Ref 和远程协议；优先在 Kotlin/Java 边界内完成 P0/P1。
- 先以数据正确性、确定性编码、JGit Pack 性能和 Minecraft 主线程预算完成技术验证，再决定是否引入原生性能模块。
- Web 前端可采用 TypeScript + React，界面只实现文本 diff、列表、筛选和审查交互，不引入 Three.js/WebGL 世界渲染依赖。
- 游戏内 3D diff 复用 Minecraft/Fabric 的原生渲染管线，渲染模块只消费 Core 的结构化 diff，不反向定义 diff 语义。
- BlockHub 将关系型协作/身份元数据与 Git 对象存储分离；外部 Git 远程只保存标准 Git 数据。
- 首个原型应尽量减少跨语言边界；不要在对象模型尚未稳定时过早拆分微服务。

### 6.7 标准 Git 平台的兼容边界

- BlockGit 仓库可以被标准 Git 服务 clone、fetch、push、分支、打标签和存档；这是兼容性的最低保证。
- 通用 Git 平台不会原生理解 BlockGit 的方块级 diff、Workspace、Index 或冲突模型。直接查看语义 Blob 只能得到有限文本/二进制差异。
- 本地 Git 可通过 `.gitattributes` 注册 BlockGit diff/merge driver；托管平台上的语义检查由 BlockHub App/Bot、CI 或独立 BlockGit 服务生成。
- 受保护分支应要求 BlockGit 的完整性、兼容性和可合并性检查通过。若普通 Git 平台无法运行自定义 merge driver，则由 BlockGit 生成并推送 merge commit，再由平台验证其父提交和检查结果。
- BlockHub 可以自托管完整 Git 仓库，也可以只作为外部 Git 仓库的语义索引与协作层；两种模式必须使用相同的 Commit ID 作为事实关联键。

## 7. Web 协作平台设计

### 7.1 信息架构

| 页面 | 核心内容 | MVP 优先级 |
| --- | --- | --- |
| 组织 / 个人主页 | 仓库、成员、团队、活动 | P1 |
| 仓库首页 | 简介、默认分支、README、最新提交、下载 | P0 |
| 提交详情 | 元数据、父提交、变化概要、空间范围 | P0 |
| Text Diff | 变化统计、语义路径、坐标、方块/NBT 文本差异和筛选 | P0 |
| Pull Request | 说明、提交、检查、讨论、审批、合并 | P0 |
| Issue / 里程碑 | 任务、讨论、关联 PR | P1 |
| 设置与权限 | 成员、角色、保护分支、Webhook、配额 | P0 |
| 账户与安全 | 游戏身份、Web 凭据、会话、恢复和审计 | P0 |
| Insights | 贡献、活动、存储和协作效率 | P2 |

#### 7.1.1 BlockHub 文本预览规范

BlockHub 的 Commit 和 PR 页面采用类似 GitHub 的文本审查模型：先列出发生变化的语义文件/对象，再以可折叠的行级或字段级 diff 展示内容。Web 不提供 2D 地图、3D 模型、Canvas/WebGL 世界视图或三维冲突解决器。

文本预览至少包括：

- Commit/PR 变化总数、维度、空间边界、受影响 Region/Chunk 与风险标签；
- 按维度、Chunk、坐标、对象类型、作者和 staged/unstaged 类别筛选；
- 方块变化的逻辑坐标、Base/Ours/Theirs 或 Before/After BlockState；
- Block Entity 的 SNBT/JSON Path 字段级新增、删除和修改；
- 实体类型、逻辑 ID、坐标和受支持属性的文本变化；
- 大型 diff 的分页、折叠、搜索、复制链接和“内容过大，需下载查看”提示；
- “复制 Commit ID”“下载 BlockGit 对象”以及“在 Minecraft 中打开”操作。在 Minecraft 中打开通过在游戏内粘贴命令实现。

示例：

```diff
dimension: minecraft:overworld
chunk: 12, -4

@@ block 198, 72, -63 @@
- minecraft:stone
+ minecraft:oak_stairs[facing=north,half=bottom]

@@ block_entity 201, 73, -61 /CustomName @@
- '"Storage"'
+ '"Materials"'
```

文本 diff 是 BlockHub 的唯一预览形态；需要理解空间关系时，用户通过 Commit/PR 标识在 Minecraft 客户端加载游戏内 3D diff。

### 7.2 用户身份、游戏认证与 Web 登录

#### 7.2.1 身份模型

BlockGit 默认不重新发明游戏身份认证。玩家进入受信任的 Java Edition 服务器时，Server Companion 使用游戏服务端已经验证的 UUID 识别玩家；BlockHub 再把该 GameIdentity 绑定到平台内部 User。

```text
User
├─ user_id                    # BlockHub 内部不可变 ID
├─ login_name                 # Web 登录名，不依赖可变的游戏名
├─ status
└─ game_identities[]
   └─ GameIdentity
      ├─ provider = MINECRAFT_JAVA
      ├─ game_uuid
      ├─ display_name_cache   # 仅用于显示，不作为认证键
      ├─ verified_at
      └─ trust_source

WebCredential
├─ user_id
├─ type = PASSWORD | PASSKEY（后续）
├─ password_hash / public_key
├─ created_at / last_used_at
└─ revoked_at
```

核心约束：

- `(provider, game_uuid)` 是游戏身份唯一键；游戏名可以变化，只能作为缓存显示字段。
- BlockHub 使用独立 `user_id` 作为组织、权限、审计和会话主键，以便未来安全地绑定多个游戏身份；首版每个 User 默认绑定一个 Java UUID。
- 一个 GameIdentity 同时只能绑定一个有效 User。换绑、合并或解绑必须重新通过原游戏身份验证，并留下不可删除的安全审计事件。
- Java `online-mode` 或等价的受验证会话才可作为 BlockHub 云账户的默认身份根。离线模式、自行指定 UUID 或未经注册的代理链只标记为 `UNVERIFIED`，不能创建/重置全局 Web 凭据。
- 自托管 BlockHub 可以由组织管理员声明自己的信任域，但该管理员也随之成为身份信任根；跨信任域不自动合并同 UUID 的账户。

| Server 信任级别 | 可执行的身份操作 | 适用范围 |
| --- | --- | --- |
| PLATFORM_TRUSTED | 创建/恢复全局 BlockHub User 与 WebCredential | BlockHub 自营验证服务器，或能被平台独立验证的游戏身份流程 |
| ORGANIZATION_TRUSTED | 建立组织范围内的 UUID 绑定和成员身份 | 组织管理员批准的项目服务器；不能单方面接管已有全局 User |
| UNVERIFIED | 仅提供本地显示与未验证 Commit 作者信息 | offline-mode、未知代理链或未注册服务器 |

服务器操作者控制服务端进程，理论上可以伪造玩家上线事件。因此普通组织服务器即使启用了 `online-mode`，默认也不能成为全局 BlockHub 账户的最终恢复根；全局绑定/恢复需要 PLATFORM_TRUSTED 流程。自托管部署可以自行接受这一信任风险，但必须在管理界面明确提示。

#### 7.2.2 首次绑定与凭据设置流程

```text
玩家通过游戏认证进入可信服务器
        ↓
/blockgit account link 或客户端账户界面
        ↓
Server Companion 向 BlockHub 申请一次性 Enrollment Challenge
        ↓  signed(server_id, UUID, challenge, nonce, issued_at, expires_at)
通过专用客户端消息展示短时链接/二维码/一次性代码
        ↓
用户在 HTTPS 页面设置 login_name + password（或未来的 passkey）
        ↓
BlockHub 消费 Challenge，绑定 UUID，创建 WebCredential 与 Web Session
```

推荐由游戏内可信会话“授权设置”，而不是在 Minecraft 聊天或命令参数中输入密码。密码设置提供两种安全界面：

1. 默认方式：客户端打开 BlockHub HTTPS 一次性页面，密码只发送给 BlockHub。
2. 可选方式：Fabric 客户端 Mod 的专用密码界面直接通过 TLS 调用 BlockHub Auth API；Minecraft 服务端只证明 UUID，不接收密码明文。

禁止实现 `/blockgit password <明文>` 一类命令，因为命令历史、控制台、代理或插件日志可能记录其内容。Enrollment Secret 通过仅发给目标玩家的专用 Clientbound Packet/账户界面展示，不广播且不写服务端日志。Challenge 默认 5 分钟失效，绑定目标 UUID、Server ID 和浏览器流程；服务端只保存 token hash，只允许成功消费一次，并在重复使用时拒绝和审计。

完成首次绑定后，用户可以在没有启动 Minecraft 的情况下使用 `login_name + password` 登录 BlockHub，执行其角色允许的仓库浏览、PR、审查、合并和管理操作。游戏只作为默认的身份引导与恢复通道，不参与每次 Web 登录。

#### 7.2.3 密码重置、会话与高风险操作

- 忘记密码时，用户重新进入可信游戏会话并发起 `account recover`，流程复用一次性 Challenge；成功重置时可选择撤销其他全部 Web Session。
- 首版不把“知道 UUID”当作恢复凭据，也不允许服务器管理员仅凭控制台命令替玩家设置全局密码。
- 密码只保存为带独立 salt 的慢速密码哈希；首选 Argon2id，参数由部署基准确定并随哈希记录版本，绝不保存可解密密码或使用快速通用哈希代替。
- 登录、绑定、恢复和验证码接口实施按账户、IP、Server ID 的组合限速与渐进延迟；常见或已泄露密码应被拒绝。
- Web Session 使用不可预测、可撤销的服务端会话标识，通过 `HttpOnly`、`Secure`、适当 `SameSite` 的 Cookie 传递，并配置空闲和绝对过期时间；长期凭据不得放入 `localStorage`。
- Web 密码只用于 BlockHub 交互登录，不直接充当 Git Basic Auth 密码；Git push 使用可撤销、最小作用域的 Personal Access Token、SSH Key 或平台 App 凭据。
- 修改所有者、保护分支、身份绑定、密码、安全设置和高风险 merge 前要求近期重新认证；未来可加入 Passkey/MFA 与恢复码。
- 至少审计 `IDENTITY_BOUND`、`CREDENTIAL_CREATED`、`PASSWORD_RESET`、`LOGIN_SUCCEEDED/FAILED`、`SESSION_REVOKED`、`ROLE_CHANGED` 和 `HIGH_RISK_OPERATION`。

#### 7.2.4 信任边界：认证不等于授权

游戏认证只回答“这个会话对应哪个 UUID”，不能自动授予仓库权限。Server Companion 的绑定断言不得携带或提升 BlockHub 角色；每个 Web、Git 和游戏内操作仍由组织、仓库、分支与 Workspace 的 ACL 独立授权。

任意社区服务器都不能直接成为 BlockHub 云身份签发者。可用于绑定/恢复的 Server Companion 必须先注册公钥、通过组织或平台审批并维护吊销状态；断言包含 Server ID、nonce、签发/过期时间和目标 Challenge，BlockHub 验签并防重放。服务器私钥泄露后必须可以立即吊销，相关绑定进入风险复核。

#### 7.2.5 Git Commit 与游戏身份映射

标准 Git 的 `author/committer name + email` 不能单独证明 Minecraft UUID。BlockGit 创建 Commit 时可以加入便于跨平台查看的 message trailer，例如 `BlockGit-User-ID`、`Minecraft-UUID`、`Workspace-ID` 和 `BlockGit-Format`，但这些字段本身可被伪造，不能作为最终认证依据。

权威映射由以下证据之一建立：

- Commit 在可信 Server Companion 中产生，并附带服务器对 `commit_id + user_id + game_uuid + workspace_id` 的签名 Attestation；
- Commit 通过已认证的 BlockHub User 推送，BlockHub 在接收 Ref 更新时记录不可变的 Push Audit；
- 外部 Git 平台通过 BlockHub App/Bot 回传已验证的账户关联和 Commit ID。

只有验证通过的映射才用于个人贡献、审批和安全审计。仅从外部仓库导入、只有自报 trailer 或 Git author email 的 Commit 标记为 `UNVERIFIED_IDENTITY`，仍可保留历史，但不会自动归入某个游戏用户。

### 7.3 Pull Request 状态机

```text
Draft → Open → In Review → Changes Requested → Approved → Merged
             └──────────────────────────────→ Closed
Checks: object integrity · compatibility · mergeability · optional project tests
```

PR 的可合并性由目标分支最新提交动态计算。目标分支变化后必须重新执行三方合并检查；审批是否失效由仓库保护规则决定。

### 7.4 贡献统计原则

- 区分产出：提交、已合并 PR、审查、Issue、冲突解决和发布维护。
- 方块数量只是变化规模，不等同于价值；大面积填充不能自动获得更高权重。
- 默认只统计已合并到选定基线分支的贡献，并保留作者与提交者的区别。
- 个人贡献只关联已验证的 GameIdentity/BlockHub User；外部 Commit 的自报 UUID、Git author 或 trailer 未经 Attestation/Push Audit 验证时单独显示为未验证贡献。
- 涉及私有仓库、删除历史和身份合并时，统计必须遵循权限与隐私设置。

### 7.5 API 边界（初步）

- Repository API：仓库、分支、标签、提交、外部远程关联和发布元数据。
- Git Transport：通过标准 Git Smart HTTP/SSH 和 JGit 完成 Ref Discovery、Pack 上传/下载与完整性校验，不另造不兼容的对象传输协议。
- Review API：PR、diff 索引、评论、审批、检查和合并。
- Identity/Auth API：User、GameIdentity、可信 Server、Enrollment Challenge、WebCredential、Session、组织/团队、令牌、权限与审计。
- 身份内部接口：Server Companion 注册/轮换公钥、提交签名 UUID 断言、查询 Challenge 状态和吊销服务器；该接口与普通用户 API 分离。
- Events API：Webhook、任务队列与外部集成；首版只开放最小事件集合。

## 8. 非功能需求与安全

### 8.1 数据正确性

- **确定性：** 相同逻辑输入、相同编码规则必须生成相同对象哈希。
- **可逆性：** 支持范围内的世界状态经过导入、提交和检出后不得静默丢失。
- **原子性：** 提交、引用更新和工作区写回在崩溃后保持旧状态或完整新状态。
- **可校验：** 对象、Pack、提交图和引用均可执行离线完整性检查。
- **可迁移：** 仓库格式与编码器版本显式记录，并提供前向迁移策略。

### 8.2 性能与规模

- 以脏区或区块索引避免每次操作完整扫描大世界。
- 对象内容寻址与结构共享避免重复保存未变化区域。
- 传输采用协商、压缩、批处理和按需获取；BlockHub 文本 diff 索引与统计异步生成。
- 建立代表性测试语料：纯建筑、大型地图、红石密集区、实体密集区和 Mod 世界。
- 性能目标在 P0 基准后定量冻结；任何数字都必须附测试世界、硬件和配置。

### 8.3 安全威胁

| 风险 | 控制措施 | 优先级 |
| --- | --- | --- |
| 恶意或畸形世界数据 | 边界检查、递归/尺寸限制、隔离解析、模糊测试 | P0 |
| 路径穿越与任意文件写入 | 规范化路径、固定根目录、原子写入、拒绝符号链接逃逸 | P0 |
| 对象伪造或损坏 | 哈希校验、类型校验、Pack 校验和、服务器端重验 | P0 |
| 压缩炸弹 / 资源耗尽 | 配额、对象大小上限、CPU/内存/时间限制、限流 | P0 |
| 越权推送与合并 | 最小权限、保护分支、令牌作用域、审计日志 | P0 |
| 离线模式或伪造 UUID 冒充用户 | 只接受受验证游戏会话；可信 Server 注册、签名、吊销和信任域隔离 | P0 |
| Enrollment Challenge 被窃取或重放 | UUID/Server/nonce 绑定、短时有效、只存 token hash、一次消费、重复使用审计 | P0 |
| 密码进入聊天、命令或服务端日志 | 只允许 HTTPS 页面或客户端安全界面提交；协议和日志禁止接收密码明文 | P0 |
| 密码猜测、撞库与凭据泄露 | Argon2id、独立 salt、弱密码阻止、组合限速、渐进延迟、会话撤销 | P0 |
| Web Session 劫持与 CSRF | TLS、不可预测服务端 Session、Secure/HttpOnly/SameSite Cookie、CSRF 防护、重新认证 | P0 |
| 可信 Server 私钥泄露或管理员伪造断言 | 硬化密钥存储、轮换与立即吊销、断言审计、风险绑定复核、信任域限制 | P0 |
| Diff Index Worker 解析不可信对象 | 沙箱、无网络或最小网络、只读对象、递归/尺寸限制、临时目录隔离 | P1 |
| 敏感信息进入公开仓库 | 公开性提示、扫描钩子、删除与重写流程 | P1 |

### 8.4 兼容性

首发兼容基线固定为 Minecraft Java Edition 1.21.8、Fabric 和 Build Profile。适配顺序为 Fabric → NeoForge → Forge → Paper；每个平台必须复用同一 Core、仓库格式和一致性语料，不能形成互不兼容的提交格式。

Paper 插件主要承担服务端 Workspace、ACL/Lock、事务追踪和批量写入；需要游戏内 3D diff 或专用交互时，可与可选的 Fabric 客户端配合。后续加载器是否覆盖同一 Minecraft 小版本，以各自适配阶段的可用 API 和测试结果为准，但仓库 Manifest 必须始终记录实际游戏版本、数据版本、加载器、Mod/数据包依赖、适配器版本、Registry 指纹和 Profile。

检出到不兼容环境时应默认拒绝写入或进入只读预览，不能依赖游戏自身的隐式升级、缺失 Registry 的默认替换或第三方 Mod 的偶然容错作为正常工作流。

### 8.5 身份数据与隐私

- 只保存完成身份映射所需的 Java UUID、显示名缓存、验证来源和审计数据；不保存 Microsoft/Minecraft 账户密码或长期游戏登录令牌。
- 对外 API 默认返回 BlockHub 显示名和必要的游戏身份，不向无权限用户暴露登录记录、IP、可信服务器或凭据状态。
- 用户删除账户时，可删除 WebCredential、Session 和可分离的个人资料；已经发布的 Git Commit 与安全审计不能静默改写，应采用注销标记、显示名脱敏或明确的历史重写流程。
- 贡献统计、身份合并和公开 UUID 展示必须受仓库可见性及用户隐私设置约束。

> **发布前检查**  
> 项目名称、图标、宣传语和 Minecraft 相关品牌表达需要单独完成商标与平台规则核查。

## 9. MVP 范围与开发路线

### 9.1 MVP 判定

MVP 的目标不是复刻完整 GitHub，而是证明 BlockGit 的核心闭环：一个 Minecraft 世界可以被安全地版本化；共享服务器中的变化能够被正确归属和选择性暂存；两名协作者可以通过远程仓库交换提交，并在合并前看懂差异。

> **MVP 核心闭环**  
> 游戏 UUID 绑定 → init / clone → workspace → edit / track → status / stage / diff → Git commit / branch → push / pull → BlockHub PR / review → merge / conflict

### 9.2 阶段路线

| 阶段 | 目标 | 关键交付 | 退出条件 |
| --- | --- | --- | --- |
| P0 技术验证 | 证明 Java 1.21.8 Build 格式、JGit 与对账算法可行 | Fabric 解析/写回、规范化 Git Tree、JGit Commit、区块 diff、事务采集、基准语料 | 无静默丢失；相同快照产生相同 Tree；未归属差异可识别；性能可测 |
| P1 本地 Alpha | 完成 Fabric 单机版本控制语义 | init/status/stage/diff/commit/log/branch、游戏内 3D diff、在线 checkout/restore、Git remote | Index 三态正确；3D 结果对应结构化 diff；标准 Git 远程可往返；崩溃后可恢复世界 |
| P2 多人/远程 Alpha | 完成共享 Workspace、身份与远程同步 | Server Companion、Workspace、ACL/Lock、UUID 绑定、Web 凭据、clone/fetch/push | 两名用户可分别暂存；游戏身份可绑定并在无游戏时登录；外部 Git Commit ID 保持一致 |
| P3 BlockHub Beta | 完成文本协作审查 | 仓库页、提交、Text Diff、PR、权限、GitHub/Gitea 关联 | PR 可通过纯文本审查、批准、合并并保留身份与操作审计 |
| P4 Merge Beta | 提升并行开发能力 | 坐标级三方合并、NBT 合并、游戏内冲突投影与解决 | 标准冲突集结果确定、可恢复、可解释 |
| P5 稳定版 | 建立兼容和运维能力 | 格式迁移、备份、监控、配额、自托管文档 | 公开兼容矩阵与稳定性承诺 |

### 9.3 MVP 必须包含

- Minecraft Java Edition 1.21.8、Fabric 和 Build Profile 的明确兼容基线。
- 确定性对象模型、仓库完整性检查和安全检出。
- 基于 JGit 的标准 Git Tree、Commit、Branch、Tag 与 clone/fetch/push。
- Mod 方块和自定义维度的依赖清单、opaque 保真与缺失 Registry 安全拒绝策略。
- Workspace Registry、相对原点、受管范围和最小 ACL/EDIT_LOCK。
- ChangeTransaction、未归属变化标记，以及 Snapshot/Change Log 对账。
- Index 三态、按操作者/区域/事务暂存、本地提交、历史、分支、基础 diff 和恢复。
- Fabric 客户端内的 3D diff、状态投影和冲突显示；任何 3D 结果均由结构化 diff 驱动。
- 在线 checkout/restore/merge 的 Operation Lock、写前日志、玩家安全检查和崩溃恢复。
- 受信任游戏 UUID 绑定、一次性 WebCredential 设置/重置、独立 Web 登录和 Session 撤销。
- BlockHub 仓库、提交、Text Diff、PR、审批和最小权限；Web 不包含 2D/3D 世界渲染。
- 非冲突坐标的三方合并，以及明确的冲突阻止机制。

### 9.4 可后置能力

- rebase、cherry-pick、子模块、稀疏克隆和复杂历史重写。
- 完整 Web 在线世界编辑、跨服务器实时同步和自动红石行为证明。
- Redstone / Full Map Profile，以及运行状态和计划刻的版本化。
- NeoForge、Forge 与 Paper 适配器在 Fabric 基线稳定后按顺序实现。
- 跨版本自动迁移、任意 Mod 兼容和大型插件市场。
- Passkey/MFA、恢复码和跨身份提供方绑定。
- 高级 Issue 管理、CI 市场、细粒度排行榜和商业计费。

## 10. 工程实施与质量门槛

### 10.1 建议代码库结构

```text
blockgit/
├─ core/                 # JGit、Semantic Tree、Index、diff、merge
├─ adapters/
│  ├─ fabric/            # 首发 Java 1.21.8 适配器
│  ├─ neoforge/          # 后续
│  ├─ forge/             # 后续
│  └─ paper/             # 后续服务端插件
├─ server-companion/     # Workspace、ACL/Lock、事务追踪
├─ cli/                  # 命令行
├─ blockhub-server/      # Git 托管、身份认证与协作 API
├─ blockhub-web/         # Web 前端
├─ integrations/         # WorldEdit、GitHub、Gitea 等集成
├─ in-game-renderer/     # Minecraft 内 3D diff 与冲突投影
├─ diff-indexer/         # BlockHub 文本 diff 索引
├─ fixtures/             # 可公开、可复现的测试世界
├─ docs/                 # 格式、协议、RFC、威胁模型
├─ tools/                # 基准、迁移、诊断与发布工具
└─ LICENSE               # GPL-3.0-or-later
```

早期建议采用单仓库管理接口与兼容性变化。只有当部署、权限或发布节奏形成真实边界时，再拆分独立仓库或服务。

### 10.2 测试策略

| 测试层 | 覆盖内容 | 最低要求 |
| --- | --- | --- |
| 单元测试 | 规范化、哈希、对象编码、diff/merge 规则 | 确定性、边界值、属性测试 |
| Git 兼容测试 | JGit ↔ Git CLI ↔ GitHub/Gitea 测试远程 | Commit/Tree ID 一致，clone/fetch/push 可往返 |
| 金样测试 | 固定世界输入到对象和 diff 输出 | 格式变更必须显式更新并评审 |
| 往返测试 | 世界 → 仓库 → 检出 → 世界 | 支持字段无丢失、无意外变化 |
| 对账测试 | Snapshot、Change Log、Index 与当前世界 | 日志缺失时不误归属、不静默提交 |
| 归属集成测试 | 原版、WorldEdit、命令、异步 Mod/插件与跨 Tick 事件 | actor/source/confidence 正确，未知来源不误计贡献 |
| 冲突测试 | 标准三方合并语料 | 结果稳定、冲突完整、不静默覆盖 |
| 兼容测试 | 游戏版本、加载器、Mod / 数据包组合 | 发布版本必须对应公开矩阵 |
| 身份与安全测试 | UUID 绑定、Challenge、密码、Session、恢复、服务器吊销 | 防伪造、防重放、限速、越权与会话撤销均自动化 |
| 模糊与安全测试 | NBT、Pack、API 和损坏对象 | 不崩溃、不越界、不越权 |
| 端到端测试 | 两客户端、共享服务器、远程、PR、合并、检出 | 核心闭环自动化 |

### 10.3 Definition of Done

- 功能有明确支持范围、失败行为与恢复方式。
- 仓库格式或协议变化有版本号、迁移说明和兼容测试。
- 涉及世界写入的功能通过往返、崩溃和备份恢复测试。
- 用户可在 CLI 或界面理解变化，不依赖读取内部对象。
- 服务端操作具备权限检查、审计、限额与结构化错误。
- 身份功能明确认证与授权边界，不接受离线 UUID 创建全局凭据，并通过绑定重放、伪造断言和会话劫持测试。
- 标准 Git 远程兼容行为有自动化测试；语义功能在普通 Git 平台上的限制写入用户文档。
- 文档、示例世界和最小可复现测试随实现更新。

### 10.4 建议决策机制

对仓库格式、协议、合并语义和兼容性策略采用简短 RFC。RFC 至少包含：问题、目标、非目标、方案、替代方案、迁移影响、安全影响和测试计划。已发布格式的破坏性变化必须经过版本化，而不是依赖口头约定。

## 11. 主要风险、关键决策与验证项

### 11.1 风险清单

| 风险 | 影响 | 缓解方向 |
| --- | --- | --- |
| 逻辑模型不完整导致数据丢失 | 严重 | 先做往返语料与全字段清单；默认拒绝未知高风险数据 |
| 事件钩子缺失导致错误归属 | 严重 | Snapshot 对账、`UNATTRIBUTED` 标记、按版本维护能力矩阵 |
| WorldEdit/第三方扩展无法传播 actor | 高 | Integration API、主流工具适配器、source/confidence 分级、未知来源不计个人贡献 |
| Lock 被命令或第三方 Mod 绕过 | 高 | 服务端统一拦截、审计、Freeze 能力测试、默认保守失败 |
| 世界过大导致 status / clone 不可用 | 高 | 脏区索引、对象复用、Pack、按需获取和性能预算 |
| 普通 Git 平台绕过 BlockGit 语义合并 | 高 | 受保护分支强制 BlockGit Check，由 BlockGit 生成/验证 merge commit |
| 可信 Server 被滥用来伪造身份 | 严重 | 平台审批、组织信任域、签名密钥轮换/吊销、断言审计和风险复核 |
| 红石与运行状态难以正确合并 | 高 | 追踪配置、风险标签、保守冲突、专用驱动 |
| 游戏版本与 Mod 生态碎片化 | 高 | 首发范围收窄、适配器接口、公开兼容矩阵 |
| 游戏内大型 3D diff 渲染开销过高 | 中高 | 边界框优先、视距裁剪、分批上传网格、对象上限和降级文本提示 |
| 概念过度类比 Git | 中 | 保留熟悉术语，但让操作语义以世界数据安全为准 |
| 平台范围膨胀 | 高 | 以版本控制闭环作为 MVP 门槛，Issue/CI/市场后置 |

### 11.2 已确定的关键决策

| 决策项 | 结论 | 对实现的直接影响 |
| --- | --- | --- |
| 游戏版本 | 只支持 Java Edition；首发 1.21.8 | P0/P1 测试语料和适配器固定在该数据版本 |
| 平台顺序 | Fabric → NeoForge → Forge → Paper | 先完成 Fabric 纵向闭环，Core 和仓库格式保持平台无关 |
| 首版 Profile | 只实现 Build | 不追踪计划刻、方块事件和完整红石运行状态 |
| Mod 与自定义维度 | 支持 Registry/NBT 原样保真；缺少依赖时拒绝写入 | Manifest 保存依赖/Registry 指纹，未知类型允许 opaque 只读 |
| 在线 checkout/merge | 允许 | 必须使用 Operation Lock、临时 FREEZE、写前日志、玩家安全检查和恢复状态机 |
| Web 品牌 | BlockHub | BlockGit 指 VCS/Core；BlockHub 指托管和协作平台 |
| 审查呈现 | BlockHub 只提供类似 GitHub 的文本 diff；3D 只在 Minecraft 内提供 | Web 不引入 WebGL/世界模型；客户端渲染结构化 diff |
| 许可证 | GPL-3.0-or-later | 仓库使用 SPDX 标识并检查第三方依赖许可证兼容性 |
| 版本库与远程 | Git/JGit，兼容 GitHub/Gitea 等标准 Git 平台 | 语义快照构造成标准 Git Tree/Blob；BlockHub 提供语义检查与审查 |
| ChangeTransaction 跨 Tick | 显式上下文传播；Scheduled Event 保存父链；不使用宽泛时间推断 | 同 Tick 仅作低置信度回退，跨 Tick 无 token 时归 SYSTEM/UNKNOWN |
| Workspace 重叠 | 一个坐标最多一个可写所有者；只读重叠允许 | 创建时空间索引拒绝歧义；旧配置冲突采用 deny-overrides 并禁止暂存 |
| 默认用户身份 | 游戏认证后的 Java UUID 绑定 User；可信游戏会话注册 Web 凭据 | 绑定后可独立登录 BlockHub；认证与仓库授权分离 |

### 11.3 仍需通过原型验证的问题

- Build Profile 中静态实体的默认白名单，以及 opaque NBT 规范化能否在主流建筑 Mod 上稳定往返。
- Semantic Tree 采用 Chunk、Section 或更细粒度时，对 JGit Object 数量、Pack 大小、diff 和 clone 延迟的影响。
- JGit 直接构造的 Tree/Commit 与 Git CLI、GitHub、Gitea 之间能否在全部测试平台保持 Object ID 和属性行为一致。
- Fabric 1.21.8 下玩家、命令、WorldEdit、活塞及异步 Mod 的事件覆盖率；未覆盖路径必须形成公开能力矩阵。
- Scheduled Event 父链持久化、30 秒异步 token 与深度上限在真实大型工程中的存储和误归属表现。
- 在线 checkout/merge 的每 Tick 写入预算、客户端刷新、光照/邻居更新顺序和崩溃恢复耗时。
- BlockHub 纯文本 diff 对大型建筑的可读性、折叠粒度和分页上限，以及“在 Minecraft 中打开”的深链接体验。
- Fabric 游戏内 3D diff 的边界框、方块投影、冲突选择与大型变更降级策略能否保持帧率和结果一致性。
- BlockHub 云服务认可哪些 Server Companion 作为全局身份信任根，以及自托管组织信任域之间的迁移规则。
- BlockHub 关联外部 Git 平台时的最小令牌权限、Webhook 幂等性和强制 BlockGit Check 方案。
- NeoForge、Forge 和 Paper 进入适配阶段时，对目标 Minecraft 版本、API 能力和客户端 UI 配合方式重新建立兼容矩阵。

### 11.4 建议的下一步

> **推荐**  
> 先启动 Fabric 1.21.8 + Build Profile 的 P0 技术验证，不立即开发完整 BlockHub。先冻结 Git 语义 Tree 草案，并用 3–5 个代表性世界验证“读入—规范化—JGit Commit—diff—写回”、事件归属和 Snapshot 对账；身份部分只做可独立验证的绑定纵切。

1. 编写 RFC-0001：Git Semantic Tree、`blockgit.toml`、规范化规则、`.gitattributes` 和格式版本策略。
2. 建立 Java 1.21.8 Build 字段清单与世界语料库，覆盖原版、Mod 方块、Block Entity、静态实体和自定义维度。
3. 用 Fabric 实现最小读入/写回和 JGit Tree/Commit 原型，与 Git CLI 及至少一个标准远程做往返测试。
4. 捕获玩家、命令、WorldEdit 和系统变化，验证 Root/Child Transaction、actor/source/confidence 与跨 Tick 父链。
5. 实现 Snapshot、Change Log、Index 与当前世界的对账，并证明其他玩家变化不会被静默归给提交者。
6. 实现 Workspace 空间索引、重叠拒绝和在线 checkout 的 Operation Lock/写前日志最小原型。
7. 实现“可信 Fabric 会话 → 一次性 Challenge → 设置 Web 密码 → 无游戏登录”的身份纵切和安全测试。
8. 并行制作 BlockHub PR/Text Diff 低保真原型，验证纯文本审查的信息层级；3D 原型只在 Fabric 客户端实现。

## 附录 A：术语表

| 术语 | 含义 |
| --- | --- |
| VCS | Version Control System，版本控制系统。 |
| DVCS | Distributed Version Control System，分布式版本控制系统。 |
| JGit | Eclipse 的 JVM Git 实现；BlockGit 用它构造和传输标准 Git 对象。 |
| BlockHub | BlockGit 的远程托管、Web 审查、身份、权限和协作平台。 |
| Workspace | 仓库分支在具体世界、维度、原点和受管范围中的可编辑映射。 |
| Index / Stage | 位于 HEAD 与当前世界之间、决定下一次提交内容的暂存状态。 |
| ChangeTransaction | 对同一操作者、原因和时间范围内一组语义变化的归属记录。 |
| Attribution Confidence | 变化归属的可信等级：VERIFIED、PROPAGATED、INFERRED 或 UNKNOWN。 |
| Server Companion | 在 Minecraft 服务端执行 Workspace、ACL/Lock 和事务追踪的权威组件。 |
| GameIdentity | 由身份提供方和游戏 UUID 唯一确定、并与 BlockHub User 绑定的游戏身份。 |
| Enrollment Challenge | 可信游戏会话为首次绑定或凭据恢复申请的短时一次性挑战。 |
| WebCredential | 绑定 User 后用于无游戏 Web 登录的密码哈希或未来 Passkey 公钥。 |
| Commit | 对一个逻辑世界快照及其元数据的不可变记录。 |
| Branch | 指向一条开发历史最新提交的可移动引用。 |
| Diff | 两个逻辑世界状态之间的结构化差异。 |
| Merge | 基于共同祖先组合两条开发历史的过程。 |
| Pull Request | 请求把一条分支合并到另一条分支的审查单元。 |
| Content-addressed | 以内容哈希作为对象标识，使相同内容可复用和校验。 |
| Tracking Profile | 决定哪些世界数据纳入版本管理的版本化策略。 |
| Opaque Payload | BlockGit 能原样保存和恢复、但缺少类型专属语义解释的数据。 |

## 附录 B：安全与许可证参考

- [NIST SP 800-63B：Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html)
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
- [SPDX：GPL-3.0-or-later](https://spdx.org/licenses/GPL-3.0-or-later.html)
