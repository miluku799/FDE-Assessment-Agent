# Report: rebuilding the assessment-designer agent (task 5a, Guided)

## The problem

The starter repo was missing `assessment-designer`, the agent that writes each module's student quiz, instructor answer key and TA feedback pack. Before my change, one agent test failed (`test_exactly_the_expected_agents`) and the checker reported 3 blocking `MANIFEST-MISSING` findings for the three quiz files.

## What I changed

I wrote `.claude/agents/assessment-designer.md` from the spec, the three templates and the checker code, then improved it over four rounds. I never edited the quiz, key or TA pack by hand. Every change went through the agent's instructions and a rerun.

| Round | What I saw | What I changed in the agent |
| --- | --- | --- |
| 1 | Checker clean, but the quiz had 10 items. The syllabus quiz contract asks for 8. My own rule ("exactly 10 items, 5/3/2") caused this. | Take the item count and difficulty mix from the syllabus contract, with 10 items (5/3/2) only as a fallback. |
| 2 | Three other lines still assumed 10 items. After the rerun: 0 blocking, but two `HEADING-CASE` minors in the key, because open items had the whole model answer in the `## QN - Answer:` heading. | Removed every 10-item assumption. Open-item answers in key headings are now a short phrase (8 words or fewer, no full stop), with the full answer in the body. |
| 3 | Checker clean. My hand check of the PDF found problems the checker cannot see: options A to D ran together on one line, the transfer item only renamed the capstone list, the intro said "one correct answer unless stated", the ungraded note was ambiguous, the quiz contained a note meant for the author, and open items had no marking guide. | Blank line between options; exact wording for the intro and the ungraded note; transfer must change the problem, not just the names; every quiz sentence is written for a high school student; open items get full, partial and no credit lines. Where the templates use the old wording, the agent's rules win. I did not edit the templates. |
| 4 | Final run. All six fixes are visible in the PDF. | None. |

## Results

- Agent tests: 11 of 11 pass (before: 10 of 11).
- Checker: 0 blocking, 1 minor (before: 3 blocking, 1 minor). The minor is the known `HEADING-CASE` false positive in the deck, owned by deck-writer.
- No `QUIZ-*`, `KEY-*`, `WALL-LEAK` or `TA-ANSWER-LEAK` findings.
- The quiz has 8 items, matching the syllabus contract.

### Hand check: three questions from the final quiz

**Q8 (transfer, stretch). Good.** I worked the program out by hand. Removing "Math sheet" drops only the first of the two copies, appending gives four tasks, the last task is "Read chapter 4", and the numbered lines run 1 to 4. This matches the key's six output lines. It is real transfer: duplicates and a last-task line that must survive later additions are not in the capstone. Hard but fair for a high school student, and every tool it needs was taught.

**Q7 (multiple choice). Good, one weak explanation.** B is correct: starting the counter at 1 prints 1 to 4. I checked option C (moving the add-one line above the loop prints 1 on every line), and the key explains it correctly. The key's note on D is inaccurate: it says `number` would hold song titles, but with `for number in songs:` the name `song` is no longer set by the loop, so the line would raise a `NameError`.

**Q5 (judgement, open). Real flaw.** The item's requirement only says the program must print `Songs: 4` and `First song: Sunrise Walk` with no error. The key gives no credit for changing the list to match the typo, because "the specification fixes the four starting titles". That rule is not in the item, so a student who follows the item as written could be marked down unfairly. Also, the stem already states the conclusion (ValueError on line 3, nothing printed), so a student can earn most of the marks by restating it.

## What did not work

- My first rule, "exactly 10 items", conflicted with the syllabus. I fixed a count instead of reading it from the source of truth.
- Fixing one line was not enough: the 10-item assumption was in four places. Rules repeated in the self-check must change together.
- Q5 still has the flaw above. The next agent change would be: "The key may only use requirements stated in the item" and "The stem must not state the conclusion the item asks the learner to reach."

## Limits

- The checker does not check the syllabus quiz contract, the PDF layout, whether the transfer item is real transfer, or whether the key only uses rules stated in the item. Most of what went wrong passed the checker, so the agent's own self-check and a human read are still needed.
- The syllabus asks for captured output in the judgement item, but the starter was never run. The agent labels the output as worked out by hand instead of inventing tool output, and reported this under GAPS. A human needs to decide whether that is acceptable.
- I checked three questions by hand, not all eight, and tested one module of one course.
- Setup note: the project's hooks call `python`, which does not exist on macOS by default. I linked `python` to `python3` so the hooks, including the write guard, actually run.
