# EM Evidence | The Collapsed Patient: clinical and functional review

| ID | Finding | Type | Severity | Confidence | index.html lines |
|---|---|---|---|---|---|
| C01 | No immediate check for cardiac arrest or incomplete recovery | Clinical | High | High | 103–128, 386 |
| C02 | Fixed adult doses without an age or pathway boundary | Clinical | High | High | 85–86, 384–402 |
| C03 | Cardioversion indications too broad; sedation unconditional | Clinical | High | High | 389–390 |
| C04 | Atropine exception missing for cardiac transplants | Clinical | High | High | 393–394 |
| C05 | Convulsive status starts at five minutes; treatment sequence incomplete | Clinical | High | High | 397–398 |
| C06 | IV glucose volume ambiguous; no reassessment or repeat step | Clinical | High | High | 401–402 |
| C07 | Finger-prick glucose required even in peri-arrest | Clinical | High | High | 361 |
| C08 | Red-flag banner misses NICE criteria and misstates the 24-hour action | Clinical | High | High | 313–343 |
| C09 | ECG checklist uses QT rather than QTc and misses referral triggers | Clinical | High | High | 193–204, 340–343 |
| C10 | No referral route for unexplained TLoC or suspected first seizure | Clinical | High | High | 222–250, 414–432 |
| C11 | Driving advice omits the immediate restriction and notification | Clinical | High | High | 432 |
| C12 | Safety net says to return without specifying when to call 999 | Clinical | Medium | High | 419–432 |
| C13 | History checklist omits previous events, medicines and key cardiac history | Clinical | Medium | High | 138–165 |
| C14 | Single standing BP reading and no action for a negative test | Clinical | Medium | High | 181, 279, 423 |
| C15 | Seizure comparison can mislead about tongue bites and recovery time | Clinical | Medium | Moderate | 153–163, 247–250 |
| B01 | Keyboard users cannot open any of the eight panels | Bug | High | High | 30–39, 133–137, 173–177, 188–192, 222–228, 389–402, 445–467 |
| B02 | Large text cuts off ECG warnings and other clinical content | Bug | High | High | 30–39, 137–167, 192–205, 226–254 |
| B03 | Switching panels can move the entire answer above the screen | Bug | Medium | Moderate | 31–38, 453–465 |
| B04 | Red-flag text fails minimum contrast | Bug | Medium | High | 40–42, 71–74, 310–344 |
| B05 | Red Flags shortcut hides the destination heading | Bug | Low | High | 79–92, 310–315, 469–476 |
| B06 | Offline reload loses the pathway | Bug | Medium | High | 7, 70, 444–479 |
| B07 | Failed logo leaves a nameless, invisible link | Bug | Low | High | 83 |

**26 December 2026 · Revision `a2df480` · 15 clinical findings and 7 bugs.** Prioritise the emergency instructions, ECG and referral criteria, then make the clinical panels reachable without a pointer and at larger text sizes. Severity reflects the potential consequence of following the teaching or losing access to it, not a claim that harm occurred. High confidence means direct guidance or reproducible behaviour; moderate means interpretation or browser-dependent impact. No score, calculator or patient-input logic was present.

## Clinical findings

### C01. Check for arrest before the blackout history
**Clinical | High severity | High confidence | `index.html:103–128, 386`**

The page covers collapse with or without loss of consciousness, then goes straight to history, examination and ECG. It never separates a patient still unresponsive or seriously injured from one who has recovered. The emergency panels much further down do not cover arrest.

