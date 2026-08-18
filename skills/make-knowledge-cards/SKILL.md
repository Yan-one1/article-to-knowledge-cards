---
name: make-knowledge-cards
description: Convert a user-pasted article or a local Markdown (.md/.markdown) or plain-text (.txt) file into 5–8 concise knowledge cards for learning and review. Use when the user asks to extract key ideas, make study cards, summarize an article as cards, or create self-test questions from supported text input. Do not use for web pages, PDFs, Anki exports, graphical interfaces, or unsupported file formats.
---

# 制作知识卡片

将输入压缩成可独立复习的卡片，而不是逐段改写摘要。只使用用户提供的原文。

## 处理输入

1. 接受直接粘贴的文章，或读取用户指定的本地 `.md`、`.markdown`、`.txt` 文件。
2. 若输入是网页、PDF、Anki 数据或要求图形界面，说明当前不支持，并请用户提供文章文本或受支持的本地文件。
3. 识别文章主题、论点、关键定义、因果关系、步骤、限制条件和可迁移的方法；忽略寒暄、重复表述、装饰性案例和与主题无关的细节。

## 提炼规则

- 先列出候选知识点，再合并语义相同或互为重复的候选项。
- 每张卡片只解释一个可独立回答的知识点。不要把定义、流程和例外条件硬塞进同一张卡片；必要时拆分。
- 优先保留理解全文所必需、可复习、能区分重要概念的内容；不按段落平均分配卡片。
- 保留原文的限定语、条件和不确定性。不得补充原文没有的事实、机制、数据、背景或结论。
- 例子只能改写或压缩原文已有的例子；若原文没有合适例子，改用可由原文回答的自测问题。
- 目标为 5–8 张。仅在原文确有足够且彼此不同的重要知识点时达到该范围；信息不足时输出更少卡片，并简短说明原因。

## 输出格式

先给出一行 `知识卡片（共 N 张）`，然后按以下模板输出。不要额外加入与原文无关的延伸阅读或建议。

```markdown
### 1. 标题

- 核心知识：一句可复习的关键结论、定义或规则。
- 简明解释：用 1–3 句说明它的含义、条件或作用。
- 例子/自测：原文中的简短例子；若没有，写一个可由原文回答的问题。
```

标题应具体、可区分，避免使用“要点一”“重要概念”等泛称。核心知识应尽量可脱离上下文理解；解释和例子不得重复其他卡片的主要内容。

## 完成前检查

- 检查每一张卡片能否指向原文的明确内容；无法指向时删除或改写。
- 检查相邻卡片是否讲同一件事；若是，合并或保留信息更完整的一张。
- 检查卡片数量是否由信息密度决定，而非由目标数量决定。
