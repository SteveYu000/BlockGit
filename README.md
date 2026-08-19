# 讨论：设计一个面向 Minecraft 建筑协作的 Git 式版本管理 Mod

我想发起一个项目，尝试为 Minecraft 的建筑、红石机器、地图制作等场景实现一套真正适合多人协作的 **Git 式版本管理系统**。

目前已经有一些很有启发性的项目，例如 **Gitmatica、MCGit、Reden RVC**。它们已经证明“把 Git 的版本管理思想引入 Minecraft 建筑编辑”是可行的，但现有方案在多人协作、工作区隔离、变更归属、冲突处理等方面仍有不少可以继续完善的地方。

这个话题主要用于讨论项目的总体架构、已有项目的实现思路，以及一个新的实现应该如何取长补短。

## 一、为什么需要建筑版本管理

现在大型 Minecraft 建筑或红石工程的协作通常仍依赖：

- 手动保存多个 `.litematic`
- 定期备份
- WorldEdit schematic
- Litematica Schematic Projects
- CoreProtect 一类操作日志
- 玩家口头协调各自负责区域

这种方式能解决“备份”和“回滚”，但很难解决软件开发中 Git 已经解决的问题：

- 一个建筑长期存在多个版本
- 同时开发多个方案
- 查看某次修改具体改了什么
- 多个人独立修改后合并
- 只提交自己完成的部分
- 回退某次修改
- 将建筑托管到 GitHub/Gitea 等平台
- 在不同服务器或世界中 clone 同一个建筑
- 对建筑模块进行依赖管理

所以希望最终能形成类似：

```text
Minecraft World
      │
      ▼
 Working Tree
      │
      ▼
    Stage
      │
      ▼
    Commit
      │
 ┌────┴────┐
Branch A  Branch B
 │            │
 └────Merge───┘
      │
      ▼
 Git Remote
```

的工作方式。

## 二、现有项目参考

### 1. Gitmatica

Gitmatica 是目前我认为架构最完善的建筑 Git 实现之一。

它并不是直接把 `.litematic` 当成 Git 二进制文件提交，而是在 Git 和 Minecraft 之间增加了一层语义数据模型。

核心思路大致是：

```text
Minecraft 建筑
      │
      ▼
Semantic Capture
      │
      ▼
16×16×16 Semantic Chunk
      │
      ├─ trackedMask
      ├─ BlockState
      ├─ Block Entity
      └─ Entity
      │
      ▼
Content-addressed Objects
      │
      ▼
Git Commit
```

它使用真正的 Git/JGit 管理：

- Commit DAG
- Branch
- Merge Base
- Merge Commit
- Remote

Minecraft 本身的数据合并则由专门的 Semantic Merge Engine 完成。

例如：

```text
Base:
stone

Branch A:
gold

Branch B:
stone
```

可以自动合并成：

```text
gold
```

而：

```text
Base:
stone

Branch A:
gold

Branch B:
diamond
```

则会形成真正的方块级冲突。

它的一个非常好的设计是：

```text
fullHash
trackedHash
```

`fullHash` 用于保存完整可恢复数据，`trackedHash` 用于判断“从建筑版本管理角度是否发生了有意义变化”。

这说明它已经开始区分：

> 完整世界状态

和：

> 用户真正关心的建筑语义变化

另外 `trackedMask` 允许一个 16³ chunk 中只有部分方块属于项目，而不会简单地把整个包围盒都看成项目内容。

这些设计都非常值得参考。

### 2. MCGit

MCGit 使用了另一种非常直接的思路：

> 一个 Minecraft 方块对应一个 Git 文件。

例如：

```text
minecraft/overworld/x/y/z.snbt
```

文件内容保存 BlockState：

```text
{Name:"minecraft:stone"}
```

这样天然形成：

```text
坐标 = pathname
方块 = blob
建筑 = Git tree
```

于是不同玩家修改不同方块，本质上就是修改不同文件，Git 可以直接自动 merge。

它还有比较完整的 Git 使用体验：

- `git add`
- staging area
- commit
- status
- branch
- clone
- push
- pull
- remote

这使它非常接近传统 Git 的：

```text
Working Tree
→ Index
→ Commit
```

模型。

它的 relative origin 设计也很值得参考。

Git 中保存的是相对坐标，因此同一个建筑仓库可以：

```text
Alice:
origin = 100,64,100

Bob:
origin = 500,80,-300
```

