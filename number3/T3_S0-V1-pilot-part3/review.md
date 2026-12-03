# Review: AETHER S0-V1 pilot run 7v, part 3 of 3 (pdf08-pdf10)

## Sources read

| File | What was read |
|---|---|
| pdf08 | All extracted text: pages 348-427 of 1040, items C165 to C49. |
| pdf09 | Pages 2-80 of 171. Extraction stopped there, so pages 81-171 are UNVERIFIED. |
| pdf10 | Pages 1-20 of 20, all of it. |
| pdf01 | Front matter only (pages 1-4). |

The zip `..._full_docx_3of3.zip` was not opened. Its mapping to pdf08-pdf10 is UNVERIFIED.

## Notes on the evidence

- **Page numbers** are the PDFs' own footer counters ("page N of M"). Item IDs are those printed in the PDFs.
- **The 70% pass mark:** no "70%" pass mark was found in pdf08-pdf10. Every exit gate reads "rubric at 80% or more", and every rubric row has "Pass at" equal to 80% of its points. The conflict with the 80% rule (R6) shows up in the product-ladder scores instead (see C01).
- **Rule numbering:** the front matter names R1 and R2 but never labels the 80% rule as "R6". The name R6 comes from the brief and is UNVERIFIED in the text.

## (a) Content fixes

### S0V1P3-C01: Product-ladder scores fail the volume's own pass mark

- **Location:** pdf08, every item, section 5 "Product ladder". For example, C165 (p. 350) and the Flash file-system item (p. 348). The rule itself is in pdf09 p. 2 and pdf01 p. 2.
- **Problem:** the rule reads "Every examination, quiz, list, evidence tier and product score passes at 80% or more". Yet the rung scores below it are:
  - C165: Entry "67 / 57 [M]", Mid "73 / 66", Senior "80 / 75".
  - Flash FS item: Entry "66 / 56", Mid "70 / 65".
  - Across pdf08, nearly all Entry/Mid rungs score between 56 and 75.
- **Fix:** do one of the following.
  - State that rung scores are design-time forecasts and not gated (and drop "product score" from the pass-mark sentence).
  - Or set the targets so that every rung must reach ≥80 sec and ≥80 perf, and show the gap.
  - The current text tells a student that every planned rung fails.

### S0V1P3-C02: Placeholder or garbage capstone titles

- **Location:** pdf08, item headers.
- **Problem:** the following items have titles that are not real titles:

| Item(s) | Printed title |
|---|---|
| C20, C25, C31, C32, C34, C35, C40-C46 | "capstone" |
| C165 | "Record frontier project; original stage S0; Mathematics probability numerical methods and reinforce…" |
| C26 | "Record legacy project; original stage S0; Robotics…" |
| C18 | "Gates R0 → M0 [PG01.D] R1+R2 → M1 [PG01.A, PG03.A, PG12.A] R3" |
| C23 | "S1 · profile world: World models dynamics and planning (13 records) Quoted" |
| C17 | "Verification by exact reference simulation · L2 · PRQ-P35DQC-C05…" |

- **Why it matters:** these strings are used as the design problem, the code docstring and the product name in the ladder. For example, C165's ladder reads "Entry Record frontier project; original stage S0; Mathe…: the measured prototype".
- **Fix:** make an empty or non-descriptive title a hard build error. Take the title from the linked project record, or write one by hand.

### S0V1P3-C03: A university course is filed as a capstone

- **Location:** pdf08, C191.
- **Problem:** the item is titled "Introduction to Quantum Computing (title verified). Fontes Berkeley CS C191 [V title]". It is a course (Berkeley CS C191), yet it is typed "capstone" and gets a 1xx-hour build contract.
- **Fix:** retype it as a course or resource and remove its contract and ladder. A second cause may be that "C191" collides with the capstone ID namespace.

### S0V1P3-C04: Author lists do not belong to the paper titles

- **Location:** pdf09, paper record.
- **Problem:** the author name embedded in the title disagrees with the Authors field:

