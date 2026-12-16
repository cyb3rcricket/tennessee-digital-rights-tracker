# Tracker Research Notes: Tennessee Public Chapter 647 (SB 1580 / HB 1470) — AI Mental-Health Professional Representation Ban

> Working evidence record under `docs/research-protocol.md` and `docs/methodology.md`. This file is supporting research, not a published Tracker entry. This note provides public-record research only, not legal or medical advice.

## Investigation Metadata

| Field | Working value |
|---|---|
| Working title | Tennessee Public Chapter 647 (SB 1580): Ban on Advertising or Representing AI Systems as Qualified Mental Health Professionals |
| Research status | First-pass primary-source research complete; awaiting human review |
| Date opened | 2026-12-15 |
| Last updated | 2026-12-15 |
| Researcher / agent | Antigravity (AI research pass for human review) |
| Related GitHub issue | [#82](https://github.com/cyb3rcricket/tennessee-digital-rights-tracker/issues/82) |
| Related Tracker entry, if updating | None (new candidate entry) |
| Jurisdiction | State of Tennessee |
| Agency / government body | Tennessee General Assembly; Office of the Tennessee Attorney General and Reporter (Consumer Protection Act enforcement); Tennessee Department of Mental Health and Substance Abuse Services (TDMHSAS, Title 33 context) |
| Candidate Tracker category | `government-ai-automation` (provisional; note: check `docs/taxonomy.md` during editorial review — also touches `health-data-privacy` / consumer AI regulation; secondary tags: `healthcare`, `legislature`, `consumer-protection`) |
| Candidate Tracker status | `Active` (provisional — enacted law took effect July 1, 2026; `Monitoring` is an alternative if emphasizing the absence of public enforcement actions or AG guidance to date) |
| Candidate confidence | `High` on statutory text and effective date; `Medium` overall (provisional — because codified T.C.A. `§ 33-1-101` QMHP text and full TCPA remedies/private-right-of-action scope were not directly opened in codified T.C.A., and no public AG enforcement action or guidance specific to PC 647 has been located) |

## Research Question

> What conduct does Tennessee Public Chapter 647 (SB 1580 / HB 1470, effective July 1, 2026) actually prohibit; who is regulated; how are "artificial intelligence" and "qualified mental health professional" defined; what penalties and enforcement mechanisms apply; what does the law NOT do; and has any Tennessee agency issued guidance or brought an enforcement action under it?

## Scope and Eligibility

| Question | Assessment |
|---|---|
| What is the Tennessee connection? | Direct. Enacted Tennessee statute (Public Chapter 647 of 2026, adding `T.C.A. § 33-1-205` and amending `T.C.A. § 47-18-104(b)`). |
| What is the digital-rights relevance? | High. Tennessee's sole substantive AI-chatbot law enacted during the 2026 legislative session (per TACIR's own June/September/December 2026 records), setting consumer-protection boundaries on how AI systems may be marketed in mental-health contexts while leaving broader AI chatbot safety, privacy, and clinical-use issues unregulated. |
| Why might this belong in the Tracker? | Clarifies an enacted Tennessee AI consumer-protection statute for everyday Tennesseans—especially distinguishing what the law actually bars (misrepresenting an AI system as a qualified mental health professional) from what it does NOT do (it does not ban AI chatbots, wellness apps, or regulate AI mental-health data privacy). |
| Why might it ultimately be out of scope? | It is in scope, though a reviewer should note that `docs/taxonomy.md`'s `government-ai-automation` description emphasizes *government* AI systems while `health-data-privacy` emphasizes health *data*; confirm best primary category during editorial review (similar to how `_entries/2026-07-27-tennessee-political-deepfake-law-blackburn-ad.md` handles private-actor AI statutes). |

## Original Lead

| Field | Record |
|---|---|
| URL | `https://wapp.capitol.tn.gov/apps/BillInfo/Default?BillNumber=SB1580&ga=114` |
| Title | `[Discovery] SB1580: Health Care - As enacted, prohibits a person from developing or deploying an artificial intelligence system that advertises or represents to the public that such system...` |
| Publisher / source | Tennessee Rights Scout (`general-assembly` adapter) via GitHub Issue #82 |
| Author, if known | Automated Scout (`app/github-actions`) |
| Publication date | Issue opened 2026-09-06 |
| Retrieval date | 2026-12-15 |
| Archived URL | N/A |
| Relevant claim | Prohibits developing or deploying an AI system that advertises or represents to the public that it is or is able to act as a qualified mental health professional. |
| Why the lead matters | Enacted 2026 Tennessee AI regulation affecting mental health representations and consumer protection. |
| Reliability notes | Scout text is a discovery lead only. Note also that the Scout's "Why it may matter" note inaccurately described it as "government AI and automated decision systems" — the statute regulates *any person* developing or deploying an AI system to the public, enforced via consumer protection law. |

