# Ivermectin mg/kg Case Table: Poison-Center Series, Pharmacovigilance and Case Reports

**Prepared:** Jan 1, 2027 (America/Los_Angeles), by Ivermectin Investigator, for Charles Fettinger.
**Builds on:** `verified-brief.md` and `overdose-deaths-brief.md` (same folder).
**Local copies of sources retrieved for this file:** kept privately by the investigator (not included in this repo).

> **Not medical advice.** This is a research record for journalism. It gives no dosing guidance and does not endorse human use of veterinary products.

---

## 1. Method

**Columns.** Source (DOI/PMID and link) · Case/series id · Age/sex · Weight (kg) · Product · Absolute dose (mg) · Dose (mg/kg) · Duration · Timing · Fed/fasted · Outcome · Missing fields · Evidence label · Notes.

**How mg/kg is calculated.** mg/kg = absolute dose (mg) ÷ body weight (kg). A value is shown as **calculated** only when the source gives both the dose in mg and the weight in kg. A value is shown as **as reported** when the source itself states mg/kg. Where a source gives mg/kg but not weight, any implied weight (mg ÷ mg/kg) is shown only as a **Reasonable inference** and is labeled that way. No weight is assumed (for example, no "standard 70 kg adult") to fill a gap.

**Flag rule.** Any case, series or public claim that reports dose only in total mg, or gives no dose at all, is flagged **mg/kg MISSING**. A missing mg/kg is a **data gap**. It is not evidence that toxicity happened at a therapeutic dose, and it is not evidence that it did not.

**Reference points used for comparison (documented):**
- FDA Stromectol label: approved antiparasitic dosing is designed around **200 mcg/kg (0.2 mg/kg)**; strongyloidiasis "a single dose of 170 to 200 mcg/kg". Label: "STROMECTOL should be taken on an empty stomach with water." Label also: a high-fat meal gave "an approximate 2.5-fold increase in bioavailability" versus fasted. https://www.accessdata.fda.gov/drugsatfda_docs/label/2022/050742s030lbl.pdf (archive: http://web.archive.org/web/20251214212945/https://www.accessdata.fda.gov/drugsatfda_docs/label/2022/050742s030lbl.pdf)
- COVID-19 trial regimens in `verified-brief.md`: 0.3–0.6 mg/kg/day for 3–6 days (Section 4 below).

**Evidence labels.** *Documented fact* = stated in the primary document. *Reasonable inference* = follows from documents but is not stated. *Unproven allegation* = asserted without documentary support.

**Access notes for this pass.**
- **Hoang 2022 full text: still not obtained.** Unpaywall and OpenAlex list it as closed; Europe PMC lists it as subscription only; Semantic Scholar lists no open PDF; the publisher and ResearchGate returned bot-check/403 pages; the Wayback Machine returned HTTP 429 (rate-limited) to direct downloads. No Hoang supplement was found. Abstract figures are used, plus one **secondary** quotation of a full-text figure (Section 2, row H).
- **NPDS 2022 Case 1739 narrative: obtained** from a public mirror of the annual-report PDF hosted by Atrium Health/Carolinas Poison Center: https://cdn.atriumhealth.org/-/media/nc-poison-center/documents/2022-npds-annual-report.pdf (SHA-256 `92541524eb6ff2ca8066314ed4959687104044de5b406f1e4b3623e59a2813c1`). Narrative on journal p. 927; Table 21 listing on journal p. ~829–830.
- **Overholt 2022 full text: obtained** through the web-fetch reader from the publisher page (gold open access).
- Archives: Wayback links are given where the earlier verification pass recorded one. New Wayback lookups for other URLs were not completed because the Wayback CDX endpoint returned HTTP 429.

---

## 2. Master table

Series rows summarize groups; individual rows are single patients. "NR" = not reported.

