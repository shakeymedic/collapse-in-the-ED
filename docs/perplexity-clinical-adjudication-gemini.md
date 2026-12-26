# Independent Clinical Adjudication: EM Evidence | The Collapsed Patient

**Date:** 26 December 2026  
**Scope:** Independent adjudication of every clinical finding rated Critical or High in `docs/perplexity-review-astra.md` (11 findings: `C01`–`C11`; none were rated Critical).  
**Context:** Assessed as an educational aid for trained clinicians in a UK emergency department, not a medical device.  
**Code revision note:** `docs/perplexity-review-astra.md` referenced revision `a2df480`. Commit `d8dc1aa` subsequently applied accessibility fixes to `index.html`, shifting line numbers by 3–8 lines without altering the clinical wording. Both the cited lines and current `index.html` lines are noted below.  
**Source access note:** Primary UK guidelines from NICE, NICE CKS, Resuscitation Council UK (RCUK) 2025/2026, JBDS, MHRA, DVLA, NI Direct (DVA), RCEMLearning, NHS Genomics Education, and NHS regional boards were opened and verified directly. Direct `bnf.nice.org.uk` (BNF/BNFc) pages could not be opened because NICE restricts BNF web access to UK IP addresses; no BNF/BNFc text was guessed.

## Summary

### Verdict counts
- **CONFIRMED:** 3 (`C03`, `C04`, `C08`)
- **REAL BUT OVERSTATED:** 8 (`C01`, `C02`, `C05`, `C06`, `C07`, `C09`, `C10`, `C11`)
- **WRONG:** 0
- **CANNOT VERIFY:** 0

### Independent UK ED clinician severity counts
- **Urgent:** 3 (`C03`, `C04`, `C08`)
- **Important:** 6 (`C02`, `C05`, `C06`, `C09`, `C10`, `C11`)
- **Minor:** 2 (`C01`, `C07`)

### Urgent items (could plausibly harm a patient now)
- **C03 (`index.html:395–396`):** Unqualified "Syncope" and "Heart Failure" without excluding sinus tachycardia, combined with unconditional "Requires procedural sedation" on a syncope pathway, contradicts RCUK March 2026 guidance and risks inappropriate cardioversion of a stable patient or sedating/delaying shock in an unconscious peri-arrest patient.
- **C04 (`index.html:399–400`):** Explicitly lists a single "**Exception:**" to atropine (wide-QRS high-degree AV block) while omitting RCUK 2025's other explicit prohibition—cardiac transplant recipients, in whom atropine can precipitate high-degree AV block or sinus arrest.
- **C08 (`index.html:319–351`):** Prominent "NICE Red Flags" banner omits three mandatory NICE CG109 urgent-referral criteria (history of heart failure, any heart murmur including known aortic stenosis, and family history of an inherited cardiac condition without sudden death under 40) while placing immediate shock/GI bleed under a 24-hour cardiovascular target.

| ID | Astra severity | Verdict | UK ED clinician severity | Certainty |
|---|---|---|---|---|
| C01 | High | REAL BUT OVERSTATED (Low) | Minor | High |
| C02 | High | REAL BUT OVERSTATED (Medium) | Important | High |
| C03 | High | CONFIRMED | Urgent | High |
| C04 | High | CONFIRMED | Urgent | High |
| C05 | High | REAL BUT OVERSTATED (Medium) | Important | High |
| C06 | High | REAL BUT OVERSTATED (Medium) | Important | High |
| C07 | High | REAL BUT OVERSTATED (Low) | Minor | High |
| C08 | High | CONFIRMED | Urgent | High |
| C09 | High | REAL BUT OVERSTATED (Medium) | Important | High |
| C10 | High | REAL BUT OVERSTATED (Medium) | Important | High |
| C11 | High | REAL BUT OVERSTATED (Medium) | Important | High |

---

## C01: No immediate check for cardiac arrest or incomplete recovery

1. **Code check (`index.html:107–134, 390–410`; cited as `103–128, 386`):**  
   The code matches the finding. Under "The Clinical Challenge", Collapse is defined as "Abrupt loss of postural tone, with or without loss of consciousness" (`index.html:113`), and the next section goes straight to "A thorough history, focused exam, and 12-lead ECG" (`index.html:134`). Neither the opening nor "Managing Emergencies" (`index.html:390–410`) mentions checking for cardiac arrest, incomplete recovery, or serious injury before entering the TLoC pathway. **Certainty:** High (verified directly in current `index.html`).

