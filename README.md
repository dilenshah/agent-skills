# agent-skills

Skills for AI agents. An agent reads a skill file with a GitHub or web tool, then follows it.

## Skills

| Skill | What it does |
|---|---|
| [`hub-pr-review`](skills/hub-pr-review/SKILL.md) | Reviews one GitHub pull request with no human in the loop. Posts one review with short inline comments. |

## Use a skill in an agent

Pin the file to a commit, so a later edit cannot change what the agent does:

```text
Read https://raw.githubusercontent.com/dilenshah/agent-skills/<commit-sha>/skills/hub-pr-review/SKILL.md and follow it.
```

Update the commit in the agent after you have read each change.
