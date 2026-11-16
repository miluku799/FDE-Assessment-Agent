---
course: intro-python-lists-hs
stage: 03-assessments/instructor
module: 01
author: assessment-designer
date: 2026-11-16
outcomes: LO-1, LO-2, LO-3, LO-4, LO-5
---

# Instructor key: quiz-m01

Instructor only. Never copy into the student tree.

Human grading only. Q7 and Q8 are open items and need a person to read them. No output in the quiz is a captured run (QA-4 waived, SP-U1): Q5 and Q7 show results worked out by hand.

## Q1 - Answer: B

- A: A student choosing this thinks counting starts at 1, so the first item is index 1.
- **B is correct.** The first item has index 0 (SP-1.1).
- C: A student choosing this thinks the last index equals the count, and also confuses first with last. An index equal to the length raises `IndexError` (SP-1.2, SP-1.3).
- D: A student choosing this thinks an index is passed like a function argument with round brackets.

## Q2 - Answer: C

- A: A student choosing this thinks Python clamps an out of range index to the last item instead of raising an error.
- B: A student choosing this thinks the last index equals the count, because the first index is 1 (SP-1.2, SP-1.3).
- **C is correct.** Four items give `len(songs)` of 4, indexes 0 to 3, and index 4 raises `IndexError` (SP-1.2, SP-1.3).
- D: A student choosing this thinks a missing item quietly gives `None` instead of an error.

## Q3 - Answer: A

- **A is correct.** `append()` changes `songs` in place and returns `None`, so `result` is `None` and `len(songs)` is 5 (SP-1.4).
- B: A student choosing this thinks `append()` returns the item it added.
- C: A student choosing this thinks `append()` returns the new list, the misconception from the source pack (SP-1.4).
- D: A student choosing this thinks the method returns the change and leaves `songs` untouched, so the count stays at 4.

## Q4 - Answer: D

- A: A student choosing this thinks `remove(1)` deletes the first song, counting from 1.
- B: A student choosing this thinks `remove()` takes a position, because `songs[1]` uses the same shape (SP-1.5).
- C: A student choosing this thinks a delete that matches nothing is harmless and silent (SP-1.5).
- **D is correct.** `remove()` matches by value, nothing in the list equals the number 1, so `ValueError` is raised and the list is unchanged (SP-1.5, SP-0.6).

## Q5 - Answer: B

- A: A student choosing this thinks the fix is to change the list to match the typo. The requirement fixes the four titles, so the call must change.
- **B is correct.** The error at line 3 shows `remove()` found no item equal to "Blue Windows". Lines 4 and 5 never ran, so the result says nothing about them (SP-1.5, SP-0.6).
- C: A student choosing this thinks the error line is the one before the failing call, or that the missing count points at `append()`. Line 2 ran without error.
- D: A student choosing this thinks one error spoils the whole file, so every line is wrong. The error names one line.

Source of truth: a written specification (the lab's expected-output block and the four starting titles).
Requirement quoted from the item: "After one song is added and "Blue Window" is removed by name, four songs remain, and the program ends with no error."
Boundary check: The name "Blue Windows" is one letter off, so it matches nothing and fails. The exact title "Blue Window" matches the first item and passes, leaving four songs.

## Q6 - Answer: C

- A: A student choosing this thinks the loop variable holds the index.
- B: A student choosing this thinks the loop variable is a pass counter.
- **C is correct.** The loop variable holds each item in list order, and the second item is "Blue Window" (SP-1.6).
- D: A student choosing this thinks `song` is set once and never changes.

## Q7 - Answer: The output fails the requirement. It proves the loop visits every song once, in list order, with the right titles. It does not prove the loop is wrong: only the counter start is wrong.

Model answer: The numbers run 0 to 3, but the requirement says 1, 2, 3, 4, so the output fails. It proves `for song in songs` gives each item in order, and that the counter goes up once per pass. It does not prove the list or the loop is at fault. Starting the counter at 1 and adding one after the print gives 1 to 4 (SP-1.6, SP-1.1).

Source of truth: a written specification (the lab's expected-output block, and the requirement stated in the item).
Requirement quoted from the item: "The playlist prints one line per song, in list order, and the numbers run 1, 2, 3, 4."
Boundary check: The first number printed is 0, which is below the range that starts at 1, so the output fails. A first number of 1 passes. The last number printed is 3, but the range must end at 4, so the range is not met at either end.

## Q8 - Answer: Program builds the list, appends, removes by name, prints the count and first task, then a numbered loop. Output is five lines. Last valid index is 2.

Model program, one line per statement: `tasks = ["Read chapter 4", "Math sheet", "Essay draft"]`, `tasks.append("Science report")`, `tasks.remove("Math sheet")`, `print("Tasks:", len(tasks))`, `print("First task:", tasks[0])`, `number = 1`, `for task in tasks:` with the body `print(number, task)` then `number = number + 1`. Other counter names and labels are fine.

Expected output, worked by hand:

```text
Tasks: 3
First task: Read chapter 4
1 Read chapter 4
2 Essay draft
3 Science report
```

The list has three items at the end (three, plus one, minus one), so the last valid index is 2 (SP-1.1, SP-1.3, SP-1.4, SP-1.5, SP-1.6). Accept any label wording if the count, first item, and numbers 1 to 3 match.

What a learner who pattern-matched the capstone would answer instead: a count of 4 and numbers running to 4, copied from the playlist, or a last valid index of 3.
