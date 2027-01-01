# Political skills in this kit

[`skills/political-agent-skills/`](../skills/political-agent-skills/) holds Charles Fettinger's four skills from [Oncorporation/Political-Agent-Skills](https://github.com/Oncorporation/Political-Agent-Skills) (Apache-2.0, commit `5b685fe1963bd292191091feeb4484a0290da039`), copied unchanged with their scripts, docs and assets: `chaos-seize`, `civilization-preserve`, `burke-conservative` and `counter-chaos`.

Use them to decode the political or communications strategy behind announcements, advisories and messaging waves, alongside [political-influence-map](../skills/political-influence-map/SKILL.md), which documents the money, lobbying and pressure. Use them for analysis of strategy only, not to instruct anyone to seize power or break laws. See the [README section](../README.md#political-agent-skills-vendored).

Each skill bundles `scripts/debate-simulator.js` (Node) and `scripts/validate-doctrine.py` (Python). The debate simulator finds the other skills by scanning the folder two levels above its own `scripts/` folder, so run it from inside `skills/political-agent-skills/`:

```bash
cd skills/political-agent-skills
node chaos-seize/scripts/debate-simulator.js --list
```
