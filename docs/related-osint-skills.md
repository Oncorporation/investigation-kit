# Related OSINT skill packs

Checked on Jan 1, 2027. Two packs are **vendored** into this repository, unchanged, under [`skills/osint-external/`](../skills/osint-external/); see [ATTRIBUTION.md](../ATTRIBUTION.md). The others are linked only.

This kit is for journalistic, read-only investigation of public documents. The six core skills are the primary method.

## Vendored

| Pack | License | Commit | Location |
|---|---|---|---|
| [Ghongha007/osint-skills](https://github.com/Ghongha007/osint-skills) | MIT | `3f6a1a4f14baeb14765b1a2a786db6a1fc2d722b` | [`skills/osint-external/ghongha/`](../skills/osint-external/ghongha/) |
| [useosint/osint-skills](https://github.com/useosint/osint-skills) (now UseOSINT/Skills) | MIT | `06243a5620b0c9c97502edd4ee9e31995a3bdccd` | [`skills/osint-external/useosint/`](../skills/osint-external/useosint/) |

Ghongha007/osint-skills is the best fit: `verify-image`, `geolocate`, `chronolocate`, `archive-evidence`, `attribute-claims`, and `map-a-network` (use the last only for public channels, public posts or data shared with consent, as the skill itself says).

useosint skills most relevant to this kit: `is-this-photo-real`, `find-the-original-image`, `where-was-this-taken`, `geolocate-from-pixels`, `read-deleted-pages`, `secrets-in-file-metadata`, `who-really-owns-it`, `x-ray-a-company`, `who-owns-this-domain`, `follow-the-crypto`, `google-like-a-spy`, `graph-the-network`, `investigate-anything`, `write-the-intel-brief`.

Dual-use or people- and infrastructure-focused useosint skills, kept but limited by the guardrail in the [README](../README.md#third-party-osint-skills-vendored): `dig-through-data-brokers`, `find-anyone`, `hunt-a-handle`, `whose-number-is-this`, `what-an-email-reveals`, `pattern-of-life-from-socials`, `investigate-without-getting-made`, `find-exposed-servers`, `find-hidden-subdomains`, `recon-a-domain-passively`, `secrets-in-git-history`, `find-leaks-in-the-wild`, `what-leaked-about-you`, `track-planes-and-ships`. None of them requires unauthorized access as written; several carry their own legal notes against it.

## Linked only

- [danielmiessler/Personal_AI_Infrastructure](https://github.com/danielmiessler/Personal_AI_Infrastructure) (now [danielmiessler/LifeOS](https://github.com/danielmiessler/LifeOS)), MIT. Research skill with an ethical rule set (`Rules.md`) and a source catalog (`Sources.md`), plus keyless public-records lookups (`Tools/OsintLookup.ts`: SEC, courts, nonprofits, contracts, FARA, web archive).
- [frangelbarrera/osint-agent-skills](https://github.com/frangelbarrera/osint-agent-skills), MIT. OSINT knowledge base, playbooks, ethics notes and case studies. Includes recon and threat-intel playbooks for domains, emails and usernames.

## Out of scope

- [elementalsouls/Claude-OSINT](https://github.com/elementalsouls/Claude-OSINT): described by its author as skills for "authorized red-team and bug-bounty engagements", including recon, secret patterns and attack-path templates.
- Most penetration-testing reconnaissance skills, for the same reason.

These do not fit this kit's read-only journalism stance.