## Provisional Hypothesis

> Public Chapter 647 (effective July 1, 2026) is a narrow advertising/representation prohibition enforceable under the Tennessee Consumer Protection Act of 1977 with a $5,000-per-violation civil penalty—not a ban on AI chatbots or mental-health wellness apps—and no public enforcement action or PC 647-specific agency guidance has yet been located.

## Claim Matrix

| ID | Atomic claim | Status | Best evidence | Source type | Notes |
|---|---|---|---|---|---|
| CLM-01 | SB 1580 (114th GA, substituted for HB 1470) was enacted unamended as Public Chapter No. 647, signed April 1, 2026, and took effect July 1, 2026. | **Verified** | Enacted Public Chapter 647 PDF (`SRC-01`); Bill Information page (`SRC-02`) | Primary statute / official legislative record | Passed Senate 32–0 on 2026-02-09; House substituted SB 1580 for HB 1470 and passed 94–0 (0 PNV) on Consent Calendar on 2026-03-16; signed by Gov. Bill Lee 2026-04-01; assigned PC 647 on 2026-04-06; effective 2026-07-01 (Sec. 3). |
| CLM-02 | PC 647 enacts `T.C.A. § 33-1-205` and amends `T.C.A. § 47-18-104(b)` (Tennessee Consumer Protection Act of 1977 unlawful acts). | **Verified** | Enacted Public Chapter 647 PDF (`SRC-01`, Sections 1–2) | Primary statute | Adds `Violating § 33-1-205;` as a new subdivision of `§ 47-18-104(b)`. |
| CLM-03 | Prohibited conduct is narrow: a person who develops or deploys an AI system shall not advertise or represent to the public that the system is or is able to act as a qualified mental health professional. | **Verified** | Enacted Public Chapter 647 PDF (`SRC-01`, Sec. 1 — T.C.A. § 33-1-205(a)) | Primary statute | Does not ban AI chatbots, wellness apps, or clinician-assistive AI tools; contains no explicit statutory exceptions or safe-harbor disclaimer language. |
| CLM-04 | `"Artificial intelligence"` is defined in `§ 33-1-205(c)` as models and systems capable of performing functions generally associated with human intelligence, including reasoning and learning. | **Verified** | Enacted Public Chapter 647 PDF (`SRC-01`, Sec. 1 — T.C.A. § 33-1-205(c)) | Primary statute | `"Qualified mental health professional"` is not defined inside PC 647 itself; under Tennessee's Title 33 (documented on TDMHSAS's official MPA webpage, `SRC-04`), QMHP comprises enumerated Tennessee-licensed mental health professions. |
| CLM-05 | Violations constitute an unfair or deceptive act or practice under the Tennessee Consumer Protection Act of 1977 (`Title 47, Ch. 18, Part 1`) and carry a civil penalty of **$5,000 per violation** (overriding standard TCPA civil penalty limits). | **Verified** | Enacted Public Chapter 647 PDF (`SRC-01`, Sec. 1 — T.C.A. § 33-1-205(b)); Fiscal Note HB 1470 (`SRC-03`) | Primary statute + official fiscal note | Fiscal Note (`SRC-03`) also notes that committing an unfair or deceptive act or practice under the TCPA is a **Class B misdemeanor offense** and that complaints are handled by the Attorney General. |
| CLM-06 | PC 647 was the only substantive AI-chatbot safety/representation bill enacted during Tennessee's 2026 legislative session. | **Verified** (attributed to TACIR) | TACIR June 2026 Research Plan (`SRC-05`, p. 2) and Dec. 17, 2026 Draft Report (`SRC-06`, pp. 2, 75) | Official state commission records | TACIR notes that of four 2026 AI-chatbot bills, only PC 647 passed as a substantive rule; two (SB 1493 / PC 1066 and SB 1700 / PC 1082) became TACIR studies, and one (SB 2171 / HB 1898) did not pass. |
| CLM-07 | No public Tennessee Attorney General enforcement action or agency guidance specifically implementing PC 647 (`§ 33-1-205`) was located as of December 15, 2026. | **Verified negative finding** (absence of located record is not proof of absence) | Searches of `tn.gov/attorneygeneral`, `tn.gov/behavioral-health`, `tn.gov/health` (`SRC-07`, `SRC-08`, `SRC-09`) | Official agency pages | AG Skrmetti took related multistate AI chatbot actions (Aug. 2025 letter, Oct. 2026 Character.AI bankruptcy notice), and the LPC/MFT Board adopted a *clinician* AI clinical-practice policy on Sept. 22, 2025 (predating PC 647), but neither cites `§ 33-1-205`. |

