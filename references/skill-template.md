# Skill Package Template

Use this template when creating a new skill package. Adapt names and file choices to the user's task; do not create empty files unless the structure itself is useful.

## Recommended Folder Structure

```text
skill-name/
  SKILL.md
  references/
    template.md
    checklist.md
    examples.md
  examples/
    example-input-output.md
  assets/
```

Add only when needed:

```text
scripts/
  script-name.py

evals/
  test-cases.md
  rubric.md
```

## Main SKILL.md Template

```markdown
---
name: skill-name
description: Use when [specific user intent, trigger phrases, task contexts, file types, or workflow conditions]. This skill helps Codex [core outcome] by [main method/pattern].
---

# Skill Display Name

One concise paragraph explaining what this skill enables and the stance Codex should take.

## When To Use

Use this skill when the user asks to [specific triggers]. If the user only asks a general question, answer normally unless they want the repeatable workflow.

## Resources To Load

- Load `references/template.md` when creating the final deliverable.
- Load `references/checklist.md` before validation.
- Load `references/examples.md` when examples are needed.

## Workflow

1. Clarify only missing critical details.
2. Choose or confirm the path/mode/style if multiple routes are possible.
3. Execute the core workflow step by step.
4. Produce the agreed output format.
5. Validate with the quality checklist and revise once if needed.

## Output Format

Return [deliverable type] with:

- [required section 1]
- [required section 2]
- [required section 3]

## Quality Standard

- The output solves the stated user problem.
- The structure is reusable and not tied to hidden context.
- The result follows all constraints, style requirements, and forbidden boundaries.
- The final answer includes a short usage note or test prompt when useful.
```

## Reference File Templates

### `references/template.md`

Use for reusable output shells, prompt blocks, document structures, or final artifact schemas.

```markdown
# Template

## Inputs

- Goal:
- Audience:
- Context:
- Constraints:
- Output format:

## Output Skeleton

[Section 1]
[Section 2]
[Section 3]
```

### `references/checklist.md`

Use for validation criteria.

```markdown
# Checklist

- [ ] Scope is clear.
- [ ] Required inputs are handled.
- [ ] Output format is followed.
- [ ] Edge cases or forbidden actions are respected.
- [ ] The result is actionable and testable.
```

### `references/examples.md`

Use for short, realistic examples that help another agent infer expected behavior.

```markdown
# Examples

## Example Input

```text
[User request]
```

## Expected Output Shape

```text
[Condensed output]
```
```

## Generation Notes

- Use lowercase hyphen-case for skill folder names.
- Keep main `SKILL.md` lean. Move long rules and examples into references.
- Include scripts only when deterministic logic would otherwise be repeatedly rewritten.
- Include assets only when the skill actually reuses files.
- Include evals when the skill will benefit from repeatable tests.
- Avoid README, changelog, installation guide, or other auxiliary docs unless explicitly requested.
