# pr-checker

An AI agent that reviews pull requests for code quality, security issues, performance concerns, and best practices. Provides actionable, context-aware feedback.

## Run

```bash
npx @open-gitagent/gitagent run -r https://github.com/Namit1867/pr-checker
```

## What It Can Do

- Review PR diffs for bugs, security vulnerabilities, and performance issues
- Categorize findings by severity (critical, warning, suggestion, nitpick)
- Provide actionable fix suggestions with code snippets
- Check test coverage gaps
- Summarize with a clear approve/request-changes recommendation

## Structure

```
pr-checker/
├── agent.yaml
├── SOUL.md
├── RULES.md
├── README.md
├── skills/
│   └── pr-review/
│       └── SKILL.md
├── tools/
│   └── github-pr.yaml
├── knowledge/
│   ├── index.yaml
│   └── review-checklist.md
├── hooks/
│   └── pre-review.md
├── workflows/
│   └── review-flow.md
├── compliance/
│   └── policy.md
├── memory/
├── agents/
└── config/
```

## Built with

[gitagent](https://github.com/open-gitagent/gitagent) — a git-native, framework-agnostic open standard for AI agents.

Checked by a Helix test run.
