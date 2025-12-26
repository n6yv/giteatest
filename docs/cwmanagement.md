---

# Context Window Management & Workflow Optimization

To maintain peak performance within the Claude Code CLI, we actively manage our context window using **[ccusage](https://github.com/ryoppippi/ccusage)**. By enabling the `statusline` option, we get a real-time visualization of token usage in the bottom-right corner of every session.

## The 60% Threshold

Our testing indicates that once context usage exceeds **60%**, Claude’s reasoning can become "distracted," leading to a noticeable decline in work quality. To maintain high-precision output, we treat this 60% mark as a strict threshold for clearing the environment.

While the `Write Plan` tool is effective at breaking phases into bite-sized tasks, complex implementation plans can occasionally push usage toward this limit before the plan is fully executed.

## Monitoring and Intervention

As context usage approaches **50%**, we begin monitoring the session closely. Our goal is to halt execution as soon as a task completes to perform a "context reset." Depending on the state of the work, we follow one of two paths:

* **Clean Breaks:** If a task is fully finished, we simply clear the context window and resume via **Subagent Driven Development**, specifying exactly which task the agent should pick up next.
* **In-Progress Transitions:** If we must stop mid-task, we use the `/create_handoff` command from **[Human Layer](https://github.com/humanlayer/humanlayer)**. This generates a handoff file containing all critical information needed to resume work after a context wipe. Creating this handoff file will consume between 3% - 6% of the context window.

### Resuming Work

To pick up where we left off, you can:

1. Pass the handoff file as a direct argument to a subagent or skill.
2. Use the Human Layer `/resume_handoff` command.

> [!IMPORTANT]
> We avoid the native `/compact` command because it lacks the nuance to distinguish between "noise" and critical project details, which can result in the loss of vital information.

## Tracking Subagents and Skills

A current limitation of `ccusage` is that it does not monitor the context used by subagents or specific skills. To manage this, we manually review the summary provided by the `delegate` tool upon task completion:

**Example Output:**

● Task(Implement Task 5: Extract CheckDataIntegrity)
 ⎿ Done (55 tool uses · **89.9k tokens** · 9m 27s)

We ensure these sub-tasks stay within a **120,000 token** threshold. While this limit is occasionally exceeded, our secondary safeguards—**Specification Review**, **Code Review**, and **Automated Testing**—provide the necessary checks and balances to ensure code integrity.


