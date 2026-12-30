# Estimate

Read this when you have Broam's tool `send_estimate`, and the children of an epic are written, or one was finished, added or dropped. [Broam](https://github.com/wyrd-company/broam) compares the estimate with the epic's budget, so that people see whether the budget is enough.

## When the epic is planned

1. **Price each child,** its reviews included, and the orchestration of the whole epic. The price is the tokens the work will take, at the provider's list price in US dollars. Take it from what finished threads that did such work used. Price the work for every provider that may do it: where one has no such threads, scale another's price by the ratio of their cost per task in the [lookup](../../epic-orchestration/references/dispatch.md#the-model)'s list. Use only the ratio: the figure itself is what a benchmark's task costs. Where there are no such threads at all, guess how many requests the work takes and how much context each one reads, price those tokens, and correct the open rows once the first tasks have finished.
2. **Log the table on the epic task,** under `ESTIMATE` and the [epic's name](#the-epics-name). Use the work types of [Dispatch](../../epic-orchestration/references/dispatch.md#ask-broam). Give Antigravity a column for each model, because its limits differ between them:

   ```text
   ESTIMATE <project>/<epic>
   | Task | Work type     | claude | codex | antigravity, <model> |
   | 12   | building      |        |       |                      |
   | 12   | review        |        |       |                      |
   | all  | orchestration |        |       |                      |
   ```

3. **Send it** with `send_estimate`: one line for each column and work type, with its sum over the whole epic.

## As the epic runs

The orchestrator sends the whole estimate again when a task has finished. `usd` stays the sum over the whole epic, and `finished_usd` is the sum of the rows of the finished tasks: what was planned for them, not what they used. Of the orchestration row, count the share of the tasks that are finished.

When tasks are added or dropped, log a new table first and send that one.

## The epic's name

Broam calls an epic `<project>/<epic>`, in lower case with hyphens. Take the project from `show_budget`, or the name of its folder when Broam does not name it yet, and the epic from its board. Planning and the orchestrator use the same name.
