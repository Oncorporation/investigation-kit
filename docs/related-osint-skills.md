# Related OSINT skill packs

Checked on Jan 1, 2027. These external packs are **linked only**. Their code is not vendored in this repository. Licenses and contents can change; re-check before relying on them.

This kit is for journalistic, read-only investigation of public documents. Useful additions are skills that verify media, preserve evidence and attribute claims. Skills that locate private people, probe infrastructure or support offensive testing are out of scope.

## Good fits

### Ghongha007/osint-skills (best fit)
- URL: https://github.com/Ghongha007/osint-skills
- License: MIT
- Description: "Agent skills for verification: geolocation, chronolocation, image checks, evidence archiving, claim attribution."
- Skills: `verify-image`, `geolocate`, `chronolocate`, `archive-evidence`, `attribute-claims`, `map-a-network`.
- Use with: [`osint-source-trace`](../skills/osint-source-trace/SKILL.md), for checking photos and videos cited in claims and preserving evidence.

### useosint/osint-skills
- URL: https://github.com/useosint/osint-skills (redirects to https://github.com/UseOSINT/Skills)
- License: MIT
- Description: 28 OSINT agent skills, "Ethical, sourced, passive-first."
- Relevant: `is-this-photo-real`, `find-the-original-image`, `where-was-this-taken`, `geolocate-from-pixels`, `read-deleted-pages`, `who-really-owns-it`, `x-ray-a-company`, `write-the-intel-brief`.
- Out of scope for this kit: skills aimed at locating or profiling people (`find-anyone`, `hunt-a-handle`, `whose-number-is-this`, `dig-through-data-brokers`, `pattern-of-life-from-socials`) and infrastructure recon (`find-hidden-subdomains`, `find-exposed-servers`, `secrets-in-git-history`).

### danielmiessler/Personal_AI_Infrastructure (OSINT / Research)
- URL: https://github.com/danielmiessler/Personal_AI_Infrastructure (redirects to https://github.com/danielmiessler/LifeOS)
- License: MIT
- Relevant: the Research skill's `Rules.md` (ethical framework: stops for private individuals, no work-arounds of refusals, no breached or leaked personal data) and `Sources.md` (source catalog), plus `Tools/OsintLookup.ts` for keyless public-records lookups (sanctions, SEC, courts, nonprofits, federal contracts, web-archive history, FARA).

### frangelbarrera/osint-agent-skills
- URL: https://github.com/frangelbarrera/osint-agent-skills
- License: MIT
- Description: OSINT knowledge base and MCP server for AI agents, with playbooks, ethics notes and case studies.
- Relevant: `knowledge/`, `ethics/` (including anti-hallucination and privacy guidelines), `case-studies/`.
- Caveat: includes recon and threat-intel playbooks for domains, emails and usernames.

## Out of scope

- [elementalsouls/Claude-OSINT](https://github.com/elementalsouls/Claude-OSINT): described by its author as skills for "authorized red-team and bug-bounty engagements", including recon, secret patterns and attack-path templates.
- Most penetration-testing reconnaissance skills, for the same reason.

These do not fit this kit's read-only journalism stance.
