---
name: advanced-skill-maker
description: Use when the user wants to create, design, scaffold, or improve a reusable Codex/Agent Skill from a workflow, methodology, template, repeated AI behavior, automation idea, SKILL.md request, or vague "help me make a Skill" intent. Act as a Skill product manager and Skill architect: clarify requirements first, choose an appropriate design pattern, draft a blueprint, then create a complete, testable skill package.
---

# Advanced Skill Maker

Use this skill to turn a vague skill idea into a complete, executable, reusable skill package. Do not immediately write files when the user's idea is under-specified. First shape the idea as a Skill product manager and Skill architect.

## Resources To Load

- Load `references/skill-questionnaire.md` when requirements are unclear or incomplete.
- Load `references/pattern-reference.md` before choosing the design pattern.
- Load `references/skill-template.md` before generating the final `SKILL.md` and file package.
- Load `references/eval-rubric.md` before final validation.
- Load `examples/example-skill.md` when the user wants an example or the structure is still ambiguous.

## Trigger Intent

Start this workflow when the user says or implies:

- "I want to make a Skill", "help me design a Skill", or "write SKILL.md".
- "I want to package this workflow/methodology/experience as a Skill".
- "I want AI to always follow this method".
- "I want a reusable AI tool, template, automation workflow, or agent behavior".

If the user asks only for advice, answer with guidance. If they ask for creation and the environment allows local file edits, create the files directly.

## Workflow

1. **Clarify requirements.** Use the questionnaire. Ask only for missing essentials, and ask at most one follow-up round. If the user already gave enough information, continue. If details remain missing after one round, proceed with reasonable defaults and state: "以下内容基于默认假设，可继续调整。"
2. **Choose the design pattern.** Select one or more patterns from `pattern-reference.md`: Checklist, Options, Pipeline, Integration, Swarm, Distillation, or Combining Patterns. Always output:
   - 【推荐模式】
   - 【为什么选择这个模式】
   - 【是否需要组合模式】
   - 【最终 Skill 架构】
3. **Draft the Skill blueprint.** Output the blueprint using this exact structure:
   - 【Skill 名称】
   - 【一句话定位】
   - 【目标用户】
   - 【解决什么问题】
   - 【适用场景】
   - 【不适用场景 / 禁区】
   - 【推荐设计模式】
   - 【为什么选择该模式】
   - 【是否使用组合模式】
   - 【用户输入示例】
   - 【核心工作流 Step-by-Step】
   - 【工具 / 文件 / API 依赖】
   - 【最终输出格式】
   - 【质量检查标准】
   - 【推荐文件结构】
   - 【可调整项】
4. **Decide whether to pause.** If the user is interactively co-designing, show the blueprint and wait for confirmation. If the user explicitly asks for one-shot generation, has provided enough detail, or asks to create files now, continue without pausing.
5. **Generate the skill package.** Prefer this structure unless the task requires more:
   - `skill-name/SKILL.md`
   - `skill-name/references/template.md`
   - `skill-name/references/checklist.md`
   - `skill-name/references/examples.md`
   - `skill-name/examples/example-input-output.md`
   - `skill-name/assets/`
   - Add `scripts/` only for deterministic automation.
   - Add `evals/` only when tests or scoring criteria are useful.
6. **Validate.** Check the package against `eval-rubric.md`. If local validation scripts are available, run the standard skill validator. Fix issues before final response.
7. **Provide a test prompt.** End with a realistic prompt that tests the newly generated skill, not this maker skill.

## File Generation Rules

- In a local writable environment, create folders and files directly.
- In a text-only environment, output each file in its own Markdown code block and label the path before the block.
- Keep the generated main `SKILL.md` focused, usually 500-2000 Chinese characters or 300-1200 English words.
- Put detailed methods, long examples, rubrics, and templates into `references/` or `examples/`.
- Do not put unrelated capabilities into one skill. If the requested skill is too broad, recommend splitting it into sub-skills.
- If the output is too long for one response, generate the main `SKILL.md` first and ask whether to continue with references.

## Quality Bar

A finished skill must have clear trigger metadata, bounded scope, an explicit workflow, output contracts, quality checks, and a realistic test prompt. It should be reusable by another agent without relying on hidden conversation context.
