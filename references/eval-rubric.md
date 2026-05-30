# Skill Evaluation Rubric

Use this rubric before delivering a generated skill package.

## Pass/Fail Checks

- [ ] Folder name is lowercase hyphen-case and matches the skill name.
- [ ] `SKILL.md` has YAML frontmatter with only `name` and `description`.
- [ ] `description` clearly states what the skill does and when to use it.
- [ ] Main `SKILL.md` is focused on trigger, workflow, outputs, and quality standards.
- [ ] Long explanations, examples, and rubrics are placed in `references/` or `examples/`.
- [ ] The skill has a clear scope and does not bundle unrelated capabilities.
- [ ] Tool use is explicit when the skill depends on files, web, images, documents, code, APIs, or automation.
- [ ] Forbidden actions and non-use cases are named when relevant.
- [ ] Output format is concrete enough for another agent to follow.
- [ ] A realistic test prompt is provided.

## Score Rubric

Score each item from 1 to 5.

1. **Trigger clarity**: The skill is discoverable from realistic user requests.
2. **Scope control**: The skill has a bounded job and avoids capability sprawl.
3. **Workflow executability**: Another agent can follow the steps without hidden context.
4. **Pattern fit**: The chosen design pattern matches the task type.
5. **Resource design**: References, examples, scripts, and assets are used only where helpful.
6. **Output contract**: The final deliverable format is specific and testable.
7. **Validation**: The skill includes useful quality checks or eval criteria.
8. **User experience**: The skill asks only necessary questions and moves forward decisively.

## Delivery Threshold

- 32-40: ready to deliver.
- 24-31: deliver only after fixing the weakest areas.
- Below 24: redesign the skill architecture before generating files.

## Common Failure Modes

- The `description` is generic and will not trigger reliably.
- The skill asks too many questions before helping.
- The skill writes a giant `SKILL.md` instead of using progressive disclosure.
- The package includes empty or decorative folders with no purpose.
- The workflow assumes tools that may not exist.
- The test prompt tests the maker process instead of the newly generated skill.
