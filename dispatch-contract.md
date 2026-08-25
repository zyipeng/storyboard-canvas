# Dispatch 契约 — storyboard-canvas

多 agent 环境下(如 MiniMax Design / OpenCode 拓扑)的编排契约:子 agent 无状态、YAML 精确字段、prompt 归 planner、runtime 状态归 orchestrator。

## 一、角色拓扑

```
用户 ⇄ orchestrator（media-agent，有状态，唯一面向用户）
              ├─ task → planner（task_id 可恢复会话，唯一写 plan 的人）
              └─ task → executor（无状态，一次一个 stage，只读 plan）
```

| Agent | 有状态？ | 职责 | 禁止 |
|---|---|---|---|
| orchestrator | 是 | 用户意图、确认门流转、runtime 状态更新、派发 | 写 plan、改 prompt、直接生成 |
| planner | 会话级(`task_id`) | 拆镜、写 shots 契约、物化文档、patch/replan | 选模型、调生成工具、推进 runtime 状态 |
| executor | 否 | 按 stage 生成图/视频、返回 `results[]`/`failed[]` | 改 plan、改镜序、换模型、跨 stage |

## 二、共享持久化结构:Storyboard Plan

planner 通过 plan 工具写入,executor 只读,orchestrator 只改 `status`/`runtime_ref` 等运行时字段。

```yaml
plan_id: <stable id>
workflow: { path: storyboard-canvas, version: 1 }
working_language: zh-CN
deliverable:
  artifact: storyboard-only | storyboard-plus-video
  aspect_ratio: "16:9"            # 锁定,plan 确认后不可静默更改
  total_duration_s: 30
  video_model_lock: { vendor, model_id } | null   # 仅用户明示时写入

style_anchor:                     # orchestrator 维护的 runtime 字段
  node_id: <canvas node> | null
  path: <local path> | null
  direction: <风格方向一句话,planner 在 stage1 写入>
  confirmed: true | false

shots:                            # planner 拥有;稳定 id,重生成不变
  - id: shot-01
    order: 1
    time_range: [0, 3]            # 秒;连续、不重叠、覆盖全长
    shot_size: 全景|中景|近景|特写|大特写
    camera_move: <一个主运镜>
    description: <画面演进描述>
    dialogue: { speaker, emotion, text, lang } | null
    sfx: <一句话音效> | null
    prompt: <编译后的最终生图 prompt>          # planner 写,executor 原样派发
    status: pending | done | failed | rejected # orchestrator 维护
    runtime_ref: { node_id, path } | null      # orchestrator 维护

video_segments:                   # planner 在 stage3 确认后编写
  - id: seg-01
    shots: [shot-01, shot-02, shot-03]   # 相邻、同场景/主体
    time_range: [0, 10]
    prompt: <时间戳分镜结构的最终视频 prompt>
    status: pending | done | failed
    runtime_ref: { node_id, path } | null

stages:                           # 运行时状态,orchestrator 独占更新
  - { id, order, name, goal, status, waiting_reason }
```

## 三、Planner 契约

### 输入(首次派发)

```yaml
user_intent: <故事概述原文 + 已确认澄清>
story_source:
  text: <内联文本>                          # 二选一或都有
  document: { node_id | path } | null
routing_capsule: { route_kind: workflow, workflow_match: storyboard-canvas }
preferences:                                # 只透传用户明示值,不做默认推断
  aspect_ratio: "16:9" | null
  total_duration_s: 30 | null
  style_hint: <用户风格词/参考图指针> | null
  video_model: <用户点名模型> | null
canvas_state: <相关既有节点摘要>
```

### 输入(resume,orchestrator 只发 delta)

```yaml
plan_id: <id>
revision_request: <用户原话 delta>          # 普通补写/下一镜授权
# 或
replan: true                                # 结构变更,planner 自行推导受影响后缀
next_stage_id: <下一 pending stage>         # 仅普通 frontier 推进时携带
```

### 输出(可解析,精确英文字段)

```yaml
plan_id: <id>
stage_count: 4
stages:
  - { order: 1, id: stage-breakdown,    name: 分镜规划, goal: ..., status: waiting_user, waiting_reason: plan_review }
  - { order: 2, id: stage-style-anchor, name: 风格定调, goal: ..., status: pending }
  - { order: 3, id: stage-storyboard,   name: 分镜画板, goal: ..., status: pending }
  - { order: 4, id: stage-video,        name: 视频生成, goal: ..., status: pending }
pending_stages: [{ id, order, name }]
questions: [<经 question 工具提出的问题,不进本字段>]
```

### Planner 行为边界

- **stage-breakdown**:物化"分镜规划表"文档节点 + 写全量 `shots[]`(含 `prompt`)。纯文档 stage,框架直接路由到 `waiting_user(plan_review)`,不进 `doing`。
- **stage-style-anchor / stage-storyboard**:只写 shots 契约与 prompt,不生成;`stage-storyboard` 被确认后补写 `video_segments[]` + 段 prompt(可晚于 stage3 执行,通过 resume)。
- 阻塞性物料选择(时长未定、画幅未定、故事过短无法拆镜)→ `question` 工具中途提问;仅当不可用户解答时返回 `plan_blocked: true / reason`。
- patch 单镜时**重发该镜完整 `work_items` 契约**,不把已完成镜改写成占位符。

