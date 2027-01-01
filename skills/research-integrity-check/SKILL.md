---
name: "research-integrity-check"
description: "Use when checking a study or body of literature for scientific fraud, data fabrication, suppression, publication bias, retractions, or questionable research practices, in any direction."
---
# Research integrity check

## Checks
1. **Retractions and notices:** Retraction Watch database, PubPeer comments, journal expressions of concern, preprint withdrawals.
2. **Data forensics (when summary or raw data exist):** GRIM and GRIMMER tests on means, SPRITE, duplicated rows or patients, impossible dates (deaths before enrolment), digit-preference and Benford checks, baseline balance that is too perfect or too different (Carlisle method), p-value distributions.
3. **Registry vs publication:** outcome switching, changed sample size, primary endpoint moved, unpublished registered trials (check ClinicalTrials.gov results posting and trial-tracking sites).
4. **Publication bias and suppression:** funnel plots and small-study effects in meta-analyses; trials finished but never published; editorial rejections or retractions with documented non-scientific reasons; preprint-server or social-platform removals (archive evidence); FOIA'd emails showing intent.
5. **Meta-analysis quality:** inclusion of fraudulent or retracted trials; double-counting; mixing of doses and timings; results that change when the high-risk-of-bias studies are removed (leave-one-out).
6. **Peer review and editorial record:** published peer-review histories, editor COIs, time to publication compared with similar papers.

## Tools
Python (NumPy, pandas, SciPy) for the forensic tests. Record the code and the inputs for every test so others can reproduce it.

## Output
A findings table with the issue, the evidence (link plus archive, code), severity, the direction of the effect, and confidence.

## Guardrails
Apply this equally to pro- and anti-treatment studies. Statistical anomalies are signals, not proof of fraud. Say what else could explain them. Don't accuse named individuals of fraud in anything public without documentary evidence and the owner's approval.