## Primary-Source Search

- [x] Government websites (`tn.gov/attorneygeneral`, `tn.gov/behavioral-health`, `tn.gov/health`, `tn.gov/tacir`)
- [x] Legislative records (`wapp.capitol.tn.gov`, `publications.tnsosfiles.com`, Fiscal Review Committee PDF)
- [ ] Court records and dockets (no Tennessee court action citing `§ 33-1-205` located)
- [x] Agency pages and official guidance (TDMHSAS MPA/QMHP page; Board of LPC/MFT Sept. 22, 2025 AI Clinical Practice Policy; AG PR25-43 and PR26-48)

### Search Terms and Synonyms

| Entity / concept | Terms, spellings, product names, or date ranges |
|---|---|
| Legislation | `SB1580`, `SB 1580`, `HB1470`, `HB 1470`, `Public Chapter 647`, `PC 647`, `33-1-205`, `47-18-104` |
| Definitions & enforcement | `qualified mental health professional`, `QMHP`, `33-1-101`, `Tennessee Consumer Protection Act`, `AI`, `artificial intelligence`, `mental health`, `therapy`, `chatbot` |

## Search Log

| Date | Location / site | Search terms or path | Result | Follow-up |
|---|---|---|---|---|
| 2026-12-15 | `wapp.capitol.tn.gov` | `BillInfo/Default?BillNumber=SB1580&ga=114` | HTTP 200. Confirmed PC 647, zero amendments, Senate 32–0 (2026-02-09), House Consent Calendar 94–0 (2026-03-16), signed 2026-04-01, effective 2026-07-01. | Downloaded `pc0647.pdf` and `HB1470.pdf` fiscal note. |
| 2026-12-15 | `publications.tnsosfiles.com` | `/acts/114/pub/pc0647.pdf` | HTTP 200. Read full enacted text (Sections 1–3). | Verified `$5,000 per violation` and exact prohibition wording. |
| 2026-12-15 | `tn.gov/behavioral-health` | `/crisis/providers/mpa-program.html` | HTTP 200 (with full Chrome UA). Listed all 11 licensed categories of Qualified Mental Health Professionals in Tennessee. | Used for official state QMHP scope while noting codified `§ 33-1-101` was not directly opened. |
| 2026-12-15 | `tn.gov/health` | `healthprofboards/lpc-mft/Policy%20on%20the%20Use%20of%20AI%20in%20Clinical%20Practice.pdf` | HTTP 200. Sept. 22, 2025 LPC/MFT Board policy governing *licensed clinicians'* use of AI tools (predates PC 647). | Useful context separating clinician AI rules from PC 647's developer/deployer advertising rule. |
| 2026-12-15 | `tn.gov/attorneygeneral` | `pr25-43.html` (Aug. 25, 2025), `pr26-48.html` (Oct. 23, 2026), site search for `33-1-205` / `Public Chapter 647` / `SB 1580` | Opened PR25-43 and PR26-48 (both HTTP 200). Neither cites PC 647 / `§ 33-1-205`. No PC 647-specific AG enforcement press release or guidance located. | Logged as negative finding. |
| 2026-12-15 | `tn.gov/tacir` | `2026June_Tab3ResearchPlan_AI_ChildSafety.pdf` & `2026Dec_Tab5_AIandChildSafety_DraftReport.pdf` | HTTP 200. Contextualizes PC 647 as the sole 2026 enacted AI-chatbot law and cites June 15, 2026 AG Office interview on TCPA penalty limits for large AI companies. | Captured attributed AG/TACIR analysis. |

