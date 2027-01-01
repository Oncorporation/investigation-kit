# Contributing

Thanks for helping improve the kit. Contributions that make findings easier to check are the most useful.

## Evidence standards

Every finding in an example, template output or skill should meet these standards:

1. **Primary source.** Cite the primary document (DOI/PMID, registry ID, docket, official PDF, filing). Mark news, fact checks and aggregators as secondary.
2. **Archive.** Give an archive link (web.archive.org or archive.today) where one exists, and the retrieval date.
3. **Status.** Mark each claim verified, corrected, partly verified, unverified or contradicted.
4. **Evidence label.** Mark each finding as documented fact, reasonable inference or unproven allegation.
5. **Dose, timing, duration.** For drug claims, record mg/kg, days from symptom onset, fed vs fasted, and duration, or mark them missing.
6. **Every side.** Apply the same checks and the same standard of proof to every party. Weigh incentives by scale and power.
7. **Evidence over status.** Judge unpublished, preprint and retracted work on its data and methods. Record the stated reason for any retraction and whether it can be checked.
8. **No individual dosing guidance**, and never suggest veterinary products for human use.
9. **No accusations** of fraud against named individuals without documentary evidence.
10. **Copyright.** Quote short excerpts only; link to the source instead of copying whole articles or papers.

## Adding or changing a skill

- Put each skill in `skills/<skill-name>/SKILL.md`, with YAML frontmatter containing `name` and `description` ("Use when ...").
- Include: when to use it, sources, steps, output format, and guardrails.
- Keep skills general enough to reuse on other topics, and free of private paths, credentials or personal data.
- If the skill produces a table, add or update a matching file in `templates/`.
- Update the skill table in `README.md`.

## Correcting an example

If you find an error in `examples/`, open an issue or pull request with the primary source and archive link that shows the correction. Corrections are welcome; the examples are worked products of the method, not final answers.

## Third-party skills

Vendored third-party skills live under `skills/osint-external/` and are listed in `ATTRIBUTION.md`. Keep them unchanged where possible; if you update one, record the new upstream commit and license in `ATTRIBUTION.md`.
