# Edge continuation: run 3 state, 2026-11-25 (improved copy)

Source: Claude Docs artifact "Edge run 3 state (2026-11-25)" (project b1cff6fd-ad9f-4220-a210-fc29f4d074cc, tab "Tab 1", node dbaf370c-a2ee, rev 1). The original doc was read only and not edited. This copy keeps every original fact and only adds structure, clarifications and status flags. Later state comes from the project memory `memory_claude8a.md` (Save 10, Claude-8a).

Tags used below: **[M]** = modelled or simulated, not measured. **UNVERIFIED** = carried forward, not re-checked. **SUPERSEDED by run 7w: ...** = a later save replaces this item; the original text stays above the flag.

---

## 1. Summary

- No real traces have run (no `p1.csv`), so there is no measured PASS and nothing has been bought.
- In the synthetic routing model [M], the C2 arm beats the fair baseline Pd by a median 9.7% (best cell 15.9%, 0 of 32 cells at or above 25%). The 25% claim fails against a fair baseline.
- P1 is therefore framed as a replication of SliceMoE and PagedMoE with about a 10% gain; a replication paper outline is drafted.
- Commercial gate stays closed: 0 of 5 S1 buyer talks.
- Highest-EV scenario [M]: S1 + P1 paper, R$12,299. Buying the box now has negative EV (-R$5,491).

## 2. Goals for the next run (from the run 3 next prompt)

1. Save this run 3 state.
2. G2: full RAM re-quote (planned for 1 Dec 2026).
3. G6: Espacenet search (needs Chrome open on a computer).
4. If a real `p1.csv` arrives (arms A, Pd, B, C2; caches 512/1024/1536/2048 MB): compare C2 with the strongest baseline and decide buy or no-buy.
5. Report the S1 buyer-talk count; first commercial action is to send 5 invitations offering the Pro bundle at R$1,600.

> SUPERSEDED by run 7w: the later saves (Save 8 to Save 10) work Drive-only ("forget GitHub"), add-only, with no schedule dates, and the current work queue is the AETHER run 7w set (5 volumes, 53 parts, 8,311 items, 6,388 price-free pages). None of goals 2 to 5 appears in the memory's later "Next" lists, so their status after 25 Nov is not recorded; treat them as still open for the edge project, not as done.

---

## 3. Where this state is saved

Original instruction: paste this section into `claude/edge-continuation-session-2026-11-24.md`, or save it as `claude/edge-continuation-session-2026-11-25.md`. Earlier saves stay unchanged.

> SUPERSEDED by run 7w: since Save 8 (3 Dec 2026) the rule is "forget GitHub: no push, no access requests; Drive only". Sessions now boot from the Drive memory file (currently `memory_claude8a.md` in Drive folder "AETHER deep research 2026-12-03", folder 1LF_y1LdmySXOX-0j6GuOp4hAwSH4ovxO), with the repo restored from a git bundle if needed. A local `claude/edge-continuation-session-*.md` file may still exist, but it is no longer the boot source.

## 4. Input and decision

| Item | State at run 3 |
|---|---|
| Real traces (`p1.csv`) | Not received. Traces have not run. No measured PASS; nothing bought. |
| Run 2 state | Never saved to the project. Rebuilt from the chat; its simulation reproduced exactly: C2 22.3%, B 15.7%, 14 of 32 cells at or above 25%. |

Clarification: the run 2 figures are gains against plain baseline A. The run 3 figures in section 5 are against the fairer baseline Pd, which is why the C2 number drops from 22.3% to 9.7%. The two runs do not contradict each other.

## 5. G19b result: synthetic routing [M]

32 cells per comparison (the original does not break the cells down). All numbers are modelled.

| Comparison | Median | Best / range | Cells at or above 25% | Note |
|---|---|---|---|---|
| Pin-only P vs plain A | -13.1% | P worse in 32 of 32 cells | 0 | Beating P proves nothing. |
| Pin + delta Pd vs plain A | +7.1% | up to +33.5% at 2048 MB | not stated | Dj chose "Refine". Hot experts keep a pinned 2-bit copy; higher precision comes from separate 2-to-k delta objects. |
| C2 vs Pd | +9.7% | best cell +15.9% | 0 of 32 | Max 95% CI half-width 1.4 points. Pd ran inside `ut2/sandbox.sh` (no network, uid 65534). |

Conclusion:
- The 25% line fails against a fair baseline.
- P1 is a replication of SliceMoE (arXiv 2512.12990) and PagedMoE (arXiv 2611.03173) with about a 10% gain.
- Proposed ADR 0004: state the claim against the strongest of A, P and Pd. In this model P is never the strongest (worse than A in every cell), so in practice the reference is Pd, or A in any cell where Pd loses to A.

Clarification: "G19b closed" (section 10) means closed in the model only. It is not a measured result; the real-trace check in goal 4 is still needed.

## 6. Replication paper outline

1. **Question:** does bit-plane expert caching cut SSD bytes per token on a cheap CPU laptop?
2. **Prior art:** SliceMoE (2512.12990), PagedMoE (2611.03173), HOBBIT (2411.01433), DynaExq (2511.15015).
3. **Setup:** OLMoE-1B-7B on an 8 GB i5 laptop; arms A, Pd, B, C2; caches 512/1024/1536/2048 MB. (P is left out because it is dominated by A; see section 5.)
4. **Results:** bytes per token, perplexity EN/PT, tok/s, CV, ANOVA.
5. **Finding:** about 10% gain against a fair baseline, with the cache-size threshold.
6. **Release:** code under Apache-2.0, data under CC BY 4.0, Zenodo DOI.