而不产生版本差异。

不过“一方块一文件”也有明显问题：

- 大型建筑会产生大量小文件
- Git index 和文件系统压力很大
- 当前主要只保存 BlockState
- Block Entity / Entity 支持不足
- 同一个方块双方修改时只能形成普通文本冲突
- 缺少 Minecraft 语义冲突解决器

所以它最值得参考的是：

> Git 原生 Working Tree / Stage / Commit 工作流

而不是直接照搬它的存储格式。

### 3. Reden RVC

Reden RVC 的定位更偏向：

> 红石机器的 Git + IDE。

它的语义数据甚至包括：

```text
BlockState
Block Entity
Entity
Block Event
Scheduled Block Tick
Scheduled Fluid Tick
```

这对于红石工程尤其重要。

因为两个机器即使方块完全一样：

```text
BlockState 相同
```

如果 scheduled tick 状态不同，它们的实际运行行为也可能完全不同。

Reden 没有“一方块一文件”，也没有 Gitmatica 那样额外实现 content-addressed chunk store，而是把结构序列化为多个 Git-friendly 文本文件，例如：

```text
blocks.rvc
blockEntities.rvc
entities.rvc
blockEvents.rvc
blockScheduledTicks.rvc
fluidScheduledTicks.rvc
```

然后直接交给 Git/JGit 管理。

另外 Reden 已经开始探索：

```text
Region
Git Submodule
Package Manager
Debugger
Test
```

这种模式。

例如大型仓储：

```text
MegaStorage
├─ Filter
├─ Loader
├─ Sorter
└─ Display
```

未来可以把其中一些模块直接作为 Git Submodule。

这个设计非常适合参考“红石工程模块化”和“建筑组件依赖”。

## 三、现有方案最大的多人协作问题

Gitmatica 目前在多人服务器中有一个非常关键的问题：

> Git repository 是每个人自己的，但 Minecraft 世界中的 Working Tree 是所有人共享的。

例如：

```text
HEAD

Alice:
stone → stairs

Bob:
air → lamp
```

世界当前已经变成：

```text
Alice 修改
+
Bob 修改
```

Alice 此时保存版本，Gitmatica重新扫描整个 tracked area。

最终 commit 里会同时出现：

```text
Alice 的 stairs
Bob 的 lamp
```

但 commit author 可能只有 Alice。

系统不知道：

```text
哪个方块是谁修改的
```

因为 Gitmatica 当前主要记录：

```text
世界状态快照
```

而不是：

```text
玩家操作来源
```

这和普通 Git 有一个根本区别：

```text
普通 Git

Alice Working Tree
Bob Working Tree
```

是隔离的。

但 Minecraft 多人服务器：

```text
Alice ─┐
       ├─ 同一个物理建筑
Bob ───┘
```

共享同一个 Working Tree。

因此如果想真正支持多人建筑开发，就不能只实现 Git repository，还必须实现：

> Minecraft Workspace 模型。

## 四、项目核心设计：Workspace

希望将 Workspace 提升为一级概念：

```text
Workspace
├─ Project
├─ Repository
├─ Branch
├─ World
├─ Dimension
├─ Origin
├─ Tracked Area
├─ Owner
├─ Writers
├─ Lock Mode
└─ Dirty State
```

一个 Repository 可以有多个 Workspace。

例如：

```text
Castle Repository
│
├─ Workspace Main
│   ├─ branch: main
│   ├─ origin: 0,64,0
│   └─ team: builders
│
├─ Workspace Roof
│   ├─ branch: feature/roof
│   ├─ origin: 500,64,0
│   └─ owner: Alice
│
└─ Workspace Interior
    ├─ branch: feature/interior
    ├─ origin: 1000,64,0
    └─ owner: Bob
```

这实际上很接近：

```text
git worktree
```

在 Minecraft 中的对应物。

## 五、多人修改归属记录

另一个核心功能是：

> 记录每一次工作区变化是谁造成的。

但不应该简单设计成：

```text
这个方块属于 Alice
```

因为一个方块可能被多人连续修改。

更合理的是记录 Change Event / Transaction：

```text
ChangeTransaction
├─ actor
├─ timestamp
├─ cause
└─ changes[]
```

每个 change：

```text
BlockChange
├─ position
├─ before
└─ after
```

例如：

```text
stone
  ↓ Alice
stairs
  ↓ Bob
oak_stairs
  ↓ Alice
stone_brick_stairs
```