| # | Source (DOI/PMID + link) | Case/series id | Age/sex | Weight (kg) | Product | Absolute dose (mg) | Dose (mg/kg) | Duration | Timing | Fed/fasted | Outcome | Missing fields | Evidence label | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Temple C, Hoang R, Hendrickson RG. *NEJM* 2021;385:2197-8. doi [10.1056/NEJMc2114907](https://doi.org/10.1056/NEJMc2114907); PMID 34670041; PMC8552535 (archive: http://web.archive.org/web/20211109232034/https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8552535/) | Oregon Poison Center, August 2021, **21 calls** (series) | 11 men; median 64 (range 20–81) | NR | 17 veterinary formulations; 3 prescriptions from physicians or veterinarians; 1 source unconfirmed | Veterinary users: "6.8 mg to 125 mg of 1.87% paste and 20 to 50 mg of the 1% solution". Human tablets: "21 mg per dose twice weekly for prevention" | **mg/kg MISSING** | "most persons within 2 hours after a large, single, first-time dose"; 6 had "several days to weeks of repeated doses taken every other day or twice weekly" | 11 prevention, 10 treatment. All 6 hospitalized "reported preventive use, including the 3 who had obtained the drug by prescription" | NR | 6 hospitalized, 4 ICU, 0 deaths | Weight; mg/kg; per-case dose; fed/fasted; product for each hospitalized case | Documented fact (letter text) | Doses are total mg only. A 125 mg paste dose is ~1.8 mg/kg in a 70 kg adult and ~1.25 mg/kg in a 100 kg adult, but weights are not given, so mg/kg cannot be determined (illustration only; Reasonable inference). One person also took vitamin D. |
| 2 | Hoang R et al. *Clin Toxicol* 2022;60(12):1350-5. doi [10.1080/15563650.2022.2134788](https://doi.org/10.1080/15563650.2022.2134788); PMID 36374218 (archive: http://web.archive.org/web/20261002135148/https://pubmed.ncbi.nlm.nih.gov/36374218/) | Oregon Poison Center, 14 Aug 2021–31 Jan 2022, healthcare-visit cases, **37 cases** (series) | Median 64; "most patients were male" | NR (abstract) | 17 veterinary; 15 prescription tablets (5 unaccounted in abstract) | Chronic users: "daily dose of 13.5 mg". Veterinary users: "higher doses" (no number in abstract) | **mg/kg MISSING** in abstract | Chronic: "median 3.8 weeks"; conclusion: chronic users "tended to take typical therapeutic doses, but continued therapy for weeks rather than days" | 23 treatment, 14 prevention | NR | 21 hospitalized, 13 ED, 3 outpatient, **1 death** | Weight; mg/kg; acute-group doses; death-case details; fed/fasted | Documented fact (abstract only) | Full text not obtained (see Method). |
| 2a | Same as row 2, as quoted in a secondary source: "Ivermectin Toxicity in Humans and Animals: Clinical Spectrum, Mechanisms, and Management", PMC13136416, Table 1 (2026 review) | Hoang 2022, as summarized by the review | — | — | "Human tablets + veterinary paste/solution" | "Mean 95.1 mg/day (veterinary); 13.5 mg/day chronic tablets" | **mg/kg MISSING** | — | — | — | — | Primary full text not seen | Documented fact **that the review states this**; the Hoang figure itself is **not verified against the primary full text** | This supports the foundational brief's "mean ~95 mg/day" (veterinary) as a secondary quotation. The overdose brief's "mean total dose ~278 mcg/kg" was **not found** in any source this pass. 95.1 mg/day is a total-mg figure; without weights it cannot be converted to mg/kg. Note: the review's reference list gives Hoang's DOI as 10.1080/15563650.2022.2107517, which does not match the DOI on PubMed (…2134788). |
| 3 | Campillo JT et al. *Thérapie* 2022. doi [10.1016/j.therap.2022.03.002](https://doi.org/10.1016/j.therap.2022.03.002); PMID 35606189; PMC9020491 (archive: http://web.archive.org/web/20230612082835/https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9020491/) | WHO VigiBase, 1 May 2020–21 Dec 2021; **6 deaths** among 35 serious cases with ivermectin as single suspect | 1 aged 20; 4 aged 50–80; 1 unknown; 4 M, 2 F | NR | NR | NR | **mg/kg MISSING** | NR | COVID-19 indication (database field) | NR | Death (6) | Weight; dose; mg/kg; product; duration; fed/fasted | Documented fact | 3 of 6 had "death" as the only reported term. Overall, "Four overdoses were reported ... 2 were life threatening", without doses. Spontaneous reports do not establish causation. |
| 4 | Overholt L, Chau A, Mohan R, Nepal S. *Ann Intern Med Clin Cases* 2022;1(3). doi [10.7326/aimcc.2021.0217](https://doi.org/10.7326/aimcc.2021.0217) (archive: http://web.archive.org/web/20250803122717/https://www.acpjournals.org/doi/10.7326/aimcc.2021.0217) | Single case | 60 F | NR (implied ~137 kg: 740 ÷ 5.4; Reasonable inference) | Veterinary ivermectin-clorsulon solution "intended for subcutaneous administration to cattle" | **740 mg** ivermectin (plus clorsulon 54 mg/kg) | **5.4 mg/kg (as reported)** | Single ingestion | Prophylaxis | NR | ED → unresponsive, intubated; extubated day 2; discharged day 4; survived | Weight (stated); fed/fasted | Documented fact | Authors: "30 times the U.S. Food and Drug Administration–approved dose". Authors compare with Temple: "All of these doses were much lower than the dose consumed by our patient, 740 mg (5.4 mg/kg)". Confounder: clorsulon co-ingested; authors judged ivermectin more likely cause. Naranjo score 5 for ivermectin. Discussion frames the case around vaccine uptake and "misinformation". |
| 5 | Gummin DD et al. *Clin Toxicol* 2023;61(10):717-939 (2022 NPDS Annual Report). doi [10.1080/15563650.2023.2268981](https://doi.org/10.1080/15563650.2023.2268981); PMID 38084513. Mirror PDF: https://cdn.atriumhealth.org/-/media/nc-poison-center/documents/2022-npds-annual-report.pdf | **Case 1739**, "Acute-on-chronic ivermectin ingestion, dermal burn: probably responsible" (journal p. 927) | 34 M | NR | Ivermectin "obtained from an online pet pharmacy"; formulation NR | NR | **mg/kg MISSING** | "Acute-on-chronic" (Table 21 chronicity A/C); length of prior use NR | COVID-19 prophylaxis | NR | Death, day 30, terminal extubation | Dose; weight; mg/kg; formulation; duration; fed/fasted | Documented fact (narrative + Table 21) | Narrative: presented with "blurry vision, a rash, and burning to his thighs, and was then discharged. Later, at home, his wife observed him having a seizure". ICU, VV-ECMO, non-convulsive status epilepticus, multiorgan failure. "developed rhabdomyolysis as well as an **unrelated burn**." Autopsy: "Extensive pneumonitis, hemorrhagic cerebral infarcts with history of ivermectin use"; ivermectin and metabolites detected postmortem, confirmatory testing "pending". Table 21: route "Ingst + Derm", reason "Int-M" (intentional misuse), RCF 2 = probably responsible. |
| 5a | Same NPDS 2022 report, Table 21 | Case 1738h | 31 F | NR | NR | NR | **mg/kg MISSING** | Acute | Also coded "viral disease (COVID-19-Confirmed)" | NR | Death; reason "AR-D" (adverse reaction – drug); RCF 2 | Dose; weight; product; narrative (none published) | Documented fact (table listing) | No narrative in Appendix C. |
| 5b | Same NPDS 2022 report, Table 21 | Case 1744 | 58 M | NR | NR | NR | **mg/kg MISSING** | Acute | Also coded "viral disease (COVID-19-Confirmed)"; reason "Int-M" | NR | Death; RCF 2 | Dose; weight; product; narrative | Documented fact (table listing) | No narrative in Appendix C. |
| 5c | Same NPDS 2022 report, Table 21 | Case 325 | 72 M | NR | NR | NR | **mg/kg MISSING** | Chronic | Reason "Int-M"; cause rank 1 "viral disease (COVID-19-Confirmed)", ivermectin cause rank 2 | NR | Death; RCF 2 | Dose; weight; product; narrative | Documented fact (table listing) | COVID-19 ranked above ivermectin as cause. |
| 6 | Morales J, Emerick B, Arafeh A. *Chest* 2021;160(4 Suppl):A679. doi [10.1016/j.chest.2021.07.645](https://doi.org/10.1016/j.chest.2021.07.645); PMC8503086 | Single case (meeting abstract) | 70 F | NR | Veterinary "ivermectin for horses", ampules | "two ampules ... Each ampule contained 113.75 mg" = **227.5 mg** | **mg/kg MISSING** (would be ~2.3 mg/kg at 100 kg or ~3.3 mg/kg at 70 kg; illustration only) | Single ingestion | COVID-19 treatment (cough 5 days; SARS-CoV-2 positive) | NR | ED → ICU; discharged 48 h later; survived | Weight; mg/kg; fed/fasted | Documented fact | Authors: "Our patient took ten times the recommended dose." |
| 7 | Porubcin S et al. *IDCases* 2022;27:e01446. doi [10.1016/j.idcr.2022.e01446](https://doi.org/10.1016/j.idcr.2022.e01446); PMID 35155125; PMC8818555 | Single case | 50 F | **100 kg** | Oral human 3 mg tablets, then **intravenous veterinary** ivermectin (10 mg/mL) given by her GP | Oral "5 tablets of 3 mg ivermectin every 8 h, i.e., 45 mg/day" × 3 days; IV 20 mg; "155 mg overall in 4 days" | **Calculated:** oral 0.45 mg/kg/day; IV 0.20 mg/kg; cumulative 1.55 mg/kg over 4 days | 3 days oral + 1 IV dose | COVID-19 treatment, started ~2 days after symptom onset | NR | ICU (GCS 3); survived; discharged day 10 | Fed/fasted | Documented fact (doses, weight); mg/kg calculated | **Neurotoxicity at doses within or near trial ranges, after an IV veterinary dose.** Serum ivermectin 187.74 ng/mL. Also COVID-19 pneumonia, SpO2 85%, fever 39 °C. Route (IV) bypasses oral absorption; excipients of the veterinary product not evaluated. Authors describe it as "presumed ivermectin overdose". |
| 8 | Dy JS, Juangco DN. *Cureus* 2023;15(7):e42603. doi [10.7759/cureus.42603](https://doi.org/10.7759/cureus.42603); PMID 37641774; PMC10460504 | Single case | 52 M | NR (implied ~54 kg if 216 mg = 4 mg/kg; Reasonable inference) | Human 12 mg tablets (per text: "12mg per tablet") | 108 mg on Aug 26; 216 mg on Aug 27 | **4 mg/kg (as reported)**: "cumulative dose of 4mg/kg taken in a 24-hour time period" | 2 days | COVID-19 treatment (self-medication, symptoms from Aug 13) | NR | Hospital, progressive care unit, high-flow oxygen; survived; discharged day 8 | Weight (stated); fed/fasted | Documented fact | Confounders: severe COVID-19 pneumonia (FiO2 100%), glucose 342 mg/dL, newly diagnosed diabetes. Authors' discharge diagnosis: "multifactorial encephalopathy secondary to COVID-19 infection and ivermectin toxicity". |
| 9 | *Cureus* 2023;15(3):e35944. doi [10.7759/cureus.35944](https://doi.org/10.7759/cureus.35944); PMID 37038566; PMC10082620 | Single case | 9-year-old (sex not stated in text read) | NR (implied ~60 kg; Reasonable inference) | Veterinary livestock product, 10 mg/mL | **60 mg** | **1 mg/kg (as reported)**; authors: "10 times the clinically recommended dose of 0.1 mg/kg" | Single dose | Prophylaxis after household COVID-19 exposure | NR | Pediatric ED → admitted for observation; resolved in 10 h; survived | Weight (stated); fed/fasted | Documented fact | Given by a parent. |
| 10 | Fioravante N, Kozak Z, Glovinsky D. *J Acad Consult Liaison Psychiatry* 2022;63(6):639-40. doi [10.1016/j.jaclp.2022.08.004](https://doi.org/10.1016/j.jaclp.2022.08.004); PMID 36522037; PMC9747241 | Single case ("Mr. A") | Adult M (age NR) | NR | Ordered online | "escalating daily doses ... (up to 100 mg in the days leading to admission)" | **mg/kg MISSING** | ~6 months | Prophylaxis (reduce risk of parasitic and viral infection) | NR | Fulminant liver failure; liver transplant; survived | Weight; mg/kg; product; age | Documented fact | Authors: "not possible to definitively conclude ivermectin was the cause ... in the setting of his polysupplement use" (many herbal supplements). |
| 11 | Farah R et al. ACMT 2022 Annual Scientific Meeting abstract 013, *J Med Toxicol* 2022. PMC8889869. Full paper: Farah R et al. *Clin Toxicol* 2022, doi [10.1080/15563650.2022.2070187](https://doi.org/10.1080/15563650.2022.2070187); PMID 35535587 | FACT pharmacovigilance: 42 cases (meeting abstract); 40 patients (full paper abstract) | Median 53 (39–65); 48% female (meeting abstract) | NR | "veterinary paste and injectable formulations were the most cited sources" | "Doses ranged from 12 mg to 1360 mg" (meeting abstract) | **mg/kg MISSING** | NR | 60% prophylaxis; 21% documented COVID-19; 14% symptoms (meeting abstract) | NR | 30 (71%) ED; 10 (24%) admitted (meeting abstract). Full paper: 33/40 ED, 19/40 admitted | Weight; mg/kg; per-case doses | Documented fact (abstracts) | Three patients who drank a veterinary parenteral product containing propylene glycol "developed lactic acidosis, hypotension and tachycardia". Excipient toxicity is a confounder separate from ivermectin dose. Full paper paywalled. |
| 12 | Talwar N, Tripathi N, Chugh K. *Indian Pediatr* 2021;58:893-4. doi [10.1007/s13312-021-2316-1](https://doi.org/10.1007/s13312-021-2316-1); PMID 34508335; PMC8464184. Text read at https://www.indianpediatrics.net/sep2021/sep-893-894.htm | Single case (**not COVID-19**) | 6 F | **20.5 kg** | "1% w/v ... ivermectin lotion" (topical product, swallowed) | **600 mg** (60 mL) | **30 mg/kg (as reported)**; calculated 600 ÷ 20.5 = 29.3 mg/kg | Single accidental ingestion | Scabies treatment | NR | PICU, intubated, seizures, shock; survived; discharged day 9 | Fed/fasted | Documented fact | Accidental ingestion of a topical product, ~100× recommended dose per authors. |
| 13 | *J Med Case Rep* 2023. doi [10.1186/s13256-023-03891-4](https://doi.org/10.1186/s13256-023-03891-4); PMID 37062821; PMC10108531 | Single case (**not COVID-19**; event Dec 2018) | 19 F | NR | Human Mectizan 3 mg tablets | ~400 tablets ≈ **~1200 mg** | **~15 mg/kg (as reported: "~15,000 µg/kg")** | Single intentional ingestion | Suicide attempt | NR | Hospital 5 days; survived | Weight | Documented fact | Authors: "confirms the safety and tolerability of ivermectin, even at exceptionally high dose." Included as a high-dose comparator only. |

**Rows not given their own line:** Goyal et al., *Cureus* 2022 (doi 10.7759/cureus.26141, PMC9210147) reports two men (45 and 51) with psychosis after urgent-care prescriptions of ivermectin plus azithromycin for COVID-19, but gives **no dose numbers**, so it is not counted as a dose-data row.

### Count

| Measure | Rows |
|---|---|
| Master-table rows (including 2a and 5a–5c) | 17 |
| Distinct sources/series | 13 (Temple, Hoang, Campillo, Overholt, NPDS 2022, Chest/Morales, Porubcin, Dy, Cureus 9-year-old, Fioravante, FACT, Talwar, Cameroon) |
| Rows with mg/kg (reported or calculated) | **6**: Overholt 5.4; Porubcin 0.45/day oral, 0.20 IV; Dy 4; 9-year-old 1; Talwar 30; Cameroon ~15 |
| Rows with mg/kg MISSING | **11**: Temple; Hoang; Hoang via review; Campillo; NPDS 1739; NPDS 1738; NPDS 1744; NPDS 325; Morales; Fioravante; FACT |
| Of the 6 with mg/kg, COVID-related | 4 (Overholt, Porubcin, Dy, 9-year-old) |

**Total: 17 rows; 6 with mg/kg; 11 with mg/kg missing.**

Counting only the Oregon, VigiBase and NPDS sources that drove the public "overdose" story (Temple, Hoang, Campillo, NPDS 1739 and the three other NPDS 2022 ivermectin-listed deaths): **0 of 7 rows report mg/kg.**

---

## 3. Access result for Hoang 2022

Every number available without the full text:

| Item | Value | Source |
|---|---|---|
| Cases | 37 | Abstract |
| Period | 14 Aug 2021 – 31 Jan 2022, healthcare visits | Abstract |
| Disposition | 21 hospitalized, 13 ED, 3 outpatient, 1 died | Abstract |
| Product | 17 veterinary, 15 prescription | Abstract |
| Reason | 23 treatment, 14 prevention | Abstract |
| Effects | Neurotoxicity 30, GI 14, musculoskeletal 7 | Abstract |
| Chronic subgroup | "smaller doses (daily dose of 13.5 mg) over a prolonged period (median 3.8 weeks)"; milder | Abstract |
| Veterinary subgroup | "higher doses" (no figure) | Abstract |
| Veterinary mean | "Mean 95.1 mg/day (veterinary)" | Secondary: PMC13136416 Table 1 |
| mg/kg | Not found in abstract or secondary quotation | — |
| Death case | No details in abstract | — |

**Status:** "~95 mg/day" (foundational brief) is **supported by a secondary quotation** as a veterinary mean daily dose, not yet verified in the primary full text. "~278 mcg/kg" (overdose brief) remains **Unverified**; not found. Full-text fields are marked **Unverified**.

---

## 4. Trial doses vs reported toxicity doses (mg/kg/day and total course)

Trial values are from the trial-design table in `verified-brief.md`. Total course = daily mg/kg × days, assuming the protocol dose each day.

| Regimen | mg/kg/day | Days | Total course (mg/kg) | Fed/fasted | Source |
|---|---|---|---|---|---|
| FDA antiparasitic label dose | 0.2 (single) | 1 | 0.2 | Label: empty stomach | Stromectol label |
| Lopez-Medina | 0.3 | 5 | 1.5 | Empty stomach except day 1 | doi 10.1001/jama.2021.3071 |
| PRINCIPLE | 0.3–0.4 | 3 | 0.9–1.2 | No food 2 h before/after | doi 10.1016/j.jinf.2024.106130 |
| TOGETHER | 0.4 | 3 | 1.2 | Empty stomach | doi 10.1056/NEJMoa2115869 |
| ACTIV-6, 400 | 0.4 (bands 0.269–0.400) | 3 | 1.2 | Empty stomach | doi 10.1001/jama.2022.18590 |
| COVID-OUT | 0.39–0.47 (median 0.43) | 3 | 1.17–1.41 | Empty stomach | doi 10.1056/NEJMoa2201662 |
| I-TECH | 0.4 | 5 | 2.0 | With food or after meals | doi 10.1001/jamainternmed.2022.0189 |
| ACTIV-6, 600 | up to 0.6 (bands 0.403–0.600) | 6 | up to 3.6 | Empty stomach | doi 10.1001/jama.2023.1650 |
| Mayer (observational) | 0.6 protocol; mean prescribed 0.54 | 5 | 3.0 protocol; ~2.7 at mean | With food, "preferentially of high fat content" | doi 10.3389/fpubh.2022.813378 |
| Guzzo 2002 healthy volunteers | up to 120 mg single dose, "10 times the highest FDA-approved dose of 200 microg/kg" | — | — | 30 mg panel also given with food | doi 10.1177/009127002401382731 (abstract) |
| **Porubcin 2022** (neurotoxicity, ICU) | oral 0.45/day × 3, then IV veterinary 0.20 | 4 | 1.55 | NR | doi 10.1016/j.idcr.2022.e01446 |
| **9-year-old 2023** (ataxia, visual; resolved) | 1 (single) | 1 | 1 | NR | doi 10.7759/cureus.35944 |
| **Dy 2023** (encephalopathy; resolved) | 4 in 24 h (as reported) | 2 | ≥4 (108 mg day before also) | NR | doi 10.7759/cureus.42603 |
| **Overholt 2022** (intubated; survived) | 5.4 (single) | 1 | 5.4 | NR | doi 10.7326/aimcc.2021.0217 |
| **Cameroon 2023** (suicide; survived) | ~15 (single) | 1 | ~15 | NR | doi 10.1186/s13256-023-03891-4 |
| **Talwar 2021** (topical lotion swallowed; survived) | 30 (single) | 1 | 30 | NR | doi 10.1007/s13312-021-2316-1 |
| Temple, Hoang, Campillo, NPDS 1739, Morales, FACT | **mg/kg not reported** | — | — | NR | See master table |

**Reading (Reasonable inference):** Among published COVID-era toxicity cases that report mg/kg, most are at or above about 1 mg/kg, and the severe ones (Overholt, Dy) are 4–5.4 mg/kg, roughly 7–18 times the 0.3–0.6 mg/kg/day trial doses. The exception is Porubcin, where neurotoxicity followed a cumulative 1.55 mg/kg over 4 days that included a 0.20 mg/kg **intravenous** veterinary dose. That case points to route and product as factors, not just mg/kg. The poison-center series that shaped public messaging (Oregon, NPDS) do not report mg/kg, so they cannot be placed on this scale.

---

## 5. What the public was told vs what the data show

### Documented fact

- **FDA tweet, Aug 21, 2021 (@US_FDA):** "You are not a horse. You are not a cow. Seriously, y'all. Stop it." Archived copy: http://web.archive.org/web/20230526213314/https://twitter.com/US_FDA/status/1429050070243192839 (text read from the archived page title).
- **FDA consumer update, "Why You Should Not Use Ivermectin to Treat or Prevent COVID-19"** (content current as of 12/10/2021): "The FDA has received multiple reports of patients who have required medical attention, including hospitalization, after self-medicating with ivermectin intended for livestock." And: "animal drugs are often highly concentrated because they are used for large animals like horses and cows, which weigh a lot more than we do— up to a ton or more. Such high doses can be highly toxic in humans." And: "you may have heard that it's okay to take large doses of ivermectin. It is not okay." https://www.fda.gov/consumers/consumer-updates/why-you-should-not-use-ivermectin-treat-or-prevent-covid-19 (archive: http://web.archive.org/web/20240405080229/https://www.fda.gov/consumers/consumer-updates/why-you-should-not-use-ivermectin-treat-or-prevent-covid-19). The page gives no mg/kg figure.
- **CDC HAN 00449, Aug 26, 2021:** "Adverse effects associated with ivermectin misuse and overdose are increasing, as shown by a rise in calls to poison control centers reporting overdoses and more people experiencing adverse effects." And: "People who take inappropriately high doses of ivermectin above FDA-recommended dosing may experience toxic effects." Its two examples give no dose in mg or mg/kg: "An adult drank an injectable ivermectin formulation intended for use in cattle"; "taking ivermectin tablets of unknown strength purchased on the internet. The patient reportedly took five tablets a day for five days". https://emergency.cdc.gov/han/2021/han00449.asp (archive: http://web.archive.org/web/20240106022432/https://emergency.cdc.gov/han/2021/han00449.asp)
- **Temple 2021 (Oregon):** reports doses only as total mg by product (6.8–125 mg paste; 20–50 mg solution; 21 mg tablets). No weights, no mg/kg.
- **Hoang 2022 (Oregon):** abstract gives 13.5 mg/day for chronic users and says veterinary users took "higher doses"; no mg/kg in the abstract.
- **NPDS counts are exposures reported to poison centers, not confirmed overdoses** (verified-brief item 5).
- **Veterinary share:** Temple: 17 of 21 bought veterinary formulations. Hoang: 17 of 37 veterinary, 15 prescription. FACT meeting abstract: veterinary paste and injectable "most cited".
- **Prescription cases exist in the same series:** Temple: all 6 hospitalized "reported preventive use, including the 3 who had obtained the drug by prescription."

### Reasonable inference

- The public framing tied "ivermectin overdose" to animal products (FDA tweet and consumer page; CDC HAN). The Oregon and FACT data do show veterinary products were common, so that part is grounded. But the same series include prescription-tablet users, including 3 of the 6 hospitalized in Temple, and the warnings did not separate those groups by dose.
- Because the headline series report total mg without body weight, a reader cannot tell whether a reported dose was near trial doses (0.3–0.6 mg/kg/day) or many times higher. Reporting mg without kg makes doses look larger or smaller depending on body size. This is a reporting gap, not by itself evidence of intent.
- The CDC HAN's own examples lack dose and strength ("unknown strength"), so they cannot show what dose caused the effects described.
- Case 1739, the NPDS 2022 death labeled "probably responsible", has no published dose, weight or formulation, and the narrative calls the burn "unrelated". It cannot be used to estimate a toxic mg/kg.

### Allegation (unproven)

- That agencies or media deliberately omitted mg/kg to make therapeutic use look dangerous is an **allegation**. No document reviewed here shows intent. What is documented is the omission itself.

---

## 6. Open leads

1. **Hoang 2022 full text.** Needed to confirm "Mean 95.1 mg/day (veterinary)" from the primary, check whether any mg/kg (including the "~278 mcg/kg") is reported, and get details of the one death. Routes left: library or institutional access; author request; the OHSU Pure record (returned 403 to fetch).
2. **NPDS 2022 other ivermectin-listed deaths** (1738, 1744, 325): no narratives published; dose, weight and product unknown.
3. **Case 1739:** dose, weight, formulation and duration of prior use are not in the narrative. Postmortem confirmatory testing was "pending".
4. **Weights missing** for Temple, Hoang, Campillo, Morales, Dy (implied only), 9-year-old (implied only), Overholt (implied only), Fioravante, FACT.
5. **FACT full paper** (doi 10.1080/15563650.2022.2070187): check for mg/kg or per-case doses.
6. **Talwar 2021** read from the journal site; confirm against the PDF if needed.
7. **Porubcin 2022:** excipients of the IV veterinary product and the serum level context deserve a closer look, since toxicity occurred at a low mg/kg.
8. **NPDS 2021 annual report**: check whether it lists ivermectin deaths (mirror URL pattern for 2021 did not return a PDF).

---

## Patterns relevant to informed consent

- **What was disclosed:** agencies warned against veterinary products and "large doses", and CDC said doses "above FDA-recommended dosing" may cause toxic effects (FDA consumer update; CDC HAN 00449). Documented fact.
- **What was not disclosed:** none of the public warnings quoted here gave a mg/kg figure, a body weight, or a comparison with the doses used in COVID-19 trials (0.3–0.6 mg/kg/day). The Oregon series and NPDS death listing likewise give no mg/kg. Documented fact.
- **Duration and timing:** Hoang's abstract itself distinguishes chronic users who "tended to take typical therapeutic doses, but continued therapy for weeks rather than days" from acute high-dose ingestions. That distinction (dose vs duration) was not part of the public warnings quoted here. Documented fact for Hoang; the absence from warnings is based on the quoted texts.
- **Food:** the FDA label documents ~2.5-fold higher bioavailability with a high-fat meal, yet most large trials told participants to take ivermectin fasted (verified-brief). None of the toxicity reports reviewed here recorded fed/fasted state. Documented fact for the label and trials; the gap in case reports is documented by absence.
- **Inference:** without mg/kg, duration and food information, a member of the public could not judge whether a reported "overdose" involved a therapeutic regimen or a many-fold excess. That limits informed consent, regardless of intent.
- **Scale note (from verified-brief):** industry and agency resources far exceed those of alternative-treatment sellers. That asymmetry is documented, but it does not by itself show that any specific omission was deliberate.

---

*Not medical advice. Research record published as a worked example of the investigation method.*