## 7. Prices and rates

| Item | Value | Source / status |
|---|---|---|
| RAM Kingston KF560C40BBK2-32 | R$3,299.99 | Terabyte, out of stock (page opened). Pichau pages would not load. |
| RAM full re-quote | planned 1 Dec 2026 | Not recorded as done. |
| PTAX sell, 17 Nov 2026 | 5.7851 | rankia, page opened. |
| PTAX sell, 24 Nov 2026 | 5.8573 | Carried forward, UNVERIFIED. |
| PTAX sell, 25 Nov 2026 | not published yet | |

> SUPERSEDED by run 7w (dates only): the 1 Dec re-quote date has passed and the memory up to Save 10 has no record of it; the later rule "no schedule dates" (Save 6) applies to curriculum schedules, not to this quote, so the re-quote remains an open task without a date. The prices themselves are not replaced by anything later and stay as recorded.

## 8. Scenarios 19x19 v3 [M], ranked by EV

| Rank | Scenario | EV | Spread |
|---|---|---|---|
| 1 | S1 + P1 paper | R$12,299 | P10 3,714, P90 21,491 |
| 2 | S1 base | R$11,668 | |
| 3 | S1 pessimistic | R$3,894 | |
| 4 | P1 paper | R$3,251 | |
| 5 | Buy box now | -R$5,491 | |

Minimum prices:

| Offer | Minimum |
|---|---|
| Consulting | R$100/h |
| Report | R$1,200 (Brent break-even R$669.25) |
| Seat | R$160 |
| Pro bundle | R$1,600 |

## 9. S1 buyer talks

- 0 of 5. The commercial gate stays closed.
- First action: send 5 invitations offering the Pro bundle at R$1,600.

Clarification: these 5 buyer invitations are not the same as the "5 applications" in the later memory (Save 5 onward), which are job-application drafts from run 7v (`run7v/jobs/applications_5.md`). Neither save records the buyer invitations as sent.

## 10. Scores (security / performance) [M]

| Component | Security | Performance |
|---|---|---|
| P1 store + C2 arm | 80 | 58 (down from 66) |
| Sandbox | 80 | 84 |
| Box | 78 | 62 |
| Pi Vault | 70 | 45 |
| P4 | 88 | 60 |
| LC-045 | 84 | 52 |
| LC-051 | 90 | 58 |

Clarification: "down from 66" is read as the performance score of P1 store + C2 dropping from 66 to 58 after the fair-baseline result; the original does not say which score fell.

## 11. Gaps

| Status | Gaps |
|---|---|
| Updated this run | G19b (closed in the model only, see section 5); G19 (updated; the original does not say closed) |
| Open | G2 (RAM re-quote), G3, G4, G6 (Espacenet; needs Chrome on a computer), G7, G9, G10, G11, G12, G14, G15, G17, G18 |
| Human-only | G16 |
| Not listed in this save | G1, G5, G8, G13 |

Not done this session: the closing gate check and the project-doc write (voice call).

> SUPERSEDED by run 7w (project doc only): the project doc is now at rev 67 (doc W1q2EVmWiPvF2Z6Cb7ed8r, section "Claude-8a"). The memory does not say whether this run 3 state was ever written into it, so the run 3 doc write should be treated as still not done. Later sessions report Gate PASS for their own runs (Save 5, Save 6), but there is no record of the run 3 closing gate check itself.

## 12. Next prompt (original)

"/ultimatet2 Edge Project phase 2, run 4. Input: [p1.csv from real traces, arms A, Pd, B, C2, caches 512/1024/1536/2048] or 'traces not run yet'. Gates: key. Focus: save run 3 state, G2 (RAM re-quote 1 Dec), G6 (Espacenet with Chrome open). Boot from the newest claude/edge-continuation-session-*.md. If there is a CSV, compare C2 with the strongest baseline and decide buy or no-buy. Report the S1 buyer-talk count."

> SUPERSEDED by run 7w: the current next prompt (Save 10) is "Claude-<next>: read memory_claude8a.md (Drive folder 'AETHER deep research 2026-12-03'; restore the repo from yih_claude8a.gitbundle if needed). Forget GitHub. Doc is at rev 67. Task: <your task>. Add only." To resume the edge work, put the edge task from the original prompt above into "<your task>" and drop the "boot from claude/edge-continuation-session-*.md" step.

---

## 13. Later state (from memory Save 10, 3 Dec 2026), for reference

Added for context; it belongs to the AETHER curriculum line, not to the edge measurements above.

| Item | State |
|---|---|
| Complete set | Run 7w: 5 volumes, 53 parts, 8,311 items, 6,388 price-free pages. All 8 run 7 folders (7p to 7w) done. |
| O21, O22, O27 | Work under the run 7w defaults. |
| O28 | Done: 892 VERIFIED titles on 1,784 cards in 19 rebuilt files; 3,413 pages. |
| O29 | Done: XP03-6 merged into XP01-6; Y4-X 54 items, 0% near-dup; 53 of 53 parts pass. |
| O30 | Done: run-7w ACCEPT confirmed (6/6 x4 vs 0/6; needs scipy). |
| O31 | Done: 2611.34039 prototype FAIL on the scout rule (win20 37.0%, 95% 34.9-39.1%, needs 80%). |
| Open | Q-254, REV-14. Dj decides the Y2-6b PDF split; Dj sends the 5 applications. |
| Rules | Drive only (forget GitHub), add only, no schedule dates, Dj's order of work first. |