这样系统记录的是：

```text
谁产生了哪一次变化
```

而不是：

```text
这个方块永久属于谁
```

## 六、不能只记录 Place / Break

Minecraft 中世界变化并不只有玩家放置和破坏。

例如：

```text
玩家放置
玩家破坏
WorldEdit
/fill
/setblock
活塞
爆炸
液体
火焰
方块更新
其他 Mod
结构方块
```

所以应该设计：

```text
Actor
  ↓
Transaction
  ↓
Semantic Changes
```

例如 Alice 按按钮：

```text
Alice
↓
按钮状态变化
↓
红石变化
↓
活塞推动
↓
12 个方块变化
```

可以视作一次 transaction：

```text
actor = Alice
cause = INTERACTION
```

其中包含一组派生修改。

无法归属的变化可以记录成：

```text
actor = SYSTEM
```

例如：

```text
creeper explosion
自然液体更新
随机刻
```

这样不会伪造玩家归属。

## 七、Workspace Lock

变更归属适合正常多人协作，但有些时候用户确实需要：

> 一个稳定且不会被其他人修改的 Working Tree。

因此希望 Workspace 创建时可以使用：

```text
lock
```

例如：

```text
/workspace create castle-redesign --branch redesign --lock
```

Workspace：

```text
owner:
Alice

writers:
Alice
Bob

lock:
true
```

此时：

```text
Alice/Bob
→ 可以修改

Charlie
→ 尝试修改
→ 服务端拒绝
```

Lock 不建议设计成：

```text
一个玩家独占
```

而更适合做成 ACL：

```text
owner
writers
readers
```

并提供类似权限：

```text
WORKSPACE_CREATE
WORKSPACE_WRITE
WORKSPACE_LOCK
WORKSPACE_UNLOCK
WORKSPACE_COMMIT
WORKSPACE_CHECKOUT
WORKSPACE_MERGE
WORKSPACE_RESTORE
```

其中：

```text
checkout
restore
merge
```

应该要求更高权限，因为这些操作可能瞬间修改大量方块。

## 八、Lock 必须在服务端执行

如果 Lock 只是客户端功能：

```text
Alice:
显示 Locked
```

Bob 不安装这个 Mod：

```text
仍然可以直接放方块
```

因此多人协作模式最好采用：

```text
Client Mod
        │
        ▼
Server Companion
        │
        ├─ Workspace Registry
        ├─ ACL / Lock
        ├─ Change Tracker
        └─ Transaction Tracker
        │
        ▼
Minecraft World
```

Server Companion 应该成为工作区权限和变化归属的权威来源。

## 九、Lock 可以分为 EDIT_LOCK 和 FREEZE

这里还需要区分两个概念。

### EDIT_LOCK

阻止：

```text
未经授权玩家编辑
```

但允许：

```text
红石
活塞
液体
自然更新
```

正常运行。

适合：

```text
普通建筑协作
```

### FREEZE

阻止工作区发生任何未经允许的状态变化。

例如：

```text
爆炸
活塞
水
火
随机刻
```

都被冻结。

更适合：

```text
红石归档
稳定重现
测试环境
```

这两个模式最好分开。

## 十、引入真正的 Minecraft Staging Area

现有 Gitmatica 比较接近：

```text
Save Snapshot
```

但如果已经有了玩家变化归属，那么完全可以进一步实现真正的：

```text
Working Tree
Index
HEAD
```

三态模型。

例如当前世界：

```text
Alice:
A → gold

Bob:
B → diamond
```

可以只 Stage Alice：

```text
HEAD:
A = stone
B = stone

Index:
A = gold
B = stone

Working Tree:
A = gold
B = diamond
```

Commit Alice 以后：

```text
HEAD:
A = gold
B = stone
```

世界仍然：

```text
A = gold
B = diamond
```

于是：

```text
Bob 的修改仍然是 unstaged change
```

这和真正 Git 的语义完全一致。

可以支持：

```text
stage by actor
stage by area
stage by transaction
stage individual change
```

甚至做 Minecraft 版本的：

```text
git add -p
```

## 十一、空间化 Git Status

Minecraft 不应该只显示文本状态。

可以使用 Litematica 风格投影：

```text
绿色
= staged

黄色
= unstaged

紫色
= other actor

红色
= conflict
```

同时显示：

