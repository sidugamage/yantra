# yantra

## Install

Pick the skills you want from an interactive menu:

```bash
npx skills@latest add YOUR-USERNAME/your-repo
```

### Skills for codebases inherited from another team

```bash
npx skills@latest add https://github.com/YOUR-USERNAME/your-repo/tree/main/handover
```

## Skills

| Skill | What it does |
|---|---|
| `code-tour` | Explains how any part of a codebase works, with a diagram and file references |
| `heap-risk-scan` | Finds Java/Spring code that could cause OutOfMemoryError |
| `explain-system` (handover) | Explains inherited code and checks it against the team's docs |
