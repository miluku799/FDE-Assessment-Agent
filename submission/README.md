# Submission: task 5a (Guided), rebuild the quiz agent

## What I built

`.claude/agents/assessment-designer.md`: the agent that writes each module's student quiz, instructor answer key and TA feedback pack. I wrote it from `specs/assessment-designer-spec.md` with help from Claude Code. Then I ran it on `intro-python-lists-hs` module 1 and improved it over four rounds until the checker showed no blocking findings and my hand check passed.

## Commits

| | Commit | What it is |
| --- | --- | --- |
| Before | `a93b9da` | Starter with the agent missing, plus `qa-report-before.md` |
| First agent | `4ef4f31` | First version of the agent, all agent tests pass |
| After | `caba9dc` | Final agent output (Round 4), checker 0 blocking |

Each round is its own commit in between (`Round 1` to `Round 4` in `git log`).

## Files in this folder

| File | What it is |
| --- | --- |
| `quiz-after.pdf` | The quiz the agent wrote, as a student sees it, copied unchanged from `dist/03-assessments/student/quiz-m01.pdf` |
| `qa-report-before.md` | Agent tests and checker before the change: 1 failing test, 3 blocking `MANIFEST-MISSING` |
| `qa-report-after.md` | Agent tests and checker after: 11 of 11 tests pass, 0 blocking, 1 known deck minor |
| `report.md` | The problem, what I changed, results with three hand-checked questions, what did not work, limits |
| `ai-usage.md` | How I used AI, and where I did not take its suggestion, and why |

## How to check it

    python3 -m unittest scripts/test_agents.py -v
    python3 scripts/check_package.py intro-python-lists-hs --through production --no-pdf