| Paper | Name in title ("Autoria registrada") | Authors field |
|---|---|---|
| 2610.34111 "Functional Superoscillations in a Wave Processor" | Yuntian Wang; Md Sadman… | "Amirhossein Shekofteh, Rémi A. Chou" |
| 2610.35578 "Transverse detuned loading … VCSELs" | Giacomo… | "Igal Sason" |
| 2611.13760 "Recursive memory for prediction and generation" | Pengbin Feng; Chunlei Meng | "Yahya Emara, Chi-Chih Chang, …" |

- **Likely cause:** an off-by-one or wrong-key join.
- **Fix:** join authors by arXiv ID and re-pull them from arXiv. Add a check that compares the registered authorship with the Authors field. Which of the two lists is correct in each case is UNVERIFIED.

### S0V1P3-C05: Authors field is a placeholder

- **Location:** pdf09, paper record.
- **Problem:** 184 of the 321 records visible on pages 2-80 read "Authors authors as recorded at the source".
- **Fix:** fill the field from the arXiv metadata, or print "UNKNOWN (fetch pending)" and count these entries in the gap register.

### S0V1P3-C06: The "cheapest reproduction" is boilerplate

- **Location:** pdf09, every paper record.
- **Problem:** all 321 visible records say "one reported number checked with the {digital|gpu|quantum|rf|robotics|photonics|electronics} kit". None names which number is checked, so the reproduction cannot be acted on.
- **Fix:** name the figure or table and the metric. Otherwise drop the field until the essay that names it exists.

### S0V1P3-C07: Domains are assigned wrongly

- **Location:** pdf08, the "Domain" field.
- **Problem:** several items have a domain that does not match their content:
  - C165 (mathematics/numerical) is "robotics".
  - C166 "DNA fountain codec" is "rf".
  - C37 "Memory scaling law: recall and plan completion (topic T03 Agents, memory…)" is "robotics".
  - C17 (exact reference simulation, quantum PRQ) is "robotics".
- **Knock-on effects:** the robotics template then adds the wrong requirements, steps and parts. C165 ends up with "tracking error RMS at most 3.1 mm" and "Servo arm… ROS 2 workspace".
- **Fix:** derive the domain from the topic code (T01/T02 = quantum, T03 = agents, T36 = exotic computing). Do not use a fallback.

### S0V1P3-C08: Off-topic or odd persona and company alignment

- **Location:** pdf08, section 4 of each item.
- **Problem:** examples of links that do not fit the item:

| Item | Linked persona or company | Item topic |
|---|---|---|
| p. 348 | Jony Ive | "T35 Own OS and kernel" |
| C165 | Zhang Yiming; Vercel, Tecton, Dropbox | Robotics capstone |
| C167 | Ford, Moderna | Processing-in-memory (PIM) |
| C19 | Waymo | Quantum-simulator benchmark |

- **Cause:** the links come from process sections such as "Learning-pack audit and fill (step 26b)" (S0-V1 p. 2841). The rule on pdf01 p. 2 promises quote lists, paper authors or role sections.
- **Fix:** allow alignment only from content sections and paper authors. Drop links whose source section is a pipeline or audit step.

### S0V1P3-C09: The same personas repeat across unrelated items

- **Location:** pdf08.
- **Problem:** Paul Whatmough, Omar Khattab, Matthew Mattina, Manu Prakash, Christine Silberhorn and Cheng Wang each appear 5×. Seymour Cray appears 3×, always via "Syllabus · T06 Edge and tiny ML" (S0-V3 p. 936).
- **Fix:** cap each persona at 2 links per part and prefer the authors of each item's cited papers.

### S0V1P3-C10: Role mismatch

- **Location:** pdf08, C165, section 4.
- **Problem:** the roles evidenced are "RL048 Container Engineer Early Mid" and "RL049 Control Systems Engineer (pure fallback)". A container role does not fit a robotics/maths capstone, and "(pure fallback)" is a pipeline note that should not reach the reader.
- **Fix:** map roles from the domain and the topic. Hide fallback markers or send them to the gap register.

### S0V1P3-C11: The workload cannot be delivered

