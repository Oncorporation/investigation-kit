# Verified Brief: Ivermectin, Pharmacist Restrictions, Safety and Overdose Data, Trial Design

**Prepared:** Jan 1, 2027 (America/Los_Angeles) by Ivermectin Investigator, for Charles Fettinger.
**Inputs verified:** `foundational-brief.md` (11-item verification queue plus body claims) and `overdose-deaths-brief.md`.
**Local source copies:** kept privately by the investigator (not included in this repo).

> **Not medical advice.** This is a source-verification record for journalism and research. It gives no dosing guidance to anyone and does not endorse human use of veterinary products.

## Method and conventions

- **Status values:** Verified / Corrected (correct value given) / Partially verified / Unverified / Contradicted.
- **Evidence labels:** *Documented fact* (stated in a primary document), *Reasonable inference* (follows from documents but is not stated in them), *Unproven allegation* (asserted without documentary support).
- **Primary sources:** DOI/PMID, trial registry, court opinion, official agency or legislature document, IRS Form 990, SEC filing. News reports, fact checks, OpenSecrets, c19early.org and Wikipedia are marked **(secondary)**.
- **Archives:** each source lists a web.archive.org snapshot where one was found through the Wayback availability API. No new snapshots were requested (read-only). "No archive found" means the API returned none for that URL on Jan 1, 2027.
- **Evidence over publication status (Charles's method rule):** unpublished, preprint and withdrawn studies are judged on data availability, methods, registration and internal consistency, and peer-reviewed papers get the same audit. Withdrawals are recorded with the stated reason, who raised it, and whether it can be checked independently.
- **Access limits:** the full texts of Hoang 2022, the NPDS 2022 annual report narrative and Guzzo 2002 were paywalled or returned 403. For those, only abstracts or listings were checked.

---

## Status tally

Counting claim rows in the item tables (items 1–11) and the overdose-brief table, with rows marked "Added" left out (including the HAN's "39,000" January peak, which neither brief claims) and claims repeated across the two briefs counted once:

| Status | Count |
|---|---|
| Verified (incl. "verified, details added" and "verified, one wording difference") | 23 |
| Corrected (incl. "corrected nuance") | 3 |
| Partially verified (incl. "overbroad") | 4 |
| Unverified (incl. "not independently verified here") | 3 |
| Contradicted | 1 |
| Consistent with abstract (no individual death details) | 1 |
| **Total claim rows** | **35** |

---

## Corrections to the brief

1. **July 2021 NPDS count.** The foundational brief says calls rose from "~133 calls (July)" to over 470 in August. The AAPCC NPDS bulletin lists **July 2021 = 136** and **August 2021 = 478**. "Over 470" is correct; ~133 is not.
2. **NPDS 2022 death case wording.** The overdose brief says the case was "judged probably contributory." The 2022 NPDS Annual Report contents list reads: "Case 1739. Acute-on-chronic ivermectin ingestion, dermal burn: **probably responsible**." NPDS uses "Probably responsible" and "Contributory" as separate relative-contribution categories. The foundational brief's "probably responsible" matches the listing. The case narrative itself was not retrieved.
3. **Minnesota case identified.** *Salier et al. v. Walmart, Inc. et al.*, No. 0:22-cv-00082 (PJS/ECW), D. Minn., Chief Judge Patrick J. Schiltz, order of **Aug 19, 2022** (Doc. 36; 622 F. Supp. 3d 772). The defendants were **Walmart and Hy-Vee**. The **Eighth Circuit affirmed** on Aug 7, 2023 (No. 22-2960, 76 F.4th 796).
4. **"Courts consistently upheld" refusals is too broad.** The Minnesota case was about *pharmacies*. Most other ivermectin cases were about *hospitals*. At least one hospital case went the other way: in Buffalo, a judge ordered a hospital to administer ivermectin (news report, secondary; docket not found). Separately, in *Stock v. Gray* (W.D. Mo. 2025) a federal court struck down part of Missouri's pharmacist-speech restriction.
5. **Missouri and Arizona laws.** Missouri **HB 2149 (2022)** passed and was signed on June 7, 2022. It bars pharmacists from *contacting the prescriber or patient to dispute efficacy* unless asked, and bars board discipline for lawful dispensing. It does **not** require dispensing. Arizona **SB 1016 (2022)**, which would have required pharmacists to dispense off-label prescriptions during an emergency, **failed** Senate third reading 14–15 on Mar 14, 2022.
6. **Mississippi "2%".** The ~2% figure is the Mississippi Poison Control Center's statement that ivermectin "made up nearly 2 percent of all calls." MSDH's earlier "at least 70%" referred to the share of *ivermectin* calls that involved animal formulations, not the share of all calls. This is a documented clarification of an official figure. It rests on news reports (secondary); the primary MSDH statement was not found.
7. **Texas "591%".** The Texas DSHS alert of Aug 26, 2021 itself reports a "more than 150 percent increase" in August over the previous month, and 159 calls from Jan 1 to Aug 24, 2021 vs 48 in all of 2020. The 591% figure appears in a USA Today fact check (secondary) comparing Jan–Aug 2020 (23) with Jan–Aug 2021 (159). The arithmetic is correct, but the figure is not in the DSHS alert.
8. **Hoang dose figures.** Neither "mean ~95 mg/day" (foundational) nor "mean total dose ~278 mcg/kg" (overdose brief) appears in the Hoang abstract. The full text was not accessible, so both are **Unverified** and the conflict between the briefs is unresolved.
9. **Wentzel is a conference abstract**, not a full paper (OFID 2021;8 Suppl 1:S365). The overall-AE RR of 1.02 is correct. The **serious-AE** RR was **1.95 (0.75–5.11)**, not significant. The brief's "no significant difference" is accurate, but the point estimate points the other way.
10. **Mayer dose.** The protocol was 600 μg/kg/day × 5 days, but the **mean prescribed dose was 0.54 ± 0.09 mg/kg/day** because of rounding down.
11. **Food effect.** The FDA label gives an **approximate 2.5-fold** increase with a high-fat meal; Guzzo 2002 reports **2.6 times** higher AUC. Both are documented; cite the one that matches the source.
12. **Temple dose ranges** are specific to formulation: paste 6.8–125 mg, 1% solution 20–50 mg. The overdose brief states this correctly.
13. **PRINCIPLE result framing.** PRINCIPLE found faster self-reported recovery with ivermectin (HR 1.15, 95% BCI 1.07–1.23), but the probability of a *meaningful* effect (HR ≥1.2) was 0.192. Hospitalization/death showed no difference (OR 1.02). Calling PRINCIPLE simply "negative" leaves out the recovery finding.

---

## Item-by-item verification

### 1. CDC prescription counts and the CDC HAN (Aug 26, 2021)

| Claim (brief) | Status | Primary source (archive) | Quote / figure | Label |
|---|---|---|---|---|
| Baseline ~3,600 prescriptions/week | Verified | CDC HAN CDCHAN-00449, Aug 26, 2021, 11:40 AM ET. https://emergency.cdc.gov/han/2021/han00449.asp (archive: http://web.archive.org/web/20240106022432/https://emergency.cdc.gov/han/2021/han00449.asp) | "increase from an average of 3,600 prescriptions per week at the pre-pandemic baseline (March 16, 2019–March 13, 2020)" | Documented fact (CDC, citing IQVIA NPA Weekly) |
| Peak of 39,000 in week ending Jan 8, 2021 (HAN text) | Verified | same | "to a peak of 39,000 prescriptions in the week ending on January 8, 2021" | Documented fact |
| 88,000+ in week ending Aug 13, 2021; 24-fold | Verified | same; underlying analysis Lind JN et al., J Gen Intern Med 2021, doi 10.1007/s11606-021-06948-6, PMID 34145521 | "reaching more than 88,000 prescriptions in the week ending August 13, 2021. This represents a 24-fold increase" | Documented fact |
| Poison calls: ~3-fold in Jan 2021, ~5-fold in Jul 2021 | Verified | same | "three-fold increase ... in January 2021 compared to the pre-pandemic baseline"; "In July 2021 ... five-fold increase from baseline" | Documented fact |
| Monthly counts 133 → 470+ attributed to the HAN | Corrected | The HAN gives no monthly counts. The counts come from the AAPCC bulletin (item 5) | July 136, August 478 | Documented fact |

Caveat: prescription counts measure dispensing, not COVID-19 use specifically. The HAN presents the rise as "associated with" COVID-19 use (Reasonable inference by CDC).

### 2. AMA/APhA/ASHP joint statement

| Claim | Status | Source (archive) | Quote | Label |
|---|---|---|---|---|
| Joint statement opposing ivermectin for COVID-19 outside trials | Verified; **dated Sept 1, 2021** | AMA press release. https://www.ama-assn.org/press-center/ama-press-releases/ama-apha-ashp-statement-ending-use-ivermectin-treat-covid-19 (archive: http://web.archive.org/web/20261204085145/https://www.ama-assn.org/press-center/ama-press-releases/ama-apha-ashp-statement-ending-use-ivermectin-treat-covid-19) | "strongly oppose the ordering, prescribing, or dispensing of ivermectin to prevent or treat COVID-19 outside of a clinical trial." Also: "Calls to poison control centers due to ivermectin ingestion have increased five-fold" | Documented fact |

The D. Minn. order in *Salier* also cites the statement as Sept. 1, 2021.

### 3. Minnesota federal case against pharmacies (see case table below)

| Claim | Status | Source (archive) | Quote | Label |
|---|---|---|---|---|
| Minnesota federal judge dismissed patients' suit against pharmacies incl. Walmart | Verified, details added | *Salier v. Walmart*, No. 22-CV-0082 (PJS/ECW), D. Minn., Aug 19, 2022, Doc. 36. https://cases.justia.com/federal/district-courts/minnesota/mndce/0:2022cv00082/198347/36/0.pdf (no archive found) | "It is one thing to say that a patient has the right to refuse medical treatment. It is quite another thing to say that a patient has the right to force a medical provider to provide a particular type of medical treatment against his or her professional judgment." | Documented fact |
| Judge noted major authorities advised against ivermectin for COVID-19 | Verified | same | "every major medical authority and government agency that had addressed the issue had said that ivermectin and hydroxychloroquine should not be used to treat COVID-19 ... there is nothing extreme or outrageous about a pharmacist's following the advice of these authorities." | Documented fact |
| "Similar outcomes occurred in other cases" / "Courts consistently upheld" | Partially verified / overbroad | See case table | Most hospital cases denied orders to compel. Buffalo ordered administration (secondary). *Stock v. Gray* struck down Missouri's speech limit | Documented fact (mixed outcomes) |

Nuance: the court wrote that it "can imagine ... circumstances under which a pharmacist's refusal to dispense life-saving medicine ... could be extreme and outrageous," but held this case did not approach that. An alternative ground was failure to serve the expert affidavit required by Minn. Stat. §145.682. The claims (a common-law "right to self-determination," IIED, tortious interference) were dismissed with prejudice. The plaintiffs' prescriber was a Missouri telehealth physician, and the order notes the plaintiffs later used veterinary "horse paste."

### 4. Missouri and Arizona legislation (plus other states)

| Claim | Status | Source (archive) | Quote / outcome | Label |
|---|---|---|---|---|
| Missouri considered or passed legislation | Verified: **passed**, HB 2149 (2022), approved June 7, 2022 | Truly agreed text, CCS#2 SS HB 2149. https://documents.house.mo.gov/billtracking/bills221/hlrbillspdf/4028H.06T.pdf (archive: http://web.archive.org/web/20250621025005/https://documents.house.mo.gov/billtracking/bills221/hlrbillspdf/4028H.06T.pdf) | "A pharmacist shall not contact the prescribing physician or the patient to dispute the efficacy of ivermectin tablets or hydroxychloroquine sulfate tablets for human use unless the physician or patient inquires of the pharmacist about the efficacy..." | Documented fact |
| Effect of HB 2149 | Corrected nuance | same; *Stock v. Gray*, No. 2:22-cv-04104-DGK (W.D. Mo.) | It limits pharmacist speech and board discipline. It does not compel dispensing. On Mar 28, 2025 (Doc. 71) the court held the second sentence of Mo. Rev. Stat. § 338.055.7 unconstitutional viewpoint discrimination | Documented fact |
| Arizona considered or passed legislation | Verified: **considered, failed** | SB 1016 (2022), Sen. Townsend. https://www.azleg.gov/legtext/55leg/2r/bills/sb1016s.htm (no archive found). LegiScan status (secondary): archive http://web.archive.org/web/20240728211629/https://legiscan.com/AZ/bill/SB1016/2022 | During a proclaimed emergency "a pharmacist shall dispense all prescriptions orders written by a medical practitioner for the off-label use of a prescription drug" (with exceptions). Failed Senate third reading 14–15, Mar 14, 2022 | Documented fact |
| Tennessee | Added | Tenn. Code § 63-10-224 (Acts 2022, ch. 908) (no archive found) | Pharmacist may provide ivermectin to adults 18+ under a collaborative practice agreement | Documented fact |
| Arkansas | Added | Ark. Code § 20-7-147 (Acts 2025, No. 396) (no archive found) | Ivermectin suitable for human use available OTC | Documented fact |
| Missouri 2026 | Added | RSMo 338.208 (L. 2026 H.B. 2372 / S.B. 878) (no archive found) | Pharmacist may dispense ivermectin/HCQ without a prescription under board protocols | Documented fact |

### 5. NPDS/AAPCC figures

| Claim | Status | Source (archive) | Quote / figure | Label |
|---|---|---|---|---|
| 2,337 ivermectin exposures in 2021 | Verified | AAPCC NPDS bulletin "COVID-19 (Ivermectin)". https://npr.brightspotcdn.com/06/8e/72f45189455ea8d3561012b1608e/poisoncontrolpdf.pdf (archive: http://web.archive.org/web/20260124003623/http://npr.brightspotcdn.com/06/8e/72f45189455ea8d3561012b1608e/poisoncontrolpdf.pdf) | 2019: 594; 2020: 650; 2021: 2,337 | Documented fact |
| +260% vs prior year | Verified | same | "increase of 260% compared to the same time period during the previous year" | Documented fact |
| July ~133 → August 470+ | Corrected (July) | same | Monthly 2021: Jan 112, Feb 82, Mar 91, Apr 97, May 92, Jun 80, **Jul 136, Aug 478**, Sep 413, Oct 242, Nov 207, Dec 307 | Documented fact |
| 2022 NPDS annual report death case "probably responsible" | Verified (listing only) | Gummin et al., Clin Toxicol 2023, doi 10.1080/15563650.2023.2268981, PMID 38084513 (archive: http://web.archive.org/web/20250605014952/https://www.tandfonline.com/doi/full/10.1080/15563650.2023.2268981) | "Case 1739. Acute-on-chronic ivermectin ingestion, dermal burn: probably responsible." | Documented fact |
| Overdose brief: same case "probably contributory" | Contradicted | same | Listing says "probably responsible" | Documented fact |

Caveat: NPDS counts are *exposures reported to poison centers*, not confirmed overdoses or deaths. A rise in calls can reflect more use, more concern, or both (Reasonable inference).

### 6. Temple et al. (NEJM 2021) and Hoang et al. (Clin Toxicol 2022)

| Claim | Status | Source (archive) | Quote / figure | Label |
|---|---|---|---|---|
| Oregon: 0.25/month (2020) → 0.86/month (Jan–Jul 2021) → 21 calls in Aug 2021 | Verified | Temple C, Hoang R, Hendrickson RG. NEJM 2021;385:2197-8, doi 10.1056/NEJMc2114907, PMC8552535 (archive: http://web.archive.org/web/20211109232034/https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8552535/) | 21 calls in August 2021 | Documented fact |
| 6 hospitalized (4 ICU), no deaths | Verified | same | "Six of the 21 persons were hospitalized ... Four received care in an intensive care unit, and none died." | Documented fact |
| Mix of prescription and veterinary; doses | Verified | same | "Three persons had received prescriptions ... and 17 had purchased veterinary formulations"; "ranged from 6.8 mg to 125 mg of 1.87% paste and 20 to 50 mg of the 1% solution" | Documented fact |
| All 6 hospitalized had used it preventively | Added | same | "all 6 reported preventive use, including the 3 who had obtained the drug by prescription" | Documented fact |
| Hoang: 37 cases, Aug 14, 2021–Jan 31, 2022, 1 death | Verified | Hoang R et al., Clin Toxicol 2022;60(12):1350-5, doi 10.1080/15563650.2022.2134788, PMID 36374218 (archive: http://web.archive.org/web/20261002135148/https://pubmed.ncbi.nlm.nih.gov/36374218/) | "We identified 37 cases ... A minority were treated in an outpatient setting (3) and one patient died." 21 hospitalized, 13 ED; 17 veterinary, 15 prescription | Documented fact (abstract) |
| Veterinary users: mean ~95 mg/day (foundational) | Unverified | Full text not accessible (403/paywall) | Abstract: "Patients taking veterinary products took higher doses" (no figure) | — |
| "Mean total dose ~278 mcg/kg across cases with data" (overdose brief) | Unverified | same | Not in abstract | — |
| No individual details on the death | Consistent with abstract | same | Abstract gives no case-level detail | Reasonable inference (abstract only) |

### 7. Texas and Mississippi

| Claim | Status | Source (archive) | Quote / figure | Label |
|---|---|---|---|---|
| Texas ~591% | Partially verified | Texas DSHS health alert, Aug 26, 2021 https://www.dshs.texas.gov/news-alerts/health-alert-increased-ivermectin-exposure-calls-to-texas-poison-centers-potential-toxicity-august-26-2021 (archive: http://web.archive.org/web/20261105005157/https://www.dshs.texas.gov/news-alerts/health-alert-increased-ivermectin-exposure-calls-to-texas-poison-centers-potential-toxicity-august-26-2021). USA Today fact check, Aug 30, 2021 **(secondary)** (archive: http://web.archive.org/web/20251122154938/https://www.usatoday.com/story/news/factcheck/2021/08/30/fact-check-590-spike-texas-poison-control-calls-ivermectin/5643254001/) | DSHS: August "more than 150 percent increase"; 159 calls Jan 1–Aug 24, 2021 vs 48 in all of 2020. USA Today: 23 (Jan–Aug 2020) vs 159 = 591%, citing DSHS data | Documented fact (DSHS figures); 591% is a secondary calculation |
| Mississippi corrected to ~2% | Partially verified | WLBT, Aug 28, 2021 **(secondary)** (archive: http://web.archive.org/web/20250411123912/https://www.wlbt.com/2021/08/28/exclusive-over-3-weeks-17-people-called-states-poison-control-center-after-taking-ivermectin-records-show/); Washington Post correction note **(secondary)** (archive: http://web.archive.org/web/20250722052622/https://www.washingtonpost.com/nation/2021/08/21/mississippi-ivermectin-covid-surge-livestock/) | Mississippi Poison Control Center: ivermectin "made up nearly 2 percent of all calls"; 17 exposures Aug 1–23 vs 3 in July. MSDH clarified that the 70% was the share of ivermectin calls involving animal formulations | Documented correction reported by secondary sources; primary MSDH statement not found |

### 8. WHO VigiBase: 6 deaths, ivermectin sole suspect

| Claim | Status | Source (archive) | Quote / figure | Label |
|---|---|---|---|---|
| 6 deaths with ivermectin as single suspect | Verified | Campillo JT et al., Therapie 2022, doi 10.1016/j.therap.2022.03.002, PMID 35606189, PMC9020491 (archive: http://web.archive.org/web/20230612082835/https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9020491/) | "From May 1st 2020 to December 21, 2021, a total of 1777 cases were reported with ivermectin specifying an indication for COVID-19." "...the 35 serious cases (including 6 deaths) where ivermectin was reported as the single suspect." | Documented fact |
| Overdose brief details: ages, sex, terms, 4 overdoses | Verified, one wording difference | same | 1 aged 20, 4 aged 50–80, 1 unknown; 4 male, 2 female; 3 had "death" only. Terms: "confusional state, septic shock and digestive disorders"; "abnormal state sensation and acute respiratory distress syndrome" (overdose brief says "abnormal sensation"); "cardiac arrest, serious myasthenia and nervous system disorder". "Four overdoses were reported ... 2 were life threatening" | Documented fact |

Caveat: spontaneous reports do not establish causation. The authors themselves write: "It is not excluded that these effects also reflect the lack of effectiveness of ivermectin in the management of COVID-19." That sentence is an interpretation, not a finding.

### 9. Guzzo et al. 2002

| Claim | Status | Source (archive) | Quote / figure | Label |
|---|---|---|---|---|
| Single doses up to 120 mg generally well tolerated, no significant CNS toxicity | Verified | Guzzo CA et al., J Clin Pharmacol 2002;42(10):1122-33, doi 10.1177/009127002401382731, PMID 12362927 (archive: http://web.archive.org/web/20261211031836/https://pubmed.ncbi.nlm.nih.gov/12362927/) | "generally well tolerated, with no indication of associated CNS toxicity for doses up to 10 times the highest FDA-approved dose of 200 microg/kg"; AEs "similar between ivermectin and placebo and did not increase with dose" | Documented fact (abstract) |
| Design | Added | same | Double-blind, placebo-controlled dose escalation, n=68, four panels (3:1): 30 or 60 mg three times weekly, or 90 or 120 mg single dose. Primary safety endpoint: mydriasis. The 30 mg panel also got a dose with food | Documented fact |
| Funding | Partially verified | same | First author affiliation: "Merck Research Laboratories, Blue Bell, Pennsylvania". Explicit funding statement not seen (full text not accessible) | Documented fact (affiliation) |

### 10. Wentzel et al. and Mayer et al.

| Claim | Status | Source (archive) | Quote / figure | Label |
|---|---|---|---|---|
| Wentzel: AE RR ~1.02 | Verified | Wentzel et al., OFID 2021;8(Suppl 1):S365 (conference abstract), doi 10.1093/ofid/ofab466.728, PMC8644070 (archive: http://web.archive.org/web/20230512184940/https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8644070/) | 18 trials, 2,496 participants; 371/1261 (29%) vs 376/1284 (29%), RR 1.02 (0.77–1.34). Serious AEs RR 1.95 (0.75–5.11), p=0.18. "All Authors: No reported disclosures" | Documented fact |
| Mayer: 0.6 mg/kg/day × 5 days, MEURI | Verified | Mayer MA et al., Front Public Health 2022;10:813378, doi 10.3389/fpubh.2022.813378, PMC8902036 (archive: http://web.archive.org/web/20261108103506/https://www.frontiersin.org/journals/public-health/articles/10.3389/fpubh.2022.813378/full) | 600 μg/kg/day × 5 days, within 5 days of onset, "within 30 min of food ingestion, preferentially of high fat content". Mean prescribed 0.54 ± 0.09 mg/kg/day. 3,266 IVM vs 17,966 non-participants; mortality 1.5% vs 2.1%, OR 0.720. 3.13% discontinued | Documented fact |
| Mayer limitations | Added | same | Non-randomized comparison with concurrent non-participants. Authors call observational bias "the most significant limitation". Funding: Government of La Pampa; no commercial COI declared | Documented fact |

### 11. Fed vs fasted bioavailability

| Claim | Status | Source (archive) | Quote | Label |
|---|---|---|---|---|
| Bioavailability higher with a fatty meal | Verified | FDA Stromectol label (2022, s030). https://www.accessdata.fda.gov/drugsatfda_docs/label/2022/050742s030lbl.pdf (archive: http://web.archive.org/web/20251214212945/https://www.accessdata.fda.gov/drugsatfda_docs/label/2022/050742s030lbl.pdf) | "Administration of 30 mg ivermectin following a high-fat meal resulted in an approximate 2.5-fold increase in bioavailability relative to administration of 30 mg ivermectin in the fasted state." Label also says: "STROMECTOL should be taken on an empty stomach with water." | Documented fact |
| PK study | Verified | Guzzo 2002 (above) | "geometric mean AUC of 30 mg ivermectin was 2.6 times higher when administered with food." | Documented fact |
| Fasting leaves more drug in the gut (suits parasites) | Not independently verified here | — | Mechanistic rationale stated in the brief; not checked against a primary source in this pass | Reasonable inference |

Note the tension: the label documents higher systemic exposure with fat, yet instructs fasting. The fasting instruction is the labeled antiparasitic use. Whether higher systemic exposure matters for antiviral effect is a hypothesis, not established here.

---

## Trial design table (item 11)

Same audit applied to negative, null and positive studies. "Food" is the instruction given to participants.

| Trial | DOI / registry (archive) | Dose & duration | Fed vs fasted | Time from onset | Primary endpoint → key result | Protocol changes / contamination | Funder / ties |
|---|---|---|---|---|---|---|---|
| **TOGETHER** (Reis 2022, NEJM) | doi 10.1056/NEJMoa2115869, PMC9006771; NCT04727424 (PMC archive: http://web.archive.org/web/20240621074659/https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9006771/; registry archive: http://web.archive.org/web/20261209103514/https://clinicaltrials.gov/study/NCT04727424) | 400 μg/kg once daily × 3 days | "Patients were advised to take the pill on an empty stomach." | Mean 3.8 ± 1.9 days; 44% at 0–3 days | Composite hospitalization or ED observation >6 h: 14.7% vs 16.3%, RR 0.90 (0.70–1.16). ≤3-day subgroup RR 1.14 (0.76–1.74) | Placebo regimens of 1, 3, 10 or 14 days; ITT pooled 3-day and 14-day placebo groups | FastGrants; Rainwater Charitable Foundation. Registry collaborators include Cytel and Eiger BioPharmaceuticals |
| **ACTIV-6, 400** (Naggie 2022, JAMA) | doi 10.1001/jama.2022.18590, PMC9587497; NCT04885530 (PMC archive: http://web.archive.org/web/20240429013807/https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9587497/; registry: http://web.archive.org/web/20261221030706/https://clinicaltrials.gov/study/NCT04885530) | 400 μg/kg daily × 3 days (7-mg tablets; weight bands give 269–400 μg/kg) | Protocol v12.0: "Ivermectin should be taken on an empty stomach with water (30 minutes before a meal or 2 hours after a meal)." | Median 6 (IQR 4–8) days from onset to drug receipt | Time to sustained recovery: HR 1.07 (0.96–1.17); median 12 vs 13 days. Hospitalization/death 10 vs 9 | Remote, decentralized; adherence self-reported | NCATS (3U24TR001608-06S1); BARDA contract 75A50122C00037. PI disclosures include Gilead, AbbVie, Vir stock options. Drug from Apotex, distributed by Belmar Pharmacy |
| **ACTIV-6, 600** (Naggie 2023, JAMA) | doi 10.1001/jama.2023.1650, PMC9941969; NCT04885530 (PMC: no archive found) | "maximum targeted dose of 600 μg/kg" daily × 6 days (bands 403–600 μg/kg) | Same empty-stomach instruction | Median 5 (3–7) days to drug receipt; 3 (2–5) to enrollment | Recovery median 11 vs 11 days, HR 1.02 (0.92–1.13); composite 5.7% vs 6.0% | Same platform | Same as ACTIV-6 400 |
| **COVID-OUT** (Bramante 2022, NEJM) | doi 10.1056/NEJMoa2201662, PMC9945922; NCT04510194 (PMC archive: http://web.archive.org/web/20240609054011/https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9945922/; registry: http://web.archive.org/web/20261121125758/https://clinicaltrials.gov/study/NCT04510194) | 390–470 μg/kg/day × 3 days (median 430) | Protocol v3.4: "Participants will be advised to take ivermectin and its matching placebo on an empty stomach with water." Protocol notes absorption "may be increased with a high-fat meal" | Mean 4.8 ± 1.9 days | Composite hypoxemia ≤93%, ED, hospitalization or death: aOR 1.05 (0.76–1.45). Secondary ED/hosp/death aOR 1.39 (0.72–2.69) | 2×3 factorial (metformin, ivermectin, fluvoxamine) | Parsemus Foundation, Rainwater Charitable Foundation, Fast Grants, UnitedHealth Group Foundation |
| **PRINCIPLE** (Hayward 2024, J Infect) | doi 10.1016/j.jinf.2024.106130, PMC10981761; ISRCTN86534580 (PMC: no archive found; registry: http://web.archive.org/web/20250218205240/https://www.isrctn.com/ISRCTN86534580) | Target 300–400 μg/kg daily × 3 days | "Participants were advised not to eat two hours before or after taking ivermectin." | Median 5 (IQR 3–7) days | Co-primary self-reported recovery: HR 1.15 (1.07–1.23), median 2.06 days shorter; probability of meaningful effect (HR ≥1.2) 0.192. Hospitalization/death OR 1.02 (0.63–1.62) | Open-label vs usual care | UKRI/NIHR (MC_PC_19079). de Lusignan reports grants/advisory roles with AstraZeneca, GSK, Sanofi, Seqirus, Takeda |
| **I-TECH** (Lim 2022, JAMA Intern Med) | doi 10.1001/jamainternmed.2022.0189, PMC8980926; NCT04920942 (PMC archive: http://web.archive.org/web/20241003211742/https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8980926/; registry: http://web.archive.org/web/20260914211341/https://clinicaltrials.gov/study/NCT04920942) | 0.4 mg/kg daily × 5 days | "Patients were encouraged to take ivermectin with food or after meals to improve drug absorption." | Mean 5.1 (SD 1.3) days | Progression to severe disease: 21.6% vs 17.3%, RR 1.25 (0.87–1.80). Deaths 3 vs 10, RR 0.31 (0.09–1.11) | Open-label vs standard care; hospitalized high-risk patients ≥50 | Sponsor: Clinical Research Centre, Ministry of Health Malaysia. "Conflict of Interest Disclosures: None reported." Funding statement not located |
| **Lopez-Medina** (2021, JAMA) | doi 10.1001/jama.2021.3071, PMC7934083; NCT04405843 (PMC archive: http://web.archive.org/web/20240621074701/https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7934083/; registry: http://web.archive.org/web/20261204050654/https://clinicaltrials.gov/study/NCT04405843) | 300 μg/kg/day × 5 days | "Patients were asked to take the investigational product on an empty stomach, except on the first study day" | Median 5 (4–6) days | Time to symptom resolution: median 10 vs 12 days, HR 1.07 (0.87–1.32) | Placebo was a dextrose/saline solution until Aug 26, 2020. Labeling error Sept 29–Oct 15, 2020: "all patients receiving ivermectin and none receiving placebo"; affected patients excluded from primary analysis | Unrestricted grant from Centro de Estudios en Infectología Pediátrica. Ivermectin supplied by Tecnoquímicas (Torres: nonfinancial support). Lead authors report grants from Sanofi Pasteur, GSK, Janssen |
| **Elgazzar** (Research Square preprint, withdrawn) | doi 10.21203/rs.3.rs-100956/v1–v4 (archive: http://web.archive.org/web/20261203020937/https://www.researchsquare.com/article/rs-100956/v4) | Not re-audited from the withdrawn text in this pass | Not checked | Not checked | Reported large benefit (widely cited in early meta-analyses) | Withdrawn July 14, 2021 (see integrity section) | Preprint declares "There is NO Competing Interest." |
| *Reference: Mayer 2022 (observational MEURI)* | doi 10.3389/fpubh.2022.813378 | 600 μg/kg/day × 5 days (mean 0.54 mg/kg/day) | With food, "preferentially of high fat content" | Within 5 days of onset | Mortality 1.5% vs 2.1% | Non-randomized | Government of La Pampa |

**Design observations (Reasonable inference unless stated):**
- **Food:** TOGETHER, ACTIV-6 (both doses), COVID-OUT and Lopez-Medina instructed empty stomach or fasting. PRINCIPLE required no food for 2 h before or after. Only I-TECH encouraged food, and Mayer (observational) advised a fatty meal. Given the label's ~2.5-fold food effect, the fasting trials tested lower systemic exposure than a fed regimen would (Documented fact about instructions; the effect on outcomes is inference).
- **Dose:** most large trials used 300–400 μg/kg/day for 3 days. ACTIV-6 600 tested up to 600 μg/kg for 6 days, still mostly fasted. Mayer used 600 μg/kg/day × 5 with food.
- **Timing:** median or mean onset-to-treatment was about 4–6 days in most trials. TOGETHER's ≤3-day subgroup (RR 1.14) did not favor ivermectin, which cuts against a simple "too late" explanation, though that subgroup was small.
- **Endpoints:** several trials used subjective recovery or composite endpoints. PRINCIPLE's recovery endpoint favored ivermectin but fell short of its meaningful-effect threshold.
- **Conduct:** Lopez-Medina had a documented labeling error that gave controls ivermectin. TOGETHER pooled placebo groups of different durations.

---

## Overdose-deaths brief: verification and conflicts with the foundational brief

| Overdose-brief claim | Status | Source | Note |
|---|---|---|---|
| Hoang: period, 37 cases, 1 death | Verified | Hoang abstract (above) | Matches |
| Hoang: "mean total dose ~278 mcg/kg" | Unverified | Full text not accessible | Conflicts with foundational "mean ~95 mg/day"; neither is in the abstract |
| Temple: 21 calls, 6 hospitalized (4 ICU), no deaths; paste 6.8–125 mg, solution 20–50 mg | Verified | Temple NEJM (above) | Matches |
| Campillo: 1,777 COVID-indication cases; 6 deaths among 35 serious single-suspect cases; ages; sex; terms; 4 overdoses | Verified | Campillo (above) | "abnormal sensation" should read "abnormal state sensation" |
| Overholt 2022: 60-year-old woman, ~5.4 mg/kg ivermectin-clorsulon, intubated, survived | Verified | Overholt L et al., Ann Intern Med Clin Cases 2022;1(3), doi 10.7326/aimcc.2021.0217 (archive: http://web.archive.org/web/20250803122717/https://www.acpjournals.org/doi/10.7326/aimcc.2021.0217) | Cattle subcutaneous solution; "30 times the U.S. Food and Drug Administration–approved dose"; total 740 mg; discharged day 4 |
| NPDS 2022 case "probably contributory" | Contradicted | NPDS 2022 AR listing | "probably responsible" |
| "Safety meta-analyses (e.g., Wentzel et al.) found no significant difference in overall or serious adverse events" | Verified, with caveat | Wentzel abstract | Serious-AE RR 1.95 (0.75–5.11); conference abstract only |
| Guzzo: tolerability up to ~10× labeled dose | Verified | Guzzo abstract | Matches |

---

## Legal and regulatory record (case table)

| Case | Docket | Court / judge | Date | Holding (exact quote) | Appeal | Source (archive) |
|---|---|---|---|---|---|---|
| *Salier et al. v. Walmart, Inc. et al.* | 0:22-cv-00082 (PJS/ECW) | D. Minn., Chief Judge Patrick J. Schiltz | Aug 19, 2022 (Doc. 36) | All claims dismissed with prejudice: "a patient [does not have] the right to force a medical provider to provide a particular type of medical treatment against his or her professional judgment." | Affirmed | https://cases.justia.com/federal/district-courts/minnesota/mndce/0:2022cv00082/198347/36/0.pdf (no archive found) |
| *Salier v. Walmart* (appeal) | No. 22-2960 | 8th Cir., Loken, J. | Aug 7, 2023; 76 F.4th 796 | Affirmed | — | https://storage.courtlistener.com/pdf/2023/08/07/william_salier_v._walmart_inc..pdf (no archive found). Justia page archive: http://web.archive.org/web/20250514131527/https://law.justia.com/cases/federal/appellate-courts/ca8/22-2960/22-2960-2023-08-07.html |
| *Stock v. Gray* (pharmacist speech) | 2:22-cv-04104-DGK | W.D. Mo., Judge Greg Kays | Prelim. injunction Mar 22, 2023 (Doc. 26); summary judgment and permanent injunction Mar 28, 2025 (Doc. 71) | Declared the second sentence of Mo. Rev. Stat. § 338.055.7 unconstitutional viewpoint discrimination | Not checked | https://law.justia.com/cases/federal/district-courts/missouri/mowdce/2:2022cv04104/164664/71/ (no archive found) |
| *D.J.C. v. Staten Island Univ. Hosp.-Northwell Health* (hospital) | 2021 NY Slip Op 21293; 73 Misc 3d 840 | N.Y. Sup. Ct. Richmond County, Porzio, J. | Sept 20, 2021 | Motion to compel ivermectin denied | Not checked | https://www.nycourts.gov/Reporter/3dseries/2021/2021_21293.htm (archive: http://web.archive.org/web/20220310220547/https://www.nycourts.gov/Reporter/3dseries/2021/2021_21293.htm) |
| *Smith v. West Chester Hospital* (hospital) | Docket not found | Ohio, Butler County Common Pleas, Judge Michael Oster Jr. | Sept 6, 2021 | Hospital cannot be compelled (an earlier judge had granted a 14-day temporary injunction) | — | Cincinnati Enquirer **(secondary)**; DocumentCloud copies returned 403 |
| *Bontell v. OhioHealth Corp.* (hospital) | Docket not found | Ohio, Franklin County, Judge Carl Aveni | Dec 23, 2021 | Injunction denied | — | Volokh/Reason **(secondary)** |
| Millard Fillmore Suburban case, Buffalo (hospital) | Docket not found | N.Y. Sup. Ct., Justice Henry Nowak | 2021 | Ordered administration (counterexample) | — | WKBW **(secondary)** |
| Cited in *Salier* / 8th Cir. | — | Various state courts | 2021–2023 | *DeMarco v. Christiana Care*, 263 A.3d 423 (Del. Ch. 2021); *Tex. Health Huguley v. Jones*, 637 S.W.3d 202 (Tex. App. 2021); *Abbinanti v. Presence*, 2021 IL App (2d) 210763; *Pisano v. Mayo Clinic Fla.*, 333 So. 3d 782 (Fla. DCA 2022); *Gahl v. Aurora*, 977 N.W.2d 756 (Wis. App. 2022), aff'd 989 N.W.2d 561 (Wis. 2023) | — | As cited in the opinions above; not independently pulled |
| Nebraska AG Opinion No. 210017 | — | Neb. AG Douglas J. Peterson | Oct 15, 2021 (PDF metadata Oct 14) | "the mere fact of prescribing ivermectin or hydroxychloroquine for COVID-19 will not result in our office filing disciplinary actions." | — | https://ago.nebraska.gov/sites/ago.nebraska.gov/files/docs/opinions/21-017_0.pdf (archive: http://web.archive.org/web/20241125113725/https://ago.nebraska.gov/sites/ago.nebraska.gov/files/docs/opinions/21-017_0.pdf) |

Procedural note: these rulings are mostly narrow. They decide whether a court can *compel* a provider, not whether ivermectin works.

---

## Research integrity: withdrawals and removals

| Study | Status / stated reason | Who raised it | Independently checkable? | Publisher / journal COI |
|---|---|---|---|---|
| Elgazzar et al., Research Square preprint | Withdrawn July 14, 2021. Editorial note: "due to verifiable concerns communicated directly to our staff. These concerns are now under formal investigation by the Egyptian Ministry of Higher Education." Research Square editor-in-chief (to MedPage Today, **secondary**): "evidence of both plagiarism and anomalies in the dataset" | Jack Lawrence, a British medical student (per MedPage/Guardian, **secondary**); also reported involvement of Nick Brown and Gideon Meyerowitz-Katz (Guardian, **secondary**) | Partly. Plagiarism can be checked by text comparison. Duplicated or implausible patient rows can be checked if the raw dataset is available. The dataset was not re-examined in this pass | Research Square funding/COI not checked. The preprint declares no competing interest |
| "REMOVED: Ivermectin and COVID-19", J Infect 2025;91(2):106530 (Butler et al., PRINCIPLE group) | Removed Aug 2025; removal notice doi 10.1016/j.jinf.2025.106579. PubMed marks it "Retraction in" | Not stated in records retrieved | Unknown | Not checked |

Notes:
- The 2025 removed article is **not** the 2024 PRINCIPLE trial report (doi 10.1016/j.jinf.2024.106130), which Crossref shows with no update. Its content and the reason for removal were not retrieved (ScienceDirect/journal pages gave 403 or timed out).
- Under the evidence rule, Elgazzar's withdrawal is not itself proof of fabrication. The concerns are described by the publisher as "verifiable," but this pass did not re-check them against raw data. Conversely, peer review of the large null trials does not exempt them from the design audit above.
- Journal and fact-checker funding was not mapped in this pass (see Open leads).

---

## Incentives and possible bias in the sources

A documented tie is not proof of bias or corruption. The point of this section is to record incentives on every side and weigh them by scale and power.

### Documented ties by source

| Source | Documented incentive / tie | Label |
|---|---|---|
| Merck (originator of Stromectol; molnupiravir developer) | Feb 4, 2021 statement: "No scientific basis for a potential therapeutic effect against COVID-19 from pre-clinical studies"; "No meaningful evidence for clinical activity." https://www.merck.com/news/merck-statement-on-ivermectin-use-during-the-covid-19-pandemic/ (archive: http://web.archive.org/web/20261206232505/https://www.merck.com/news/merck-statement-on-ivermectin-use-during-the-covid-19-pandemic/) | Documented fact (statement and commercial interest both documented; influence on policy is not) |
| Guzzo 2002 | First author at Merck Research Laboratories | Documented fact |
| FDA | PDUFA user fees from industry (see table) | Documented fact (funding); capture is an Unproven allegation unless shown |
| CDC HAN / AMA statement | Relied on IQVIA prescription data and poison-center data. No funding ties examined | — |
| ACTIV-6 | Federal funders (NCATS, BARDA). PI disclosures include Gilead, AbbVie, Vir | Documented fact |
| PRINCIPLE | Public funders (UKRI/NIHR). One author reports industry grants/advisory roles | Documented fact |
| Lopez-Medina | Drug supplied by Tecnoquímicas; lead authors report grants from Sanofi Pasteur, GSK, Janssen | Documented fact |
| TOGETHER / COVID-OUT | Philanthropic funders (FastGrants, Rainwater; Parsemus, UnitedHealth Group Foundation) | Documented fact |
| EUA incentive | An EUA requires that there be "no adequate, approved, and available alternative." Paxlovid received EUA on Dec 22, 2021 (FDA announcement; archive: http://web.archive.org/web/20261222053431/https://www.fda.gov/news-events/press-announcements/coronavirus-covid-19-update-fda-authorizes-first-oral-antiviral-treatment-covid-19) | Documented fact (legal condition and timing). That this motivated suppression of ivermectin is an **Unproven allegation** |
| Alt-treatment side | FLCCC Alliance revenue grew sharply in 2021 (table). Telehealth platforms charged for ivermectin consultations (secondary, hacked-data reporting) | Documented fact (990); secondary (telehealth) |

### Were official numbers corrected or overstated?

- **Mississippi:** MSDH's "at least 70%" was clarified. Ivermectin was "nearly 2 percent of all calls," and 70% was the share of ivermectin calls involving animal products (secondary reports of the clarification). **Documented correction.**
- **Texas:** the DSHS alert's own framing was "more than 150 percent" month-over-month. The 591% year-over-year figure is a secondary calculation. Not a correction, but the headline figure depends on the comparison period.
- **"Overdose" framing:** NPDS counts are exposures, not confirmed overdoses. Temple's 21 August cases had no deaths. Hoang's 37 cases had 1 death. **Documented fact** that serious outcomes were a minority; whether messaging overstated risk is **Reasonable inference** at most.
- **CDC HAN** figures (3,600 → 88,000+) were not found to have been corrected.

### Scale and power comparison

| Actor | Magnitude (documented unless marked) | Source |
|---|---|---|
| Pharmaceuticals/Health Products industry, federal lobbying, 2021 | **$365.5M**, the top-spending industry | OpenSecrets, LD-2 aggregate **(secondary compilation of primary LDA filings)**. https://www.opensecrets.org/federal-lobbying/top-industries?year=2021 (no archive found) |
| Pfizer Paxlovid sales, 2022 | **$18,933M** | Pfizer 2022 Form 10-K, SEC accession 0000078003-23-000024 |
| Merck Lagevrio (molnupiravir) sales, full-year 2022 | **$5,684M** | Merck FY2022 results release |
| FDA prescription drug user fees, FY2021 | **$1.153B** net collections | FDA PDUFA FY2021 financial report: "In FY 2021, FDA had net collections of $1.153 billion in prescription drug user fees" |
| FLCCC Alliance (ivermectin-protocol advocate nonprofit), 2021 | **$4,931,516** total revenue (2020: $352,493); contributions $4,894,734 | IRS Form 990, 2021 (Candid copy) (no archive found) |
| Telehealth ivermectin platforms (Cadence/Ravkoo; SpeakWithAnMD / America's Frontline Doctors) | At least ~$15M paid for consultations and prescriptions (Jul–Sep 2021 period reported) | The Intercept via Becker's **(secondary; based on hacked data)** |

**Assessment:** The two sides differed greatly in resources and access to regulators. Industry lobbying in 2021 alone (~$366M) was roughly 70 times the FLCCC's entire 2021 revenue (~$4.9M). Revenue from the two EUA oral antivirals in 2022 (~$24.6B combined) was orders of magnitude larger than reported alt-treatment telehealth income. Pharma also had established regulatory relationships, including user-fee funding of FDA review. Alt-treatment advocates had far smaller budgets but did have political access in some states, shown by the official support below. This disparity is **Documented fact** about resources. It does not by itself show that any decision was bought (**Unproven allegation** if asserted).

### Documented official support for off-label ivermectin

- **Nebraska AG Opinion No. 210017** (Oct 2021): prescribing ivermectin or HCQ for COVID-19 alone "will not result in our office filing disciplinary actions." (primary)
- **Missouri HB 2149 (2022):** enacted; limited pharmacist challenges to ivermectin/HCQ efficacy. Later partly enjoined in *Stock v. Gray* (2025). (primary)
- **Tennessee § 63-10-224 (2022)** and **Arkansas § 20-7-147 (2025):** pharmacist provision under agreement; OTC human ivermectin. (primary)
- **Missouri RSMo 338.208 (2026):** pharmacist dispensing without prescription under protocols. (primary)
- **Arizona SB 1016 (2022):** would have required dispensing off-label prescriptions during emergencies; failed 14–15. (primary)

---

## Open leads

1. Hoang 2022 full text: resolve "~95 mg/day" vs "~278 mcg/kg" and look for any detail on the fatal case.
2. NPDS 2022 Case 1739 narrative (p. 211): confirm details and the relative-contribution rating.
3. Primary Mississippi State Department of Health clarification statement.
4. Guzzo 2002 funding statement.
5. Dockets for the Ohio (Butler and Franklin County) and Buffalo hospital cases.
6. Reason for removal of J Infect 2025;91(2):106530 and what the article contained.
7. Elgazzar: obtain the raw dataset or the Lawrence analysis and check the duplicated-row claims directly.
8. Journal and fact-checker funding sources (e.g., pharma advertising, foundation grants) for NEJM, JAMA, and major fact-checkers.
9. I-TECH funding statement; ACTIV-6 protocol version history (ClinicalTrials.gov history endpoint returned 403).
10. LDA filings for individual companies (Merck, Pfizer) in 2021, to replace the industry aggregate.

---

*Not medical advice. Research record published as a worked example of the investigation method.*