## Source Register and Provenance

| Source ID | Title / issuer | Type | Document date | URL | Retrieved | Local filename | Hash (SHA-256) | Pages / sections | Supports |
|---|---|---|---|---|---|---|---|---|---|
| SRC-01 | Public Chapter No. 647 (SB 1580 / HB 1470), State of Tennessee / Secretary of State | Enacted statute (PDF) | Passed 2026-03-16; Approved 2026-04-01 | `https://publications.tnsosfiles.com/acts/114/pub/pc0647.pdf` | 2026-12-15 | Scratch: `green/pc0647.pdf` | `6c92d608d27da9e8bba485ac602eef6e1cb775561b3c7b973a5b5c33d3e1c493` | pp. 1–2, Sections 1–3 | CLM-01 through CLM-05 |
| SRC-02 | Bill Information: SB 1580 (114th General Assembly), Tennessee General Assembly | Official legislative portal (HTML) | Updated through 2026-04-06 | `https://wapp.capitol.tn.gov/apps/BillInfo/Default?BillNumber=SB1580&ga=114` | 2026-12-15 | Live fetch | N/A | History, sponsors, floor votes | CLM-01 |
| SRC-03 | Fiscal Note HB 1470 (SB 1580), Tennessee General Assembly Fiscal Review Committee | Official fiscal analysis (PDF) | 2026-01-11 | `https://capitol.tn.gov/Bills/114/Fiscal/HB1470.pdf` | 2026-12-15 | Scratch: `green/HB1470_fiscal.pdf` | `935c0d0e03f444baedb38467cae9cbf1eaa5952fd91fcb421b76f2c0a78718db` | p. 1 | CLM-05 (notes AG complaint handling and TCPA Class B misdemeanor classification) |
| SRC-04 | Mandatory Pre-Screening Agent (MPA) Program — Qualified Mental Health Professionals list, TDMHSAS | Official agency webpage (HTML) | Undated (live as of retrieval) | `https://www.tn.gov/behavioral-health/crisis/providers/mpa-program.html` | 2026-12-15 | Scratch: `green/qmhp_tn.dat` | N/A | "Qualified mental health professionals" list | CLM-04 (lists the 11 licensed categories of QMHPs in Tennessee) |
| SRC-05 | TACIR Research Plan: Public Chapter 1066, Acts of 2026 — AI and Child Safety | Official commission record (PDF) | Approved 2026-06-01 | `https://www.tn.gov/content/dam/tn/tacir/commission-meetings/2026june/2026June_Tab3ResearchPlan_AI_ChildSafety.pdf` | 2026-12-15 | Scratch: `green/tacir_june2026_childsafety.pdf` | `bfb8cabfe986430c14ea3d83df9f2110e5bae90231ffa66878cd79eb7f138720` | p. 2 | CLM-06 |
| SRC-06 | TACIR Draft Report: AI Chatbots, Risks to Child Safety, and Mitigating Harms | Official commission draft report (PDF) | 2026-12-17 (posted by 2026-12-15) | `https://www.tn.gov/content/dam/tn/tacir/commission-meetings/2026december/2026Dec_Tab5_AIandChildSafety_DraftReport.pdf` | 2026-12-15 | Scratch: `green/2026Dec_Tab5_AIandChildSafety_DraftReport.pdf` | `62ad4fc2da26aa243edb187566e1112247a521cc204431accbca6d437ae3548d` | pp. 2, 75 & fn. 341–343 | CLM-06; attributes AG Office comments on TCPA limits |
| SRC-07 | Policy on the Use of AI in Clinical Practice, TN Board of Licensed Professional Counselors, Licensed Marital and Family Therapists and Licensed Clinical Pastoral Therapists | Official licensing board policy (PDF) | Approved 2025-09-22 | `https://www.tn.gov/content/dam/tn/health/healthprofboards/lpc-mft/Policy%20on%20the%20Use%20of%20AI%20in%20Clinical%20Practice.pdf` | 2026-12-15 | Scratch: `green/lpc_mft_ai_policy.pdf` | `d9bf865f1dbfaceda4c9e6ea5c1a66f09a45953ff9e2131db1c04bb22769680f` | pp. 1–3 | Contextual licensing-board policy for *human clinicians* using AI (predates PC 647) |
| SRC-08 | Press Release PR26-48: Tennessee Attorney General Fights to Protect Children and Consumers in Character.AI Bankruptcy | Official AG press release (HTML) | 2026-10-23 | `https://www.tn.gov/attorneygeneral/news/2026/10/23/pr26-48.html` | 2026-12-15 | Scratch: `green/ag_pr26_48.html` | `25a9760cc6da038b9c1e13ee30288ead94b67fd452b8dfe54f92c7bf8c5c5cb5` | Full release | Related AG consumer-protection action on AI chatbots; does not cite PC 647 |
| SRC-09 | Press Release PR25-43: Attorney General Skrmetti Leads 44 States in Demanding Companies End Predatory AI Interactions with Kids | Official AG press release (HTML) | 2025-08-25 | `https://www.tn.gov/attorneygeneral/news/2025/8/25/pr25-43.html` | 2026-12-15 | Scratch: `green/ag_pr25_43.html` | `a7f376786cc5cd6e0c1ec4e928047e3c3137a7cced67e4688ebb2bc5609ede48` | Full release | Pre-PC 647 multistate AG AI-chatbot warning letter |

