# EM Evidence | The Collapsed Patient: fixes from the review

**26 December 2026 · Base commit `a845973` · Changes are uncommitted.**

Source: `docs/perplexity-review-astra.md` (15 clinical findings, 7 bugs, none rated critical). There is no `perplexity-security-*.md` file in this repository, so there were no security findings to work through.

- **Fixed:** B01, B02, B03, B04, B05, B07
- **Needs owner decision:** B06 and all 15 clinical findings, C01 to C15
- **Not real:** none

No clinical wording was changed. The visible text of the page is identical before and after (compared automatically, high confidence). The one new piece of text is "EM Evidence", shown only when the logo cannot load.

There are no database security rules in this repository, so nothing needs to be published separately.

## Functional findings

All fixes are in `index.html`. "Reproduced" means the fault was seen in Chrome on the original page before any edit.

| ID | Severity | Status | Confidence | What was wrong and what changed |
|---|---|---|---|---|
| B01 | High | Fixed | High | Reproduced: Tab reached none of the eight panel headings and focus entered a closed panel. The headings are now real buttons that announce whether they are open. Closed panels are fully hidden from the keyboard and from screen readers. |
| B02 | High | Fixed | High | Reproduced: at 360 × 640 and 200% text, up to 4,440 px of a panel was cut off and the page was 517 px wide. The height limit is gone, long words wrap, and card padding is capped on narrow screens. |
| B03 | Medium | Fixed | High | Reproduced at all three screen sizes: a tapped heading could jump off the screen. It now stays where it was tapped. Only one panel per group stays open, as before. |
| B04 | Medium | Fixed | High | Reproduced: the lowest possible contrast was 3.30:1. The light end of the red gradient is darker and the faded introductory text is now solid. The lowest is now 4.83:1, against a 4.5:1 minimum. |
| B05 | Low | Fixed | High | Reproduced: the Red Flags heading landed behind the header. Jump targets now stop below it. The shortcut is still hidden on narrow screens, because adding it there is a design choice. |
| B06 | Medium | Needs owner decision | High that it is real | The repository contains no offline support, so a reload without a connection fails. See the question below. |
| B07 | Low | Fixed | High | Reproduced: a failed logo left an empty, zero-width link. "EM Evidence" now appears in its place. |

**Side effect to know about:** panels now open and close instantly. The old sliding animation depended on the height limit that was cutting off content.

## Clinical findings for the owner

You asked for no changes to clinical content, so none of these were edited. In every case the wording the review describes is present in `index.html` (high confidence). "Guidance re-checked" says whether I read the source again for this work. None of this is clinical sign-off.

