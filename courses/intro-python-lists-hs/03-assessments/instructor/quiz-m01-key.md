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

- A: A student choosing this thinks the first item has index 1, because people count from one in daily life (SP-1.1).
- **B is correct.** The first item has index 0, so `songs[0]` is "Sunrise Walk" (SP-1.1).
- C: A student choosing this thinks `len()` gives a position, but it returns the count of items, 4 (SP-1.3).
- D: A student choosing this guesses that a list has a `first()` method, but the course never uses one and the list methods do not include it (SP-0.3).

## Q2 - Answer: C

- A: A student choosing this counts positions from one, so thinks the last index equals the count (SP-1.1, SP-1.2).
- B: A student choosing this thinks `len()` and the last index are the same number, so mixes up count and position (SP-1.3).
- **C is correct.** `len(songs)` is 4, the last valid index is `len(songs) - 1`, which is 3, and index 4 does not exist so Python raises `IndexError` (SP-1.2, SP-1.3).
- D: A student choosing this thinks a missing index quietly gives `None` instead of stopping with an error (SP-1.2).

## Q3 - Answer: A

- **A is correct.** `append()` changes `songs` in place, so `len(songs)` is 5, and it returns `None`, so `result` holds `None` (SP-1.4).
- B: A student choosing this thinks `append()` gives back the new list, the misconception behind `Newlist = List.append(7)` (SP-1.4).
- C: A student choosing this thinks that assigning the result to a variable stops the list from changing, or that `None` means nothing happened (SP-1.4).
- D: A student choosing this thinks `append()` returns the item it added (SP-1.4).

## Q4 - Answer: D

- A: A student choosing this thinks `remove(2)` removes by position, like `songs[2]` (SP-1.5).
- B: A student choosing this thinks `remove()` takes a position and counts from one (SP-1.5, SP-1.1).
- C: A student choosing this thinks a delete that matches nothing is harmless and quietly does nothing (SP-1.5).
- **D is correct.** `remove()` matches by value, not by position. No item equals 2, so Python raises `ValueError` and the program stops at that line (SP-1.5, SP-0.6).

## Q5 - Answer: No, it stops with a ValueError

Model answer: The output does not meet the requirement. The requirement asks for `Songs: 4` and `First song: Sunrise Walk` with no error, and the run prints nothing and stops with a `ValueError` on line 3. The output shows three things: the error type is `ValueError`, line 3 (the `remove()` line) is where Python stopped, and the two `print()` lines on lines 4 and 5 never ran because an error ends the run at the failing line. The cause is that `"Blue Windows"` has an extra `s`, so no item in the list equals it (SP-1.5). The output does not show the exact wording of the error message (SP-U1), whether lines 4 and 5 would print the right text, or whether the fix belongs in the name or the list. The specification fixes the four starting titles, so the fix is to correct the name in `remove()`, not to change the list.

Source of truth: a written specification (the class's requirement as stated in the item, matching the lab's expected-output block).
Requirement quoted from the item: "Running the program below must print `Songs: 4` and `First song: Sunrise Walk`, and it must end with no error."
Boundary check: The name must match an item exactly. `"Blue Windows"` differs by one letter, so it fails. With `"Blue Window"` the program would add one song, remove one, print `Songs: 4` and `First song: Sunrise Walk`, and meet the requirement.

Full credit: States that the output does not meet the requirement. Names `ValueError` and line 3 as where it stopped. Says the print lines did not run because the error stopped the program. Says what the output does not show (the other lines' correctness, or the exact message text) and links the cause to the name not matching the list item.
Partial credit: Says it does not meet the requirement and names the error or the line, but misses either the reason the prints are missing or what the output does not show. Also partial: gives the right cause but does not say what is not shown.
No credit: Says it meets the requirement, or says only "there is an error" with no error type, line, or cause. Also no credit for proposing to change the list to match the typo.
Alternative methods: A learner who says the fix is to add an `if` check earns partial credit at most, because conditionals are out of scope and the spec says to fix the name. A learner who names the fix but not what is not shown earns partial credit.

## Q6 - Answer: C

- A: A student choosing this thinks the loop variable holds each index, as in loops that count from 0 (SP-1.6).
- B: A student choosing this thinks the loop variable counts from one, as in a numbered list (SP-1.6).
- **C is correct.** A `for` loop over a list gives the loop variable each item, in list order, not each index (SP-1.6, SP-0.5).
- D: A student choosing this thinks the name after `for` is printed as text, not as a variable that holds each item (SP-1.6).

## Q7 - Answer: B

- A: A student choosing this thinks swapping the order of the printed values changes the numbers, so mixes up order and value.
- **B is correct.** The counter starts at 0 and goes up after the print, so it shows 0 to 3. Starting at 1 and keeping the add-one line after the print gives 1 to 4, which matches the lab's expected-output block (SP-1.1, SP-1.6).
- C: A student choosing this thinks one add-one line anywhere is enough, but placed above the loop it runs once, so every line shows 1.
- D: A student choosing this thinks the loop variable can be the number, but with this loop `number` would hold song titles (SP-1.6).

## Q8 - Answer: Code using len minus one for last task

Model answer:

```python
tasks = ["Math sheet", "Essay draft", "Lab report", "Math sheet"]
tasks.remove("Math sheet")
tasks.append("Read chapter 4")
print("Tasks:", len(tasks))
print("Last task:", tasks[len(tasks) - 1])
number = 1
for task in tasks:
    print(number, task)
    number = number + 1
```

The six lines printed, in order:

```text
Tasks: 4
Last task: Read chapter 4
1 Essay draft
2 Lab report
3 Math sheet
4 Read chapter 4
```

Why: `remove()` drops only the first matching "Math sheet", so the second one stays (SP-1.5). `append()` adds to the end (SP-1.4). The count is 4. The last valid index is `len(tasks) - 1`, which is 3 (SP-1.2, SP-1.3). The counter starts at 1 and goes up after the print (SP-1.6).

What a learner who pattern-matched the capstone would answer instead: Prints `tasks[0]` for the last task or starts the numbers at 0, and often thinks `remove()` drops both "Math sheet" items.

Full credit: A working program with `remove("Math sheet")`, `append("Read chapter 4")`, `len(tasks)`, a last-task expression that uses `len(tasks) - 1` (or `tasks[-1]`), and a numbered loop starting at 1. The six lines match the model, including the second "Math sheet" still in the list.
Partial credit: The program is mostly right but has one fault, such as a hard-coded index for the last task (`tasks[3]`, which fails the "must still show the last task" condition), a counter that starts at 0, or one wrong output line. Also partial: correct code but the six printed lines wrongly show both "Math sheet" items removed.
No credit: Uses `tasks[0]` for the last task, uses `remove()` with a position, prints the result of `append()`, or has no numbered loop.
Alternative methods: `tasks[-1]` for the last task earns full credit, because it is valid Python and gives the right line. Hard-coding `tasks[3]` earns partial credit because it ignores the later-additions condition. `enumerate(tasks, start=1)` or `range()` earns partial credit at most, because both are out of scope for this course. Any other counter name or design that gives the same output earns full credit.
