# Investigation Kit

Reusable skills, templates and a playbook for investigating public-health and drug claims with primary sources: dose, trial design, conflicts of interest, courts, lobbying and research integrity.

By Charles Fettinger (Oncorporation). MIT licensed.

> **Not medical advice.** See [Medical safety](#medical-safety) below.

## Purpose

This kit exists to **find truth for science, health and journalism**, to **map the patterns that explain why the public is misled**, and to **protect informed consent** so that corporate profits and political expediency cannot take the truth away, from people or from AI agents.

It grew out of an investigation into ivermectin and early COVID-19 treatment. The method is general: it works for any treatment, drug, vaccine, guideline, agency decision or contested scientific claim.

## Stance

- **Skeptical of every conflict of interest and incentive, on every side.** Pharmaceutical companies, regulators, global public-health bodies, journals, fact-checkers, advocacy groups, telehealth sellers and alternative-treatment promoters all have possible financial or political motives. Treat each as a source with interests, not as a neutral authority.
- **Weigh incentives by scale and power.** A drug company's lobbying budget, its ties to regulators and its revenue from emergency-use products are not on the same scale as a small nonprofit's donations or a telehealth prescriber's fees. Record both, and say plainly how large the gap is. A large disparity is a documented fact about resources; it is not, by itself, proof that any decision was bought.
- **Primary documents first.** Prefer the trial registry, protocol, paper and supplement, court opinion, agency PDF, bill text, SEC filing, IRS Form 990 and lobbying filing over news reports, fact checks and summaries. Mark secondary sources as secondary.
- **Label every finding** as one of:
  - **Documented fact**: stated in a primary document.
  - **Reasonable inference**: follows from documents but is not stated in them.
  - **Unproven allegation**: asserted without documentary support.
- **Judge work on its evidence, not its credentials or publishing status.** Preprints, unpublished trials and retracted or withdrawn papers are evaluated on their raw data, methods, registration and internal consistency. Peer-reviewed papers get the same audit. For each retraction or withdrawal, record the stated reason, who raised it, and whether the reason can be checked independently. A retraction over a funding or political dispute is different from one over data problems anyone can check.
- **Same standard of proof for every side.** Skepticism is not a license to invent supporting evidence. If there is no document, the claim is unverified.

## Documents over consensus

AI agents carry training-data consensus, and search engines, journals and agencies carry their own messaging. **When training-data consensus, journal reputation, fact-checker labels or agency messaging conflict with primary documents, follow the documents and state the conflict plainly.** Do not soften findings to match consensus, and do not invent evidence to oppose it. This applies to people and to AI agents using this kit.

## Key concern: dose, timing and duration

For any drug claim, especially safety and toxicity claims, record:

| Question | Record |
|---|---|
| **Dose** | mg/kg (or mcg/kg) per dose and per day, patient weight, total mg, product and formulation (human tablet vs veterinary product) |
| **Timing** | Days from symptom onset to first dose; fed vs fasted (food can change absorption substantially; check the label and PK studies) |
| **Duration** | Number of doses, days of consecutive use, cumulative exposure |

**Flag any claim that comes without these numbers.** Poison-center and "overdose" reports often give total milligrams, call counts or product types but not patients' weights or mg/kg, so they cannot by themselves show toxicity at normal doses. Treat that as a missing-data problem unless documents show the data was deliberately misrepresented. Use [`templates/mgkg-case-table.md`](templates/mgkg-case-table.md).

## How to run an investigation

Order of operations for a new topic:

1. **Collect the claims.** Write down the brief, article or conversation you are checking, claim by claim, exactly as stated. Put each claim in [`templates/verification-ledger.md`](templates/verification-ledger.md).
2. **Trace each claim to its source** with [`osint-source-trace`](skills/osint-source-trace/SKILL.md). Find the earliest appearance and the primary document, archive it, compare word for word, and mark it verified, corrected, partly verified, unverified or contradicted.
3. **Audit the trials** with [`trial-design-audit`](skills/trial-design-audit/SKILL.md) and [`templates/trial-design-table.md`](templates/trial-design-table.md): dose in mg/kg, fed vs fasted, days from onset, duration, endpoints, protocol changes, funding. Apply the same checklist to trials with positive and negative results.
4. **Check safety and toxicity claims by mg/kg** with [`templates/mgkg-case-table.md`](templates/mgkg-case-table.md). Mark every case missing weight, mg/kg, formulation, duration or outcome.
5. **Check research integrity** with [`research-integrity-check`](skills/research-integrity-check/SKILL.md): retractions and their reasons, data forensics, registry vs publication, unpublished trials, suppression.
6. **Document the legal and regulatory record** with [`legal-regulatory-record`](skills/legal-regulatory-record/SKILL.md): court opinions and dockets, agency guidance and its versions, state laws, FOIA releases.
7. **Map money and incentives** with [`conflict-of-interest-map`](skills/conflict-of-interest-map/SKILL.md) and political influence with [`political-influence-map`](skills/political-influence-map/SKILL.md): lobbying, campaign contributions, advisory committees, messaging campaigns, platform moderation pressure. Put the scale comparison in [`templates/incentives-scale.md`](templates/incentives-scale.md).
8. **Write the verified brief.** Lead with corrections and surprises. Keep evidence labels on every finding and list open leads.
9. **Keep watching.** Log new fraud findings, retractions, rulings, FOIA releases and disclosures in [`templates/integrity-watch-log.md`](templates/integrity-watch-log.md).

## Using the skills with any AI agent

Each skill is a plain Markdown file (`SKILL.md`) with a short description, steps, an output format and guardrails. They follow the common agent-skill format, so you can:

- **Paste** a skill's text into the system prompt or the first message of any chat assistant or local model, together with [`AGENTS.md`](AGENTS.md).
- **Install** the `skills/` folders into an agent harness that loads skills from a directory.
- **Give** the agent a template to fill in, so its output is a table you can check line by line.

Ask the agent to cite a primary source and an archive link for every row, and to say "unverified" rather than fill gaps from memory. Check its citations yourself.

## Contents

```
README.md            this playbook
AGENTS.md            short agent profile to paste into a new bot
CONTRIBUTING.md      how to add skills and the evidence standards
LICENSE              MIT
skills/              six reusable investigation skills, plus vendored third-party OSINT skills and Political-Agent-Skills
templates/           blank ledgers and tables
examples/            worked briefs from the ivermectin investigation
docs/                notes on related external OSINT skill packs and the political skills
ATTRIBUTION.md       vendored skills: upstream URLs, commits, licenses
```

### Skills

| Skill | Use it for |
|---|---|
| [osint-source-trace](skills/osint-source-trace/SKILL.md) | Tracing a claim, number, quote or document to its primary source with archives and a provenance chain |
| [trial-design-audit](skills/trial-design-audit/SKILL.md) | Auditing a trial or meta-analysis for design choices that bias the result (dose, food, timing, endpoints, funding) |
| [conflict-of-interest-map](skills/conflict-of-interest-map/SKILL.md) | Mapping funding, payments, patents, revolving door and product incentives such as EUA conditions |
| [research-integrity-check](skills/research-integrity-check/SKILL.md) | Checking for fraud, fabrication, suppression, publication bias and retractions, in any direction |
| [legal-regulatory-record](skills/legal-regulatory-record/SKILL.md) | Documenting court cases, board actions, agency guidance, legislation and FOIA records |
| [political-influence-map](skills/political-influence-map/SKILL.md) | Investigating lobbying, campaign money, advisory committees, messaging and moderation pressure |

### Templates

- [verification-ledger.md](templates/verification-ledger.md): claim, status, primary source, archive, evidence label.
- [trial-design-table.md](templates/trial-design-table.md): RCT audit columns, including dose in mcg/kg, fed/fasted, days from onset, endpoint and funder.
- [mgkg-case-table.md](templates/mgkg-case-table.md): toxicity case columns with dose, weight, mg/kg, product, duration and outcome.
- [incentives-scale.md](templates/incentives-scale.md): scale-and-power comparison of incentives on each side.
- [integrity-watch-log.md](templates/integrity-watch-log.md): weekly log of new integrity findings.

## Examples

The [`examples/`](examples/) folder holds the worked product of this method applied to ivermectin. **They are examples, not gospel.** Check them against their sources, and expect later findings to correct them.

- [foundational-brief.md](examples/foundational-brief.md): the starting brief, compiled from conversation and unverified when written.
- [overdose-deaths-brief.md](examples/overdose-deaths-brief.md): a second brief on overdose and death reports, also unverified when written.
- [verified-brief.md](examples/verified-brief.md): 35 claims from both briefs checked against primary sources, with corrections, a trial-design table, the legal record, integrity notes and a scale-and-power comparison of incentives.
- [mgkg-case-table.md](examples/mgkg-case-table.md): a case-by-case mg/kg table of poison-center and published toxicity reports set beside trial doses.

## Related repository

[Oncorporation/InvestigatoryScripts](https://github.com/Oncorporation/InvestigatoryScripts) holds Python scripts for investigating data on the internet, including collecting and clipping YouTube video data.

## Third-party OSINT skills (vendored)

The six core skills in [`skills/`](skills/) remain the primary method of this kit. Two third-party MIT skill packs are also included, unchanged, for journalistic verification and passive OSINT. See [ATTRIBUTION.md](ATTRIBUTION.md) for upstream URLs, commit SHAs and license texts.

- [`skills/osint-external/ghongha/`](skills/osint-external/ghongha/): [Ghongha007/osint-skills](https://github.com/Ghongha007/osint-skills). Six verification skills: `verify-image`, `geolocate`, `chronolocate`, `archive-evidence`, `attribute-claims`, `map-a-network`.
- [`skills/osint-external/useosint/`](skills/osint-external/useosint/): [useosint/osint-skills](https://github.com/useosint/osint-skills). 28 passive-first skills plus a router skill, with the upstream `ETHICS.md`.

**Guardrail for third-party skills:** use them read-only, on public information, for journalism and research.

- Some vendored skills are dual-use or aimed at people or infrastructure: for example `dig-through-data-brokers`, `find-anyone`, `hunt-a-handle`, `whose-number-is-this`, `pattern-of-life-from-socials`, `find-exposed-servers`, `find-hidden-subdomains`, `recon-a-domain-passively`, `secrets-in-git-history` and `find-leaks-in-the-wild`. In this kit they are limited to public figures and organizations acting in a public role, and to passive lookups.
- No logging in under false pretenses, no probing or downloading from systems you are not authorized to access, no use of leaked credentials, and no locating, profiling or exposing private individuals.
- Never use breached, leaked or purchased personal data.
- Where an upstream skill and this kit's rules differ, this kit's rules apply.

Other packs are listed in [docs/related-osint-skills.md](docs/related-osint-skills.md). Red-team and penetration-testing reconnaissance packs, such as elementalsouls/Claude-OSINT, stay out of this kit.

## Political-Agent-Skills (vendored)

Charles Fettinger's own [Oncorporation/Political-Agent-Skills](https://github.com/Oncorporation/Political-Agent-Skills) (Apache-2.0) is copied unchanged into [`skills/political-agent-skills/`](skills/political-agent-skills/). That repository is the canonical source; if the copies here fall behind, use it.

| Skill | Use it for in this kit |
|---|---|
| [chaos-seize](skills/political-agent-skills/chaos-seize/SKILL.md) | Recognizing disruption tactics: how an actor creates or exploits disorder, fear or confusion to shift power or shape a narrative |
| [civilization-preserve](skills/political-agent-skills/civilization-preserve/SKILL.md) | Recognizing appeals to order, rule of law and institutional authority, and how they are used to defend or enforce a position |
| [burke-conservative](skills/political-agent-skills/burke-conservative/SKILL.md) | Recognizing arguments from tradition, precedent and gradual change, and resistance to rapid reversal of established practice |
| [counter-chaos](skills/political-agent-skills/counter-chaos/SKILL.md) | Recognizing responses framed as defending constitutional order against destabilization, including how dissent is characterized |

**What they are for:** decoding political and communications tactics when evaluating announcements, advisories, press campaigns and messaging waves. They pair with [political-influence-map](skills/political-influence-map/SKILL.md): that skill documents who spent, funded, lobbied or pressured; these skills help analyze **what play is being run**, which strategy a message uses, who benefits from its timing and framing, and what the wording is doing.

**Guardrail:** use them to analyze strategy, not to instruct anyone to seize power, destabilize institutions or break laws. A strategy reading is an interpretation. Label it as a reasonable inference unless documents show intent, and apply it to messaging from every side, including alternative-treatment promoters.

See [docs/political-skills.md](docs/political-skills.md) and [ATTRIBUTION.md](ATTRIBUTION.md).

## Medical safety

- Nothing in this kit is medical advice, legal advice, or a recommendation to take or avoid any treatment.
- **Never give individual dosing guidance.** Doses quoted in the examples and templates are records of what studies, labels or reports stated, for research and journalism only.
- **Never suggest veterinary products for human use.**
- Decisions about treatment belong with a person and their licensed clinician, with informed consent.

## License

[MIT](LICENSE). Linked third-party documents remain under their own terms; the examples quote short excerpts and link to sources.