| ID | Severity | Decision needed | Guidance re-checked |
|---|---|---|---|
| C01 | High | Add a first step for arrest or incomplete recovery? | Yes. [RCUK ABCDE](https://www.resus.org.uk/library/abcde-approach) says to start CPR if unresponsive and not breathing normally. High confidence. |
| C02 | High | Label the page and doses as adult only? | Partly. [NICE CG109](https://www.nice.org.uk/guidance/cg109/chapter/Recommendations) covers over 16s. The paediatric doses quoted in the review were not re-checked. Moderate confidence. |
| C03 | High | Narrow the cardioversion criteria, and make sedation conditional? | Yes. The [RCUK March 2026 algorithm](https://www.resus.org.uk/sites/default/files/2026-03/Adult%20tachyarrhythmia%20algorithm%20V3%20March%202026.pdf) says "syncope with severe or ongoing hypotension", "severe heart failure with pulmonary oedema" and "consider sedation or anaesthesia if conscious". It also excludes sinus tachycardia. The page's broader headings do match the [RCUK ALS text](https://www.resus.org.uk/professional-library/2025-resuscitation-guidelines/adult-advanced-life-support-guidelines). High confidence on sedation, moderate on the criteria. |
| C04 | High | Add "no atropine after cardiac transplant" and the repeat interval? | Yes. [RCUK ALS](https://www.resus.org.uk/professional-library/2025-resuscitation-guidelines/adult-advanced-life-support-guidelines) states both: aminophylline instead, and repeat every 3 to 5 minutes to 3 mg. High confidence. |
| C05 | High | Change ">5 mins" to "5 minutes or more", and add the second benzodiazepine dose and valproate precautions? | Yes. [NICE NG217, 7.1](https://www.nice.org.uk/guidance/ng217/chapter/treating-status-epilepticus-repeated-or-cluster-seizures-and-prolonged-seizures) supports all three. High confidence. |
| C06 | High | Replace "75ml 20%" with a named protocol, rate and recheck? | Mostly. [JBDS 01](https://abcd.care/sites/default/files/site_uploads/JBDS_Guidelines_Current/JBDS_01_Hypo_Guideline_with_QR_code_January_2023.pdf) gives 100 ml of 20% or 200 ml of 10% over 15 minutes for adults with diabetes. I did not confirm the review's explanation of where 75 ml comes from. High confidence on the dose, moderate on the explanation. |
| C07 | High | Specify a venous or arterial glucose sample in peri-arrest? | Yes. [RCUK ABCDE](https://www.resus.org.uk/library/abcde-approach) says so. High confidence. |
| C08 | High | Separate the NICE criteria from the extra ED concerns, and correct the 24-hour wording? | Yes. [NICE CG109, 1.1.4.2](https://www.nice.org.uk/guidance/cg109/chapter/Recommendations) lists six criteria and asks for the referral to be reviewed and prioritised within 24 hours. For over 65s with no prodrome it says "consider". High confidence. |
| C09 | High | Say QTc rather than QT, drop the 40 bpm cut-off, and add sustained atrial arrhythmia, paced rhythm, ectopics and ST or T changes? | Yes. [NICE CG109, 1.1.2.2 and 1.1.2.3](https://www.nice.org.uk/guidance/cg109/chapter/Recommendations) supports these. High confidence. The Brugada lead detail was not re-checked. |
| C10 | High | Add referral routes for unexplained TLoC and suspected first seizure? | Yes. [NICE CG109, 1.2.2 and 1.2.3](https://www.nice.org.uk/guidance/cg109/chapter/Recommendations) gives specialist cardiovascular assessment, or an epilepsy specialist within 2 weeks. High confidence. |
| C11 | High | Tell unexplained TLoC patients to stop driving now and notify DVLA? | Yes. [DVLA Appendix D](https://www.gov.uk/guidance/appendices-assessing-fitness-to-drive) says must not drive and must notify. For a single episode that is 6 months for Group 1 and 12 months for Group 2. High confidence. |
| C12 | Medium | State when to call 999, and add recurrence and exercise advice? | Yes. [NHS fainting page](https://www.nhs.uk/symptoms/fainting/) and [NICE CG109, 1.3.2.2 and 1.5.4](https://www.nice.org.uk/guidance/cg109/chapter/Recommendations). High confidence. |
| C13 | Medium | Add previous episodes, cardiac and family history, medicines and injury to the history list? | Yes. [NICE CG109, 1.1.1.2 and 1.1.2.1](https://www.nice.org.uk/guidance/cg109/chapter/Recommendations). High confidence. |
| C14 | Medium | Add an earlier standing reading, and a next step when the test is negative? | Partly. [NICE NG136, 1.1.5 to 1.1.8](https://www.nice.org.uk/guidance/ng136/chapter/Recommendations) says at least 1 minute standing, so 3 minutes is not wrong. [CG109, 1.2.1.2](https://www.nice.org.uk/guidance/cg109/chapter/Recommendations) supports referral if the test is negative but symptoms fit. High confidence on referral, moderate on the extra reading. |
| C15 | Medium | Separate time to wake from time to feel better, and clarify tongue biting? | Partly. The [NHS](https://www.nhs.uk/symptoms/fainting/) says people usually wake within 30 seconds, and [NICE CG109, 1.2.2.1](https://www.nice.org.uk/guidance/cg109/chapter/Recommendations) treats any bitten tongue as a seizure feature. Moderate confidence. |

**Suggested order:** C04, C05, C06, C03 and C07 first, because they affect emergency treatment. Then C01, C02, C08 to C11, then the rest.

## Question on B06

Should this page work offline? If yes, it needs a rule for how quickly old copies are replaced, so nobody reads superseded guidance. If no, a short note that a connection is needed would be enough.

## Tests and build

**No automated test was added to the repository.** It has no test set-up, `package.json` or lock file, so there was no suite to extend or run.

Instead, a temporary script drove the installed Chrome 159 against the page with outside network access blocked. The script and its files have been deleted.

| Run | Result |
|---|---|
| Original page | 15 of 21 checks failed |
| Fixed page | 21 of 21 checks passed |

The checks covered:

- **B01:** Tab, Enter and Space on all eight panels, focus order, and what screen readers are given.
- **B02:** every panel at 100%, 150% and 200% text, at 320 × 568, 360 × 640 and 1,280 × 800.
- **B03:** every switch from one panel to another within a group, at the same three sizes.
- **B04, B05, B07:** contrast, the Red Flags shortcut and a failed logo.
- **Page errors:** none.

**Build: not run.** The only build step is the Tailwind command noted in `tailwind.config.js`. It would download an unpinned package that is not in any lock file. A rebuild is not needed for these fixes: the only utility classes added, `w-full` and `text-left`, are already in `tailwind.bundle.css`.

**Not tested:** Safari, Firefox, physical phones, real screen readers, or the live site. Text size was tested by changing the page's base font size, which is close to, but not the same as, a phone's text-size setting.

## Files changed

- `index.html`: the six fixes
- `docs/perplexity-fixes.md`: this report