## Current Status Verification

- [x] **Approved** (signed April 1, 2026)
- [x] **Operational / In Force** (effective **July 1, 2026**, Section 3 of `SRC-01`)

| Field | Finding |
|---|---|
| Best current-status evidence | Enacted Public Chapter 647 (`SRC-01`, Sec. 3: effective July 1, 2026) |
| Evidence date | Signed 2026-04-01; effective 2026-07-01; reviewed 2026-12-15 |
| Most defensible present state | **Enacted law in force since July 1, 2026**, with no public enforcement actions or PC 647-specific agency guidance located as of December 15, 2026. |
| Remaining uncertainty | Whether any nonpublic AG investigations or consumer complaints exist under `§ 33-1-205`, and how courts or the AG will interpret `"represent to the public"` or `"per violation"` counting. |

## Legal and Policy Authority — Exact Scope vs. What It Does NOT Do

| Question | Finding and source |
|---|---|
| Who is regulated? | `"A person who develops or deploys an artificial intelligence system"` (`§ 33-1-205(a)`, `SRC-01`). |
| Exact prohibited conduct | Shall not `"advertise or represent to the public that such system is or is able to act as a qualified mental health professional"` (`§ 33-1-205(a)`, `SRC-01`). |
| Definitions | `"Artificial intelligence"` = `"models and systems capable of performing functions generally associated with human intelligence, including reasoning and learning"` (`§ 33-1-205(c)`). `"Qualified mental health professional"` is not defined in PC 647 itself; under Title 33 (`SRC-04`), TDMHSAS lists 11 licensed categories (psychiatrist; physician with expertise in psychiatry; psychologist with health service provider designation; licensed psychological examiner; licensed senior psychological examiner; LMSW with 2 years mental health experience; LCSW; licensed/certified marital and family therapist; licensed professional counselor; master's psychiatric nurse; licensed PA with master's degree and psychiatry expertise). |
| Exceptions or disclaimers | **None written into `§ 33-1-205`.** The statute contains no safe-harbor disclaimer language, no exemption for wellness/coaching apps, and no exemption for clinician-supervised tools—compliance hinges entirely on whether the developer or deployer advertises or represents to the public that the system is or is able to act as a qualified mental health professional. |
| Enforcement & penalties | Violation is an unfair or deceptive act or practice under the **Tennessee Consumer Protection Act of 1977** (`Title 47, Ch. 18, Part 1`, added to `§ 47-18-104(b)`), subject to TCPA penalties and remedies, plus an explicit override civil penalty of **$5,000 per violation** (`§ 33-1-205(b)`). Fiscal Note (`SRC-03`) notes AG complaint handling and that committing an unfair or deceptive act under the TCPA is a Class B misdemeanor. *(Note: Whether private individuals can sue under TCPA's private right of action — `T.C.A. § 47-18-109` — for a `§ 47-18-104(b)` violation was not independently verified by opening codified `§ 47-18-109` in this pass due to 403/CAPTCHA blocks on online code sites; do not assert private-right-of-action details without first opening `§ 47-18-109`.)* |
| **What PC 647 does NOT do** | (1) Does **not** ban AI chatbots, mental-health wellness apps, mood trackers, or conversational AI companions; (2) does **not** regulate an AI system's actual outputs, hallucinations, or crisis/suicide-prevention protocols (separate subjects of the PC 1066 / PC 1082 TACIR studies); (3) does **not** create data-privacy, HIPAA-like confidentiality, retention, or deletion rules for sensitive mental-health conversations shared with AI chatbots; (4) does **not** prohibit licensed human clinicians from using AI tools (which are separately addressed by licensing-board policies such as the LPC/MFT Board's Sept. 2025 policy, `SRC-07`). |