- **Location:** pdf08, all items.
- **Problem:** 31 capstones at 160-198 h each add up to 5,736 h in "year 1", and every one is "Due 2027-11-28". pdf09 adds 553 papers and 123 essays at 10-25 h each.
- **Fix:** cap Y1-X hours, for example ≤ 600 h per year (UNVERIFIED target; take it from the volume's hour budget). Make most items electives, stagger the due dates, and print the year total at the top of the part.

### S0V1P3-C12: Duplicate linked items in the same table

- **Location:** pdf08, C166 (P138 listed twice, p. ~351) and C26. In pdf09 p. 80, LC-024 and LC-025 are each listed twice under "Used by".
- **Fix:** de-duplicate the rows of linked-item tables.

### S0V1P3-C13: One project is linked to unrelated capstones

- **Location:** pdf08.
- **Problem:** "P32 Noise-model gap on a Heron r2 QPU" is linked 5× (C165 robotics, C18, C20 and others) at similarity 0.11-0.20.
- **Fix:** set a similarity floor (for example ≥ 0.35) for linked items.

### S0V1P3-C14: The held essay is still counted and cited

- **Location:** pdf10, p. 1 and pp. 6, 19, 20.
- **Problem:**
  - The header lists "Papers 2603.06397, 2608.25512, 2609.29892, 2609.40118" with "25 h each", but p. 20 says "ES-2609.40118 · held … sanitiser flagged this essay (FLAG)".
  - Essay 1, section 6 still relies on RECAP (2609.40118) as a connecting paper.
  - p. 20 names a reviewer ("until Dj reviews it"). That is a personal name inside a curriculum file.
- **Fix:**
  - Mark the group as 3 of 4 essays complete.
  - Move the held item to a status appendix and replace the reviewer's name with a role ("editor").
  - Note in the connection sections that RECAP's essay is pending.

### S0V1P3-C15: Essay metadata not verified

- **Location:** pdf10, the essays' "Field Value" tables. For example, 2608.25512 lists "Yifan Shi, Wei Zhang, Tianyi Cui; Peking University; DeepSeek-AI".
- **Problem:** the authors and affiliations were not checked against arXiv in this review (UNVERIFIED). Given C04, check them.
- **Fix:** run an automated check of authors and affiliations against arXiv before release.

### S0V1P3-C16: Citing pages point outside the source volume's subject

- **Location:** pdf08 p. 348 and others.
- **Problem:** the part covers items "first cited in S0-V1", yet the alignment comes from "S1-V1 p. 551" and "S0-V3 p. 936". Several "Cited in" values reach S0-V1 p. 2910. Whether the source volume has that many pages is UNVERIFIED.
- **Fix:** say in the "How to read" section that alignment may come from other volumes, and check the page ranges.

## (b) Structure and clarity

### S0V1P3-S01: Part numbering contradicts itself

- **Location:** pdf01 p. 1 ("PART 1 OF 20"), pdf09 p. 1 ("PART 15 OF 20"), pdf10 p. 1 ("PART 21 OF 21"). pdf08 has no part header at all.
- **Fix:** number parts once, at release. Make the essay groups an appendix of the item part, or "Part 21 of 21" everywhere.

### S0V1P3-S02: Items are split across file boundaries

- **Location:**
  - pdf08 opens mid-item at p. 348: the Flash file-system item starts with "tests and their evidence files … 30 24" and has no header.
  - pdf08 ends with C49 cut before its contract.
- **Fix:** split the PDFs on item boundaries, and repeat the part header and "How to read" box in each file.

### S0V1P3-S03: Items are sorted as text, not by number

- **Location:** pdf08.
- **Problem:** the order is C165, C166, C167, C17, C18, C19, C191, C20…. There are gaps (C21, C22, C29, C38, C39, C48), and nothing explains them.
- **Fix:** sort by number, and list the missing IDs with a reason (merged, dropped or in another part).

### S0V1P3-S04: Templates repeat across items

- **Location:** pdf08.
- **Problem:** all 30 contracts carry the same entry gate ("the Y1-X period exams passed"), the same exit gate and the same due date. The 8 implementation steps are the domain template with "Done when" values such as "check passes" and "number recorded".
- **Fix:** move the shared text to the part's "How to read" section and print only what differs per item.

### S0V1P3-S05: Linked-item tables are broken

- **Location:** pdf08 p. 349 (C165) and C20.
- **Problem:**
  - Rows such as "T12 track", "T14 track", "T25 track" and "P33 mini_project" have empty titles.
  - Titles wrap into the wrong rows: "(topic T01 … T16 track Chiplets and die-to-die links)".
  - C20's "Context in the volume" is just "'O que revisar primeiro'" (Portuguese for "What to review first").
- **Fix:** drop rows with no title, keep one row per record, and use a real context sentence.

### S0V1P3-S06: The paper record and the essays are not connected

- **Location:** pdf09 and pdf10.
- **Problem:** pdf09 says "Items 676 (paper 553, essay 123)", but only the 3 NEWG22 essays appear in this part. Which of the 123 essays exist is not stated.
- **Fix:** add an essay status column (written / held / to do) to the paper record.

### S0V1P3-S07: The pass criterion mixes a point estimate with an interval

- **Location:** pdf10 p. 6 (essay 1, section 5) and p. ~13 (essay 2).
- **Problem:** "must win on at least 200 of 250 … with the Wilson 95% interval reported (about 0.75 to 0.84)". The gate uses the point estimate (80%), while the lower bound is 0.75.
- **Fix:** state explicitly that the gate is the point estimate. Alternatively, require the lower bound to be ≥ 0.80, which needs about 220/250 (my estimate, UNVERIFIED).

## (c) Layout and formatting

### S0V1P3-L01: Truncated text with "…"

- **Location:** pdf08, 406 occurrences. Examples: "Flash file-system write amplification and wear (t…", "RL114 Kernel Observability and Performance Engineer Mid…", and companies "…builds or hires for this sk…".
- **Fix:** wrap the text instead of truncating it, or use short titles of 60 characters or fewer.

### S0V1P3-L02: Portuguese pipeline text leaks into English content

- **Location:** pdf08 (28 lines) and pdf09 (163 lines). Examples:
  - "Aceite Vínculo primário em aberto. Anexar fonte atribuível" (C33 title).
  - "Fontes Berkeley" (C191).
  - "Autoria registrada" (pdf09 titles).
  - "· continuação;…" (pdf09 p. 80).
- **Fix:** strip the status and annotation text from titles, and translate or remove the rest.

### S0V1P3-L03: Footers and page counters disagree

- **Location:** pdf08 "page 348 … of 1040" vs pdf09 "page 2 … of 171" and pdf10 "of 20". The running header also varies: "Y1-X" (pdf08) vs "Y1-Xc" (pdf09).
- **Fix:** use one footer per file ("file k of 10, page n of m") plus the item ID, and one subject label.

### S0V1P3-L04: Escaped Markdown shows up in the PDF

- **Location:**
  - pdf08: "1\. Design", "\[M\]", "mini\_project", "R\&R".
  - pdf10: "---1. The problem" is fused onto the Convention paragraph (p. 2), and "\*collection\*" shows its asterisks.
- **Fix:** render the Markdown before export, or remove the escapes.

### S0V1P3-L05: Code skeletons lose their line breaks

- **Location:** pdf08 p. 349, the C165 code block. The docstring, `def` and loop run onto one line: `"""C165 … target: …""" def run_record_frontier_project_original(cfg):`.
- **Fix:** use a monospace block that keeps newlines. The docstring should not hold the garbage title (see C02).

### S0V1P3-L06: Words are split by hyphens

- **Location:** pdf08 ("PRQ-P35DQC- C08", "(p- bits,") and pdf10 ("Best- of-N", "242- task", "80%- retention").
- **Fix:** turn off hyphenation inside identifiers and compounds.

### S0V1P3-L07: Gate and rubric data is printed as prose tables

- **Location:** pdf08, section 3 of each item.
- **Problem:** the rubric "Pass at" column is always 80% of the points, which is redundant.
- **Fix:** print the points only, with the 80% rule once in the header. That saves about 6 lines per item × 31 items.
