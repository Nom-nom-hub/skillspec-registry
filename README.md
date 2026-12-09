# SkillSpec Registry

The index of [SkillSpec](https://github.com/Nom-nom-hub/skillspec) skills — tested, versioned, measurable agent skills.

GitHub is the registry: every skill lives in its own repo under the topic [`skillspec-skill`](https://github.com/topics/skillspec-skill). This repo indexes them with their scoreboards. Trust comes from committed scoreboard history — audit any skill's pass rate in its git log.

## Skills

| Skill | Role | Version | Pass rate | Runs | Repo |
|---|---|---|---|---|---|
| code-reviewer | reviewer | 1.0.0 | — | 0 | [Nom-nom-hub/skillspec](https://github.com/Nom-nom-hub/skillspec/tree/master/examples/code-reviewer) |
| test-writer | tester | 1.0.0 | — | 0 | [Nom-nom-hub/skillspec](https://github.com/Nom-nom-hub/skillspec/tree/master/examples/test-writer) |
| implementer | implementer | 1.0.0 | — | 0 | [Nom-nom-hub/skillspec](https://github.com/Nom-nom-hub/skillspec/tree/master/examples/implementer) |

Pass rates appear once skills accumulate scored runs. A skill with no scoreboard is listed as unmeasured — never estimated.

## List your skill

1. Build it to the [SkillSpec format](https://github.com/Nom-nom-hub/skillspec/blob/master/SPEC.md) — `skillspec init` scaffolds one.
2. Run `skillspec publish-check` until it's registry-ready.
3. Add the `skillspec-skill` topic to your repo.
4. Open a PR here adding your `skillspec registry-entry` JSON to `index.json` and a row above.

If it isn't tested, it isn't a skill.