## Contradictory Evidence / Discrepancies

| Issue | Source A | Source B | Possible explanation | Resolution or current treatment |
|---|---|---|---|---|
| Private right of action claim in secondary web summaries | Web search summaries (citing secondary law-firm blogs) asserted PC 647 provides a private right of action. | Enacted Public Chapter 647 (`SRC-01`) incorporates `"the penalties and remedies provided in the Tennessee Consumer Protection Act of 1977"` without spelling out private-right-of-action eligibility; codified `T.C.A. § 47-18-109` was not directly opened. | Secondary summaries infer private-right-of-action availability from TCPA `§ 47-18-104(b)` incorporation (which in Tennessee also interacts with `§ 47-18-109(a)` and statutory carve-outs). | Mark private-right-of-action availability as **Unverified / Unknown** until codified `T.C.A. § 47-18-109` is directly opened. |
| Scout framing ("government AI") | Issue #82 Scout "Why it may matter" note called SB 1580 an intervention in "government AI and automated decision systems." | Enacted `SRC-01` regulates any `"person who develops or deploys an artificial intelligence system"` advertising/representing to the public, enforced via consumer protection law. | Automated Scout matched the Tracker's `government-ai-automation` keyword topic. | Follow enacted text (`SRC-01`). |

## Important Unknowns

