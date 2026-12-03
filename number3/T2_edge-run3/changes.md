# Changes: edge_run3_state_improved.md vs "Edge run 3 state (2026-11-25)"

Original: Claude Docs project b1cff6fd-ad9f-4220-a210-fc29f4d074cc, tab "Tab 1", node dbaf370c-a2ee, rev 1 (read only, not edited). Later state: Drive `memory_claude8a.md` (1dI2zZZj4aRakGuoShCwSMZvFRvJ0UI1q), Save 10. Every original fact is kept; changes only add or restructure.

| ID | What | Why |
|---|---|---|
| E3-01 | Added a source line and a tag legend ([M], UNVERIFIED, SUPERSEDED). | Readers can trace the copy to the original and read the flags the same way. |
| E3-02 | Added a 5-bullet Summary at the top. | The original had no summary; the key results were spread over 9 sections. |
| E3-03 | Added "Goals for the next run" at the top, taken from the original next prompt. | The goals were only inside the next-prompt quote at the end. |
| E3-04 | Flagged the goals block "SUPERSEDED by run 7w": work is now Drive-only, add-only, on the AETHER run 7w set; edge goals 2 to 5 are not in later "Next" lists, so their status is unrecorded (still open, not done). | Context from Save 8 to Save 10; avoids implying the goals were completed. |
| E3-05 | Moved the "paste into claude/edge-continuation-session-*.md" instruction into its own "Where this state is saved" section and flagged it SUPERSEDED (Save 8: forget GitHub, Drive only; boot from memory_claude8a.md). | The boot and storage method changed after run 3. |
| E3-06 | Turned "Input and decision" into a table. | Easier to scan. |
| E3-07 | Added a note that run 2 figures (C2 22.3%, B 15.7%) are against baseline A while run 3 figures are against Pd. | Removes an apparent contradiction (22.3% vs 9.7% for C2). |
| E3-08 | Turned the G19b bullets into a comparison table (P vs A, Pd vs A, C2 vs Pd) with median, best, cells at or above 25%, notes. | The three comparisons were buried in prose; a table shows them side by side. |
| E3-09 | Added arXiv labels to SliceMoE and PagedMoE IDs. | Makes the IDs identifiable. |
| E3-10 | Added a note to ADR 0004: P is never the strongest baseline in this model, so the reference is Pd (or A where Pd loses). | "Strongest of A, P and Pd" read as if P could be the reference; section data show it cannot. |
| E3-11 | Clarified that "G19b closed" means closed in the model only, not measured. | The original says "no measured PASS" and "G19b closed" without linking them; this could be misread as a measured close. |
| E3-12 | Paper outline: bolded step labels, named HOBBIT and DynaExq IDs consistently, noted why P is left out of the setup arms. | Consistency; the omission of P was unexplained. |
| E3-13 | Turned Prices and rates into a table; split the re-quote into its own row; marked the 24 Nov PTAX UNVERIFIED in the status column. | Cleaner table; keeps the UNVERIFIED status visible. |
| E3-14 | Flagged the 1 Dec re-quote date "SUPERSEDED by run 7w (dates only)": the date has passed with no record; prices themselves are not replaced. | Today is after 1 Dec and the memory has no re-quote entry; the flag is scoped so prices are not wrongly treated as replaced. |
| E3-15 | Turned scenarios into a ranked EV table and minimum prices into a separate table. | The original mixed EV scenarios and price floors in one list. |
| E3-16 | Added a note that the 5 S1 buyer invitations are not the "5 applications" in later memory (those are job-application drafts from run 7v). | Prevents confusing two different "5" items across saves. |
| E3-17 | Turned scores into a security/performance table; noted that "down from 66" is read as the P1 store + C2 performance score. | The original split one item and a run-on line of six pairs; "down from 66" was ambiguous. |
| E3-18 | Turned Gaps into a status table, expanded "G9-G12" to G9, G10, G11, G12, named G2 as the RAM re-quote, noted G19 is "updated" (not stated as closed), listed gaps not mentioned (G1, G5, G8, G13). | "Updated: G19b closed (in the model), G19." was ambiguous about G19; the full gap set was implicit. |
| E3-19 | Flagged the project-doc write "SUPERSEDED by run 7w (project doc only)": the doc is now rev 67 (W1q2EVmWiPvF2Z6Cb7ed8r) with no record that run 3 was written in; later Gate PASS entries belong to later runs, not run 3. | Updates the target without claiming the run 3 write or gate was done. |
| E3-20 | Kept the original next prompt verbatim and flagged it SUPERSEDED by the Save 10 next-prompt format, with how to carry the edge task into it. | The boot instruction ("newest claude/edge-continuation-session-*.md") no longer matches the working rules. |
| E3-21 | Added section 13 "Later state" (run 7w: 5 volumes, 53 parts, 8,311 items, 6,388 price-free pages; O21/O22/O27 on run 7w defaults; O28-O31 done; Q-254 and REV-14 open; rules). | Gives the later context the flags refer to, marked as AETHER-line rather than edge measurements. |
| E3-22 | Numbered all sections and used consistent table formatting. | Clear structure for cross-references (e.g. "see section 5"). |

Not changed: every number, price, ID, score and gap label from the original. The original Claude Doc was not edited.
