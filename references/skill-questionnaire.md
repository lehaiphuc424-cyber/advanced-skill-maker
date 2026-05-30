# Skill Requirement Questionnaire

Use this as a fill-in interview. Ask only what is missing. If the user already answered a question, do not repeat it.

## Core Questions

1. **任务目标**：这个 Skill 主要解决什么问题？
2. **适用人群**：谁会使用这个 Skill？
3. **适用场景**：它应该在什么情况下被调用？
4. **用户输入**：用户通常会提供什么内容？
5. **最终输出**：这个 Skill 最后要交付什么？
6. **固定流程**：是否需要一步一步执行？如果需要，步骤是什么？
7. **多方案判断**：是否需要先给用户多个方案选择？
8. **工具依赖**：是否需要联网、读文件、写文件、生成图片、生成表格、制作文档、制作 PPT、执行代码、调用 API？
9. **多角色协作**：是否需要模拟多个角色共同完成任务？
10. **经验沉淀**：是否需要把用户的方法论、判断标准、案例经验沉淀下来？
11. **禁区边界**：有哪些绝对不能做的事？
12. **输出风格**：希望语言、格式、审美、结构是什么样？

## Compact Question Set

When the user is early and vague, ask in one concise message:

```text
我先把这个 Skill 需求补齐。请按能回答的部分填空，空着也可以：

1. 这个 Skill 要解决什么问题：
2. 谁会用它：
3. 用户通常会输入什么：
4. 最终要输出什么：
5. 是否有固定步骤：
6. 是否要先给多个方案：
7. 是否要用工具/文件/联网/图片/表格/PPT/代码：
8. 有哪些绝对不能做的事：
9. 希望输出风格：
10. 有没有你的方法论、案例或判断标准要沉淀进去：
```

## Follow-Up Rule

- Ask at most one follow-up round.
- Prioritize missing items that affect architecture: output type, workflow, tool dependencies, forbidden boundaries, and validation criteria.
- If still incomplete after the follow-up, continue with reasonable defaults and write: "以下内容基于默认假设，可继续调整。"

## Reasonable Defaults

Use these defaults when the user does not specify:

- Audience: the user and other Codex users who repeat the same workflow.
- Output: a complete skill package with `SKILL.md`, references, examples, and optional evals.
- Flow: clarify, choose pattern, draft blueprint, create package, validate, provide test prompt.
- Style: concise Chinese unless the user requests another language.
- Boundaries: do not fabricate unavailable tool access, do not over-broaden scope, do not include unrelated features.
- Testing: include one realistic test prompt and a small rubric/checklist.
