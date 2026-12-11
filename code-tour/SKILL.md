---
name: code-tour
description: Use when someone asks how part of a codebase works (a feature, flow, module, rule, or 'what does X do'). Traces the real code and gives a plain-English explanation with file references.
---

# Code Tour

The person asking wants to understand how part of a codebase works. They may be new to the project, returning after time away, reviewing it, or about to change it. The code may be well documented or not documented at all. Either way, they need an explanation they can trust, based on code you have actually read, that they can follow without reading every file themselves.

## Project docs

Before tracing code, look for existing documentation, wherever it lives:

- Any docs folder or path the user names. Always check these first.
- README files at the root and in subfolders.
- `docs/`, `doc/`, `wiki/`, `architecture/`, `adr/` or similar folders.
- Architecture decision records, design docs, diagrams (including images), API specs such as OpenAPI or GraphQL schemas, and CONTRIBUTING or onboarding guides.
- Docstrings, header comments and module-level comments.

Treat docs as someone's understanding at the time they were written, not as proof. The code is the source of truth for current behaviour. Use the docs as background and as something to check the code against. If there are no docs, say so in one line and carry on.

## 1. Pin down the question

- In one line, say what you will explain: a feature, flow, module, term or rule.
- Choose a depth from the request:
  - **quick**: sections A, B and C, plus the stage headlines of D.
  - **standard**: all sections. This is the default.
  - **deep**: standard, plus short code excerpts at the key steps.
- Adjust for the reader. If they already use the system's terms fluently, don't define terms they clearly know.
- If the request is vague, choose the most useful reading, say that you chose it, and offer the alternatives at the end. Ask first only if a wrong guess would waste a lot of work.

## 2. Investigate before writing

- **Get oriented.** Work out the language, framework, build tool and overall structure from the manifest files (for example `package.json`, `pom.xml`, `build.gradle`, `pyproject.toml`, `go.mod`, `Cargo.toml`, `*.csproj`, `Gemfile`) and the top-level folders. Use this to know where entry points and config usually live in this stack.
- **Docs first.** Open every doc or diagram that relates to the question. Note what they say should happen, and use that to decide where to look in the code.
- **Find every entry point** that applies: UI routes and components, API endpoints, CLI commands, `main` functions, public library functions, scheduled jobs, queue or event listeners, webhooks, and database triggers.
- **Trace the full path** through whatever layers the project has. In a web app that might be UI → API → service → data access → database. In a CLI or library it might be command → handler → core logic → output. Include external calls. Open every function you rely on.
- **Check what changes behaviour outside the code**: config files, environment variables, feature flags, constants, dependency injection or wiring, migrations and schema, and seed data.
- **Find duplicates**: two implementations of the same thing, old and new versions side by side, and dead code. Work out which one actually runs.
- **Look for intent**: why each part exists. Check names, comments, commit messages (`git log`, `git blame`), tests and docs. Tests are often the clearest statement of intended behaviour.
- Keep going until you can explain every step from code you have opened.

## 3. Answer structure

Order the answer from the big picture down to the detail. That way the reader builds a mental frame first and can stop once they have enough. Use exactly these headings so every answer looks the same and readers know where to find things.

### A. In short
2–4 plain sentences. The first sentence answers the question directly. Use business or user-facing terms: who or what triggers this, what it is for, and what the end result is. No class or function names.

### B. Key terms
Only the 3–5 terms the reader needs to follow the rest, such as domain words, status names or main components. Define each in a few words. Use the project docs' wording where it exists. Skip this section if there are no terms worth defining.

### C. The flow at a glance
If 3 or more components are involved, draw a Mermaid diagram: `sequenceDiagram` for a request flow, `flowchart` for decision logic, `erDiagram` for data. Number the nodes or messages to match the stages in section D. Skip the diagram if only 1–2 components are involved.

### D. Step by step
Group the flow into 3–5 numbered stages, for example "1. Receive the request", "2. Validate", "3. Save", "4. Notify". For each stage:
- One line on what the stage achieves and why it exists, in plain terms. If the reason isn't visible in the code or docs, write *(reason unknown)*.
- Up to 4 steps. Each step says what happens in plain words, followed by the file and line and the function name, for example `src/orders/service.py:123` (`OrderService.submit`).
- Never put more than 4 steps in a stage. Split it into another stage instead.

### E. Worked example
Take one realistic case through the stages using concrete values. For example: "A user submits an order for 60,000 → in stage 2 it is routed for a second approval because…". Use the most common path unless the question is about an edge case.
An analogy is optional. Add one only if it has the same structure as the code (the same parts and the same relationships), keep it to one sentence, and say where it stops matching.

### F. Business rules
List every validation, condition, calculation, status change, limit and hardcoded value that decides behaviour. Write each as a plain rule with its location, for example: "An order over 50,000 needs a second approval (`src/orders/rules.py:42`)."

### G. Watch out
The 1–3 things that matter most before anyone changes this code: surprising behaviour, hidden coupling, or parts that break easily. Bold the single most important one.

### H. Reference
This section is for looking things up, not reading straight through. Leave out any item that has nothing to report.
- **Data touched**: tables, collections, files, caches or external services read or written, and the stage that touches each.
- **Docs vs code**: name the doc you checked, then list:
  - ✅ what matches
  - ⚠️ "Doc says X (`doc`), code does Y (`path/file:123`)", without deciding which one is right
  - ➕ important behaviour that no doc mentions
- **Looks wrong or unclear**: dead code, duplicates, TODOs, swallowed errors, inconsistent rules, magic numbers. Flag each with a reason. Do not fix anything.
- **Confidence**: anything inferred rather than read in the code, marked *(inferred)*. Anything you couldn't find: "I couldn't find where X happens", plus where you looked.
- **Open questions to confirm**: 1–3 questions the code cannot answer (intended or a bug? what should the rule be? when a doc and the code disagree, which is right?). Word them so they can be passed straight to whoever owns the code.

### I. Next
Suggest 2–3 follow-up questions. Then offer: "Want 3 quick questions to check your understanding?" If they say yes, ask one question at a time. Each should make them recall or apply the flow, not just repeat a definition. Give brief feedback after each answer.

## 4. Writing rules

- One idea per sentence. Keep sentences short and use active voice ("the service checks…", not "it is checked").
- Call each thing by one name throughout. If it is an "approval request", never switch to "approval ticket".
- The diagram and the text each have their own job. Don't repeat one in the other.
- Use bold only for a key term the first time it appears and for the single most important point in a section.
- Cut anything that doesn't help explain this flow: generic language or framework explanations, restating the question, filler intros, and closing summaries.
- Quote code only when the exact line matters, and keep it to 10 lines or fewer.
- Never invent behaviour. A doc saying something does not prove the code does it.
- Do not modify any code, docs or files while explaining.
- Cover one flow per answer. List any other flows as follow-ups.

## 5. Follow-ups

- If the user says they don't get it, take a different approach rather than rewording. Start from the worked example, use fewer stages, or try a different analogy.
- If they want to go deeper on one stage, explain just that stage using the same structure (A–I).
- If they ask to save the explanation, write it as Markdown to the folder they name. If they don't name one, suggest `system-notes/<topic>.md`.
