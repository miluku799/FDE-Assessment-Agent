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

## Q1 - Answer: B

- A: A student choosing this thinks counting starts at 1, so the first song sits at index 1. That line prints `Blue Window` (SP-1.1).
- **B is correct.** The first item is zero steps from the start, so its index is 0 (SP-1.1).
- C: A student choosing this thinks the count from `len()` names the first song. It prints 4 (SP-1.3).
- D: A student choosing this thinks the index equals the count. Index 4 does not exist in a four-item list and raises an `IndexError` (SP-1.2).

## Q2 - Answer: C

- A: A student choosing this thinks indexes run from 1 to the count, so the last index is 4 and index 4 holds the fourth song. Index 0 is the first item (SP-1.1, SP-1.2).
- B: A student choosing this thinks an index that does not exist returns `None`, as if the value were empty. Python stops with an `IndexError` instead (SP-1.2).
- **C is correct.** Four items give a count of 4 and indexes 0 to 3, so the last index is the count minus one. Index 4 does not exist and raises an `IndexError` (SP-1.2, SP-1.3).
- D: A student choosing this thinks the count and the last index are the same number, so a four-item list counts to 3. `len()` counts items and gives 4 (SP-1.3).

## Q3 - Answer: D

- A: A student choosing this thinks `append()` leaves the original list alone and hands back a new, longer list. It changes `songs` in place (SP-1.4).
- B: A student choosing this thinks `append()` returns the item it added and does not change the list. It changes the list and returns nothing (SP-1.4).
- C: A student choosing this thinks `append()` changes the list and also returns it, so assigning the result keeps the list. This is the forum misconception where the learner got `None` after assigning the result (SP-1.4).
- **D is correct.** `append()` adds the item at the end of `songs` and returns `None`, so `x` holds `None` (SP-1.4, SP-0.6).

## Q4 - Answer: A

- **A is correct.** `remove()` matches by value, not position, and compares each item with the number 1 using equality. No item equals 1, so Python raises a `ValueError` and stops (SP-1.5, SP-0.6).
- B: A student choosing this thinks `remove(1)` deletes position 1, because `songs[1]` uses a number in the same shape. `remove()` takes a value (SP-1.5, hypothesis in the misconceptions table).
- C: A student choosing this thinks the number counts from 1 in everyday style, so 1 means the first song. Both the position idea and the counting habit are wrong here (SP-1.5, SP-1.1).
- D: A student choosing this thinks removing something that is not there is harmless and Python skips it. Python raises a `ValueError` and the program stops at that line (SP-1.5).

## Q5 - Answer: B

Source of truth: a written specification.
Requirement quoted from the item: "The four starting titles stay as written in the list, and the finished program ends with four songs and no error."
Boundary check: `remove()` needs an exact match. `Blue Windows` (one extra letter) fails, and `Blue Window` (identical to the list item) passes. Count after the fix: five items minus one is four, which meets "four songs".

- A: A student choosing this thinks the failing line is the index line and the error type is `IndexError`. Index 0 is valid on a four-item list, so line 5 does not fail (SP-1.1, SP-1.2).
- **B is correct.** `remove()` finds no item equal to `Blue Windows`, so it raises a `ValueError` at line 3. The specification fixes the titles, so the fix is to the name in `remove()` and not to the list (SP-1.5, SP-0.6). The message wording is deliberately not shown (SP-U1).
- C: A student choosing this thinks the list should change to match the typo. The requirement says the starting titles stay as written, so the list is right and the name is wrong.
- D: A student choosing this thinks the print lines run before the error. They sit below line 3 and Python stops at the failing line, so nothing prints (SP-1.5). Lab Step 3 and the debrief name this prediction.

## Q6 - Answer: C

- A: A student choosing this thinks the loop variable counts positions from 0, so the second pass gives 1. The loop hands over items, not indexes (SP-1.6).
- B: A student choosing this thinks the loop variable counts the passes. It holds the current item (SP-1.6).
- **C is correct.** The `for` loop gives the loop variable each item in list order, so the second pass holds the second item, `Paper Planes` (SP-1.6, SP-0.5).
- D: A student choosing this thinks the loop variable keeps the first item and does not change. It takes the next item on every pass (SP-1.6).

## Q7 - Answer: Runs fine but starts at 0

Source of truth: a written specification.
Requirement quoted from the item: "The numbered lines must run from 1 to 4, one line per song, in list order."
Boundary check: the first number must be 1, so a first line numbered 0 fails. The last number must be 4, and 3 falls short. A counter that starts at 1 and goes up after the print passes with 1 to 4.

Model answer: The output proves the loop visited every song once, in list order, with no error and no skipped song. It does not prove the numbering is right. It fails the requirement, because the numbers run 0 to 3 and the specification says 1 to 4. A run with no error is not a pass. The counter should start at 1 and still go up after the print (SP-1.6, SP-1.1).

What a weak answer does: says it passes because the program runs and lists all four songs. Or says the loop is wrong, when the counter start is the fault.

## Q8 - Answer: Same steps applied to task names

What a learner who pattern-matched the capstone would answer instead: copies `playlist.py` with `songs` and `Songs:` text, or removes by position, or starts the counter at 0.

Model answer, one acceptable version:

```python
tasks = ["Math worksheet", "Read chapter 3", "Science report"]
tasks.append("History essay")
tasks.remove("Read chapter 3")
print("Tasks:", len(tasks))
print("First task:", tasks[0])
number = 1
for task in tasks:
    print(number, task)
    number = number + 1
```

Output worked out by hand:

```text
Tasks: 3
First task: Math worksheet
1 Math worksheet
2 Science report
3 History essay
```

Accept any counter name. The count is 3 because three items plus one added minus one removed gives three. The append and remove lines must sit above the print lines (lab Step 2 and slide 8). The remove must use the name, not a position (SP-1.5). The index for the first task is 0 (SP-1.1). The counter starts at 1 and goes up after the print. Using `enumerate()` or `range()` is out of scope in this course, so do not credit it as the intended method, but the output is what the specification checks. The spelled-out label text, `Tasks:` and `First task:`, is part of the task as written.