**Suggested fix:** Lead with a short decision: summon help, check responsiveness and normal breathing/signs of life. If absent or in doubt, call the resuscitation team, start CPR and get a defibrillator. With signs of life, assess and treat using ABCDE; address injury, incomplete recovery or other immediate threats before the stable TLoC pathway. See [RCUK 2025 adult in-hospital algorithm, p. 1](https://www.resus.org.uk/sites/default/files/2025-10/Adult%20in%20hospital%20algorithm%202025.pdf) and [NICE CG109, 1.1.1.1 and 1.1.1.4](https://www.nice.org.uk/guidance/cg109/chapter/Recommendations#gathering-information-about-the-event-and-initial-decision-making).

### C02. State who the emergency doses are for
**Clinical | High severity | High confidence | `index.html:85–86, 384–402`**

Nothing labels the fixed doses as adult treatment. A learner could apply the 1 mg IM glucagon instruction to a small child. For example, RCUK's paediatric weight-band alternative for a child under 25 kg is 0.5 mg, and IV glucose is weight-based. The age scope of the blackout guideline is not a dosing rule.

**Suggested fix:** Label the page and emergency panels explicitly for adult practice, identify the [over-16s scope of NICE CG109](https://www.nice.org.uk/guidance/CG109/chapter/introduction) and direct those managing children to the [RCUK 2025 paediatric guideline, patient definitions and Disability section](https://www.resus.org.uk/professional-library/2025-resuscitation-guidelines/paediatric-basic-life-support-guidelines). Use the appropriate local pathway for adolescents rather than inferring adult dosing from the CG109 title.

### C03. Use the current unstable tachyarrhythmia decision
**Clinical | High severity | High confidence | `index.html:389–390`**

The panel lists unqualified “Syncope” and “Heart Failure” and says sedation is required. The general ALS text uses broad headings, but the March 2026 algorithm specifies syncope with severe or ongoing hypotension, severe heart failure with pulmonary oedema, shock, myocardial ischaemia, or immediately post-ROSC. A previous blackout alone is not that decision rule. Unconditional sedation can delay urgent treatment in an unconscious patient.

**Suggested fix:** Use the criteria in the [RCUK adult tachyarrhythmia algorithm, v3 March 2026, p. 1](https://www.resus.org.uk/sites/default/files/2026-03/Adult%20tachyarrhythmia%20algorithm%20V3%20March%202026.pdf). Exclude sinus tachycardia and treat its cause. For an unstable tachyarrhythmia with a pulse, retain synchronised cardioversion; specify careful sedation or anaesthesia **if conscious**, with attention to haemodynamic risk, as in [RCUK ALS, peri-arrest arrhythmias](https://www.resus.org.uk/professional-library/2025-resuscitation-guidelines/adult-advanced-life-support-guidelines#peri-arrest-arrhythmias-188).

### C04. Add the transplant exclusion and atropine repeat interval
**Clinical | High severity | High confidence | `index.html:393–394`**

The 500 microgram IV dose, 3 mg total ceiling and warning for high-degree AV block with a wide QRS are correct. The only stated exception omits heart transplant recipients, in whom atropine may cause high-degree AV block or sinus arrest. The maximum is given without the dosing interval.

**Suggested fix:** State “Do not give atropine after cardiac transplantation”; seek expert help and follow the aminophylline pathway. Where atropine is appropriate, repeat 500 micrograms IV every 3–5 minutes if necessary to 3 mg total. Retain isoprenaline/adrenaline and transcutaneous pacing as interim options, and flag early transvenous pacing for refractory instability. See [RCUK ALS, Bradycardia](https://www.resus.org.uk/professional-library/2025-resuscitation-guidelines/adult-advanced-life-support-guidelines#peri-arrest-arrhythmias-188) and the [adult bradyarrhythmia algorithm, p. 1](https://www.resus.org.uk/sites/default/files/2025-10/Adult%20bradyarrhythmia%202025.pdf).

### C05. Treat ongoing convulsions at five minutes and show the sequence
**Clinical | High severity | High confidence | `index.html:397–398`**

“>5 mins” excludes exactly five minutes and does not specify generalised convulsive status. The card goes from one benzodiazepine instruction to second-line drugs without a reassessment interval or dose count. It lists valproate without the safety qualification.

**Suggested fix:** Use “convulsive seizure lasting ≥5 minutes: resuscitate and treat now”. Follow an immediately available individual plan. Otherwise, for adults, use lorazepam 4 mg IV when IV access and resuscitation facilities are immediately available, or buccal midazolam 10 mg if no IV access per the adult pathway. Check doses already given. If ongoing after the first dose, seek expert help and give a second benzodiazepine dose after 5–10 minutes unless the plan directs otherwise. After two unsuccessful doses use IV levetiracetam, phenytoin or sodium valproate with the relevant precautions. Escalate refractory seizures for expert anaesthetic/critical care management.

**Evidence:** [NICE NG217, 7.1.1–7.1.11 and rationale including IV valproate](https://www.nice.org.uk/guidance/ng217/chapter/treating-status-epilepticus-repeated-or-cluster-seizures-and-prolonged-seizures) and [NHS Borders adult in-hospital protocol, stages 1–2](https://www.rightdecisions.scot.nhs.uk/nhs-borders-drugs-and-therapeutics/neurology/in-hospital-drug-treatment-of-convulsive-status-epilepticus-in-adults). Link the [MHRA valproate initiation precautions](https://www.gov.uk/drug-safety-update/valproate-belvo-convulex-depakote-dyzantil-epilim-epilim-chrono-or-chronosphere-episenta-epival-and-syonellv-review-by-two-specialists-is-required-for-initiating-valproate-but-not-for-male-patients-already-taking-valproate); do not turn ongoing prescribing checks into a delay to life-saving treatment, as explained by [NHS Ayrshire & Arran's status guidance](https://aaamedicines.org.uk/guidelines/central-nervous-system/sodium-valproate-dosage-and-administration-advice-in-status-epilepticus/).

### C06. Distinguish the glucose volume prescribed from the volume delivered
**Clinical | High severity | High confidence | `index.html:401–402`**

“75ml 20%” is 15 g of glucose. This is not intrinsically an invalid amount, but it is ambiguous as an infusion instruction. JBDS describes **hanging 100 mL** of 20% glucose, of which 75 mL may reach the patient with the giving set described. Prescribing only 75 mL without accounting for the set is different. There is no rate, recheck or repeat instruction.

**Suggested fix:** Name the adult protocol. For adults with diabetes following JBDS, give 100 mL of 20% or 200 mL of 10% IV over 15 minutes; recheck glucose after 10 minutes and repeat treatment if still below 4.0 mmol/L. Retain glucagon 1 mg IM if IV access is unavailable; continue trying for access as glucagon may be less effective with sulfonylureas or depleted glycogen. Include follow-on carbohydrate when recovered and safe to swallow, and monitoring for recurrence. Do not mix this schedule with the different titrated example in [RCUK ABCDE, Disability](https://www.resus.org.uk/library/abcde-approach#disability-d).

**Evidence:** [JBDS 16, Diabetes at the Front Door, appendix 2, p. 21](https://abcd.care/sites/default/files/site_uploads/JBDS_Guidelines_Current/JBDS_16_Diabetes_at_the_Front_Door_Guideline_with_QR_code_May_2023.pdf#page=21) and [JBDS 01, section C, pp. 15–16](https://abcd.care/sites/default/files/site_uploads/JBDS_Guidelines_Current/JBDS_01_Hypo_Guideline_with_QR_code_January_2023.pdf#page=15), especially the [infusion-set note on pp. 44–45](https://abcd.care/sites/default/files/site_uploads/JBDS_Guidelines_Current/JBDS_01_Hypo_Guideline_with_QR_code_January_2023.pdf#page=45).

### C07. Change the sample type in peri-arrest
**Clinical | High severity | High confidence | `index.html:361`**

The issue is “Capillary ... in ALL”, not the decision to check glucose. A finger-prick result can be unreliable in a critically ill patient. [RCUK ABCDE, Disability](https://www.resus.org.uk/library/abcde-approach#disability-d) specifically directs use of venous or arterial blood in peri-arrest.

**Suggested fix:** Say “Check glucose promptly. In peri-arrest use venous or arterial blood rather than relying on a finger-prick result.” Routine bedside testing in ED syncope is supported by [RCEMLearning, Investigation Strategies](https://www.rcemlearning.co.uk/reference/syncope/); [NICE CG109, 1.1.2.4](https://www.nice.org.uk/guidance/cg109/chapter/Recommendations#obtaining-patient-history-physical-examination-and-tests) describes targeted testing rather than a universal capillary mandate.

### C08. Separate immediate threats, NICE referral criteria and other risk markers
**Clinical | High severity | High confidence | `index.html:313–343`**

The “NICE Red Flags for Urgent Admission” banner misses heart failure by history, family history of an inherited cardiac condition without a young sudden death, and a murmur that is not new or unexplained. It makes little or no prodrome mandatory at any age. NICE says to **consider** referral within 24 hours in people **older than 65** without a prodrome. The 24-hour requirement is specialist review and prioritisation of the urgent referral, not automatic admission or completion of the assessment.

**Suggested fix:** Give immediate instability or suspected significant bleeding its own action, not a 24-hour target. Reproduce the six [NICE CG109 criteria and timing, 1.1.4.1–2](https://www.nice.org.uk/guidance/cg109/chapter/Recommendations#red-flags-people-requiring-urgent-assessment-and-treatment): abnormal ECG, heart failure by history or signs, TLoC during exertion, family history of sudden cardiac death under 40 and/or inherited cardiac disease, new or unexplained breathlessness, and a murmur. Retain supine syncope, chest symptoms, palpitations, unexplained systolic BP below 90 mmHg and GI bleeding as additional ED concerns, not verbatim NICE criteria. See [NHS Highland, high-risk features](https://www.rightdecisions.scot.nhs.uk/tam-treatments-and-medicines-nhs-highland/adult-therapeutic-guidelines/cardiovascular/syncope-guidelines/).

### C09. Correct the ECG measurement and complete the checklist
**Clinical | High severity | High confidence | `index.html:193–204, 340–343`**

The printed cut-offs are for **corrected QT (QTc)**, not raw QT. “Inappropriate sinus bradycardia (<40bpm)” can exclude inappropriate persistent bradycardia at a higher rate. The detailed list misses sustained atrial arrhythmia and paced rhythm; “ischaemia” in the banner is narrower than any reported ST or T abnormality. The VT example does not make ventricular ectopics explicit.

**Suggested fix:** Distinguish automated flags from competent manual review. Use QTc >450 ms or <350 ms for the manual TLoC screen, not diagnostic criteria for a congenital syndrome. Include all the above findings, retain any degree of heart block and the other existing abnormalities. Clarify that a type 1 Brugada pattern can appear in V1 or V2 alone, not necessarily across V1–V3. See [NICE CG109, 1.1.2.2–3](https://www.nice.org.uk/guidance/cg109/chapter/Recommendations#obtaining-patient-history-physical-examination-and-tests) and [NHS Genomics Education, Brugada type 1 pattern](https://www.genomicseducation.hee.nhs.uk/genotes/knowledge-hub/brugada-syndrome/).

### C10. Give patients outside the low-risk group a route to follow-up
**Clinical | High severity | High confidence | `index.html:222–250, 414–432`**

The pathway stops at urgent red flags or a confident benign diagnosis. A recovered patient with an unexplained blackout and normal ECG has no stated referral route. Nor does a patient with a suspected first seizure, despite the detailed comparison table.

**Suggested fix:** Refer for specialist cardiovascular assessment unless a firm uncomplicated faint, situational syncope or postural hypotension diagnosis is made, or the presentation strongly suggests epilepsy. For suspected first seizure, arrange urgent specialist assessment **within two weeks**. Preserve immediate care and urgent cardiac referral where indicated. See [NICE CG109, 1.2.2–1.2.3](https://www.nice.org.uk/guidance/cg109/chapter/Recommendations#further-assessment-and-referral) and [NICE NG217, 1.1.1](https://www.nice.org.uk/guidance/ng217/chapter/Diagnosis-and-assessment-of-epilepsy).

### C11. Make the driving instruction actionable
**Clinical | High severity | High confidence | `index.html:432`**

“A period off driving” for unexplained TLoC omits what to do now. NICE advises no driving while awaiting specialist assessment. For unexplained loss of consciousness without seizure markers, both GB licence groups must stop driving and notify DVLA. Durations differ by group, recurrence and subsequent diagnosis.

**Suggested fix:** Give and document immediate advice at first presentation. Link [NICE CG109, 1.5.2](https://www.nice.org.uk/guidance/cg109/chapter/Recommendations#driving) and the [DVLA unexplained loss of consciousness table](https://www.gov.uk/guidance/appendices-assessing-fitness-to-drive#unexplained-loss-of-consciousness-without-seizure-markers). For example, a single unexplained episode without seizure markers carries six months off for Group 1 and 12 months' revocation for Group 2 if still unexplained. Do not apply this to every faint. For Northern Ireland, direct licence holders to [DVA's medical guidance](https://www.nidirect.gov.uk/articles/car-and-motorcycle-medical-questionnaires).

### C12. Specify emergency help, recurrence advice and activity restrictions
**Clinical | Medium severity | High confidence | `index.html:419–432`**

“Return immediately” for an exertional blackout or one with chest pain does not tell the patient or witness to call 999. The list also leaves no advice for another otherwise uncomplicated episode or for someone awaiting investigation after exertional syncope.

**Suggested fix:** Distinguish 999 from routine review. Give examples including fainting during exercise or lying down, chest pain/palpitations, serious injury, failure to wake within a minute or incomplete recovery; do not suggest self-driving. If unresponsive and not breathing normally, act immediately, not after a minute. For recurrent uncomplicated faint or situational syncope advise GP review, particularly if different. Explain workplace risks, and after syncope during exercise avoid exercise until advised otherwise following assessment. See [NHS fainting, immediate action](https://www.nhs.uk/symptoms/fainting/), [RCUK in-hospital algorithm](https://www.resus.org.uk/sites/default/files/2025-10/Adult%20in%20hospital%20algorithm%202025.pdf), [NICE CG109, 1.5.3–1.5.4](https://www.nice.org.uk/guidance/cg109/chapter/Recommendations#health-and-safety-at-work) and [1.3.2.1–2](https://www.nice.org.uk/guidance/cg109/chapter/Recommendations#diagnostic-tests).

### C13. Add the background history that changes risk
**Clinical | Medium severity | High confidence | `index.html:138–165`**

The before/during/after checklist covers the event well but never prompts for previous episodes and frequency, personal cardiac history, family history of inherited disease, or current medicines. Some appear later as differential diagnoses rather than questions. Injury site and severity are also missing.

**Suggested fix:** Add a short background and injury checklist before the examination, including previous TLoC, heart disease, family cardiac history, medicines such as diuretics and injury sustained. Ask about eyes open/shut and time spent jerking. Keep the witness and paramedic prompts. See [NICE CG109, 1.1.1.2](https://www.nice.org.uk/guidance/cg109/chapter/Recommendations#gathering-information-about-the-event-and-initial-decision-making) and [1.1.2.1](https://www.nice.org.uk/guidance/cg109/chapter/Recommendations#obtaining-patient-history-physical-examination-and-tests).

### C14. Do not rely on a single three-minute standing BP
**Clinical | Medium severity | High confidence | `index.html:181, 279, 423`**

The ≥20 mmHg systolic or ≥10 mmHg diastolic falls are right. Three minutes satisfies NICE's “at least 1 minute”; it is not a wrong cut-off. But taking only that reading can miss an earlier symptomatic fall. There is no next step if the history fits and the reading is negative. A measured drop does not by itself prove why a patient blacked out.

**Suggested fix:** If safe and appropriate, measure after five minutes supine, then at about one and three minutes standing, noting symptoms and other possible causes. Review medicines. Refer for specialist cardiovascular assessment if suggestive symptoms persist without confirmatory measurements. See [NICE NG136, 1.1.5–7](https://www.nice.org.uk/guidance/ng136/chapter/Recommendations#postural-hypotension), [NICE CG109, 1.2.1](https://www.nice.org.uk/guidance/cg109/chapter/Recommendations#suspected-postural-hypotension) and the [NHS lying and standing BP measurement timeline, p. 1](https://remedy.bnssg.icb.nhs.uk/media/5787/final-version-lying-and-standing-bp-timeline_0-1.pdf). [NICE CKS, Assessment](https://cks.nice.org.uk/topics/blackouts-syncope/diagnosis/assessment/) also describes a symptomatic fall to systolic BP below 90 mmHg.

### C15. Distinguish time to wake from time to feel better
**Clinical | Medium severity | Moderate confidence | `index.html:153–163, 247–250`**

“Rapid and complete (1-2 mins)” does not say whether this means waking, orientation or resolution of residual symptoms. It could normalise prolonged unresponsiveness. The table calls tongue biting “common” in seizures and places tip bites under syncope, while the history calls tip bites non-specific. Bite location can help, but the presence of a bite matters for referral and absence does not exclude seizure.

**Suggested fix:** Separate duration of unconsciousness, confusion and residual fatigue. Describe prompt awakening, usually within seconds, rather than a one-to-two-minute recovery target. Record any bite and its site; do not rule out seizure by site alone. The ambiguity, not an assertion that all recovery must be complete in 30 seconds, is the reason for this finding. See [NHS fainting, usual waking time and emergency action](https://www.nhs.uk/symptoms/fainting/), [NICE CKS, duration and tongue biting](https://cks.nice.org.uk/topics/blackouts-syncope/diagnosis/assessment/), [NICE CG109, 1.2.2.1](https://www.nice.org.uk/guidance/cg109/chapter/Recommendations#suspected-epilepsy) and [RCEMLearning, syncope examination](https://www.rcemlearning.co.uk/reference/syncope/).

## Functional and accessibility findings

### B01. All eight disclosures are pointer-only
**Bug | High severity | High confidence | `index.html:30–39, 133–137, 173–177, 188–192, 222–228, 389–402, 445–467`**

All eight headers are click-only divs with a tab index of −1. In Chrome, Tab skipped every header. With the comparison closed, focus entered its invisible table region inside a zero-height panel. Enter and Space opened nothing. The accessibility tree still exposed the collapsed atropine text, without disclosure controls or state.

**Suggested fix:** Use native details/summary, or real buttons with synchronised `aria-expanded`, `aria-controls` and a hidden state that also removes closed content from focus and the accessibility tree. Check Tab, Shift+Tab, Enter and Space, including after another panel closes.

### B02. The height cap removes clinical content at larger text sizes
**Bug | High severity | High confidence | `index.html:30–39, 137–167, 192–205, 226–254`**

At 360 × 640 CSS pixels with the root font set to 200%, the open ECG panel had 3,280 px of content but only 2,000 px of visible height. Brugada, pre-excitation, Q waves and ventricular hypertrophy were below the clip. The comparison lost its final rows. At 150%, history alone needed 3,588 px. The fixed cap and hidden overflow prevent ordinary scrolling to the remainder. At 200% the page also widened to 517 px.

**Suggested fix:** Remove the open-state cap and allow intrinsic height; limit clipping to any actual transition. Allow headings and long words to wrap, reduce excessive narrow-screen padding and retest at 150% and 200%. Keep horizontal scrolling local to the comparison table.

### B03. Opening the next section can appear to do nothing
**Bug | Medium severity | Moderate confidence | `index.html:31–38, 453–465`**

At 360 × 640, open History, scroll until Focused Physical Examination is centred, then tap it. In a measured run, History collapsed above the tap and the newly open examination body ended 26 px **above** the viewport. At 320 × 568, moving from examination to ECG left the ECG body starting 272 px above the viewport. The effect varied with scroll position and browser scroll anchoring; the panel did actually open.

**Suggested fix:** Allow multiple sections to remain open, or retain the selected header's position when a previous section closes. After layout settles, ensure the selected header and start of its content are visible below the sticky header, without stealing keyboard focus.

### B04. White text on the lighter part of the red banner has insufficient contrast
**Bug | Medium severity | High confidence | `index.html:40–42, 71–74, 310–344`**

Using the computed gradient endpoints and position near the start of “TLoC during exertion”, the 16 px white list text was approximately 3.84:1 at 1,280 px width and 4.08:1 at 360 px. Both are below the [WCAG 2.2 minimum of 4.5:1 for ordinary text](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html). The slate-colour override does not affect this area.

**Suggested fix:** Darken the light end of the gradient or use a solid dark red. Remove reduced opacity from the explanatory text and check the lightest background behind every line.

### B05. The shortcut scrolls the heading behind the sticky header
**Bug | Low severity | High confidence | `index.html:79–92, 310–315, 469–476`**

At 1,280 × 800, activating Red Flags put the heading at y=26–62 px behind the opaque header at y=0–80 px. The first visible line was the instruction, not the heading. The shortcut itself is hidden on both narrow layouts tested.

**Suggested fix:** Give the target an appropriate `scroll-margin-top` or set root scroll padding using the actual header height. Prefer normal fragment navigation, with a compact narrow-screen shortcut if space permits.

### B06. Reloading offline loses the whole page
**Bug | Medium severity | High confidence | `index.html:7, 70, 444–479` and repository asset list**

With local HTML and CSS loaded over loopback, turning Chrome offline still allowed the hypoglycaemia panel to open. A normal reload failed with `ERR_INTERNET_DISCONNECTED`. No service worker was registered and none is shipped. This is a demonstrated limitation of the repository with ordinary static serving, not evidence about a production host's cache settings.

**Suggested fix:** If offline access is intended, cache a versioned copy of the page, stylesheet and local assets after first use. Show the clinical revision date and provide a reliable update path to avoid retaining superseded guidance. Test online first visit, offline reopen and update. Otherwise state that reopening requires a connection.

### B07. The offline home link is an invisible focus stop
**Bug | Low severity | High confidence | `index.html:83`**

Blocking the remote logo triggered the inline error handler, hiding the link's only child. The first Tab stop then had zero width and the accessibility tree reported a link with an empty name. The lost image is cosmetic; the invisible focus stop is the defect.

**Suggested fix:** Supply a local logo or visible “EM Evidence” text fallback and a stable accessible name on the anchor. If deliberately removing the entire control on failure, remove it from keyboard navigation too.

## Verification and remaining clinical checks

**Local checks (high confidence within this setup).** The four tracked files contained no test suite, package manifest, lock file or build/test runner, so there were no existing tests to execute. No dependencies were installed. Chrome 159 was driven locally through Playwright with public requests blocked. Tests used a local static response or loopback server, touch-enabled 320 × 568 and 360 × 640 viewports and a 1,280 × 800 desktop viewport. All eight panels opened by touch/click, without page errors in the baseline run. At default text size neither small layout overflowed the document horizontally; the 354 px table scrolled within its own region. Text stress tests changed only the in-memory root font size, not the repository. No live app or production endpoint was requested.

**Clinical cross-checks.** These are the remaining checks, not additional findings. Source agreement applies only to the stated proposition. Where a guideline leaves room for clinical judgement, the review does not turn an example into a mandatory rule.

| Lines | Checked against | Conclusion and confidence |
|---|---|---|
| 103–115, 128–165 | [NICE introduction](https://www.nice.org.uk/guidance/CG109/chapter/introduction), [CG109 event history and paramedic records](https://www.nice.org.uk/guidance/cg109/chapter/Recommendations#initial-assessment), [RCEMLearning definition and history](https://www.rcemlearning.co.uk/reference/syncope/) | **High:** TLoC recovery definition, cerebral hypoperfusion, witness contact, paramedic history, posture, prodrome, movement, focal weakness, vital signs, focused examination and 12-lead ECG are supported. Collapse is broader than TLoC. No exact prevalence claimed or verified. |
| 144–165, 239–250 | [NICE CKS clinical clues](https://cks.nice.org.uk/topics/blackouts-syncope/diagnosis/assessment/), [NICE seizure features](https://www.nice.org.uk/guidance/cg109/chapter/Recommendations#suspected-epilepsy), [NHS Scotland-hosted ESC guidance, table 10](https://www.rightdecisions.scot.nhs.uk/m/1489/2018-esc-syncope-guidelines.pdf), [ESC practical instructions, eyewitness clues](https://academic.oup.com/eurheartj/article/39/21/e43/4939242) | **Moderate:** “typically <1 minute” is a clue, not an exclusion rule. Triggers, upright posture, pallor, aura, jerking pattern and confusion support comparison, not a binary diagnosis. Brief jerks can accompany a faint. Stiffness or colour alone is insufficient. European tables were supplementary, not a UK referral standard. See C10 and C15. |
| 179–204, 340–343 | [NICE CG109 ECG criteria](https://www.nice.org.uk/guidance/cg109/chapter/Recommendations#obtaining-patient-history-physical-examination-and-tests), [NICE definitions](https://www.nice.org.uk/guidance/CG109/chapter/terms-used-in-this-guideline), [RCEMLearning Brugada](https://www.rcemlearning.co.uk/reference/brugada-syndrome/) | **High:** Full observations, cardiac and neurological examination, conduction defects including complete bundle branch and AV block, ventricular arrhythmia, pre-excitation, hypertrophy, abnormal T inversion and pathological Q waves are appropriate concerns. See C09 for the thresholds and omissions. |
| 262–284, 419–424 | [NICE CG109, 1.1.4.3–5](https://www.nice.org.uk/guidance/cg109/chapter/Recommendations#making-a-judgement-based-on-initial-assessment), [NHS Highland syncope features](https://www.rightdecisions.scot.nhs.uk/tam-treatments-and-medicines-nhs-highland/adult-therapeutic-guidelines/cardiovascular/syncope-guidelines/), [NHS Scotland vasovagal advice](https://www.rightdecisions.scot.nhs.uk/media/pvqpnkep/pil-vasovagal-syncope.pdf), [RCEMLearning causes](https://www.rcemlearning.co.uk/reference/syncope/) | **High:** The three Ps, consistent situational triggers, carotid pressure/head movement, volume depletion, medication and autonomic causes fit. Low-risk discharge is conditional on no alternative explanation or clinical/social concern. Give the patient records/ECG and inform the GP. See C10 and C14. |
| 292–301, 320–334 | [RCEMLearning syncope](https://www.rcemlearning.co.uk/reference/syncope/), [pulmonary embolism](https://www.rcemlearning.co.uk/reference/pulmonary-embolism/), [aortic dissection](https://www.rcemlearning.co.uk/reference/aortic-dissection/), [NICE exercise-related syncope](https://www.nice.org.uk/guidance/cg109/chapter/Recommendations#diagnostic-tests) | **Moderate:** Abrupt arrhythmic events, exertional aortic stenosis/HCM, PE and dissection are relevant. Tearing pain is an example, not essential; dissection with syncope can be painless. The source supports syncope as an atypical PE presentation, not a frequency for isolated syncope. See C08. |
| 359–372 | [NICE CG109 targeted tests](https://www.nice.org.uk/guidance/cg109/chapter/Recommendations#obtaining-patient-history-physical-examination-and-tests), [NG148, 1.1.1](https://www.nice.org.uk/guidance/NG148/chapter/recommendations), [CG95, 1.2.5.1](https://www.nice.org.uk/guidance/CG95/chapter/recommendations), [RCEMLearning PE risk assessment](https://www.rcemlearning.co.uk/reference/pulmonary-embolism/) | **High** for selective haemoglobin/FBC, renal function and electrolytes in the stated contexts, and avoiding routine ACS troponin screening. **Moderate** for “ONLY”: correct in the ACS-testing context, not a prohibition on separate indications such as risk assessment in diagnosed PE. See C07. |
| 371–372 | [NICE NG232 CT criteria](https://www.nice.org.uk/guidance/ng232/chapter/Recommendations#criteria-for-doing-a-ct-head-scan), [NG228, 1.1.7](https://www.nice.org.uk/guidance/NG228/chapter/recommendations), [CG109 structural disease](https://www.nice.org.uk/guidance/cg109/chapter/Recommendations#assessment-and-assignment-to-type-of-syncope) | **High:** Selective CT, not routine syncope imaging. Apply head-injury criteria rather than scanning every secondary injury; urgent non-contrast CT for suspected SAH after senior assessment. Echo is appropriate for suspected structural disease. |
| 389–402 | [RCUK 2025 ALS](https://www.resus.org.uk/professional-library/2025-resuscitation-guidelines/adult-advanced-life-support-guidelines), [NHS Borders adult doses](https://www.rightdecisions.scot.nhs.uk/nhs-borders-drugs-and-therapeutics/neurology/in-hospital-drug-treatment-of-convulsive-status-epilepticus-in-adults), [JBDS 16, pp. 8 and 20–21](https://abcd.care/sites/default/files/site_uploads/JBDS_Guidelines_Current/JBDS_16_Diabetes_at_the_Front_Door_Guideline_with_QR_code_May_2023.pdf), [RCEMLearning hypoglycaemia, recommendation 8](https://www.rcemlearning.co.uk/reference/hypoglycaemia/) | **High:** All displayed drug quantities, routes, maximum and the seizure time threshold are addressed in C02–C06. The three IV second-line choices and escalation for refractory seizures are supported. Gliclazide is a sulfonylurea; admission and monitoring after severe drug-related hypoglycaemia are defensible. **Moderate** for a universal admission rule: JBDS gives a clinical decision pathway. |
| 427–432 | [NICE CG109 safety advice](https://www.nice.org.uk/guidance/cg109/chapter/Recommendations#safety-advice-for-people-who-have-had-tloc), [Gloucestershire Hospitals counter-pressure advice](https://www.gloshospitals.nhs.uk/your-visit/patient-information-leaflets/reflex-neurally-mediated-syncope/) | **High:** Explanation, trigger avoidance and counter-pressure manoeuvres when warning allows are supported. See C11–C12 for the missing actions. |

## Areas not checked

- **Devices and accessibility:** No physical Android handset, Android WebView, TalkBack, other screen reader, Safari or Firefox testing. Root-font scaling is not a test of Android's system text scaling. No full WCAG conformance audit.
- **Production and offline infrastructure:** No deployed site, external logo, font or home-page requests, host-specific headers, caching/CDN configuration, installed app, or production services tested. No change was made to application code.
- **Clinical source limits:** Direct BNF and BNFc monographs and some NICE CKS subpages returned access restrictions. The CKS assessment page was readable. Adult doses were checked against the linked RCUK, NHS and JBDS sources, not independently verified against restricted formularies. No non-public TOXBASE, local trust protocol or individual patient prescribing review. No poisoning protocol or risk score was present to validate.
- **Scope:** No standalone paediatric pathway validation, independent diagnostic-accuracy meta-analysis, incidence estimates, or validation of teaching superlatives such as “most frequent and consequential”. This is a review of the displayed teaching, not clinical sign-off.
