# Example: Creating a Skill From a Vague Workflow

## User Request

```text
我想做一个 Skill，帮我把小红书选题方法封装起来。它应该先判断用户的账号定位，然后给 5 个选题方向，再用我的爆款标准检查标题。
```

## Pattern Decision

```text
【推荐模式】
Options + Distillation + Checklist

【为什么选择这个模式】
用户需要先获得多个选题方向，这是 Options；还要沉淀自己的爆款判断标准，这是 Distillation；最终要检查标题是否达标，这是 Checklist。

【是否需要组合模式】
需要。单一 Pipeline 无法覆盖选方向、沉淀标准和质检三件事。

【最终 Skill 架构】
SKILL.md 放触发条件和主流程；references/topic-framework.md 放选题方法；references/title-checklist.md 放爆款检查标准；examples/example-input-output.md 放示例。
```

## Blueprint

```text
【Skill 名称】
xiaohongshu-topic-maker

【一句话定位】
把账号定位转化为可发布的小红书选题方向与标题草案。

【目标用户】
小红书创作者、内容运营、个人品牌操盘者。

【解决什么问题】
解决选题发散、标题不稳定、爆款标准难复用的问题。

【适用场景】
用户提供账号定位、目标人群、近期内容方向，希望得到选题与标题建议。

【不适用场景 / 禁区】
不承诺真实流量结果；不编造平台数据；不生成违规营销内容。

【推荐设计模式】
Options + Distillation + Checklist

【核心工作流 Step-by-Step】
1. 提取账号定位与目标人群。
2. 生成 5 个选题方向。
3. 对比方向优劣并推荐 1-2 个。
4. 为每个方向生成标题。
5. 用爆款检查清单评估并修改。
6. 输出最终选题表。

【最终输出格式】
选题方向表、标题候选、推荐理由、风险提醒、优化建议。
```

## Generated Package Shape

```text
xiaohongshu-topic-maker/
  SKILL.md
  references/
    topic-framework.md
    title-checklist.md
    output-template.md
  examples/
    example-input-output.md
  evals/
    rubric.md
```

## Test Prompt For The Generated Skill

```text
我是一个做职场沟通的小红书账号，目标用户是 25-35 岁的一线城市职场人。请帮我生成下周 5 个选题方向，每个方向给 3 个标题，并用爆款标题标准检查一遍。
```