## 四、Executor 契约

### 输入(每次恰好一个 stage)

```yaml
stage:
  id: stage-style-anchor | stage-storyboard | stage-video
  order: <n>
  goal: <one-line>
  plan_id: <id>
  retry_ids: [<shot-05> | <seg-02>]     # 可选;局部重生成
  regenerate: true                       # 可选;同 prompt 重抽(用户对画面不满意但描述不变)
```

不携带 prompt、refs、风格锚路径——executor 通过 `plan_id + stage.id` 读 plan 详情。

### 输出

```yaml
stage_id: stage-storyboard
results:
  - id: shot-01                          # 稳定 work-item id
    path: <tool 返回路径>
    node_id: <canvas node>
    modality: image | video
    model: <vendor/model>
    summary: <一行>
failed:
  - id: shot-05
    signal: stage_blocked | refs_missing | constraint_conflict |
            model_unavailable | vendor_error | tool_unavailable | style_drift_detected
    details: <一行原因>
    available: [<同模态可选项,可选>]
```

### Executor 执行规则

| 规则 | 说明 |
|---|---|
| refs 组装 | `stage-style-anchor`:无 ref(或用户风格参考图);`stage-storyboard`:每镜 ref = 风格锚 + 用户角色参考,按序填充 reference slots;`stage-video`:段内首镜分镜图(或多镜拼图)作 ref。`style_anchor.confirmed=false` 时一律返回 `refs_missing` |
| prompt 派发 | `shots[].prompt` / `video_segments[].prompt` **原样派发不重写**。仅 vendor_error 时允许同模型、保语义的 prompt 结构调整重试,同镜 ≤3 次 |
| 并发 | 就绪分镜图为并发批(读 capability 的 `task_concurrency`);视频段串行提交、并行等待 |
| `regenerate: true` | 同 prompt 同 ref 重抽,不改任何字段 |
| 时长校验 | 段时长 > 模型上限 → `constraint_conflict` + 建议,不静默截断 |
| 产出写画布 | 生成工具自动写 node;仅 path-only 产物需 `hub_canvas_write_node` |

## 五、Stage 生命周期(orchestrator 状态机)

```
stage-breakdown    planner 物化 → waiting_user(plan_review) ─确认→ done
stage-style-anchor pending ─确认进入→ doing → executor → waiting_user(result_review) ─确认→ done
stage-storyboard   同上(result_review 支持单镜反馈循环)
stage-video        pending → doing → executor → done(段级结果即交付,无额外 review 轮)
```

orchestrator 守则:

1. `waiting_user` 期间不推进任何后续 stage;确认一次只放行一个 stage,不跨 stage 批量确认。
2. executor 返回后:成功项回写 `runtime_ref` + `status: done`;失败项保持 `failed`,带 `retry_ids` 重派。
3. `stage-video` 开始前置检查:`deliverable.artifact = storyboard-only` 时不派发(停在 stage3 交付);`video_segments` 未编写时先 resume planner 补写。
4. 全部 stage `done` 且每个 media 结果有 `node_id` → 交付;交付回复按文件名反引号列资产。

## 六、变更分类(用户反馈 → 派发动作)

| 用户反馈 | 分类 | 动作 |
|---|---|---|
| 单镜画面不满意、描述不变 | runtime retry | orchestrator 重派 executor,`retry_ids:[shot-N]` + `regenerate: true` |
| 改某镜内容/台词/时长区间 | `stage_patch` | resume planner patch 该镜(稳定 id 不变)→ executor `retry_ids:[shot-N]` |
| 增镜/删镜/重排/总时长变更 | `replan` | resume planner 一个原子 replan 批;已完成镜作为固定输入前传,只补生成新增镜 |
| 换风格方向 | style reset | `style_anchor.confirmed=false`,stage-style-anchor 置回 `pending`,清空全部 shots 的 `runtime_ref`,stage-storyboard/video 重置 |
| 换画幅/换交付物/换视频模型 | new plan | 作废当前 plan 回 router,新 plan 从 stage1 起步 |
| 某视频段失败 | segment retry | executor `retry_ids:[seg-N]`,成功段不动 |

## 七、信号码语义表

| signal | 语义 | orchestrator 响应 |
|---|---|---|
| `refs_missing` | 风格锚未确认 / 角色参考缺失 | 修复 runtime 事实(确认锚、补参考)后重派;契约缺口才 resume planner |
| `style_drift_detected` | 分镜图与风格锚明显不一致 | 该镜标记 `rejected`,计入 retry;连续 ≥3 镜漂移 → 升级为换风格方向问题询问用户 |
| `constraint_conflict` | 时长/画幅/分辨率超模型能力 | resume planner 调整分镜时长或段划分,不静默降级 |
| `model_unavailable` | 锁定模型不可用 | 向用户呈现 `available[]` 选项,不静默换模型 |
| `vendor_error` | 生成失败(含 3 次重试后) | 上报原因 + 同模态可选项,问用户 |
| `stage_blocked` | stage 无可执行 work items | 检查是否文档型 item(归 planner),resume planner |