```text
Workspace: Castle
Branch: feature/roof

Changes to be committed:

Alice
+128
-17
~43

Changes not staged:

Bob
+32
~8

System
~3
```

这样可以直接在三维世界里理解 Git 状态。

## 十二、版本数据与 Change Log 必须分离

这里非常重要。

Change Log：

```text
谁
什么时候
做了什么
```

适合：

```text
Attribution
Staging
Audit
Undo
```

但不能把它当成版本库的唯一真相来源。

原因是：

- 事件可能漏掉
- 其他 Mod 可能绕过 Hook
- 服务器可能崩溃
- 世界状态可能被外部工具修改
- 服务端升级可能导致事件追踪失效

所以建议采用：

```text
Semantic Snapshot
= Source of Truth

Change Log
= Attribution / Staging Metadata
```

Commit 前仍然重新扫描 Workspace：

```text
HEAD
+
Stage
+
Current World
```

并验证当前语义状态。

也就是说：

> Gitmatica 式 semantic snapshot 保证版本数据正确，Change Tracker 只用于解释这些变化来自哪里。

## 十三、建议的整体架构

目前我比较倾向：

```text
Minecraft Git
│
├─ Repository Layer
│   ├─ Git/JGit
│   ├─ Commit
│   ├─ Branch
│   ├─ Merge Base
│   ├─ Remote
│   └─ GitHub/Gitea
│
├─ Semantic Storage
│   ├─ BlockState
│   ├─ Block Entity
│   ├─ Entity
│   ├─ trackedMask
│   └─ content-addressed chunks
│
├─ Semantic Merge
│   ├─ Base
│   ├─ Ours
│   ├─ Theirs
│   └─ voxel-level conflict
│
├─ Workspace Manager
│   ├─ Repository
│   ├─ Branch
│   ├─ Origin
│   ├─ World/Dimension
│   ├─ ACL
│   └─ Lock
│
├─ Change Tracker
│   ├─ Actor
│   ├─ Transaction
│   ├─ Cause
│   ├─ Before
│   └─ After
│
├─ Staging Area
│   ├─ Stage by actor
│   ├─ Stage by area
│   ├─ Stage by transaction
│   └─ Stage individual changes
│
└─ Client UI
    ├─ Status Overlay
    ├─ Diff Viewer
    ├─ Branch Graph
    ├─ Commit UI
    └─ Conflict Resolver
```

其中大体可以理解为：

```text
Gitmatica
提供：
Semantic Storage
Semantic Diff
Semantic Merge

MCGit
提供：
Working Tree
Stage
Commit
Remote
Relative Origin 思路

Reden RVC
提供：
Structure
Region
Submodule
Redstone Runtime State
Package Manager 思路

新项目
重点补：
Workspace
Actor Attribution
Transaction Tracking
ACL / Lock
多人协作
```

## 十四、未来还可以继续扩展

### 三维 Conflict Resolver

发生：

```text
Base:
stone

Ours:
gold

Theirs:
diamond
```

时，在世界中直接投影：

```text
红色 = conflict
```

玩家点击冲突方块：

```text
Use Base
Use Ours
Use Theirs
Manual
```

甚至允许逐块解决。

### Blame

实现 Minecraft 版：

```text
git blame
```

例如看一个方块：

```text
Block:
minecraft:piston

Introduced by:
Alice

Commit:
a13f9d2

Message:
重新设计入口机构
```

这里的长期归属应该来自 commit history，而不是临时 Change Log。

### Region / Module

大型建筑可以拆成：

```text
Castle
├─ MainHall
├─ Tower
├─ Gate
└─ RedstoneDoor
```

其中某些部分甚至可以作为独立 repository：

```text
RedstoneDoor
→ Git Submodule
```

### Package Manager

未来可以形成：

```text
Building Package
Redstone Module
Decoration Library
Machine Dependency
```

类似 Reden 规划中的 RVC Package Manager。

## 十五、项目目标

本项目目标是：

1. **为 Minecraft 建筑、地图制作和红石工程建立一套真正适合多人开发的分布式版本管理系统。**

希望最终能够做到：

```text
建筑可以像代码一样：

clone
edit
stage
commit
branch
diff
merge
revert
blame
push
pull
review
```

同时保留 Minecraft 自身的三维空间、方块语义和多人实时协作特点。

2. **提供一个web管理平台，管理协作者权限，处理pr，统计贡献等。**
这样对于大型工程比较方便管理和统计，例如校区还原项目这种。
