# worklog

What did a month of Claude Code cost, and what did it deliver? A skill that answers both on one page.

![The overview splits the cost of a month between tickets, code reviews, tooling and other work. Below it, the ticket "Invoice export" shows its outcome in one sentence, and each sub-task with its days, pull request, models, time and cost.](images/work.png)

Every session lands in exactly one place: a Jira ticket, a code review, your own tooling or other work. The data in these pictures is made up.

## Install

```bash
npx skills@latest add araltiparmak/worklog -g -a claude-code
python3 ~/.claude/skills/worklog/worklog.py setup
```

Run both in a terminal, not inside Claude Code: setup asks a few questions. Then type `/worklog` in Claude Code, or `/worklog week`, or `/worklog last-month`.

It needs macOS or Linux, Python 3.9 or newer, and git, and installs no packages. With `gh` it also finds your pull requests, and with a Jira API token your tickets. Without them the page still shows your sessions, cost and habits. Jira tickets show their names only when they have the label `non-personal-data`; the others show their key.

## What it tells you about your habits

![One suggestion about long breaks. Below it, the share of input read from the cache, the cost of sessions with a large context, and the five most expensive sessions with their peak context, prompts, interrupts and failed tool calls.](images/habits.png)

A suggestion appears only when a measure crosses its line, and says what to try.

`/worklog context` lists every skill, plugin and MCP server that loads into your sessions, what each one costs in tokens, and how to turn off the ones you do not use.

## Why you can trust the page

- **Nothing is left out silently.** The report stops with an error when the parts do not add up to the cost of all sessions.
- **You decide who sees it.** The records and the page stay on your computer. `/worklog` shows Claude titles, branch names and the start of a prompt, so that it can sort the sessions the rules could not and write one sentence per ticket. In a shell, `worklog.py report` writes the page without a model. Only `/worklog share` uploads the page, as a private link.
- **An estimate is called an estimate.** Costs use API list prices, and time leaves out every gap over 15 minutes. It is for learning about your own work, not for comparing people.

[The full guide](skills/worklog/README.md) has every setting, measure and rule.

## License

[MIT](LICENSE)
