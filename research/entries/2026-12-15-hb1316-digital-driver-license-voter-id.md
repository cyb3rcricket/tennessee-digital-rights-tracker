# Tracker Research Notes: Tennessee Public Chapter 297 (HB 1316 / SB 1297) — Digital Driver License System and Voter ID Prohibition

> Working evidence record under `docs/research-protocol.md` and `docs/methodology.md`. This file is supporting research, not a published Tracker entry.

## Investigation Metadata

| Field | Working value |
|---|---|
| Working title | Tennessee Public Chapter 297 (HB 1316): Digital Driver License Privacy Rules and Voter ID Ban |
| Research status | First-pass primary-source research complete; draft entry prepared with `Monitoring` status (awaiting human review) |
| Date opened | 2026-12-15 |
| Last updated | 2026-12-17 |
| Researcher / agent | Antigravity (AI research pass for human review) |
| Related GitHub issue | [#71](https://github.com/cyb3rcricket/tennessee-digital-rights-tracker/issues/71) |
| Related Tracker entry, if updating | None (new candidate entry) |
| Jurisdiction | State of Tennessee |
| Agency / government body | Tennessee General Assembly; Tennessee Department of Safety and Homeland Security (TDOSHS); Tennessee Secretary of State (Division of Elections) |
| Candidate Tracker category | `online-identity-age-verification` (provisional; secondary relevance to `election-systems-data` and `government-surveillance`) |
| Candidate Tracker status | `Monitoring` (selected in draft entry; valid literal schema value in `schemas/entry.schema.json`; earlier pre-drafting pending note superseded, though `Active` remains an editorial alternative for Tommi) |
| Candidate confidence | `Medium` (provisional — statutory text and current non-deployment are verified from primary records (`High` on law), but internal development status, vendor/procurement details, and post-2025 codification/enforcement details remain unresolved) |

## Research Question

> What did Tennessee's 114th General Assembly enact in HB 1316 / SB 1297 (Public Chapter 297 of 2025) regarding digital driver licenses, biometric identifiers, geolocation data, data retention, optional use, and voter identification; what is in force as of December 15, 2026; and has the Tennessee Department of Safety and Homeland Security actually deployed a live digital driver license system?

## Scope and Eligibility

| Question | Assessment |
|---|---|
| What is the Tennessee connection? | Direct. Enacted Tennessee statute (Public Chapter No. 297, 114th General Assembly) amending T.C.A. § 2-7-112 and Title 55, Chapter 50, and governing a statewide digital driver license system authorized for the Tennessee Department of Safety and Homeland Security (TDOSHS). |
| What is the digital-rights relevance? | High. Directly governs state-issued digital identity credentials, biometric identifier collection by contractors, geolocation/IP-address tracking bans, a three-calendar-day retention ceiling, law-enforcement and subpoena disclosure carve-outs, anti-coercion protections for physical IDs, and the exclusion of digital IDs from voter identification. |
| Why might this belong in the Tracker? | Fits the Tracker's focus on online/digital identity systems, personal-data privacy, government surveillance/tracking, and election-related ID verification. Distinguishing what the law authorizes/restricts from whether a system is actually live is directly useful to Tennessee residents. |
| Why might it ultimately be out of scope? | It is clearly in scope. The main scoping caution is that a Tennessee digital driver license is not yet live, so an entry must clearly separate enacted statutory guardrails from operational deployment and avoid implying residents can currently enroll. |

## Original Lead

| Field | Record |
|---|---|
| URL | `https://wapp.capitol.tn.gov/apps/BillInfo/Default?BillNumber=HB1316&ga=114` |
| Title | `[Discovery] HB1316: Driver Licenses - As enacted, prohibits the use of digital driver licenses and digital photo identification licenses for voter identification purposes; regulates the use...` |
| Publisher / source | Tennessee Rights Scout (`general-assembly` adapter) via GitHub Issue #71 |
| Author, if known | Automated Scout (`app/github-actions`) |
| Publication date | Issue opened 2026-09-05 |
| Retrieval date | 2026-12-15 |
| Archived URL | N/A (live GitHub issue #71 and official `capitol.tn.gov` bill page) |
| Relevant claim | HB 1316 was enacted to prohibit digital driver licenses and digital photo IDs for voter ID, regulate use/retention/disclosure of participant data including biometric identifiers, and prohibit geolocation data collection for the digital driver license system. |
| Why the lead matters | Points to enacted Tennessee legislation governing digital identity privacy, biometrics, geolocation, and voting ID rules. |
| Reliability notes | Scout text and Gemini scoring are discovery leads only, not evidence. Additionally, the General Assembly bill-page main summary reflects the *introduced* bill; although the bottom of the page appends Amendment #1's biometric and photograph-data revisions, that amendment summary omits the `may`-vs-`must` acceptance change in Section 6 (see Contradictory Evidence). |

## Provisional Hypothesis

> Tennessee enacted HB 1316 as Public Chapter 297 (effective April 24, 2025) to update its 2015 digital driver license statute (T.C.A. § 55-50-306) with voter-ID exclusions and privacy guardrails, while TDOSHS has not yet launched a live mobile/digital driver license for Tennessee residents.

## Claim Matrix

| ID | Atomic claim | Status | Best evidence | Source type | Notes |
|---|---|---|---|---|---|
| CLM-01 | HB 1316 (114th GA, companion SB 1297) was enacted as Public Chapter No. 297 and took effect April 24, 2025. | **Verified** | Enacted Public Chapter 297 PDF (`SRC-01`) and General Assembly bill page (`SRC-02`) | Primary statute / official legislative record | Passed House 83–7 (4 PNV) on 2025-04-07; Senate substituted HB 1316 for SB 1297 and passed 27–1 (3 PNV) on 2025-04-10; signed by Gov. Bill Lee 2025-04-24; effective immediately (Sec. 10); assigned PC 297 on 2025-04-28. |
| CLM-02 | PC 297 amends T.C.A. § 2-7-112(c)(1), § 2-7-112(c)(3), § 55-50-306, § 55-50-304, and § 55-50-102(22)(D). | **Verified** | Enacted Public Chapter 297 PDF (`SRC-01`, Sections 1–9) | Primary statute | Sections 4 (§ 55-50-304 licensing exemption for a person 18+ operating a non-commercial vehicle while accompanied by a Department of Safety employee during an actual demonstration of ordinary and reasonable control under § 55-50-322(a)(1)(A)) and 9 (§ 55-50-102(22)(D) Class D autocycles) are non-digital provisions in the same act. |
| CLM-03 | PC 297 prohibits using a digital driver license or digital photo ID license for voter identification. | **Verified** | Enacted Public Chapter 297 PDF (`SRC-01`, Sections 1, 2, 6, 8 — T.C.A. § 2-7-112(c)(1), (3) and § 55-50-306(e), (k)) | Primary statute | Inserts "physical" into § 2-7-112(c)(1) and (3), bars presenting or accepting a digital license for voting in § 55-50-306(e), and includes photo ID licenses under § 55-50-336 via § 55-50-306(k). |
| CLM-04 | Data obtained from using a digital driver license cannot be retained longer than necessary to confirm accuracy and never longer than 3 calendar days, with limited government/subpoena disclosure exceptions. | **Verified** | Enacted Public Chapter 297 PDF (`SRC-01`, Section 7 — T.C.A. § 55-50-306(f)(1)–(2)) | Primary statute | May not be sold or provided except to a law enforcement agency in the course of duties, a governmental entity entitled under state law, or pursuant to a court subpoena. |
| CLM-05 | Both TDOSHS and contracting entities are prohibited from capturing or retaining geolocation data (including IP addresses) for the digital driver license system. | **Verified** | Enacted Public Chapter 297 PDF (`SRC-01`, Section 8 — T.C.A. § 55-50-306(g)(1)(B), (g)(3)) | Primary statute | "Geolocation data" explicitly includes IP addresses or other location information for the device/network used to access the system. |
| CLM-06 | Contractor biometric capture is barred except for capturing a photograph solely to compare against the driver license photo on file to confirm identity. | **Verified** (with scope caveat) | Enacted Public Chapter 297 PDF (`SRC-01`, Section 8 — T.C.A. § 55-50-306(g)(1)(A), (g)(2)); HA0118 (`SRC-03`) | Primary statute | Caveat: Enacted `(g)(2)` names only *"An entity contracting with the department"*, not the department itself. HA0118 deleted the introduced bill's separate-consent clause and 3-day biometric destruction clause. |
| CLM-07 | Digital driver license use is optional, free of participation fees, and no public or private entity may require it or offer preferential service for it. | **Verified** | Enacted Public Chapter 297 PDF (`SRC-01`, Sections 5, 6, 8 — T.C.A. § 55-50-306(d), (e), (i)(1)–(2)) | Primary statute | Also, HA0118 changed § 55-50-306(e) from mandatory acceptance (`shall`/`must be accepted`) to permissive acceptance (`may be accepted`). |
| CLM-08 | PC 297 establishes specific statutory penalties or enforcement mechanisms for violations of § 55-50-306. | **Contradicted / Unsupported** | Enacted Public Chapter 297 PDF (`SRC-01`); PC 509 of 2015 (`SRC-06`) | Primary statute | Neither PC 297 nor original PC 509 contains a specific criminal penalty, civil fine, audit mandate, or private right of action within § 55-50-306. Whether general Title 55, Ch. 50 penalties or contract remedies apply is unresolved. |
| CLM-09 | PC 297 remains in force without subsequent 2026 repeal or amendment. | **Partially verified** | Enacted Public Chapter 297 PDF (`SRC-01`); web search for 2026 amendments | Primary statute + search limitation | PC 297 took effect 2025-04-24. No 2026 amending bill was found in web searches, but codified T.C.A. verification did not succeed: Justia and FindLaw returned HTTP 403, and LexisNexis Tennessee Code Unannotated Free Public Access (`advance.lexis.com`) presented a Google reCAPTCHA (`RobotValidation`) upon opening § 55-50-306. |
| CLM-10 | A Tennessee digital / mobile driver license is currently live and available to residents. | **Contradicted** | TDOSHS Driver License Information page (`SRC-07`, accessed 2026-12-15) | Official agency page | TDOSHS explicitly states: *"A digital ID on your phone, a secure electronic representation of your physical driver's license is currently not available in Tennessee."* |
| CLM-11 | TDOSHS has been building a digital driver license system using allocated federal American Rescue Plan Act (ARPA) funds. | **Partially verified** (official legislative fiscal statement as of Feb–Mar 2025; current 2026 status unresolved) | Fiscal Note SB1297 (`SRC-05`, 2025-02-15) and Fiscal Memo FM0285 (`SRC-04`, 2025-03-03) | Official legislative fiscal record | Fiscal notes state TDOSHS *"is currently in the process of building such a system as part of an ongoing Department initiative"* funded via approved/allocated ARPA 2021 funds. Current 2026 project status, expenditure, and vendor are not publicly verified. |

## Primary-Source Search

- [x] Government websites (`tn.gov`, `sos.tn.gov`, `mytn.gov`)
- [x] Legislative records (`wapp.capitol.tn.gov`, `capitol.tn.gov` PDFs, `publications.tnsosfiles.com` Public Chapters)
- [ ] Court records and dockets (not triggered — no litigation lead identified)
- [x] Agency pages and official guidance (TDOSHS `dlinfo.html`, `driver-services.html`, `photoids.html`, FY23–24 & FY24–25 Annual Reports; SOS `voter-id-requirements`)
- [ ] Meeting agendas, minutes, and packets (not yet searched — recommended follow-up for Fiscal Review Committee / procurement)
- [x] Procurement records and contracts (web search across `tn.gov/generalservices` and `tn.gov/finance`; no mDL RFP/contract located)
- [x] Budgets and financial records (General Assembly Fiscal Note SB1297 and Fiscal Memo FM0285)
- [ ] Ordinances, resolutions, regulations, and policies (no TDOSHS administrative rules or written mDL policy located)
- [ ] Public datasets or records repositories

### Search Terms and Synonyms

| Entity / concept | Terms, spellings, product names, or date ranges |
|---|---|
| Legislation | `HB1316`, `HB 1316`, `SB1297`, `SB 1297`, `Public Chapter 297`, `PC 297`, `HA0118`, `55-50-306`, `2-7-112`, `Public Chapter 509`, 114th General Assembly, 2025, 2026 |
| Digital ID / mDL | `digital driver license`, `mobile driver license`, `mobile driver's license`, `mDL`, `electronic driver license system`, `digital ID`, `digital photo identification` |
| Agencies & platforms | `Department of Safety`, `TDOSHS`, `DOS`, `MyTN`, `Apple Wallet`, `Google Wallet`, `Samsung Wallet`, `IDEMIA`, `American Rescue Plan`, `ARPA` |

## Search Log

| Date | Location / site | Search terms or path | Result | Follow-up |
|---|---|---|---|---|
| 2026-12-15 | `wapp.capitol.tn.gov` | `BillInfo/Default?BillNumber=HB1316&ga=114` | HTTP 200. Confirmed bill history, sponsors, floor votes, PC 297 link, HA0118, SA0055, FM0285, SB1297 fiscal note. | Downloaded and read all primary PDFs. |
| 2026-12-15 | `publications.tnsosfiles.com` | `/acts/114/pub/pc0297.pdf` and `/acts/109/pub/pc0509.pdf` | HTTP 200 on both. Read full enacted text of PC 297 (2025) and original PC 509 (2015). | Cross-checked PC 297 against HA0118 and introduced HB 1316. |
| 2026-12-15 | `tn.gov/safety` | `driver-services/helpful-information/dlinfo.html`, `driver-services.html`, `photoids.html` | HTTP 200. `dlinfo.html` explicitly states mDLs are "currently not available in Tennessee." | Checked TDOSHS annual reports for internal status. |
| 2026-12-15 | `tn.gov/content/dam/tn/safety/documents/annual-reports/` | `FY23-24.pdf`, `FY24-25.pdf`, `FY25-26.pdf` | FY23-24 and FY24-25 HTTP 200; FY25-26 HTTP 403. FY23-24 notes internal Apple/Google mDL discussions and STS multi-partner effort; FY24-25 has no mDL mention. | Note absence of FY24-25 update as an evidence gap. |
| 2026-12-15 | `sos.tn.gov` | `/elections/voter-id-requirements` | HTTP 200. Lists acceptable physical photo IDs; does not yet mention digital licenses. | Checked alongside TDOSHS `photoids.html`. |
| 2026-12-15 | `tn.gov/mytn.html` | Direct fetch | HTTP 200. Hosts ABC Permit Digital Wallet, DMV wait times, ID-proofing; no digital driver license. | Distinguishes MyTN from mDL deployment. |
| 2026-12-15 | `law.justia.com`, `codes.findlaw.com`, `tsa.gov`, `localmemphis.com` | Direct fetch of TCA § 55-50-306, § 2-7-112, § 55-50-601, § 55-50-604, TSA participating states, Local Memphis lead | All returned HTTP 403 to curl. | Logged as inaccessible; not cited as opened evidence. |
| 2026-12-15 | `advance.lexis.com` (via `wapp.capitol.tn.gov/apps/BillInfo/Legislation` → `lexisnexis.com/hottopics/tncode`) | Browser navigation to Title 55 → Ch. 50 → Part 3 → `55-50-306. Digital driver license system.` | Redirected to `advance.lexis.com/RobotValidation` (Google reCAPTCHA) upon opening § 55-50-306; stopped immediately without bypassing. | Codified 2026 T.C.A. (§ 55-50-306, § 2-7-112(c)) and Title 55, Ch. 50, Part 6 general penalty sections remain unverified directly in codified form. |
| 2026-12-15 | `archive.org` (Wayback Availability API) | Lookup for `pc0297.pdf`, `dlinfo.html`, `voter-id-requirements` | Found 2026 archived snapshots for all three URLs. | Recorded Wayback URLs in Source Register. |
| 2026-12-15 | Web search (`tn.gov`, `capitol.tn.gov`, general) | `"55-50-306" "2026"`, `"mobile driver" OR "digital driver" RFP OR contract OR vendor OR ARPA` | No 2026 amending bill or public mDL contract/RFP located. | Recommend direct CPO / Fiscal Review contract search or public records request. |

## Source Register and Provenance

| Source ID | Title / issuer | Type | Document date | URL | Retrieved | Archive URL | Local filename | Hash (SHA-256) | Pages / sections | Supports |
|---|---|---|---|---|---|---|---|---|---|---|
| SRC-01 | Public Chapter No. 297 (House Bill No. 1316 / Senate Bill No. 1297), State of Tennessee / Secretary of State | Enacted statute (PDF) | Passed 2025-04-10; Approved 2025-04-24 | `https://publications.tnsosfiles.com/acts/114/pub/pc0297.pdf` | 2026-12-15 | `https://web.archive.org/web/20261130041754/https://publications.tnsosfiles.com/acts/114/pub/pc0297.pdf` | Scratch: `pc0297.pdf` | `96ea8597e4bd355b8f99452dcfebe02f7693df37bf74e5e54c990f113ee60d2e` | pp. 1–4, Sections 1–10 | CLM-01 through CLM-08 |
| SRC-02 | Bill Information: HB 1316 (114th General Assembly), Tennessee General Assembly | Official legislative portal (HTML) | Updated through 2025-04-28 | `https://wapp.capitol.tn.gov/apps/BillInfo/Default?BillNumber=HB1316&ga=114` | 2026-12-15 | Not archived yet | Live fetch | N/A | Bill history, sponsors, votes, summary | CLM-01; documents discrepancy between bill summary and enacted text |
| SRC-03 | Amendment No. 1 to HB 1316 (HA0118 / 004004), House Transportation Committee / Rep. Howell | Adopted legislative amendment (PDF) | 2025 (adopted 2025-04-07) | `https://capitol.tn.gov/Bills/114/Amend/HA0118.pdf` | 2026-12-15 | Not archived yet | Scratch: `HA0118.pdf` | `651a4b4277c13c16e7e34d70cc14c292b0b99eb0b59b20dcd3a0037577192e0f` | pp. 1–3 | CLM-06, CLM-07; confirms exact changes from introduced bill |
| SRC-04 | Fiscal Memorandum FM0285 (SB 1297 - HB 1316, Amendment 004004), Tennessee General Assembly Fiscal Review Committee | Official legislative fiscal analysis (PDF) | 2025-03-03 | `https://capitol.tn.gov/Bills/114/Fiscal/FM0285.pdf` | 2026-12-15 | Not archived yet | Scratch: `FM0285.pdf` | `8d7dd3479edeb8a3b52798877b9eff57891dadea5e6d84fcc46e6fd85a2635f4` | pp. 1–2 | CLM-11; also documents summary discrepancy on `(g)(2)` |
| SRC-05 | Fiscal Note SB 1297 - HB 1316, Tennessee General Assembly Fiscal Review Committee | Official legislative fiscal analysis (PDF) | 2025-02-15 | `https://capitol.tn.gov/Bills/114/Fiscal/SB1297.pdf` | 2026-12-15 | Not archived yet | Scratch: `SB1297_fiscal.pdf` | `42c13b6e728d227ef4de6cc5dc1ac7f3aafe94ccc78c48ff2a70310432d8d739` | pp. 1–2 | CLM-11 |
| SRC-06 | Public Chapter No. 509 (House Bill No. 556 / Senate Bill No. 651), 109th General Assembly, State of Tennessee | Enacted statute (PDF) | Passed 2015-04-22; Approved 2015 | `https://publications.tnsosfiles.com/acts/109/pub/pc0509.pdf` | 2026-12-15 | Not archived yet | Scratch: `pc0509.pdf` | `97e5467530842648538f72777f6506acb1b3d2826fe0884813592923bf58bfad` | pp. 1–2, Section 1 | Establishes original unamended T.C.A. § 55-50-306(a)–(f), including device-search non-consent rule |
| SRC-07 | Driver License Information (`dlinfo.html`), Tennessee Department of Safety and Homeland Security | Official agency webpage (HTML) | Undated (current as of retrieval) | `https://www.tn.gov/safety/driver-services/helpful-information/dlinfo.html` | 2026-12-15 | `https://web.archive.org/web/20261023011704/https://www.tn.gov/safety/driver-services/helpful-information/dlinfo.html` | Live fetch | N/A | "Mobile Driver's License (mDLs)" section | CLM-10 (confirms mDLs are currently not available) |
| SRC-08 | TDOSHS Annual Report FY23–24, Tennessee Department of Safety and Homeland Security | Official agency annual report (PDF) | FY 2023–2024 | `https://www.tn.gov/content/dam/tn/safety/documents/annual-reports/FY23-24.pdf` | 2026-12-15 | Not archived yet | Scratch: `tdoshs_fy23_24.pdf` | `cc54d98ea75e1b8c1591cd2efb8028f8639ebc5d8d5bce42428b2cd25edcd49f` | p. 9 (Driver Services); STS section | Documents internal Apple/Google mDL discussions and STS multi-partner exploration |
| SRC-09 | TDOSHS Annual Report FY24–25, Tennessee Department of Safety and Homeland Security | Official agency annual report (PDF) | FY 2024–2025 | `https://www.tn.gov/content/dam/tn/safety/documents/annual-reports/FY24-25.pdf` | 2026-12-15 | Not archived yet | Scratch: `tdoshs_fy24_25.pdf` | `bd614dd7338426e270badc3dc49f59db78c90104f2732a0d9ab58fc70ac4c775` | Driver Services (pp. 10–11) | Negative finding: no mention of mDL launch or rollout |
| SRC-10 | Guide on ID Requirements when voting, Tennessee Secretary of State | Official agency webpage (HTML) | Undated (current as of retrieval) | `https://sos.tn.gov/elections/voter-id-requirements` | 2026-12-15 | `https://web.archive.org/web/20261129043030/https://sos.tn.gov/elections/voter-id-requirements` | Scratch: `sos_voter_id.html` | `9fe18365930353e97925ef7ce9c1fd7bab5f827b88cfaabac05dd12879141095` | Full page | Official voter ID guidance for residents |
| SRC-11 | Voter Photo ID (`photoids.html`), Tennessee Department of Safety and Homeland Security | Official agency webpage (HTML) | Undated (current as of retrieval) | `https://www.tn.gov/safety/driver-services/helpful-information/photoids.html` | 2026-12-15 | Not archived yet | Live fetch | N/A | Full page | Official TDOSHS guidance on voter photo IDs and free photo ID process |
| SRC-12 | MyTN — The Official App of Tennessee State Government, State of Tennessee | Official state webpage (HTML) | Footer © 2023 (live as of retrieval) | `https://www.tn.gov/mytn.html` | 2026-12-15 | Not archived yet | Live fetch | N/A | Full page | Shows MyTN hosts ABC Permit Digital Wallet but not a digital driver license |
| SRC-13 | House Bill 1316 (As Introduced / 003311), 114th General Assembly | Introduced bill text (PDF) | Filed 2025-02-06 | `https://capitol.tn.gov/Bills/114/Bill/HB1316.pdf` | 2026-12-15 | Not archived yet | Scratch: `HB1316.pdf` | `6c1c7e89a5264481086995213586df2ca802a019980572d312d16e06e13fb223` | pp. 1–6 | Documents pre-amendment provisions removed by HA0118 |

### Key Quotations and Context Notes

| Source ID | Necessary quotation or factual proposition | Transcription and context notes |
|---|---|---|
| SRC-01 | `"to verify the person's identification for the purpose of voting, the person shall not present or submit evidence of possession of a valid driver license in a digital format, and a digital driver license must not be accepted as such evidence."` | Section 6, amending T.C.A. § 55-50-306(e). Preceded by `"which may be accepted as such evidence for identification and other purposes, including upon the request of a law enforcement officer, a seller of alcoholic beverages, or any other person;"`. |
| SRC-01 | `"Data obtained from the use of a digital driver license must not be retained for longer than necessary to confirm the information provided is accurate; provided, however, that data must not be retained for longer than three (3) calendar days."` | Section 7, T.C.A. § 55-50-306(f)(1). |
| SRC-01 | `"An entity contracting with the department to provide a mobile software application or other method for utilizing a digital driver license system shall not capture or retain a biometric identifier of a person for purposes of the digital driver license system unless the entity is capturing a photograph for the sole purpose of comparing that photograph to a driver license photograph already on file to confirm the person seeking a digital driver license is the same person who holds the physical driver license."` | Section 8, T.C.A. § 55-50-306(g)(2). Note: `pc0297.pdf` is a scanned signed act with OCR artifacts (`U)` for `(j)` and `55-50-102(22)(0)` for `(D)`); native digital text of HA0118 (`SRC-03`) and HB 1316 (`SRC-13`) confirm `(j)` and `(D)`. |
| SRC-01 | `"Neither the department nor an entity contracting with the department to provide a mobile software application or other method for utilizing a digital driver license system shall capture or retain geolocation data of a person for purposes of the digital driver license system."` | Section 8, T.C.A. § 55-50-306(g)(3). `"Geolocation data"` is defined in `(g)(1)(B)` to include `"internet protocol addresses or other information that describes the location of a cellular telephone or other type of portable electronic device, computer, computer system, or computer network from which a person accesses the digital driver license system."` |
| SRC-01 | `"A private or public entity shall not require, or provide preferential service based on, a person's use of a digital driver license in lieu of a physical driver license."` | Section 8, T.C.A. § 55-50-306(i)(2). |
| SRC-04 | `"The DOS is currently in the process of building such a system as part of an ongoing Department initiative. All funding for the project is being facilitated through the use of federal funds that were received through the congressional American Rescue Plan Act of 2021. The use of these funds has already been approved and allocated."` | Fiscal Memo FM0285, p. 1 (2025-03-03); identical wording in Fiscal Note SB1297 (`SRC-05`, 2025-02-15). |
| SRC-06 | `"If a person displays the evidence in an electronic format pursuant to this subsection, the person is not consenting for a law enforcement officer to access any other contents of the electronic device."` | PC 509 of 2015, T.C.A. § 55-50-306(e) (third sentence; PC 297 replaced only the first sentence and changed "electronic" to "digital"). |
| SRC-07 | `"Mobile Driver's License (mDLs): A digital ID on your phone, a secure electronic representation of your physical driver's license is currently not available in Tennessee."` | TDOSHS `dlinfo.html`, accessed 2026-12-15. |
| SRC-08 | `"The Department is currently having discussions internally about the possibility of Google and Apple providing a mobile driver license for Tennessee citizens;"` | TDOSHS FY23–24 Annual Report, p. 9. |

## Current Status Verification

Separate **statutory authority** from **operational deployment**:

- [x] **Approved** (statutory authority: T.C.A. § 55-50-306 enacted in 2015 by PC 509 and amended in 2025 by PC 297, effective 2025-04-24)
- [x] **Funded** (per Feb–Mar 2025 Fiscal Review Committee notes, ARPA 2021 federal funds were approved and allocated for an ongoing TDOSHS initiative — current 2026 expenditure status unverified)
- [ ] Contracted (no public contract or vendor located)
- [ ] Deployed (TDOSHS states mDLs are currently not available)
- [ ] Operational (not operational)
- [ ] Proposed / Suspended / Blocked / Enjoined / Repealed / Expired / Replaced

| Field | Finding |
|---|---|
| Best current-status evidence | Enacted statute (`SRC-01`, effective 2025-04-24) + TDOSHS `dlinfo.html` (`SRC-07`, accessed 2026-12-15) |
| Evidence date | Statute: 2025-04-24; TDOSHS live webpage: 2026-12-15 |
| Most defensible present state | **Law enacted and in force; digital driver license system authorized and reportedly in development (per early-2025 fiscal notes), but NOT deployed or available to Tennessee residents as of December 15, 2026.** |
| Remaining uncertainty | Whether TDOSHS is still actively building an mDL system in late 2026, whether any vendor contract has been executed, and whether any 2026 legislative amendment modified § 55-50-306 (unconfirmed directly in codified T.C.A. due to HTTP 403 on online mirrors). |

## Implementation Details

| Detail | Evidence-supported finding | Source ID / uncertainty |
|---|---|---|
| Vendor | Unknown — no mDL vendor or mobile app contractor was identified in located primary records. FY23–24 report noted internal discussions about the possibility of Google and Apple. | `SRC-08`; **Unknown** whether any vendor/platform is contracted. |
| Product | No live product. MyTN (`SRC-12`) hosts ABC alcohol server permits, not driver licenses. | `SRC-07`, `SRC-12` |
| Funding source | Federal funds received through the American Rescue Plan Act of 2021, approved and allocated per Feb–Mar 2025 fiscal notes. Exact dollar amount not stated in fiscal notes. | `SRC-04`, `SRC-05`; dollar amount **Unknown**. |
| Cost to users | Statutory ban on participation fees by TDOSHS or any contracting entity. | `SRC-01` (T.C.A. § 55-50-306(d)) |
| Data collected | Unknown in practice (system not live). Statutorily, a contractor may capture a photograph solely to compare against the driver license photo on file; geolocation data (including IP addresses) is barred. | `SRC-01` (§ 55-50-306(g)); actual enrollment flow **Unknown**. |
| Retention | Statutorily capped at no longer than necessary to confirm accuracy and never longer than 3 calendar days for data obtained from use of a digital driver license. | `SRC-01` (§ 55-50-306(f)(1)); operational compliance **Unknown** (not live). |
| Data sharing / third-party access | Statutorily barred from sale or disclosure except to: (1) law enforcement in the course of duties, (2) a governmental entity entitled under state law, or (3) pursuant to a court subpoena. Contractor-received data (including photos) is PII subject to the same limits. | `SRC-01` (§ 55-50-306(f)(2), (h)) |
| Disabling / removal | TDOSHS must disable upon suspension, cancellation, or revocation of the physical license (or lost/stolen report), and remove from the device within 20 days if not restored. | `SRC-01` (§ 55-50-306(j)(1)–(2)) |
| Written policies / oversight / auditing | No TDOSHS mDL policy, administrative rule, or audit procedure was located. PC 297 creates no statutory audit or reporting mandate. | **Unknown** (no public record located) |

## Legal and Policy Authority

| Authority ID | Type | Citation / title | Date | URL or source ID | Relevance |
|---|---|---|---|---|---|
| AUTH-01 | Statute | Public Chapter No. 297 (HB 1316 / SB 1297), 114th GA — amending T.C.A. § 2-7-112(c)(1), (3), § 55-50-306, § 55-50-304, § 55-50-102(22)(D) | Effective 2025-04-24 | `SRC-01` | Primary governing enactment for this investigation. |
| AUTH-02 | Statute | Public Chapter No. 509 (HB 556 / SB 651), 109th GA — enacting T.C.A. § 55-50-306 | Enacted 2015 | `SRC-06` | Original authorization of the electronic (now digital) driver license system and law-enforcement non-consent provision. |
| AUTH-03 | Agency guidance | TDOSHS Driver License Information (`dlinfo.html`) & Voter Photo ID (`photoids.html`) | Accessed 2026-12-15 | `SRC-07`, `SRC-11` | Confirms mDLs are currently unavailable and states voter photo ID requirements. |
| AUTH-04 | Agency guidance | Tennessee Secretary of State — Guide on ID Requirements when voting | Accessed 2026-12-15 | `SRC-10` | Official guidance on acceptable photo IDs for voting. |

| Question | Finding and source |
|---|---|
| What does the legal or policy text say? | PC 297 (`SRC-01`) prohibits using digital driver licenses/photo IDs for voting; makes acceptance of digital licenses permissive (`may be accepted`) rather than mandatory; bars fees; bars requiring or giving preferential service for digital licenses; caps retention of use data at 3 calendar days; bars geolocation/IP-address capture or retention by TDOSHS and contractors; restricts contractor biometric capture to a photo matched against the photo on file; restricts sale/disclosure except to law enforcement, statutorily entitled government entities, or by court subpoena; and mandates disabling upon suspension/revocation/loss with 20-day removal. |
| What does the agency say it permits? | TDOSHS (`SRC-07`) states mDLs are currently not available in Tennessee. No published agency policy interpreting PC 297's privacy provisions was located. |
| What does available evidence show the agency actually does? | TDOSHS has not deployed a digital driver license (`SRC-07`). In FY23–24 (`SRC-08`), TDOSHS reported internal discussions regarding Apple/Google and STS multi-partner exploration; in Feb–Mar 2025 (`SRC-04`, `SRC-05`), Fiscal Review stated TDOSHS was building a system with ARPA funds. |
| What do critics or supporters argue? | Not yet systematically documented from primary floor debate / committee videos (not inspected in this first pass). |
| What have courts ruled? | No court decisions located regarding PC 297 or T.C.A. § 55-50-306. |
| What interpretation remains unresolved? | (1) Whether `§ 55-50-306(g)(2)` restricts TDOSHS itself or only contractors regarding biometric identifiers; (2) how the IP-address geolocation ban (`(g)(1)(B)`, `(g)(3)`) operates technically for networked mobile apps/servers; (3) whether the 3-day retention cap in `(f)(1)` ("data obtained from the use of a digital driver license") governs enrollment photographs captured under `(g)(2)`; and (4) what enforcement or penalties apply to violations of `§ 55-50-306`. |

## Contradictory Evidence

| Issue | Source A | Source B | Possible explanation | Resolution or current treatment |
|---|---|---|---|---|
| Biometric rules, consent, and mandatory acceptance (`must` vs. `may`) | General Assembly bill-page main summary (`SRC-02`) describes introduced HB 1316 (`SRC-13`): mandatory acceptance (`must be accepted`), department face-geometry rule, contractor per-capture separate consent, and 3-day biometric destruction. At the bottom of the summary, the page *does* append a bulleted note for Amendment #1 (`HA0118`) describing the biometric and photograph-data revisions, but that amendment summary omits the `may`-vs-`must` acceptance change in Section 6. | Adopted Amendment HA0118 (`SRC-03`) and enacted Public Chapter 297 (`SRC-01`): permissive acceptance (`may be accepted`), contractor-only biometric restriction with photo-match exception, and deletion of separate-consent and biometric-destruction clauses. | The General Assembly bill page leaves the original introduced-bill summary intact and appends a partial bullet list for Amendment #1 that misses Section 6's `may`-vs-`must` change. | Enacted Public Chapter 297 (`SRC-01`) governs. Do not rely solely on the bill-page summary. |
| Scope of enacted biometric restriction (`DOS and private contractors` vs. `entity contracting with the department`) | Fiscal Memo FM0285 (`SRC-04`, p. 1) states the amended bill *"prohibits the DOS and private contractors from capturing or retaining biometric identifiers of a person, except for very specific purposes."* | Enacted Public Chapter 297 (`SRC-01`, Sec. 8, T.C.A. § 55-50-306(g)(2)) states only *"An entity contracting with the department... shall not capture or retain a biometric identifier..."* (whereas `(g)(3)` on geolocation explicitly names *"Neither the department nor an entity contracting with the department..."*). | Imprecise shorthand in the Fiscal Memo summary of Amendment 004004. | Cite the literal statutory text of `SRC-01` and note the ambiguity regarding TDOSHS itself. |
| Enactment year of original T.C.A. § 55-50-306 | Search-engine summary claimed PC 509 was enacted in 2016. | Enacted Public Chapter 509 PDF (`SRC-06`) shows `PASSED: April 22, 2015` and `APPROVED ... 2015`. | Search summary error. | Use primary record (`SRC-06`): 2015. |

## Important Unknowns

1. **Current 2026 implementation status of the ARPA-funded TDOSHS project:** Fiscal notes in Feb–Mar 2025 (`SRC-04`, `SRC-05`) stated TDOSHS was actively building a digital driver license system with approved ARPA 2021 funds, yet TDOSHS's FY24–25 Annual Report (`SRC-09`) does not mention it and `dlinfo.html` (`SRC-07`) still states mDLs are not available. Whether the project is ongoing, paused, delayed, or canceled is unknown.
2. **Vendor, procurement, and cost:** Whether TDOSHS has issued an RFP, executed a contract, or partnered with a vendor or wallet platform (e.g., Apple, Google, IDEMIA, or another contractor), and how much ARPA funding was allocated or spent.
3. **Enrollment data and technical architecture:** What data an eventual enrollment flow will collect, whether photo comparison occurs on-device or server-side, and how TDOSHS/contractors would comply with the ban on capturing or retaining IP addresses (`§ 55-50-306(g)(1)(B), (g)(3)`).
4. **Enforcement and remedies:** Because PC 297 includes no specific penalty, audit, or private right of action, it is unknown how violations of the retention cap, geolocation ban, biometric restriction, fee ban, or anti-coercion rule would be enforced.
5. **Direct verification of 2026 codified T.C.A.:** Whether any 2026 General Assembly bill amended T.C.A. § 55-50-306 or § 2-7-112(c) after April 2025 (no 2026 amendment was found in web searches, but online code mirrors returned HTTP 403).
6. **Legislative debate and sponsor rationale:** Floor and committee videos on `capitol.tn.gov` were not reviewed in this pass, so official sponsor statements explaining HA0118's changes remain unexamined.

## Negative Findings

| Expected evidence | Search performed | Date | Careful finding | Follow-up |
|---|---|---|---|---|
| Public RFP, bid award, or contract for Tennessee mDL / digital driver license | Web searches across `tn.gov/generalservices`, `tn.gov/finance`, `tn.gov/safety`, and general web for TDOSHS mDL RFP/contract/vendor/ARPA | 2026-12-15 | No public RFP, contract, or vendor award specifically for a Tennessee digital driver license system was located during this review. | Search Tennessee Central Procurement Office / Edison portal and Fiscal Review Committee contract logs, or consider a Tennessee Public Records Act request. |
| Mention of mDL rollout in TDOSHS FY24–25 Annual Report | Downloaded and full-text searched `FY24-25.pdf` (`SRC-09`) for `mobile driver`, `digital driver`, `mDL`, `digital ID`, `Apple`, `Google`, `wallet`, `IDEMIA`, `ARPA` | 2026-12-15 | No mention of a mobile or digital driver license initiative was located in the TDOSHS FY24–25 Annual Report. | Check for a future FY25–26 report or TDOSHS press releases. |
| 2026 legislation amending T.C.A. § 55-50-306 | Web searches targeting `capitol.tn.gov` and general web for `"55-50-306"` in 2026 / 114th GA | 2026-12-15 | No 2026 Tennessee bill or public chapter amending § 55-50-306 was located during this review. | Verify directly in LexisNexis free public access to the Tennessee Code Annotated or via `wapp.capitol.tn.gov` Bill Search. |
| Statutory penalty or audit clause in PC 297 | Full-text review of `pc0297.pdf` (`SRC-01`) and `pc0509.pdf` (`SRC-06`) | 2026-12-15 | Neither PC 297 nor original PC 509 contains a dedicated penalty, fine, audit, or private right of action provision inside § 55-50-306. | Check general Title 55, Chapter 50 penalty statutes before making any legal-remedy claim in a published entry. |

## Digital-Rights Significance

| Implication | Evidence or reasoning | Classification | Source IDs / uncertainty |
|---|---|---|---|
| Privacy & data minimization (3-day retention cap, geolocation/IP ban, PII non-sale) | PC 297 creates explicit statutory limits against retaining digital-ID usage data beyond 3 calendar days, capturing/retaining IP addresses or device geolocation, and selling participant PII. | **Supported implication** (statutory guardrail; real-world effect depends on future deployment and enforcement) | `SRC-01`; no live system yet (`SRC-07`) and no statutory penalty/audit in § 55-50-306 |
| Biometric governance & scope gap | Enacted `(g)(2)` bars contractors from biometric capture except a photo matched to the license photo on file, but HA0118 removed the introduced bill's separate-consent requirement, 3-day biometric destruction rule, and explicit department-level restriction. | **Supported implication** | `SRC-01`, `SRC-03`, `SRC-13` |
| Law-enforcement & government access carve-outs | Both usage data (`(f)(2)`) and contractor-held PII (`(h)`) may still be provided to law enforcement in the course of duties, to government entities entitled under state law, or via court subpoena; meanwhile `(e)` preserves that showing a digital license does not consent to searching other device contents. | **Supported implication** | `SRC-01`, `SRC-06` |
| Anti-coercion & physical ID preservation | Prohibiting fees (`(d)`), prohibiting public/private entities from requiring or giving preferential service for digital IDs (`(i)(2)`), and keeping participation optional (`(i)(1)`) protect residents who lack smartphones or decline digital IDs. | **Supported implication** | `SRC-01` |
| Voting access / election ID rules | Explicitly excludes digital driver licenses and digital photo IDs from voter ID (`§ 2-7-112(c)`, `§ 55-50-306(e)`). Does not change current polling-place practice (since mDLs are not live), but prevents voters from relying on a future digital ID at the polls. | **Demonstrated legal effect** (with future practical effect if/when mDLs launch) | `SRC-01`, `SRC-10`, `SRC-11` |
| Practical enforceability risk | Without a statutory penalty, audit requirement, or private right of action in § 55-50-306, compliance with the 3-day retention cap, IP-address ban, and anti-coercion rule may depend on agency contract enforcement. | **Plausible unconfirmed risk** | `SRC-01`; general Title 55 remedies not yet checked |

## Affected Groups

| Group | Evidence-supported basis | Limits or uncertainty |
|---|---|---|
| Tennessee driver license and photo ID holders | Governed by T.C.A. § 55-50-306 (including photo ID holders under § 55-50-336 via `(k)`) if/when TDOSHS launches a digital license system. | No current enrollment impact because mDLs are not yet available (`SRC-07`). |
| Tennessee in-person voters | Explicitly required to present a physical acceptable photo ID; cannot use a digital driver license or digital photo ID to vote (`§ 2-7-112(c)`, `§ 55-50-306(e)`). | Consistent with current physical-ID practice; would mainly affect voters who later adopt a digital license and assume it works at the polls. |
| Residents without smartphones or opting out of digital IDs | Protected by `(i)(1)–(2)` against being required to use a digital ID or receiving inferior service compared to digital-ID users. | Enforcement mechanism for private-entity violations is not specified in PC 297. |
| Businesses, alcohol sellers, and law enforcement | Under amended `(e)`, digital licenses *"may be accepted"* (permissive rather than mandatory), and businesses cannot require or favor digital IDs over physical IDs (`(i)(2)`). | Practical guidance will depend on future TDOSHS rollout. |

## Confidence and Publication Readiness

### Provisional Assessment

- Candidate confidence: [ ] High  [x] Medium  [ ] Low
- Proposed Tracker status: `Monitoring` (selected in draft entry `_entries/2025-04-24-public-chapter-297-digital-driver-license-voter-id.md`, superseding the pre-drafting pending note; valid literal value in `schemas/entry.schema.json`; `Active` remains an editorial alternative for Tommi if scoped strictly to the statute itself)
- Reasoning: Core statutory facts (Public Chapter 297 text, amendments, effective date, voter ID ban, privacy provisions) and current non-deployment of a Tennessee mDL are directly verified from primary Tennessee records. Confidence is `Medium` rather than `High` because TDOSHS's current 2026 development status, vendor/procurement posture, enforcement mechanisms, and direct verification of the 2026 codified T.C.A. remain unresolved.

### Readiness Checklist

- [x] What happened is supported.
- [x] The responsible entity is identified.
- [x] The relevant place or jurisdiction is established.
- [x] The material dates are established.
- [x] Current status is supported by reasonably current evidence.
- [x] Primary evidence supports the core facts where reasonably available.
- [x] Important unknowns are stated.
- [x] Digital-rights significance is evidence-grounded.
- [x] Contradictions are resolved or documented.
- [x] The provisional confidence level fits the remaining uncertainty.

### Research Outcome

- [x] Ready for Tracker drafting (draft entry created with `status: "Monitoring"`, superseding the earlier pending status/schema call; awaiting human review on PR #101, with `Monitoring` vs. `Active` preserved for Tommi's confirmation)
- [ ] More research required
- [x] Monitor for developments (watch for TDOSHS mDL launch, RFP/vendor award, or 2027 legislation)
- [ ] Not suitable for publication
- [ ] Central claim contradicted / failed verification

## Adversarial Review

- [x] **What evidence would prove the working conclusion wrong?** A live TDOSHS mDL launch announcement or Apple/Google Wallet onboarding page for Tennessee, or a 2026 Public Chapter amending/repealing T.C.A. § 55-50-306.
- [x] **Which claim has the weakest support?** CLM-09 (no 2026 amendment to § 55-50-306, since online T.C.A. mirrors returned HTTP 403) and CLM-11's current relevance (ARPA funding statement is from Feb–Mar 2025 fiscal notes, not a 2026 agency update).
- [x] **Are any allegations being presented as facts?** No; official fiscal-note statements about the ARPA-funded build are attributed to the Fiscal Review Committee as of Feb–Mar 2025, and statutory gaps are framed as textual analysis/unknowns.
- [x] **Is current status being inferred from stale evidence?** No; non-deployment is verified directly on TDOSHS `dlinfo.html` on 2026-12-15 (`SRC-07`), separate from the 2025 statute and 2023–2025 annual reports.
- [x] **Is vendor capability being mistaken for local configuration?** No; no vendor is attributed to Tennessee's mDL program, and MyTN's ABC permit wallet is kept distinct from driver licenses.
- [x] **Is absence of evidence being treated as evidence of absence?** No; negative findings (no located RFP/contract, no FY24–25 mDL mention, no located 2026 amending bill) are stated carefully as search limitations.
- [x] **Are supposedly independent sources repeating one original source?** Yes — caught and avoided: secondary bill trackers and the General Assembly's own bill summary repeat the *introduced* HB 1316 text rather than enacted PC 297.
- [x] **Is there another reasonable interpretation?** Yes: an editor could reasonably classify the entry's Tracker status as `Active` (because PC 297 is enacted law in force today) rather than `Monitoring` (because the digital driver license system it regulates has not launched yet).

## Research Handoff

| Field | Handoff summary |
|---|---|
| Current conclusion | Tennessee enacted HB 1316 / SB 1297 as **Public Chapter No. 297** (effective April 24, 2025), barring digital driver licenses/photo IDs for voting, making digital-license acceptance permissive (`may be accepted`), banning participation fees and coercion/preferential service, capping use-data retention at 3 calendar days, barring geolocation/IP-address capture by TDOSHS and contractors, and narrowing contractor biometric capture to a photo match. However, as of December 15, 2026, TDOSHS explicitly states a mobile/digital driver license is **not currently available** in Tennessee. |
| Strongest evidence | Official Secretary of State enacted PDF of Public Chapter 297 (`SRC-01`), adopted Amendment HA0118 (`SRC-03`), original Public Chapter 509 of 2015 (`SRC-06`), Fiscal Memo FM0285 (`SRC-04`), and live TDOSHS `dlinfo.html` (`SRC-07`). |
| Weakest claim | That no 2026 General Assembly bill amended § 55-50-306 (unconfirmed directly in codified 2026 T.C.A. due to HTTP 403 on online mirrors) and the current late-2026 status of the ARPA-funded TDOSHS project described in Feb–Mar 2025 fiscal notes. |
| Unresolved questions | Current 2026 status/spending of the ARPA-funded TDOSHS mDL build; whether any vendor/platform contract exists; technical enrollment/IP-address compliance details; statutory enforcement/penalties outside § 55-50-306; legislative floor rationale for HA0118. |
| Contradictory evidence | General Assembly bill-page main summary reflects the *introduced* HB 1316; although the bottom of the page lists Amendment #1's biometric and photograph-data revisions, that amendment summary omits the `may`-vs-`must` acceptance change in Section 6. Separately, Fiscal Memo FM0285 states `(g)(2)` covers "DOS and private contractors" whereas literal enacted `(g)(2)` names only contracting entities. |
| Inaccessible sources | `law.justia.com` (HTTP 403), `codes.findlaw.com` (HTTP 403), `advance.lexis.com` (Google reCAPTCHA `RobotValidation` upon opening § 55-50-306), `tsa.gov/digital-id/participating-states` (HTTP 403), `tn.gov/.../FY25-26.pdf` (HTTP 403), `localmemphis.com` (HTTP 403). |
| Recommended next searches | (1) Complete human verification of current 2026 codified text of T.C.A. § 55-50-306, § 2-7-112(c), and Title 55, Ch. 50, Part 6 general penalty sections via LexisNexis Tennessee Code free public access; (2) check House/Senate floor video for HB 1316 (2025-04-07 / 2025-04-10) for official sponsor claims; (3) check Tennessee CPO / Fiscal Review contract logs for any TDOSHS mDL procurement. |
| Should entry drafting begin? | **Yes** — core enacted law and current non-deployment are solidly verified from primary records, with codified-T.C.A. and implementation gaps documented transparently. |

## Summary Separation: Confirmed, Disputed or Attributed, and Unknown

### Confirmed (Primary Records)
- **Public Chapter No. 297** (HB 1316 substituted for SB 1297, 114th General Assembly) passed April 10, 2025, was approved by Gov. Bill Lee on April 24, 2025, took effect immediately upon becoming law, and amended T.C.A. § 2-7-112(c)(1) and (3), § 55-50-306, § 55-50-304, and § 55-50-102(22)(D) (`SRC-01`, `SRC-02`).
- PC 297 prohibits presenting or accepting a digital driver license or digital photo ID license for voting; makes acceptance permissive (`"may be accepted"`); bans participation fees; bars requiring or giving preferential service for digital licenses over physical licenses; caps retention of digital-license usage data at 3 calendar days; limits disclosure to law enforcement in the course of duties, statutorily entitled governmental entities, or court subpoena; bans geolocation data (explicitly including IP addresses) by TDOSHS and contractors; restricts contractor biometric capture to a photograph matched against the driver license photo on file; requires disabling on suspension/revocation/loss with 20-day removal; and includes no criminal penalty, civil fine, audit requirement, or private right of action inside the act (`SRC-01`).
- Carryover non-consent language from Public Chapter 509 of 2015 in T.C.A. § 55-50-306(e) (2026 codified wording not directly verified) states that displaying a digital license does not grant a law enforcement officer consent to access other contents of the electronic device (`SRC-06`).
- As of December 15, 2026, TDOSHS states on its live Driver License Information page that a mobile/digital driver's license is **currently not available in Tennessee** (`SRC-07`).

### Disputed or Attributed
- **Official fiscal-note statements (Feb–Mar 2025):** The General Assembly Fiscal Review Committee stated that TDOSHS was *"currently in the process of building such a system as part of an ongoing Department initiative"* funded by approved and allocated ARPA 2021 federal funds (`SRC-04`, `SRC-05`).
- **Official annual-report statements (FY23–24):** TDOSHS reported internal discussions about the possibility of Google and Apple providing a mobile driver license, and STS participation in a multi-partner exploratory effort (`SRC-08`).
- **Summary discrepancies:** The Capitol bill-page main summary reflects the introduced bill; its appended Amendment #1 summary covers the biometric/photo revisions but misses Section 6's `may`-vs-`must` acceptance change (`SRC-02`, `SRC-03`). Fiscal Memo FM0285 summarizes `(g)(2)` as covering *"the DOS and private contractors"*, whereas literal enacted `(g)(2)` names only contracting entities (`SRC-04`, `SRC-01`).

### Unknown
- Whether any 2026 General Assembly act amended T.C.A. § 55-50-306 or § 2-7-112(c) after April 2025 (no 2026 amendment was found in web searches, but codified T.C.A. verification was blocked by HTTP 403 on Justia/FindLaw and a Google reCAPTCHA on LexisNexis).
- Whether general penalty provisions in Title 55, Chapter 50, Part 6 (or contract remedies) apply to violations of § 55-50-306 (blocked by HTTP 403 / reCAPTCHA during codified check).
- Current late-2026 status, budget/spending, timeline, vendor/contractor, and enrollment data architecture of TDOSHS's ARPA-funded digital driver license initiative.

## Claim Table

| Load-bearing claim | Source URL | Page/section | Short exact quote |
|---|---|---|---|
| HB 1316 (substituted for SB 1297) was enacted as Public Chapter No. 297, passed April 10, 2025, approved April 24, 2025, and took effect upon becoming law. | `https://publications.tnsosfiles.com/acts/114/pub/pc0297.pdf` | p. 1 (header), p. 3 (Sec. 10), p. 4 (signatures) | `"PUBLIC CHAPTER NO. 297"`, `"HOUSE BILL NO. 1316"`, `"Substituted for: Senate Bill No. 1297"`, `"This act takes effect upon becoming a law, the public welfare requiring it."`, `"PASSED: April 10, 2025"`, `"APPROVED this 24th day of April 2025"` |
| HB 1316 passed the House as amended 83–7 (4 PNV) on April 7, 2025, and passed the Senate 27–1 (3 PNV) on April 10, 2025. | `https://wapp.capitol.tn.gov/apps/BillInfo/Default?BillNumber=HB1316&ga=114` | Bill History / Votes (verified 2026-12-17) | `"Passed H., as am., Ayes 83, Nays 7, PNV 4 04/07/2025"` / `"Passed Senate, Ayes 27, Nays 1, PNV 3 04/10/2025"` |
| PC 297 requires a physical Tennessee driver license or physical photo ID license for voter identification under T.C.A. § 2-7-112(c)(1) and (3). | `https://publications.tnsosfiles.com/acts/114/pub/pc0297.pdf` | p. 1, Sections 1–2 | `"Section 2-7-112(c)(1), is amended by inserting the language \"physical\" immediately preceding the language \"Tennessee driver license\"."` / `"Section 2-7-112(c)(3), is amended by inserting the language \"physical,\" immediately after the language \"A\"."` |
| PC 297 makes acceptance of a digital driver license permissive (`may be accepted`) and bans presenting or accepting it for voting. | `https://publications.tnsosfiles.com/acts/114/pub/pc0297.pdf` | p. 1, Section 6 (T.C.A. § 55-50-306(e)) | `"which may be accepted as such evidence for identification and other purposes, including upon the request of a law enforcement officer, a seller of alcoholic beverages, or any other person; except, that to verify the person's identification for the purpose of voting, the person shall not present or submit evidence of possession of a valid driver license in a digital format, and a digital driver license must not be accepted as such evidence."` |
| Neither TDOSHS nor any contracting entity may charge a fee to participate in the digital driver license system. | `https://publications.tnsosfiles.com/acts/114/pub/pc0297.pdf` | p. 1, Section 5 (T.C.A. § 55-50-306(d)) | `"Neither the department nor any entity contracting with the department shall charge a fee to participate in the digital driver license system."` |
| Data obtained from using a digital driver license cannot be retained longer than necessary to confirm accuracy and never longer than three calendar days. | `https://publications.tnsosfiles.com/acts/114/pub/pc0297.pdf` | p. 2, Section 7 (T.C.A. § 55-50-306(f)(1)) | `"Data obtained from the use of a digital driver license must not be retained for longer than necessary to confirm the information provided is accurate; provided, however, that data must not be retained for longer than three (3) calendar days."` |
| Data obtained from using a digital driver license (and PII/photographs provided to a contractor) may not be sold or disclosed except to law enforcement in the course of duties, a governmental entity entitled under state law, or pursuant to a court subpoena. | `https://publications.tnsosfiles.com/acts/114/pub/pc0297.pdf` | p. 2, Sections 7–8 (T.C.A. § 55-50-306(f)(2), (h)) | `"must not be sold or otherwise provided to any entity other than a law enforcement agency through the course of the agency's duties, a governmental entity that is entitled to the information under state law, or pursuant to a subpoena issued by a court."` |
| A contracting entity may not capture or retain a biometric identifier except capturing a photograph solely to compare against the driver license photo on file to confirm identity. | `https://publications.tnsosfiles.com/acts/114/pub/pc0297.pdf` | p. 2, Section 8 (T.C.A. § 55-50-306(g)(2)) | `"An entity contracting with the department to provide a mobile software application or other method for utilizing a digital driver license system shall not capture or retain a biometric identifier of a person for purposes of the digital driver license system unless the entity is capturing a photograph for the sole purpose of comparing that photograph to a driver license photograph already on file to confirm the person seeking a digital driver license is the same person who holds the physical driver license."` |
| Neither TDOSHS nor a contracting entity may capture or retain geolocation data, explicitly defined to include IP addresses. | `https://publications.tnsosfiles.com/acts/114/pub/pc0297.pdf` | p. 2, Section 8 (T.C.A. § 55-50-306(g)(1)(B), (g)(3)) | `"\"Geolocation data\" means internet protocol addresses or other information that describes the location of a cellular telephone or other type of portable electronic device, computer, computer system, or computer network from which a person accesses the digital driver license system."` / `"Neither the department nor an entity contracting with the department... shall capture or retain geolocation data of a person for purposes of the digital driver license system."` |
| Digital license use is optional, and no private or public entity may require or give preferential service for digital over physical licenses. | `https://publications.tnsosfiles.com/acts/114/pub/pc0297.pdf` | p. 2, Section 8 (T.C.A. § 55-50-306(i)(1)–(2)) | `"A private or public entity shall not require, or provide preferential service based on, a person's use of a digital driver license in lieu of a physical driver license."` |
| TDOSHS must disable a digital license upon suspension, cancellation, revocation, or lost/stolen report, and remove it within 20 days if not restored; the section covers photo ID licenses under § 55-50-336. | `https://publications.tnsosfiles.com/acts/114/pub/pc0297.pdf` | pp. 2–3, Section 8 (T.C.A. § 55-50-306(j)–(k)) | `"The digital driver license must be disabled at the time of suspension, cancellation, or revocation of the physical driver license, and must be removed from the device within twenty (20) days if the physical driver license has not been restored."` / `"For purposes of this section, \"driver license\" includes a photo identification license issued under § 55-50-336."` |
| Displaying a digital driver license does not consent to law enforcement accessing other contents of the electronic device. | `https://publications.tnsosfiles.com/acts/109/pub/pc0509.pdf` | p. 1, Section 1 (T.C.A. § 55-50-306(e)) | `"If a person displays the evidence in an electronic format pursuant to this subsection, the person is not consenting for a law enforcement officer to access any other contents of the electronic device."` |
| A mobile/digital driver's license is currently not available in Tennessee. | `https://www.tn.gov/safety/driver-services/helpful-information/dlinfo.html` | "Mobile Driver's License (mDLs)" section | `"A digital ID on your phone, a secure electronic representation of your physical driver's license is currently not available in Tennessee."` |
| Fiscal Review stated in early 2025 that TDOSHS was building a digital driver license system funded by allocated ARPA 2021 federal funds. | `https://capitol.tn.gov/Bills/114/Fiscal/FM0285.pdf` | p. 1 (Assumptions) | `"The DOS is currently in the process of building such a system as part of an ongoing Department initiative. All funding for the project is being facilitated through the use of federal funds that were received through the congressional American Rescue Plan Act of 2021."` |
| TDOSHS reported internal FY23–24 discussions regarding Google and Apple possibly providing a mobile driver license. | `https://www.tn.gov/content/dam/tn/safety/documents/annual-reports/FY23-24.pdf` | p. 9 (Driver Services) | `"The Department is currently having discussions internally about the possibility of Google and Apple providing a mobile driver license for Tennessee citizens;"` |