2. **Source verification:**  
   - [RCUK 2025 Adult in-hospital resuscitation algorithm](https://www.resus.org.uk/sites/default/files/2025-10/Adult%20in%20hospital%20algorithm%202025.pdf) (opened): For a "Collapsed/sick patient", the first step is "Shout for HELP and assess patient" and check "Signs of life?"; if absent or in doubt, start CPR and call the resuscitation team; if present, perform an ABCDE assessment. Supports the claim.
   - [NICE CG109, 1.1.1.1 and 1.1.1.4](https://www.nice.org.uk/guidance/cg109/chapter/Recommendations) (opened): 1.1.1.1 directs using clinical judgement on urgency if the person "has sustained an injury or they have not made a full recovery of consciousness"; 1.1.1.4 directs confirming whether TLoC occurred and managing non-TLoC collapse appropriately. Supports the claim.  
   **Certainty:** High (both primary UK sources opened and verified).

3. **Verdict:** **REAL BUT OVERSTATED** (lower severity: Low).  
   The structural omission is real given the broad title "The Collapsed Patient", but rating it High overstates the clinical risk of an educational TLoC page for trained clinicians. **Certainty:** High.

4. **UK ED clinician severity:** **Minor.**  
   Trained UK ED clinicians are BLS/ILS/ALS-trained and will not withhold CPR or skip ABCDE on an unresponsive patient because an educational syncope page starts with history. Clarifying the prerequisite improves pathway framing rather than preventing imminent harm. **Certainty:** High.

5. **Smallest correct wording change:**  
   Add a one-line note at the top of "Structured Initial Assessment" (`index.html:134`):  
   "First confirm signs of life and perform an ABCDE assessment (summon help and start CPR if absent or in doubt); address immediate instability, incomplete recovery, or serious injury before using this TLoC pathway."  
   Sources: [RCUK 2025 Adult in-hospital resuscitation algorithm](https://www.resus.org.uk/sites/default/files/2025-10/Adult%20in%20hospital%20algorithm%202025.pdf); [NICE CG109, 1.1.1.1](https://www.nice.org.uk/guidance/cg109/chapter/Recommendations). **Certainty:** High.

---

## C02: Fixed adult doses without an age or pathway boundary

1. **Code check (`index.html:91–92, 395–408, 447`; cited as `85–86, 384–402`):**  
   The code matches the finding. The header reads "The Collapsed Patient" / "A Guideline-Based Approach for the UK Emergency Department" (`index.html:91–92`), the footer mentions "NICE CG109" without an age limit (`index.html:447`), and the emergency panels give fixed adult doses—"Atropine 500mcg IV (max 3mg)", "Lorazepam 4mg IV or Midazolam 10mg buccal", "IV Glucose (e.g., 75ml 20%)", and "Glucagon 1mg IM" (`index.html:400–408`)—with no "Adults" label anywhere on the page. **Certainty:** High.

2. **Source verification:**  
   - [NICE CG109 Introduction](https://www.nice.org.uk/guidance/cg109/chapter/introduction) (opened): Explicitly limits scope to "adults and young people (aged 16 and older)". Supports the claim.
   - [RCUK 2025 Paediatric Life Support](https://www.resus.org.uk/professional-library/2025-resuscitation-guidelines/paediatric-basic-life-support-guidelines) (opened): Defines paediatric patients as "0-18 years of age"; under Disability, specifies weight-based IV glucose ("2 mL kg^-1 10% glucose") and IM/SC glucagon ("1 mg if > 25 kg or 0.5 mg if < 25 kg", or 0.03 mg/kg). Supports the claim.
   - BNF / BNFc (`https://bnf.nice.org.uk/drugs/glucagon/`): Could not be opened (geoblocked outside the UK). No BNF/BNFc text was assumed.  
   **Certainty:** High (for the NICE CG109 and RCUK 2025 claims; BNFc unavailability noted).

3. **Verdict:** **REAL BUT OVERSTATED** (lower severity: Medium).  
   Publishing fixed adult emergency drug doses on a general UK ED page without an "Adults" label is a genuine clinical-governance omission, especially around adolescent boundaries (16–18 years). However, Astra's High rating overstates the risk that a trained UK ED clinician would give a small child adult doses from a syncope teaching page. **Certainty:** High.

4. **UK ED clinician severity:** **Important.**  
   Unlabelled adult doses on a mixed-ED educational tool are poor safety hygiene and could cause confusion for adolescents or small patients, though trained clinicians routinely switch to paediatric weight-based tools for children. **Certainty:** High.

5. **Smallest correct wording change:**  
   Update the subtitle (`index.html:92`) to "A Guideline-Based Adult Approach (16+ for TLoC; adult emergency doses) for the UK Emergency Department", and add to the "Managing Emergencies" intro (`index.html:392`): "Doses below are for adults; use local paediatric guidelines for children and adolescents."  
   Sources: [NICE CG109 Introduction](https://www.nice.org.uk/guidance/cg109/chapter/introduction); [RCUK 2025 Paediatric Life Support](https://www.resus.org.uk/professional-library/2025-resuscitation-guidelines/paediatric-basic-life-support-guidelines). **Certainty:** High.

---

## C03: Cardioversion indications too broad; sedation unconditional

1. **Code check (`index.html:395–396`; cited as `389–390`):**  
   The code matches the finding. Line 396 reads: "Immediate electrical therapy if adverse signs (Shock, Syncope, Myocardial Ischaemia, Heart Failure). Requires procedural sedation." There is no qualification on "Syncope" or "Heart Failure", no exclusion of sinus tachycardia, and no "if conscious" condition on sedation. **Certainty:** High.

2. **Source verification:**  
   - [RCUK Adult tachyarrhythmia algorithm, V3 March 2026](https://www.resus.org.uk/sites/default/files/2026-03/Adult%20tachyarrhythmia%20algorithm%20V3%20March%202026.pdf) (opened): Lists five "Life threatening features?": "1. Shock", "2. Syncope with severe or ongoing hypotension", "3. Myocardial ischaemia", "4. Severe heart failure with pulmonary oedema", "5. Immediately post-ROSC". Under synchronised shock it states "Consider sedation or anaesthesia if conscious", and explicitly warns: "it is not for sinus tachycardia" (do not use synchronised cardioversion). Supports the claim fully.
   - [RCUK 2025 Adult ALS Guidelines](https://www.resus.org.uk/professional-library/2025-resuscitation-guidelines/adult-advanced-life-support-guidelines) (opened): Under Tachyarrhythmias states "Conscious patients require careful anaesthesia or sedation before attempting synchronised cardioversion" and highlights the risk of haemodynamic deterioration with sedation/anaesthesia. Supports the claim.  
   **Certainty:** High.

3. **Verdict:** **CONFIRMED.**  
   Real and as serious as stated. On a pathway specifically for patients who have presented with syncope, unqualified "Syncope" and "Heart Failure" without excluding sinus tachycardia can misdirect a clinician into cardioverting a haemodynamically stable patient, while unconditional "Requires procedural sedation" can delay urgent cardioversion or lead to harmful sedative use in an unconscious peri-arrest patient. **Certainty:** High.

4. **UK ED clinician severity:** **Urgent.**  
   The March 2026 RCUK update tightened these exact criteria precisely because clinicians were misapplying unqualified "Syncope" and "Heart Failure". Unconditional sedation in an unconscious unstable patient or cardioversion of stable/sinus tachycardia could plausibly cause immediate bedside harm. **Certainty:** High.

5. **Smallest correct wording change:**  
   Replace line 396 with:  
   "Immediate synchronised DC cardioversion (not for sinus tachycardia) if life-threatening features: shock, syncope with severe/ongoing hypotension, myocardial ischaemia, severe heart failure with pulmonary oedema, or immediately post-ROSC. Consider careful sedation or anaesthesia if conscious (beware haemodynamic deterioration)."  
   Sources: [RCUK Adult tachyarrhythmia algorithm, V3 March 2026](https://www.resus.org.uk/sites/default/files/2026-03/Adult%20tachyarrhythmia%20algorithm%20V3%20March%202026.pdf); [RCUK 2025 Adult ALS Guidelines](https://www.resus.org.uk/professional-library/2025-resuscitation-guidelines/adult-advanced-life-support-guidelines). **Certainty:** High.

---

## C04: Atropine exception missing for cardiac transplants

1. **Code check (`index.html:399–400`; cited as `393–394`):**  
   The code matches the finding. Line 400 states: "Atropine 500mcg IV (max 3mg)." without a repeat interval, followed by: "Exception: Do not give atropine to patients with high-degree atrioventricular block and wide QRS." Heart transplant recipients are omitted despite the singular "Exception:" framing. **Certainty:** High.

2. **Source verification:**  
   - [RCUK 2025 Adult ALS Guidelines, Bradycardia](https://www.resus.org.uk/professional-library/2025-resuscitation-guidelines/adult-advanced-life-support-guidelines) (opened): Directs giving 500 micrograms IV atropine and "repeat every 3–5 min to a total of 3 mg", explicitly states "Do not give atropine to patients with cardiac transplants" ("high-degree atrioventricular block or even sinus arrest; use aminophylline"), and advises early transvenous pacing for refractory unstable bradycardia. Supports the claim fully.
   - [RCUK 2025 Adult bradyarrhythmia algorithm PDF](https://www.resus.org.uk/sites/default/files/2025-10/Adult%20bradyarrhythmia%202025.pdf) (opened): Shows "Atropine 500 mcg IV repeat to maximum of 3 mg" and lists "Aminophylline" under alternatives; note that the one-page PDF flowchart itself does not print the "every 3–5 min" interval or the transplant prohibition, which appear in the ALS guideline text.  
   **Certainty:** High.

3. **Verdict:** **CONFIRMED.**  
   The missing repeat interval is minor on its own, but explicitly presenting a bold "**Exception:**" (singular) while omitting RCUK 2025's other explicit "Do not give atropine" contraindication (cardiac transplantation) is a real and serious drug-safety defect. **Certainty:** High (for factual accuracy); Moderate-to-High (for overall severity given the rarity of cardiac transplant presentations, outweighed by the severity of precipitating sinus arrest).

4. **UK ED clinician severity:** **Urgent.**  
   Although cardiac transplant recipients are uncommon in general EDs, giving atropine to one with bradycardia can immediately provoke high-degree AV block or sinus arrest, and a card that explicitly lists one atropine exception implies completeness. **Certainty:** Moderate-to-High.

5. **Smallest correct wording change:**  
   Replace line 400 with:  
   "Atropine 500mcg IV, repeated every 3–5 mins if needed (max 3mg). If ineffective, use transcutaneous pacing or isoprenaline/adrenaline infusion as a bridge to early transvenous pacing." / "Exceptions: Do not give atropine in high-degree AV block with wide QRS (ineffective; may worsen block) or after cardiac transplantation (risk of high-degree AV block or sinus arrest; seek expert help and consider aminophylline)."  
   Source: [RCUK 2025 Adult ALS Guidelines, Bradycardia](https://www.resus.org.uk/professional-library/2025-resuscitation-guidelines/adult-advanced-life-support-guidelines). **Certainty:** High.

---

## C05: Convulsive status starts at five minutes; treatment sequence incomplete

1. **Code check (`index.html:403–404`; cited as `397–398`):**  
   The code matches the finding. Line 403 reads "Status Epilepticus (>5 mins): Benzodiazepines then AEDs", and line 404 reads "First line: Lorazepam 4mg IV or Midazolam 10mg buccal." followed by "Second line: Levetiracetam, Phenytoin, or Valproate. Escalate to ICU for refractory cases." It omits the individual emergency plan, the 5–10 minute reassessment/second benzodiazepine dose, checking prior doses, and MHRA valproate precautions. **Certainty:** High.

2. **Source verification:**  
   - [NICE NG217, 7.1.1–7.1.11](https://www.nice.org.uk/guidance/ng217/chapter/treating-status-epilepticus-repeated-or-cluster-seizures-and-prolonged-seizures) and [Box 2](https://www.nice.org.uk/guidance/NG217/chapter/treating-epileptic-seizures-in-children-young-people-and-adults) (opened): 7.1.1 defines convulsive status epilepticus as "seizures lasting 5 minutes or more" (note: NG217's rationale under 7.3 loosely writes "longer than 5 minutes", so the `>5` vs `>=5` distinction is minor in practice). 7.1.2–7.1.3 advise following an individualised emergency management plan if immediately available, else IV lorazepam (if IV access and resuscitation facilities immediately available) or buccal midazolam/rectal diazepam. 7.1.7–7.1.9 advise seeking expert help and giving a second benzodiazepine dose after 5–10 minutes before IV levetiracetam (quicker/fewer adverse effects), phenytoin, or sodium valproate (explicitly cross-referencing MHRA Box 2 precautions, updated Jan 2025 to cover IV valproate). Supports the core claim.
   - [NHS Borders adult status epilepticus protocol](https://www.rightdecisions.scot.nhs.uk/nhs-borders-drugs-and-therapeutics/neurology/in-hospital-drug-treatment-of-convulsive-status-epilepticus-in-adults) (opened): Confirms adult first-line doses (lorazepam 4 mg IV; buccal midazolam 10 mg), repeat once after 5–10 minutes, and levetiracetam as preferred Stage 2 choice with avoidance of valproate in pregnancy where possible. Supports the claim.
   - [MHRA Drug Safety Update, February 2025](https://www.gov.uk/drug-safety-update/valproate-belvo-convulex-depakote-dyzantil-epilim-epilim-chrono-or-chronosphere-episenta-epival-and-syonellv-review-by-two-specialists-is-required-for-initiating-valproate-but-not-for-male-patients-already-taking-valproate) and [NHS Ayrshire & Arran valproate status guidance](https://aaamedicines.org.uk/guidelines/central-nervous-system/sodium-valproate-dosage-and-administration-advice-in-status-epilepticus/) (opened): Confirm MHRA reproductive risks in under-55s/pregnancy while clarifying that emergency seizure termination takes priority and MHRA review governs ongoing treatment. Supports the claim.  
   **Certainty:** High.

3. **Verdict:** **REAL BUT OVERSTATED** (lower severity: Medium).  
   The `>5 mins` versus `>=5 mins` boundary is pedantic in real ED practice, and this two-line summary intentionally omits second-line weight-based dosing, meaning clinicians must consult their local status protocol anyway. However, omitting the two-dose benzodiazepine sequence (including counting pre-hospital doses) and listing valproate without MHRA reproductive precautions are genuine UK guideline gaps. **Certainty:** High.

4. **UK ED clinician severity:** **Important.**  
   Unlikely to cause immediate harm in trained hands because clinicians use local status epilepticus charts for IV loading doses, but omitting the 5–10 minute second benzodiazepine step and MHRA valproate precautions falls short of current NICE NG217 (2025 update) standards. **Certainty:** High.

5. **Smallest correct wording change:**  
   Replace lines 403–404 with:  
   "Convulsive Status Epilepticus (≥5 mins): Resuscitate, follow any individual emergency plan, and give benzodiazepines" / "First line (adults): Lorazepam 4mg IV (or Midazolam 10mg buccal if no IV access); count pre-hospital doses. If ongoing at 5–10 mins, seek expert help and give a second dose. Second line (after 2 doses): IV levetiracetam (often preferred), phenytoin, or sodium valproate (apply MHRA reproductive precautions, especially in pregnancy/under-55s, without delaying life-saving care). Escalate refractory seizures to ICU/anaesthetics."  
   Sources: [NICE NG217, 7.1.1–7.1.11](https://www.nice.org.uk/guidance/ng217/chapter/treating-status-epilepticus-repeated-or-cluster-seizures-and-prolonged-seizures); [MHRA DSU Feb 2025](https://www.gov.uk/drug-safety-update/valproate-belvo-convulex-depakote-dyzantil-epilim-epilim-chrono-or-chronosphere-episenta-epival-and-syonellv-review-by-two-specialists-is-required-for-initiating-valproate-but-not-for-male-patients-already-taking-valproate). **Certainty:** High.

---

## C06: IV glucose volume ambiguous; no reassessment or repeat step

1. **Code check (`index.html:407–408`; cited as `401–402`):**  
   The code matches the finding. Line 408 reads "IV Glucose (e.g., 75ml 20%) is treatment of choice." and "If no IV access, Glucagon 1mg IM." (followed by admitting if caused by long-acting oral hypoglycaemics such as gliclazide). There is no infusion duration, glucose recheck/repeat step, or follow-on carbohydrate instruction. **Certainty:** High.

2. **Source verification:**  
   - [JBDS 16, May 2023, Appendix 2, p. 21](https://abcd.care/sites/default/files/site_uploads/JBDS_Guidelines_Current/JBDS_16_Diabetes_at_the_Front_Door_Guideline_with_QR_code_May_2023.pdf) (opened): Directs "Give 100ml 20% dextrose or 200ml 10% dextrose over 15 minutes", "1mg Glucagon IM" if no IV access (noting reduced efficacy in sulphonylurea-induced hypoglycaemia, liver disease, or undernutrition), "Recheck glucose after 10 minutes", repeat if still below 4.0 mmol/L, and follow with long-acting carbohydrate once recovered. Supports the claim.
   - [JBDS 01, January 2023, Section C (pp. 15–16) and Medusa appendix (pp. 44–45)](https://abcd.care/sites/default/files/site_uploads/JBDS_Guidelines_Current/JBDS_01_Hypo_Guideline_with_QR_code_January_2023.pdf) (opened): Confirms the same regimen and explicitly explains on p. 45 that "The entire 100ml infusion bottle should be hung" because "The 100ml bottle will deliver 75ml of glucose 20%" after giving-set dead space (and states IV bolus injection is not recommended). Supports the claim fully.
   - [RCUK ABCDE, Disability](https://www.resus.org.uk/library/abcde-approach) (opened): Gives an alternative titrated protocol (50 mL boluses of 10% glucose every minute up to 250 mL) while noting specific national diabetes guidance exists. Supports avoiding mixing schedules.  
   **Certainty:** High.

3. **Verdict:** **REAL BUT OVERSTATED** (lower severity: Medium).  
   "75ml 20%" reflects superseded pre-2023 JBDS wording (and is the delivered dose of 15 g rather than a dangerous overdose). Missing the infusion time, 10-minute recheck/repeat, and follow-on carbohydrate are genuine omissions, but rating this High overstates the hazard for trained UK clinicians who routinely recheck capillary glucose and follow hospital hypo-box protocols. **Certainty:** High.

4. **UK ED clinician severity:** **Important.**  
   Updating to the 2023 JBDS hanging volume (100 mL of 20% or 200 mL of 10% IV over 15 minutes) with a 10-minute recheck/repeat and follow-on carbohydrate prevents under-dosing via giving-set dead space and aligns with current UK hospital standards. **Certainty:** High.

5. **Smallest correct wording change:**  
   Replace line 408 with:  
   "Adults (JBDS): Give 100ml 20% or 200ml 10% glucose IV over 15 mins; recheck glucose after 10 mins and repeat if <4.0 mmol/L. If no IV access, give Glucagon 1mg IM (less effective with sulphonylureas or depleted glycogen) while continuing attempts for IV access. Give follow-on carbohydrate once recovered and safe to swallow. Admit if caused by sulphonylureas (e.g., gliclazide) or persistent risk of recurrence."  
   Sources: [JBDS 16, Appendix 2](https://abcd.care/sites/default/files/site_uploads/JBDS_Guidelines_Current/JBDS_16_Diabetes_at_the_Front_Door_Guideline_with_QR_code_May_2023.pdf); [JBDS 01, Section C and pp. 44–45](https://abcd.care/sites/default/files/site_uploads/JBDS_Guidelines_Current/JBDS_01_Hypo_Guideline_with_QR_code_January_2023.pdf). **Certainty:** High.

---

## C07: Finger-prick glucose required even in peri-arrest

1. **Code check (`index.html:367`; cited as `361`):**  
   The code matches the finding. Line 367 states: "Mandatory: Capillary blood glucose in ALL patients with TLoC or altered mental state." **Certainty:** High.

2. **Source verification:**  
   - [RCUK ABCDE, Disability](https://www.resus.org.uk/library/abcde-approach) (opened): Explicitly states "In a peri-arrest patient use a venous or arterial blood sample for glucose measurement" because finger-prick readings "can be unreliable in sick patients". Supports the claim.
   - [RCEMLearning Hypoglycaemia](https://www.rcemlearning.co.uk/reference/hypoglycaemia/) (opened): Confirms capillary samples are unreliable in impaired peripheral perfusion/shock and recommends venous or arterial samples.
   - [RCEMLearning Syncope](https://www.rcemlearning.co.uk/reference/syncope/) (opened): Recommends bedside glucose for all syncope patients; [NICE CG109, 1.1.2.4](https://www.nice.org.uk/guidance/cg109/chapter/Recommendations) (opened) advises targeted blood glucose testing when hypoglycaemia is suspected.  
   **Certainty:** High.

3. **Verdict:** **REAL BUT OVERSTATED** (lower severity: Low).  
   The physiological and RCUK point is factually accurate, but rating "Capillary blood glucose in ALL patients" as High severity is clear inflation. "Capillary blood glucose" is routine UK ED shorthand on syncope investigation checklists (even RCEMLearning's own Brugada page uses the phrase), and UK resuscitation teams routinely run venous or arterial blood gases in peri-arrest patients regardless. **Certainty:** High.

4. **UK ED clinician severity:** **Minor.**  
   Worth refining to avoid implying reliance on a finger-prick reading in a shut-down peri-arrest patient, but very unlikely to cause harm in the hands of a trained UK ED clinician. **Certainty:** High.

5. **Smallest correct wording change:**  
   Replace line 367 with:  
   "Mandatory: Blood glucose in ALL patients with TLoC or altered mental state (use a venous or arterial sample in peri-arrest or shock, as capillary readings can be unreliable)."  
   Sources: [RCUK ABCDE, Disability](https://www.resus.org.uk/library/abcde-approach); [RCEMLearning Hypoglycaemia](https://www.rcemlearning.co.uk/reference/hypoglycaemia/). **Certainty:** High.

---

## C08: Red-flag banner misses NICE criteria and misstates the 24-hour action

1. **Code check (`index.html:319–351`; cited as `313–343`):**  
   The code matches every part of the finding. The heading says "NICE Red Flags for Urgent Admission" (`index.html:319`) and the subtext says any feature "mandates, at minimum, an urgent specialist cardiovascular assessment within 24 hours" (`index.html:321`). Under History it lists "Little or no warning prodrome" without an age threshold (`index.html:328`) and "Family history of sudden cardiac death <40 years" without inherited cardiac disease (`index.html:331`). Under Examination it lists "New or unexplained heart murmur" (`index.html:337`), "Clinical signs of heart failure" (`index.html:338`), "Persistent systolic BP <90 mmHg" (`index.html:339`), and "Suspicion of significant GI bleed" (`index.html:340`). **Certainty:** High.

2. **Source verification:**  
   - [NICE CG109, 1.1.4.1–1.1.4.2](https://www.nice.org.uk/guidance/cg109/chapter/Recommendations) (opened): 1.1.4.1 separates conditions requiring immediate action. 1.1.4.2 requires urgent referral for cardiovascular assessment ("reviewed and prioritised by an appropriate specialist within 24 hours", not automatic admission or completed assessment within 24 hours) for six exact criteria: abnormal ECG, "heart failure (history or physical signs)", TLoC during exertion, family history of sudden cardiac death under 40 "and/or an inherited cardiac condition", new or unexplained breathlessness, and "a heart murmur" (not restricted to new or unexplained). It then says to "Consider referring within 24 hours" people "aged older than 65 years who has experienced TLoC without prodromal symptoms". Supports every point.
   - [NHS Highland Syncope Guidelines](https://www.rightdecisions.scot.nhs.uk/tam-treatments-and-medicines-nhs-highland/adult-therapeutic-guidelines/cardiovascular/syncope-guidelines/) (opened): Confirms supine syncope, chest discomfort, palpitations, unexplained SBP <90 mmHg, and suspected GI bleed are ESC high-risk features rather than verbatim NICE CG109 red flags. Supports the claim.  
   **Certainty:** High.

3. **Verdict:** **CONFIRMED.**  
   Real and as serious as stated. Because the banner explicitly presents itself as "NICE Red Flags", omitting history of heart failure (e.g. compensated HFrEF), known murmurs (e.g. known aortic stenosis), and family history of an inherited cardiac condition without sudden death under 40 creates direct false negatives for high-risk cardiac syncope, while misstating the 24-hour rule and placing immediate shock/GI bleed under a 24-hour target. **Certainty:** High.

4. **UK ED clinician severity:** **Urgent.**  
   A clinician (particularly a junior doctor or ACP on shift) relying on this checklist could plausibly discharge a high-risk patient with euvolaemic heart failure, known aortic stenosis, or familial channelopathy/cardiomyopathy because they do not meet the narrowed wording on screen. **Certainty:** High.

5. **Smallest correct wording change:**  
   Retitle the banner (`index.html:319`) "Red Flags: Urgent Assessment & NICE Referral Criteria", update the subtext (`index.html:321`) to "Treat immediate instability or suspected significant bleeding urgently now. Any NICE CG109 red flag requires urgent cardiovascular referral, reviewed and prioritised by a specialist within 24 hours (often admission from the ED).", and amend the list (`index.html:326–340`) to:  
   - History: "TLoC during exertion.", "New or unexplained breathlessness.", "Family history of sudden cardiac death <40 years and/or an inherited cardiac condition.", "Age >65 with no prodrome (consider urgent referral within 24 hours).", plus clearly labelled "Additional high-risk ED features: supine TLoC, preceding chest pain or palpitations."  
   - Examination: "Any heart murmur (new or known).", "Heart failure (history or clinical signs).", plus clearly labelled "Immediate ED resuscitation/action: persistent systolic BP <90 mmHg; suspected significant GI bleed."  
   Sources: [NICE CG109, 1.1.4.1–1.1.4.2](https://www.nice.org.uk/guidance/cg109/chapter/Recommendations); [NHS Highland Syncope Guidelines](https://www.rightdecisions.scot.nhs.uk/tam-treatments-and-medicines-nhs-highland/adult-therapeutic-guidelines/cardiovascular/syncope-guidelines/). **Certainty:** High.

---

## C09: ECG checklist uses QT rather than QTc and misses referral triggers

1. **Code check (`index.html:199–211, 344–351`; cited as `193–204, 340–343`):**  
   The code matches the finding. The detailed ECG accordion (`index.html:201–210`) prints "Long QT (>450ms) or Short QT (<350ms)" rather than QTc, "Inappropriate sinus bradycardia (<40bpm)", "Ventricular arrhythmias (e.g. VT)" without mentioning ventricular ectopics, and "Brugada Syndrome pattern (coved ST in V1-V3)", and omits sustained atrial arrhythmia and paced rhythm. The red-flag banner (`index.html:346–349`) says "Arrhythmias or evidence of ischaemia" rather than any ST or T wave abnormality. Note that the banner at line 347 does cover "Arrhythmias" broadly. **Certainty:** High.

2. **Source verification:**  
   - [NICE CG109, 1.1.2.2–1.1.2.3](https://www.nice.org.uk/guidance/cg109/chapter/Recommendations) (opened): 1.1.2.2 lists automated ECG printout red flags: conduction abnormality (complete RBBB/LBBB or any degree of heart block), long/short QT, or "any ST segment or T wave abnormalities". 1.1.2.3 lists manual-review red flags: "inappropriate persistent bradycardia" (no <40 bpm cut-off), "any ventricular arrhythmia (including ventricular ectopic beats)", "corrected QT more than 450 ms" and "corrected QT less than 350 ms", Brugada syndrome, ventricular pre-excitation, LVH/RVH, abnormal T wave inversion, pathological Q waves, "atrial arrhythmia (sustained)", and "paced rhythm". Supports every core claim.
   - [NHS Genomics Education, Brugada syndrome](https://www.genomicseducation.hee.nhs.uk/genotes/knowledge-hub/brugada-syndrome/) and [RCEMLearning Brugada](https://www.rcemlearning.co.uk/reference/brugada-syndrome/) (opened): Confirm type 1 Brugada pattern is coved ST elevation in at least one right precordial lead (V1–V2). (Minor caveat: ESC 2018 / NHS Highland still writes V1–V3, so V1–V3 is not an egregious error.)  
   **Certainty:** High.

3. **Verdict:** **REAL BUT OVERSTATED** (lower severity: Medium).  
   The omissions—especially **paced rhythm** and **sustained atrial arrhythmia**, plus writing `QT` instead of `QTc` and restricting bradycardia to `<40bpm`—are completely real against NICE CG109 1.1.2.2–3. However, because UK ED 12-lead ECG machines display QTc and automated diagnostic flags automatically (NICE CG109 1.1.2.2), the banner already states "Arrhythmias", and trained clinicians generally know that collapse in a paced patient warrants a device check, Astra's High rating slightly overstates immediate bedside harm. **Certainty:** High.

4. **UK ED clinician severity:** **Important.**  
   Missing paced rhythm and sustained atrial arrhythmia and printing QT rather than QTc are meaningful accuracy defects on a mandatory ECG red-flag list and should be fixed promptly, though mitigated in practice by automated ECG readouts and clinician training. **Certainty:** High.

5. **Smallest correct wording change:**  
   In the ECG accordion (`index.html:201–210`), update the affected bullets to:  
   - "Any degree of AV block" (remove restrictive "(Mobitz II, 3rd degree)" parenthetical)  
   - "Ventricular arrhythmias (including ventricular ectopic beats)"  
   - "Inappropriate persistent bradycardia" (remove "(<40bpm)")  
   - "Long QTc (>450ms) or Short QTc (<350ms)"  
   - "Brugada type 1 pattern (coved ST elevation in V1–V2)"  
   - Add two bullets: "Sustained atrial arrhythmia (e.g. AF, flutter)" and "Paced rhythm"  
   - In the red-flag banner (`index.html:347`), change "Arrhythmias or evidence of ischaemia." to "Arrhythmias, paced rhythm, or any ST/T wave abnormality."  
   Sources: [NICE CG109, 1.1.2.2–1.1.2.3](https://www.nice.org.uk/guidance/cg109/chapter/Recommendations); [NHS Genomics Education, Brugada syndrome](https://www.genomicseducation.hee.nhs.uk/genotes/knowledge-hub/brugada-syndrome/). **Certainty:** High.

---

## C10: No referral route for unexplained TLoC or suspected first seizure

1. **Code check (`index.html:227–260, 415–442`; cited as `222–250, 414–432`):**  
   The code matches the finding. "Syncope vs. Epileptic Seizure" (`index.html:229–258`) differentiates the two without stating what to do if a first seizure is suspected. "Disposition & Safe Discharge" (`index.html:420–442`) only covers "Safe to Discharge" for a "confident low-risk diagnosis" (`index.html:425`: vasovagal, situational, or orthostatic hypotension) and discharge advice; it states no outpatient referral route for unexplained TLoC or suspected first seizure. Notably, however, line 425 does not instruct discharging unexplained TLoC or suspected seizure without follow-up. **Certainty:** High.

2. **Source verification:**  
   - [NICE CG109, 1.2.2.1 and 1.2.3.1](https://www.nice.org.uk/guidance/cg109/chapter/Recommendations) (opened): 1.2.3.1 states "Refer all people with TLoC (apart from the exceptions below) for a specialist cardiovascular assessment" (exceptions are firm uncomplicated faint, situational syncope, postural hypotension, or suspected epilepsy). 1.2.2.1 directs referral to a specialist in epilepsy "to be seen by the specialist within 2 weeks". Supports the claim.
   - [NICE NG217, 1.1.1](https://www.nice.org.uk/guidance/ng217/chapter/Diagnosis-and-assessment-of-epilepsy) (opened): Directs urgent referral "(for an appointment within 2 weeks) for an assessment after a first suspected seizure". Supports the claim.  
   **Certainty:** High.

3. **Verdict:** **REAL BUT OVERSTATED** (lower severity: Medium).  
   The omission is completely real—unexplained TLoC accounts for a large proportion of ED syncope presentations, and first seizures are core ED work. Because the page explicitly restricts "Safe to Discharge" to confident low-risk diagnoses rather than telling clinicians to discharge unexplained TLoC or seizures unreferred, rating this omission High overstates the immediate harm for trained clinicians. **Certainty:** High.

4. **UK ED clinician severity:** **Important.**  
   A disposition section that omits the two largest outpatient referral groups (specialist cardiovascular/syncope clinic for unexplained TLoC; 2-week first-seizure clinic for suspected epilepsy) leaves an important teaching and pathway gap. **Certainty:** High.

5. **Smallest correct wording change:**  
   Add two bullets below the "Safe to Discharge" list (`index.html:430`) under a brief "Outpatient Specialist Referral (if no red flags)" subheading:  
   - "Unexplained TLoC (no firm benign diagnosis and no red flags): Refer for specialist cardiovascular/syncope assessment."  
   - "Suspected First Seizure: Refer urgently to a first-seizure/epilepsy specialist to be seen within 2 weeks (give seizure first-aid and safety advice)."  
   Sources: [NICE CG109, 1.2.2.1 and 1.2.3.1](https://www.nice.org.uk/guidance/cg109/chapter/Recommendations); [NICE NG217, 1.1.1 and 1.1.8](https://www.nice.org.uk/guidance/ng217/chapter/Diagnosis-and-assessment-of-epilepsy). **Certainty:** High.

---

## C11: Driving advice omits the immediate restriction and notification

1. **Code check (`index.html:438`; cited as `432`):**  
   The code matches the finding. Line 438 states in bold "Driving Restrictions: THIS IS A MANDATORY COMPONENT." and advises following current DVLA guidelines, ending "An unexplained TLoC requires a period off driving." It omits immediate cessation while awaiting assessment, DVLA notification, Group 1 vs Group 2 differences, and Northern Ireland DVA, though it does flag driving advice as mandatory and points to current DVLA guidance. **Certainty:** High.

2. **Source verification:**  
   - [NICE CG109, 1.5.2.1–1.5.2.2](https://www.nice.org.uk/guidance/cg109/chapter/Recommendations) (opened): Directs giving driving eligibility advice at first presentation and advises that people with TLoC "must not drive while waiting for a specialist assessment." Supports the claim.
   - [DVLA Appendices: assessing fitness to drive, Appendix D](https://www.gov.uk/guidance/appendices-assessing-fitness-to-drive) (opened): For "Unexplained loss of consciousness (without seizure markers)", both Group 1 and Group 2 drivers "Must not drive and must notify DVLA" (single episode: 6 months off for Group 1; 12 months' revocation for Group 2; multiple episodes: 12 months Group 1, 5 years Group 2). Conversely, single uncomplicated reflex syncope with reliable prodrome (not while driving) allows Group 1 drivers to continue driving without notifying DVLA, whereas Group 2 drivers must notify DVLA. Supports the claim.
   - [NI Direct: Car and motorcycle medical questionnaires (DVA)](https://www.nidirect.gov.uk/articles/car-and-motorcycle-medical-questionnaires) (opened): Confirms Northern Ireland licence holders must notify the DVA "right away" for "fits or blackouts". Supports the claim.  
   **Certainty:** High.

3. **Verdict:** **REAL BUT OVERSTATED** (lower severity: Medium).  
   The missing details (immediate cessation pending assessment, mandatory DVLA/DVA notification, and Group 1 vs Group 2 distinction) are real and clinically helpful. However, because line 438 already stresses in bold capitals that driving restrictions are mandatory and directs clinicians to current DVLA guidelines, rating the brevity of this bullet as High overstates the risk for trained UK clinicians. **Certainty:** High.

4. **UK ED clinician severity:** **Important.**  
   Explicitly stating "do not drive while awaiting specialist assessment" and "must stop driving and notify DVLA (DVA in Northern Ireland) for unexplained TLoC" prevents patients leaving the ED assuming they can drive home or wait until clinic to notify the DVLA. **Certainty:** High.

5. **Smallest correct wording change:**  
   Replace line 438 with:  
   "Driving Restrictions: THIS IS A MANDATORY COMPONENT (document advice given). Advise patients not to drive while awaiting specialist assessment. For unexplained TLoC, patients must stop driving immediately and notify the DVLA (DVA in Northern Ireland)—typically 6 months off for Group 1 and 12 months' revocation for Group 2 after a single episode (uncomplicated single vasovagal faint with reliable prodrome does not restrict Group 1 driving, but check DVLA rules for Group 2 and recurrent/seizure-marker events)."  
   Sources: [NICE CG109, 1.5.2.1–1.5.2.2](https://www.nice.org.uk/guidance/cg109/chapter/Recommendations); [DVLA Assessing Fitness to Drive, Appendix D](https://www.gov.uk/guidance/appendices-assessing-fitness-to-drive); [NI Direct DVA](https://www.nidirect.gov.uk/articles/car-and-motorcycle-medical-questionnaires). **Certainty:** High.
