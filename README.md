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
skills/              six reusable investigation skills
templates/           blank ledgers and tables
examples/            worked briefs from the ivermectin investigation
docs/                notes on related external OSINT skill packs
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
- `mgkg-case-table.md`: **forthcoming.** A case-by-case mg/kg table of poison-center and published toxicity reports set beside trial doses.

## Related repository

[Oncorporation/InvestigatoryScripts](https://github.com/Oncorporation/InvestigatoryScripts) holds Python scripts for investigating data on the internet, including collecting and clipping YouTube video data.

## Related OSINT skill packs

Other public skill packs can complement this kit for journalistic, read-only investigation, such as checking images, dating and placing media, archiving evidence and attributing claims. They are **linked, not included**: none of their code is copied into this repo. Check each pack's license and contents yourself before using it.

| Pack | License | Why it fits | Caveats |
|---|---|---|---|
| [Ghongha007/osint-skills](https://github.com/Ghongha007/osint-skills) | MIT | Verification skills: `verify-image`, `geolocate`, `chronolocate`, `archive-evidence`, `attribute-claims`. Best fit for this kit. | Also includes `map-a-network`; use it only for public entities and records. |
| [useosint/osint-skills](https://github.com/useosint/osint-skills) (now [UseOSINT/Skills](https://github.com/UseOSINT/Skills)) | MIT | About 28 passive-first skills, including image checks, finding original images, reading deleted pages and writing an intel brief. | Some skills target people (finding people, handles, phone numbers, data brokers, pattern of life) or infrastructure (subdomains, exposed servers, git secrets). Those are outside this kit's read-only journalism stance and its no-doxxing rule. |
| [danielmiessler/Personal_AI_Infrastructure](https://github.com/danielmiessler/Personal_AI_Infrastructure) (now [danielmiessler/LifeOS](https://github.com/danielmiessler/LifeOS)) | MIT | Research skill with an ethical rule set (`Rules.md`) and a source catalog (`Sources.md`), plus keyless public-records lookups (SEC, courts, nonprofits, contracts, FARA, web archive). | A general-purpose system; only its research rules and public-records sources are relevant here. |
| [frangelbarrera/osint-agent-skills](https://github.com/frangelbarrera/osint-agent-skills) | MIT | OSINT knowledge base, playbooks, ethics notes and case studies. | Includes recon and threat-intel playbooks aimed at domains, emails and usernames; pick only what serves document-based reporting. |

**Out of scope:** [elementalsouls/Claude-OSINT](https://github.com/elementalsouls/Claude-OSINT) and most penetration-testing reconnaissance skills are built for red-team and bug-bounty work. They do not fit this kit's read-only journalism stance and are not recommended here.

See [docs/related-osint-skills.md](docs/related-osint-skills.md) for details.

## Medical safety

- Nothing in this kit is medical advice, legal advice, or a recommendation to take or avoid any treatment.
- **Never give individual dosing guidance.** Doses quoted in the examples and templates are records of what studies, labels or reports stated, for research and journalism only.
- **Never suggest veterinary products for human use.**
- Decisions about treatment belong with a person and their licensed clinician, with informed consent.

## License

[MIT](LICENSE). Linked third-party documents remain under their own terms; the examples quote short excerpts and link to sources.
