# Skill Design Pattern Reference

Choose the smallest pattern set that covers the user's need. Use Combining Patterns when one pattern is not enough.

## 1. Checklist Pattern

Best for audits, quality control, release checks, file acceptance, risk review, and tasks where steps must not be missed.

Typical flow:

```text
Input -> itemized checks -> issues -> fixes -> pass/fail result
```

Use when the skill's value is consistency, completeness, and explicit judgment.

## 2. Options Pattern

Best when the user does not know which route to choose, or when multiple creative, strategic, stylistic, or technical directions are valid.

Typical flow:

```text
User idea -> multiple options -> tradeoff comparison -> recommendation -> user confirmation -> deeper execution
```

Use when the skill should help the user decide before producing the final artifact.

## 3. Pipeline Pattern

Best for content production, storyboards, reports, scripts, product plans, or complex tasks that transform inputs over stages.

Typical flow:

```text
Input -> decomposition -> staged processing -> intermediate checks -> final output
```

Use when the skill needs a stable multi-step production line.

## 4. Integration Pattern

Best when the skill needs tools: reading files, generating files, web search, spreadsheets, images, PPT, PDF, Word, code execution, APIs, or automations.

Typical flow:

```text
Identify tool need -> define call conditions -> prepare inputs -> call tool -> process result -> deliver artifact
```

When using this pattern, specify:

- Required tools.
- When each tool is called.
- Input parameters.
- How outputs are consumed.
- Failure handling and fallback.

## 5. Swarm Pattern

Best for complex creative work, multi-role reviews, content systems, brand strategy, screenwriting, product design, or tasks needing multiple expert views.

Common simulated roles:

- Product Manager Agent: clarify user need and success criteria.
- Architect Agent: design structure and workflow.
- Creative Director Agent: judge direction and style.
- Execution Agent: produce the artifact.
- QA Agent: check omissions and risks.
- Eval Agent: score against rubric.

Specify:

- Roles needed.
- Each role's responsibility.
- Each role's prompt stance.
- Handoff order.
- Information handoff format.
- Final integrator.

If true multi-agent scheduling is unavailable, use one model to simulate the roles and clearly separate their outputs.

## 6. Distillation Pattern

Best for turning user experience into methodology, expert judgment into rules, cases into templates, tacit knowledge into workflows, or a person's style into a repeatable skill.

Typical flow:

```text
Collect experience -> extract standards -> identify common mistakes -> form workflow -> generate templates -> validate with cases
```

Use when the user's "secret sauce" is more important than a generic workflow.

## 7. Combining Patterns

Use when a skill has multiple traits.

Examples:

- Video storyboard skill: Pipeline + Checklist + Integration.
- Social title skill: Options + Distillation + Checklist.
- Product poster skill: Options + Integration + Checklist.
- Skill generator: Pipeline + Options + Checklist + Distillation.
- AI director portfolio skill: Swarm + Pipeline + Distillation.
- Topic selection system: Integration + Pipeline + Eval.

## Required Pattern Decision Output

Always output:

```text
【推荐模式】
[pattern name(s)]

【为什么选择这个模式】
[brief rationale]

【是否需要组合模式】
[yes/no and why]

【最终 Skill 架构】
[how the pattern maps to files, workflow, references, scripts, evals]
```
