# SkillSpec Registry

The index of [SkillSpec](https://github.com/Nom-nom-hub/skillspec) skills — tested, versioned, measurable agent skills.

GitHub is the registry: every skill lives in its own repo under the topic [`skillspec-skill`](https://github.com/topics/skillspec-skill). This repo indexes them with their scoreboards. Trust comes from committed scoreboard history — audit any skill's pass rate in its git log.

## Skills

| Skill | Role | Version | Pass rate | Runs | Repo |
|---|---|---|---|---|---|
| code-reviewer | reviewer | 1.0.0 | 100% (3/3) | 3 | [Nom-nom-hub/skillspec](https://github.com/Nom-nom-hub/skillspec/tree/master/examples/code-reviewer) |
| test-writer | tester | 1.0.0 | 100% (3/3) | 3 | [Nom-nom-hub/skillspec](https://github.com/Nom-nom-hub/skillspec/tree/master/examples/test-writer) |
| implementer | implementer | 1.0.0 | 100% (3/3) | 3 | [Nom-nom-hub/skillspec](https://github.com/Nom-nom-hub/skillspec/tree/master/examples/implementer) |
| planner | planner | 1.0.0 | 100% (3/3) | 3 | [Nom-nom-hub/skillspec](https://github.com/Nom-nom-hub/skillspec/tree/master/examples/planner) |
| security-reviewer | reviewer | 1.0.0 | 100% (3/3) | 3 | [Nom-nom-hub/skillspec](https://github.com/Nom-nom-hub/skillspec/tree/master/examples/security-reviewer) |
| debugger | implementer | 1.0.0 | 100% (3/3) | 3 | [Nom-nom-hub/skillspec](https://github.com/Nom-nom-hub/skillspec/tree/master/examples/debugger) |
| docs-writer | custom | 1.0.0 | 100% (3/3) | 3 | [Nom-nom-hub/skillspec](https://github.com/Nom-nom-hub/skillspec/tree/master/examples/docs-writer) |
| architect | custom | 1.0.0 | 100% (3/3) | 3 | [Nom-nom-hub/skillspec](https://github.com/Nom-nom-hub/skillspec/tree/master/examples/architect) |
| api-designer | custom | 1.0.0 | 100% (3/3) | 3 | [Nom-nom-hub/skillspec](https://github.com/Nom-nom-hub/skillspec/tree/master/examples/api-designer) |
| skill-author | custom | 1.0.0 | 100% (3/3) | 3 | [Nom-nom-hub/skillspec](https://github.com/Nom-nom-hub/skillspec/tree/master/examples/skill-author) |
| refactorer | implementer | 1.0.0 | 100% (3/3) | 3 | [Nom-nom-hub/skillspec](https://github.com/Nom-nom-hub/skillspec/tree/master/examples/refactorer) |
| frontend | implementer | 1.0.0 | 100% (3/3) | 3 | [Nom-nom-hub/skillspec](https://github.com/Nom-nom-hub/skillspec/tree/master/examples/frontend) |
| performance | implementer | 1.0.0 | 100% (3/3) | 3 | [Nom-nom-hub/skillspec](https://github.com/Nom-nom-hub/skillspec/tree/master/examples/performance) |
| dependency-manager | custom | 1.0.0 | 100% (3/3) | 3 | [Nom-nom-hub/skillspec](https://github.com/Nom-nom-hub/skillspec/tree/master/examples/dependency-manager) |
| data-migrations | custom | 1.0.0 | 100% (3/3) | 3 | [Nom-nom-hub/skillspec](https://github.com/Nom-nom-hub/skillspec/tree/master/examples/data-migrations) |
| devops-release | custom | 1.0.0 | 100% (3/3) | 3 | [Nom-nom-hub/skillspec](https://github.com/Nom-nom-hub/skillspec/tree/master/examples/devops-release) |
| incident-responder | custom | 1.0.0 | 100% (3/3) | 3 | [Nom-nom-hub/skillspec](https://github.com/Nom-nom-hub/skillspec/tree/master/examples/incident-responder) |
| skill-improver | custom | 1.0.0 | 100% (3/3) | 3 | [Nom-nom-hub/skillspec](https://github.com/Nom-nom-hub/skillspec/tree/master/examples/skill-improver) |

Measured on `claude` on 2026-12-10: 54 golden tests, 54 passed, median 1 round to accept. Each run loaded the skill's `playbook.md` as instructions and compared the output with the test's `expect` block. The full results are in [`examples/<skill>/scoreboard.json`](https://github.com/Nom-nom-hub/skillspec/tree/master/examples) and in its git history.

Pass rates are measured, never estimated. A skill with no scoreboard is listed as unmeasured.

## List your skill

1. Build it to the [SkillSpec format](https://github.com/Nom-nom-hub/skillspec/blob/master/SPEC.md) — `skillspec init` scaffolds one.
2. Run `skillspec publish-check` until it's registry-ready.
3. Add the `skillspec-skill` topic to your repo.
4. Open a PR here adding your `skillspec registry-entry` JSON to `index.json` and a row above.

If it isn't tested, it isn't a skill.

## Install in Freebuff (no terminal)

**Tell your agent (easiest):** paste this into Freebuff, Codebuff, or any coding agent:

> Install my SkillSpec skills into this project: clone Nom-nom-hub/skillspec, copy skills/code-reviewer, skills/test-writer, skills/implementer, and skills/planner into .agents/skills/, then list the skills you can see.

Verified working 2026-12-09 — the agent installs them itself.

**Upload:** Freebuff → Settings → Skills → Upload → pick a skill ZIP from [skillspec/freebuff/exports](https://github.com/Nom-nom-hub/skillspec/tree/master/freebuff/exports) (or upload a single `SKILL.md` from `skills/<name>/`). Skills sync across web and Desktop and work in every project.

**Discover:** Freebuff → Settings → Skills → Discover → search `Nom-nom-hub/skillspec`. (Catalog indexing pending as of 2026-12-09 — Upload is the verified path until the repo appears.)

**CLI agents:** `npx skills add Nom-nom-hub/skillspec` installs into `.agents/skills/` for Codebuff/Freebuff CLI projects.

**Use:** type `/` in any chat — skills appear as slash commands (e.g. `/code-reviewer`), or just describe the task and Buff matches by description.