1. **Exact codified cross-references (`T.C.A. § 33-1-101` and `§ 47-18-109`):** Online Tennessee Code mirrors returned HTTP 403 and LexisNexis presented a reCAPTCHA earlier in this session, so the exact statutory wording of `"qualified mental health professional"` in `§ 33-1-101` and TCPA private-right-of-action/remedy limits in `§ 47-18-109` were not directly opened (only TDMHSAS's official QMHP list `SRC-04` and Fiscal Note `SRC-03` were opened).
2. **Scope of `"represent to the public"`:** Whether in-app chatbot dialogue (e.g., a chatbot calling itself "your therapist" during a private user conversation) counts as representing `"to the public"` in addition to marketing materials/app-store listings.
3. **How `"per violation"` is calculated:** Whether `$5,000 per violation` is counted per ad campaign, per user exposed, per app download, or per day.
4. **Enforcement activity since July 1, 2026:** Whether the Attorney General's Division of Consumer Affairs has received complaints, issued warning letters, or opened nonpublic investigations under `§ 33-1-205`.

## Negative Findings

| Expected evidence | Search performed | Date | Careful finding | Follow-up |
|---|---|---|---|---|
| AG enforcement actions or guidance citing `§ 33-1-205` / PC 647 | Searched `tn.gov/attorneygeneral`, `tn.gov/behavioral-health`, `tn.gov/health` for `"33-1-205"`, `"Public Chapter 647"`, `"SB 1580"`, `"HB 1470"` | 2026-12-15 | No public enforcement action, press release, or agency guidance specifically citing `§ 33-1-205` or Public Chapter 647 was located. | Monitor AG consumer-protection newsroom and check TCPA complaint records. |
| Statutory safe-harbor disclaimers or exceptions | Full-text review of `pc0647.pdf` (`SRC-01`) | 2026-12-15 | No statutory exceptions or safe-harbor disclaimer provisions appear in Public Chapter 647. | None needed — verified directly from statute. |

## Digital-Rights Significance

| Implication | Evidence or reasoning | Classification | Source IDs / uncertainty |
|---|---|---|---|
| Consumer protection against deceptive AI clinical claims | Bars AI developers and deployers from misleading the public into believing an AI tool is or can act as a licensed qualified mental health professional, backed by TCPA remedies and a $5,000/violation civil penalty. | **Demonstrated legal effect** | `SRC-01`, `SRC-03` |
| Major privacy & safety gaps remain unaddressed | Because PC 647 is strictly an advertising/representation rule, users sharing sensitive mental-health disclosures with AI chatbots receive no new health-data privacy, confidentiality, retention, or crisis-handling protections under this statute. | **Supported implication** | `SRC-01`, `SRC-06` (p. 75) |
| Deterrence limits for large AI companies | In TACIR's Dec. 2026 Draft Report (`SRC-06`, p. 75 & fn. 341–342), an interview with Tennessee's Attorney General's Office is cited noting concerns that maximum penalties under current consumer protection law may not adequately deter the world's largest AI companies. | **Attributed official analysis** | `SRC-06` (p. 75) |

## Affected Groups

| Group | Evidence-supported basis | Limits or uncertainty |
|---|---|---|
| Tennesseans seeking mental-health support or using AI wellness/companion tools | Protected against public marketing or representations that an AI system is or can act as a QMHP; still face unaddressed privacy and clinical-safety risks when sharing mental-health information with chatbots that avoid making QMHP claims. | No legal or medical advice; practical effect depends on AG enforcement and industry compliance. |
| AI developers, chatbot operators, and health-tech deployers | Prohibited from advertising or representing AI systems to the Tennessee public as QMHPs; face TCPA liability and $5,000/violation civil penalties. | Boundary of `"represent to the public"` in conversational outputs is untested. |

## Confidence and Publication Readiness

### Provisional Assessment
- Candidate confidence: [ ] High  [x] Medium  [ ] Low (High on statute itself; Medium until codified `§ 33-1-101` / `§ 47-18-109` are checked and primary category fit is confirmed)
- Proposed Tracker status: `Active` (in force since July 1, 2026)
- Research Outcome: [x] Ready for Tracker drafting after human review (especially confirming primary category and checking codified `§ 47-18-109` before mentioning any private right of action).

## Summary Separation: Confirmed, Disputed or Attributed, and Unknown

### Confirmed (Primary Records)
- **Public Chapter 647** (SB 1580 substituted for HB 1470) passed the Senate 32–0 on February 9, 2026 and the House 94–0 on Consent Calendar on March 16, 2026, was signed April 1, 2026, and took effect **July 1, 2026** (`SRC-01`, `SRC-02`).
- Enacts `T.C.A. § 33-1-205` and amends `T.C.A. § 47-18-104(b)` (`SRC-01`).
- Prohibits any person who develops or deploys an AI system from advertising or representing to the public that the system is or is able to act as a qualified mental health professional (`§ 33-1-205(a)`), defines `"artificial intelligence"` (`§ 33-1-205(c)`), contains no statutory exceptions or safe-harbor disclaimers, makes violations an unfair or deceptive act or practice under the Tennessee Consumer Protection Act of 1977 (`Title 47, Ch. 18, Part 1`), and establishes a civil penalty of **$5,000 per violation** (`§ 33-1-205(b)`) (`SRC-01`).
- Does **not** ban AI chatbots or wellness apps, regulate clinical/crisis outputs, or add mental-health data-privacy protections (`SRC-01`).

### Disputed or Attributed
- **Fiscal Note (`SRC-03`):** States committing an unfair or deceptive act under the TCPA is a Class B misdemeanor and complaints are handled by the Attorney General.
- **TACIR records (`SRC-05`, `SRC-06`):** Identify PC 647 as the sole substantive AI-chatbot law passed in Tennessee's 2026 session and cite a June 15, 2026 AG Office interview raising concerns about whether existing consumer-protection penalty maximums adequately deter the largest AI companies.
- **Separate licensing policy (`SRC-07`):** The Tennessee Board of LPC/MFT approved an AI clinical-practice policy on Sept. 22, 2025 governing *licensed clinicians* (not PC 647).
- **Unverified secondary claim:** Secondary blogs claim PC 647 creates a private right of action via TCPA, which cannot be confirmed without opening codified `T.C.A. § 47-18-109`.

### Unknown
- Exact codified text of `T.C.A. § 33-1-101` (QMHP definition) and `§ 47-18-109` (TCPA private right of action/remedies) (online mirrors blocked by 403/reCAPTCHA).
- Whether any nonpublic AG investigations, complaints, or warning letters exist under `§ 33-1-205` since July 1, 2026.
- How courts or the AG will interpret `"represent to the public"` (e.g., marketing vs. private chatbot replies) and `"per violation"` counting.

## Claim Table

| Load-bearing claim | Source URL | Page/section | Short exact quote |
|---|---|---|---|
| SB 1580 (substituted for HB 1470) was enacted as Public Chapter No. 647, passed March 16, 2026, approved April 1, 2026, and took effect July 1, 2026. | `https://publications.tnsosfiles.com/acts/114/pub/pc0647.pdf` | p. 1 (header & Sec. 3), p. 2 (signatures) | `"PUBLIC CHAPTER NO. 647"`, `"SENATE BILL NO.1580"`, `"Substituted for: House Bill No. 1470"`, `"This act takes effect July 1, 2026, the public welfare requiring it."`, `"PASSED: March 16, 2026"` |
| PC 647 prohibits any person who develops or deploys an AI system from advertising or representing to the public that the system is or can act as a qualified mental health professional. | `https://publications.tnsosfiles.com/acts/114/pub/pc0647.pdf` | p. 1, Section 1 (T.C.A. § 33-1-205(a)) | `"A person who develops or deploys an artificial intelligence system shall not advertise or represent to the public that such system is or is able to act as a qualified mental health professional."` |
| A violation is an unfair or deceptive act or practice under the Tennessee Consumer Protection Act of 1977 (`§ 47-18-104(b)`) and carries a civil penalty of $5,000 per violation. | `https://publications.tnsosfiles.com/acts/114/pub/pc0647.pdf` | p. 1, Sections 1–2 (T.C.A. § 33-1-205(b), § 47-18-104(b)) | `"A violation of subsection (a) constitutes a violation of the Tennessee Consumer Protection Act of 1977, compiled in title 47, chapter 18, part 1."` / `"Notwithstanding the civil penalty limits provided by the Tennessee Consumer Protection Act of 1977, a violation of subsection (a) is subject to a civil penalty of five thousand dollars ($5,000) per violation."` |
| PC 647 defines `"artificial intelligence"` as models and systems capable of performing functions generally associated with human intelligence, including reasoning and learning. | `https://publications.tnsosfiles.com/acts/114/pub/pc0647.pdf` | p. 1, Section 1 (T.C.A. § 33-1-205(c)) | `"As used in this section, \"artificial intelligence\" means models and systems capable of performing functions generally associated with human intelligence, including reasoning and learning."` |
| Senate passed SB 1580 by 32–0 on Feb. 9, 2026; House substituted SB 1580 for HB 1470 and passed 94–0 on Consent Calendar on March 16, 2026. | `https://wapp.capitol.tn.gov/apps/BillInfo/Default?BillNumber=SB1580&ga=114` | Votes / Bill History | `"Passed H., Ayes 94, Nays 0, PNV 0"` / `"Passed Senate, Ayes 32, Nays 0"` |
| Fiscal Review noted AG complaint handling and that committing an unfair or deceptive act under the TCPA is a Class B misdemeanor offense. | `https://capitol.tn.gov/Bills/114/Fiscal/HB1470.pdf` | p. 1 (Assumptions) | `"Committing an unfair or deceptive act or practice under the Consumer Protection Act of 1977 is a Class B misdemeanor offense."` |
| TDMHSAS lists 11 licensed categories of Qualified Mental Health Professionals in Tennessee (all requiring Tennessee licensure). | `https://www.tn.gov/behavioral-health/crisis/providers/mpa-program.html` | "Qualified mental health professionals" list | `"All Qualified Mental Health Professionals must be licensed at time of registration."` |
| TACIR documented that PC 647 was the sole substantive AI-chatbot bill enacted during Tennessee's 2026 legislative session. | `https://www.tn.gov/content/dam/tn/tacir/commission-meetings/2026june/2026June_Tab3ResearchPlan_AI_ChildSafety.pdf` | p. 2 (Background) | `"The sole bill which passed this session was Public Chapter 647, Acts of 2026, which prohibits an AI chatbot from presenting itself to the public as being able to serve as a qualified mental health professional."` |
| Separately from PC 647, Tennessee's Board of LPC/MFT adopted a clinical-practice AI policy on Sept. 22, 2025 governing licensed human practitioners. | `https://www.tn.gov/content/dam/tn/health/healthprofboards/lpc-mft/Policy%20on%20the%20Use%20of%20AI%20in%20Clinical%20Practice.pdf` | pp. 1, 3 | `"AI tools may augment or assist clinical practice but do not replace the professional judgment and accountability of the licensee."` / `"Approved by the Board... the 22nd day of September, 2025."` |
