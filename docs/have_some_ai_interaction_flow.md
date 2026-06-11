# 整点艾完整交互流程图

本文档是 research journal 用流程图底稿。目标不是把所有 API 调用画成工程图，而是说明：观众看到的互动体验，如何由控制页、语音链路、本地状态机、LLM 辅助判断、规则分配和只读展示页共同生产出来。

当前 FigJam 初版：

- [Have Some Ai interaction flow FigJam](https://www.figma.com/board/u4Q5BudqPoeKHiozek80w6)

FigJam 文件内包含三张图：

1. `Have Some Ai audience journey`
2. `Have Some Ai system responsibility swimlanes`
3. `Have Some Ai authority and safety boundaries`

## 依据与边界

当前流程以 `docs/HAVE_SOME_AI_STRUCTURE.md`、`src/have_some_ai/conversation.py`、`src/have_some_ai/interfaces/api.py` 为准。`docs/APP_FLOW.md` 属于早期 Conscious Entity 概念流程，只作为背景，不直接代表整点艾现场主流程。

关键边界：

- `/` 控制页是唯一真实操作面：创建观众、请求麦克风、连接 `conversation-stream`、推进 `ConversationOrchestrator`、触发 ASR/TTS、写入答案、分配食物和操作工作人员队列。
- `/display` 与 `/particle-display` 是只读展示面：只读取 `display-state`，展示 AI 字幕、当前题目、最终食物结果或粒子身体状态。
- 豆包只负责 ASR/TTS，不生成店主逻辑、不判断 A/B、不分配食物。
- 文本 LLM 只辅助 Food Gate 歧义入口、正式题 answer/chitchat + A/B/unclear judge、以及有限闲聊话术；最终食物必须来自 `ScoringEngine`。
- 非吃饭聊天、不吃聊天、正式题 chitchat、noise、unclear_speech 都不得写入正式答案；只有两道正式题 accepted A/B 能进入食物分配。

## 可视化工具评估

推荐工作流：**Mermaid 底稿 + FigJam/Figma 精修**。

- **FigJam/Figma**：适合作为最终 journal 图，因为它能人工调整布局、分区、颜色和叙事重点，也便于给老师展示。参考：[FigJam AI diagrams](https://help.figma.com/hc/en-us/articles/18706554628119-Make-boards-and-diagrams-with-FigJam-AI)、[FigJam diagramming tool](https://www.figma.com/figjam/diagramming-tool/)。
- **Mermaid**：适合放进仓库长期维护，能用文本 diff 追踪流程变化，再导入或重生成 FigJam。参考：[Mermaid syntax reference](https://mermaid.js.org/intro/syntax-reference.html)。
- **D2**：适合 code-first 生成更漂亮的 SVG/PDF，但对当前“给老师看、需要人工排版”的 FigJam 目标来说多一层工具链。参考：[D2 docs](https://d2lang.com/)。
- **Graphviz**：适合大型工程依赖图和自动布局，但这张图需要研究叙事和观众路径可读性，不作为优先方案。参考：[Graphviz dot](https://graphviz.org/docs/layouts/dot/)。

## 主体验流程

这张图回答：观众从被唤醒到结束，可能经历哪些路径。

```mermaid
flowchart LR
  A(["Wake trigger: hardware New button or control page New"]) --> B["Control page creates anonymous participant and public code"]
  B --> C["Language Gate asks Chinese or English"]
  C -->|"Chinese or clear Chinese"| D["Set response_language zh"]
  C -->|"English or clear English"| E["Set response_language en"]
  C -->|"unclear speech"| C
  D --> F["Food Gate opener and question: eat or talk"]
  E --> F
  F -->|"WANT_FOOD"| G["Draw two formal questions from YAML"]
  F -->|"WANT_CHAT"| H["talk_only_chat: up to 3 turns"]
  F -->|"NO_FOOD"| I["not_eating_chat: up to 3 turns"]
  F -->|"unclear or noise"| F
  H -->|"turn 1 to 2"| H
  H -->|"turn 3"| Z["End session and delete transient participant"]
  I -->|"turn 1 to 2"| I
  I -->|"turn 3"| Z
  G --> J["Formal question 1 shown with A and B choices"]
  J -->|"accepted A or B"| K["Formal question 2 shown with A and B choices"]
  J -->|"unclear or repeat"| J
  J -->|"chitchat turn 1 to 2"| J
  J -->|"chitchat turn 3: pull back to question"| J
  J -->|"cancel"| Z
  K -->|"accepted A or B"| L["ScoringEngine maps two answers to food"]
  K -->|"unclear or repeat"| K
  K -->|"chitchat turn 1 to 2"| K
  K -->|"chitchat turn 3: pull back to question"| K
  K -->|"cancel"| Z
  L --> M{"Food result"}
  M --> N["soup"]
  M --> O["salad"]
  M --> P["aimiao_soup"]
  M --> Q["aimiao_salad"]
  N --> R["Assignment enters staff queue"]
  O --> R
  P --> R
  Q --> R
  R --> S["Shopkeeper speaks public code and food"]
  S --> T["post_assignment_chat: up to 2 extra turns"]
  T -->|"turn 1 to 2"| T
  T -->|"turn 3 or no more input"| Z
  B --> U["15 seconds audience silence while waiting"]
  U --> V["Control page stops voice resources"]
  V --> W["Display returns to wake prompt"]
```

## 系统责任泳道

这张图回答：同一个观众动作，分别由哪些系统层承担。

```mermaid
flowchart LR
  subgraph Audience["Audience visible experience"]
    A1["Press button or operator starts New"] --> A2["Hear shopkeeper greeting"]
    A2 --> A3["Choose language"]
    A3 --> A4["Answer Food Gate"]
    A4 --> A5["Either chat or answer two formal questions"]
    A5 --> A6["Receive food result and public code"]
  end

  subgraph Control["Control page: only real operation surface"]
    C1["POST participants"] --> C2["Open microphone with getUserMedia"]
    C2 --> C3["Connect local conversation-stream"]
    C3 --> C4["Send PCM16 16k mono audio"]
    C4 --> C5["Receive TTS PCM24k and play"]
    C5 --> C6["Sync display-state text and speaking signal"]
    C2 --> C7["15 second silence timer while waiting"]
    C7 --> C8["Stop voice resources and return to wake state"]
  end

  subgraph Voice["Voice providers"]
    V1["Doubao ASR receives audio only"] --> V2["ASR final transcript"]
    V3["Doubao TTS speaks text only"] --> V4["Audio frames to browser"]
    V5["AIHubMix file STT fallback"]
  end

  subgraph Backend["Local backend decision core"]
    B1["ConversationOrchestrator owns stage"] --> B2["LanguageGateRouter chooses zh or en"]
    B2 --> B3["FoodGateRouter plus optional LLM ambiguity classifier"]
    B3 --> B4["FormalTurnRouter plus RubricInterpreter"]
    B4 --> B5["Only accepted A or B writes formal answer"]
    B5 --> B6["ScoringEngine maps two answers to food"]
    B6 --> B7["Repository writes assignment and staff queue"]
    B1 --> B8["ShopkeeperReplyService creates reply text"]
  end

  subgraph Display["Read-only display surfaces"]
    D1["display reads display-state"] --> D2["Show AI subtitle, question, result"]
    D3["particle-display reads display-state"] --> D4["Show particle body and same text contract"]
    D5["Wake button uses BroadcastChannel only when same browser origin"]
  end

  subgraph Staff["Staff food handling"]
    S1["Staff queue pending"] --> S2["preparing"] --> S3["served"]
  end

  A1 --> C1
  C3 --> V1
  V2 --> B1
  B8 --> V3
  V4 --> C5
  C6 --> D1
  C6 --> D3
  B7 --> S1
  B6 --> A6
  C8 --> D1
```

## 权威与安全边界

这张图回答：什么组件有权做什么，以及哪些捷径被明确禁止。

```mermaid
flowchart LR
  subgraph Allowed["Authority boundaries"]
    A1["LanguageGateRouter may choose zh or en"]
    A2["FoodGateIntentInterpreter may classify only Food Gate ambiguity"]
    A3["RubricInterpreter may map formal answer or chitchat"]
    A4["ScoringEngine alone maps accepted answers to food"]
    A5["ShopkeeperReplyService may write audible reply text only"]
    A6["Control page alone starts mic and conversation-stream"]
    A7["Display pages read display-state only"]
    A8["Staff queue updates preparing or served"]
  end

  subgraph Forbidden["Forbidden shortcuts"]
    F1["Voice provider must not generate shopkeeper logic"]
    F2["LLM must not decide final food name"]
    F3["Chitchat must not write meal_answers"]
    F4["Display must not request microphone"]
    F5["Display must not open conversation-stream"]
    F6["Display must not write database or advance state"]
    F7["Food Gate must not score A or B"]
  end

  A2 -->|"routes only"| A5
  A3 -->|"accepted A or B only"| A4
  A4 -->|"soup, salad, aimiao_soup, aimiao_salad"| A8
  A5 -->|"text to speak"| A6
  A6 -->|"display-state"| A7
  F1 -."blocked by architecture".-> A6
  F2 -."blocked by ScoringEngine".-> A4
  F3 -."blocked by chat mode boundary".-> A3
  F4 -."read-only boundary".-> A7
  F5 -."read-only boundary".-> A7
  F6 -."read-only boundary".-> A7
  F7 -."entry boundary".-> A2
```

## Journal 排版建议

- 左侧放“主体验流程”，给读者 30 秒内理解观众路径。
- 中间放“系统责任泳道”，说明体验不是单一聊天机器人，而是多层边界共同运作。
- 右侧放“权威与安全边界”，突出作品的技术伦理位置：模型可以说话和辅助判断，但不能决定食物。
- 底部单独列异常出口：unclear/noise 重问、cancel、15 秒静默回待机、非吃饭聊天 3 回合结束、出餐后第 3 次追问结束。

