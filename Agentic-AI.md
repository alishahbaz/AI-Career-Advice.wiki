# Agentic AI

## What Is an Agent?

In this wiki, an “agent” is not magic. It is a workflow that can:

- Understand intent
- Make a plan
- Use tools
- Reflect on results
- Loop until the goal is met or a limit is reached

## Diagram: Agent Loop

```text
Understand Intent
      ↓
Plan Steps
      ↓
Use Tools
      ↓
Reflect on Result
      ↓
Did we meet the intent?
   /          \
  No           Yes
  ↓            ↓
Loop       Done
```

## The First Question: Why?

When a company says, “We need an agent,” the first question should not be “Which framework?” It should be:

```text
Why?
```

Then:

```text
What problem are you solving?
What outcome do you want?
What is the current process?
Where is the time being wasted?
```

## Example From the Talk: Sales Efficiency

A company wanted to “implement an agent.”

After asking why, the real need was:

```text
Make salespeople more efficient.
```

The salespeople said they spent a large amount of time researching prospects before calls:

```text
80% research
20% selling
```

The goal became:

```text
Reduce research time.
Improve salesperson efficiency by around 20%.
```

Only then did AI and agents become relevant tools.

### Result

The team built a pilot that helped salespeople research prospects. It saved some of the wasted research time, and salespeople were happier because they could focus more on selling.

## Example From the Talk: Video Generation

The talk compares two approaches to generating video.

### Unagentic Approach

A person writes a prompt directly:

```text
Make my son score a hockey goal.
```

The model may fail because it does not understand:

- The actual arena
- The camera angle
- The constraints
- The story context
- The intended emotion
- The tool’s strengths and weaknesses

The result may be wrong or awkward.

### Agentic Approach

The workflow breaks the problem into steps:

```text
1. Understand intent
   - What scene is needed?
   - What emotion?
   - What story context?

2. Plan
   - Which video tool to use?
   - What constraints?
   - What shot length?
   - What dialogue?

3. Act
   - Generate prompt.
   - Call video tool.

4. Reflect
   - Did the output match the intent?
   - If not, refine prompt and retry.
```

This approach can produce better results because the LLM helps write a much more detailed prompt and applies constraints.

## When Agents Help

Agents are useful when a task can be decomposed into steps:

| Task Type | Fit |
|---|---|
| Research | Good |
| Multi-step workflows | Good |
| Tool use | Good |
| Long-horizon planning | Good, with care |
| Ambiguous creativity | Possible, but needs reflection |
| High-stakes decisions | Needs human oversight |
| One-off simple task | May be overkill |

## Agent Design Rules

1. Start with the business problem, not the word “agent.”
2. Make the intent explicit.
3. Declare available tools.
4. Set constraints.
5. Add reflection.
6. Add human checkpoints where needed.
7. Measure cost, latency, and success.
8. Avoid infinite loops.
9. Log decisions for debugging.
10. Keep the workflow explainable.

## Key Takeaway

Agents are not magic. They are structured workflows: **intent, plan, act, reflect.**

[← Home](https://github.com/alishahbaz/AI-Career-Advice/wiki) | [Next: Small AI & Local Models](Small-AI-Local-Models)
