# Storyboard Canvas(分镜画板)

[English](./README_EN.md) | 简体中文

一个用于 AI Agent 的**分镜画板 Skill**:用户只需给一段故事概述,Agent 即可完成"故事理解 → 风格定调 → 分镜画板 → 视频生成"的完整工作流,每个阶段设用户确认门,风格与角色跨镜头一致,支持单镜级局部重试。

灵感来自小云雀 Seedance 2.5 的分镜画板能力与 MiniMax Design 的多 agent 编排架构,可作为 TRAE / OpenCode / MiniMax Design 类环境的可插拔 skill。

## 核心特性

- **四阶段流程,三道确认门** — 规划确认 → 风格确认 → 分镜确认,风格跑偏在 1 张图时就被拦截,不做全量返工
- **风格锚(Style Anchor)机制** — 先生成 1 张风格参考图,确认后作为所有分镜图的第一参考,全局视觉一致
- **单镜级局部重试** — 第 N 镜不满意只重生成第 N 镜,其余不动;反馈自动分类(regenerate / stage_patch / replan / style reset / new plan)
- **时间戳分镜结构** — 分镜表字段(镜号、时间区间、景别、运镜、台词、音效)与视频 prompt 一一对应,可机械编译,遵循 Seedance 时间戳控制最佳实践(区间连续不重叠、内容密度适中)
- **两种交付模式** — 逐镜单图(可精修)或九宫格故事板(整板节奏一目了然,可直接作为视频参考图)
- **多 agent dispatch 契约** — 附带 orchestrator / planner / executor 三角色的输入输出 schema,可直接对接多 agent 框架

## 流程

```
故事概述
   │
   ▼
Stage 1 故事理解与拆镜规划 ──► [确认门①:分镜规划表]
   │
   ▼
Stage 2 风格参考图(风格锚)──► [确认门②:风格方向]
   │
   ▼
Stage 3 分镜画板(逐镜单图 / 九宫格)──► [确认门③:分镜板,支持单镜反馈]
   │
   ▼
Stage 4 视频生成(分镜图作 ref,时间戳 prompt,按段生成合并)
```

## 仓库结构

```
storyboard-canvas/
├── SKILL.md              # Skill 本体:四阶段流程 + 一致性规则 + 边界(直接安装这个)
├── dispatch-contract.md  # 多 agent 编排契约:planner/executor 输入输出 schema + 状态机
├── README.md             # 中文说明
├── README_EN.md          # 英文说明
└── LICENSE               # MIT
```

## 安装

### TRAE

把 `SKILL.md` 放入工作区 skill 目录(若无则创建):

```
<你的工作区>/.trae/skills/storyboard-canvas/SKILL.md
```

```bash
git clone https://github.com/zyipeng/storyboard-canvas.git
mkdir -p .trae/skills
cp -r storyboard-canvas/. .trae/skills/storyboard-canvas/
```

安装后在对话中说"给这个故事做分镜"之类的话即可触发。

### 多 agent 环境(MiniMax Design / OpenCode 拓扑)

1. `SKILL.md` 放入 `skills/storyboard-canvas/`
2. `dispatch-contract.md` 提供 orchestrator/planner/executor 三角色的派发契约:
   - planner 拥有分镜表(shots)与全部 prompt 编写
   - executor 无状态,一次一个 stage,prompt 原样派发
   - orchestrator 独占 runtime 状态与确认门流转

## 使用示例

```
用户:帮我给这个故事做分镜:深夜教室里,男孩抱着小猫躲在讲台后,
     教导主任拿手电筒巡查,最后男孩被拍到肩膀……惊悚风格,30秒。

Agent(Stage 1):输出分镜规划表(10 镜 / 30s / 16:9,含每镜时长与节奏)
用户:确认,第三镜可以再长一点
Agent(Stage 2):生成 1 张风格参考图(冷蓝调深夜教室)→ 用户确认
Agent(Stage 3):逐镜生成 10 张分镜图(风格锚作 ref)
用户:第 6 镜重画,别的都好
Agent:只重新生成 shot-06
Agent(Stage 4):确认后按 3 段生成视频(每段分镜图为 ref,时间戳 prompt),合并交付
```

## 设计依据

| 决策 | 来源 |
|---|---|
| 风格图作为独立确认门 | LTX Studio "budget is protected at shot breakdown";风格是全局决策,失败成本必须前移 |
| 资产锚点跨镜复用 | LTX Elements / 小镜故事板资产库 / 小云雀角色参考机制 |
| 时间戳分镜结构 | Seedance 2.5 官方手册:按秒写分镜、区间连续、密度警告 |
| 反馈三级分类 | MiniMax Design 的 stage_patch / replan / new plan 变更拓扑 |
| 确认版分镜锁定 | MiniMax Design 的 model-lock / source-approval lock 思想 |

## License

[MIT](./LICENSE)
