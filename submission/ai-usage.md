# How I used AI

## Tools

- **Claude Code** in the repo: to read the spec, templates and checker and list the rules, to draft the agent file, to apply each round of edits, to run the agent tests, and to run the agent itself.
- **Claude (chat)**: as a step-by-step guide for setup and git, and as a second reviewer of the agent drafts, the checker output and the final quiz.

## How I split the work

The AI did the reading and drafting. I made the decisions and checked the results:

- I had Claude Code list every rule and mark which ones the checker enforces. The rules it does not enforce became explicit instructions and self-check steps in the agent.
- I gave the drafting prompt the decisions I had made: a fixed difficulty mix at first, the leak rule stated plainly with the reason, a self-check before the report, holding an item under GAPS instead of guessing, and following the templates for the `stage` field where `STYLE.md` disagrees.
- After each run I ran the free checks myself in the terminal and read the output before deciding what to change.
- I did the hand check of the final quiz and key myself, working the code out by hand.

## Where I did not take the AI's suggestion

The first draft told the agent to search the student quiz for the word `key` and remove every hit, as a leak check. I rejected this. This is a Python course, and `key` is a normal word in quiz content (for example `sorted(key=len)` or a dictionary key), so the rule would make the agent damage good questions. I changed it to search only for the markers the checker actually treats as a leak: `instructor/`, `quiz-m01-key`, `ta-feedback` and `instructor key`.

Two smaller ones:

- After Round 1, Claude Code suggested sending the change back through Gate 1 and Gate 2. This is a practice exercise, not a republish, so I told it not to touch any gate or `APPROVALS.md`.
- In Round 4 it suggested also editing the templates, because they still contained the old wording. I kept the templates unchanged, because they are inputs to the task, and put the precedence rule in the agent instead. That way the result shows what the agent does, not what changed in its inputs.

## Where the AI was wrong or incomplete

- My own first rule, "exactly 10 items", which the AI wrote in as asked, conflicted with the syllabus. Neither the AI nor the checker caught this before the run. Claude Code noticed it only while reviewing the output.
- When I asked it to fix the 10-item rule in two places, it found two more places that still assumed 10 items. Checking for related lines, not just the ones named, was useful.
