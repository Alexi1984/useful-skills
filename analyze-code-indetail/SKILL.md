---
name: analyze-code-indetail
description: Turn source code into beginner-friendly teaching material with inline, statement-adjacent comments and structured walkthroughs. Use when Codex needs to explain an unfamiliar codebase, annotate files for learning, rewrite code into a study version, add comments that explain each important variable and function, or teach a project step by step to a novice.
---

# Analyze Code Indetail

Turn existing code into a study version that is easy for a beginner to read.

## Workflow

1. Read the real file before explaining it.
2. Identify the file's role in the project before diving into line details.
3. Before explaining or annotating a symbol, inspect the related project files that define it, call it, or consume its result. Do not explain from a single Python file when the meaning depends on helpers, callers, configs, or library source available in the environment.
4. Explain code in execution order, not just top-to-bottom mechanically.
5. Prefer statement-adjacent inline comments over large comment blocks.
6. Explain every meaningful variable, function, return value, and data flow edge.
7. Preserve behavior exactly when editing learning comments into files.
8. Keep comments dense with meaning but still readable.

## File Selection Order

When the user wants to learn a codebase, teach files in this order unless the user overrides it:

1. Entry file such as `main.py`, `app.py`, or CLI bootstrap.
2. Main controller or orchestration file.
3. Core interface or protocol layers.
4. Perception / parsing / input-building modules.
5. Planning / execution / side-effect modules.
6. Utility modules only after their callers are understood.

When the project is already under discussion, continue from the most natural next dependency rather than jumping randomly.

## Comment Style

Use inline comments on the same line whenever practical.

Preferred:

```python
cfg = Config()  # cfg: global configuration object used by the whole pipeline.
```

Also acceptable when the line is too long or the explanation needs one short follow-up line:

```python
decision = self.vlm.make_decision(...)  # decision: standardized action dict returned by the VLM layer.
# It usually contains action, target_index, reasoning, and confidence.
```

Avoid large detached blocks that force the reader to visually match comments back to code.

Avoid low-value comments like:

```python
x = 1  # assign 1 to x
```

## What To Explain

For each function, explain:

- What the function does in the system.
- Its inputs.
- Its outputs.
- Why it exists.
- What important side effects it has.
- Which later code paths consume its result.

For each important variable, explain:

- What the value represents.
- Whether it is local state, shared state, model input, model output, or configuration.
- Why this variable exists in this spot instead of being omitted.
- How it is used later.

For each transformation, explain:

- What changed.
- Why the transformation is needed.
- What format the data had before and after.

## Depth Calibration

Default to detailed beginner-friendly annotation.

When explaining code, make each comment answer four things whenever relevant: what this line/function/variable is, what it represents, why it exists here, and how its result is used later. Be detailed and beginner-friendly, but keep comments high-signal: explain the purpose and effect of each non-trivial line rather than mechanically paraphrasing syntax.

When the learner is not deeply familiar with the project, explain every non-trivial variable, function call, return value, and data-format transition in place. Do not skip explanation just because the line looks short. If a line constructs an object, calls a helper, or moves data between formats, say exactly what the value is, why that helper is used, and how the result is used later.

Explain especially carefully when the code contains:

- Inheritance or abstract interfaces.
- Tensor/model inputs and outputs.
- Geometry or coordinate transforms.
- Serialization or parsing.
- Framework lifecycle hooks.
- Nested data structures.
- Implicit conventions such as indices, masks, or cached state.

Compress commentary only for truly obvious syntax.

## Teaching Output Pattern

When responding in chat, prefer this order:

1. One-sentence role of the file.
2. Annotated code or annotated excerpt.
3. Short recap of the key ideas the learner should retain.

When the user explicitly asks to write comments into files, edit the real file in place and preserve runnable behavior.

## Safety Rules

- Do not change logic while adding teaching comments unless the user also asked for a fix.
- Do not invent behavior; infer only when the code supports it.
- If a symbol is unclear, say so and point to the next file that resolves it.
- When comments risk becoming noisy, prioritize variables, function boundaries, and non-obvious transformations.
- Keep comments in the same language the user is using unless asked otherwise.

## Typical Triggers

This skill is a strong fit for requests like:

- "把这段代码讲明白"
- "给这个项目写学习版注释"
- "逐行讲解这个文件"
- "把每个变量和函数都解释清楚"
- "按初学者能看懂的方式分析这个代码库"
- "把注释放到对应语句后面"
