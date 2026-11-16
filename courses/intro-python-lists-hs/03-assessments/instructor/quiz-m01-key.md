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

Grading is done by a human. Predict and reflect answers are never graded for being right.

## Q1 - Answer: C

- A: A student choosing this thinks counting starts at 1, so the first song sits at index 1 (SP-1.1). It returns Blue Window.
- B: A student choosing this thinks the last index equals the count, or confuses an index past the end with the first item (SP-1.2).
- **C is correct.** The first item is zero steps from the start, so its index is 0 (SP-1.1).
- D: A student choosing this thinks `len()` returns the first song. It returns the number of items, which is 4 (SP-1.3).

## Q2 - Answer: B

- A: A student choosing this thinks the count of four is also the last index, so index 4 is the last song (SP-1.2, SP-1.3).
- **B is correct.** A four-item list has indexes 0 to 3, and an index that does not exist raises `IndexError` (SP-1.2).
- C: A student choosing this thinks a missing index quietly gives `None`, as a method with no result does (SP-1.4). Python does not do that for indexes.
- D: A student choosing this mixes up the two errors. `ValueError` belongs to `remove()` finding no match (SP-1.5).

## Q3 - Answer: D

- A: A student choosing this thinks `append()` hands back the new list, so `result` holds it (SP-1.4). Also thinks `songs` is unchanged, which is wrong.
- B: A student choosing this knows `append()` returns `None` but thinks a method that returns nothing changes nothing.
- C: A student choosing this thinks `append()` returns the item it added.
- **D is correct.** `append()` changes the list in place and returns `None` (SP-1.4, SP-0.6).

## Q4 - Answer: A

- **A is correct.** The loop variable holds each item in list order, so pass one holds "Sunrise Walk" (SP-1.6, SP-0.5).
- B: A student choosing this thinks the loop variable counts positions from 0 (SP-1.6).
- C: A student choosing this thinks the loop variable counts passes from 1, which is the numbering the learner must build with a counter.
- D: A student choosing this thinks the loop variable is the list itself, not one item.

## Q5 - Answer: C

- A: A student choosing this thinks `len()` gives the last index of the starting four items, 3, or loses one song.
- B: A student choosing this forgets that `remove()` deleted an item, so counts 4 plus 1 (SP-1.5).
- **C is correct.** Four songs, plus one from `append()`, minus one from `remove()`, leaves four. `len()` counts items (SP-1.3, SP-0.6).
- D: A student choosing this adds both changes, thinking `remove()` also adds an item or that both calls grow the list.

## Q6 - Answer: B

- A: A student choosing this thinks `remove()` takes a position, as `songs[1]` does (SP-1.5). This is the hypothesis in the source pack misconceptions table.
- **B is correct.** `remove()` matches by value with equality. No item equals the number 1, so Python raises `ValueError` (SP-1.5, SP-0.6).
- C: A student choosing this thinks counting starts at 1 for `remove()`, so item number 1 is the first song.
- D: A student choosing this thinks a `remove()` with no match is harmless and Python ignores it (SP-1.5).

## Q7 - Answer: It proves the loop visits all four songs in list order. It does not meet the requirement, because the numbers run 0 to 3, not 1 to 4.

Source of truth: a written specification, the lab's expected-output block.
Requirement quoted from the item: "the numbers must run 1 to 4".
Boundary check: the first printed number is 0, which is below 1, so the output fails the requirement. The last number, 3, also falls short of 4. A counter that starts at 1 and goes up after the `print()` line prints 1 to 4 and passes. The hand trace is the same as the deck's slide 17 case "start 0, add after print".

What a full answer covers:

- Proves: the loop gives each song once, in list order (SP-1.6), the four song names are the four expected ones, and the counter goes up by one per pass.
- Does not prove: that the file passes. The numbering breaks the spec. It also says nothing about the `Songs:` line, the `First song:` line, or whether extra lines such as `setup ok` appear, because those are not in this output.
- Fix, for discussion: start the counter at 1 and keep the add-one line after the `print()` line (SP-1.7 explains why a default start of 0 is common).

Partial credit guidance: a learner who says only "it is wrong, start at 1" earns the verdict but not the proves and does not-prove parts.

## Q8 - Answer: D

- A: A student choosing this thinks the list should match the `remove()` line. The specification fixes the starting titles, so the list is the side that must stay (SP-1.5).
- B: A student choosing this thinks removing the failing line fixes the error. It leaves five songs, which breaks the spec.
- C: A student choosing this thinks the error only matters for the lines below it. Python still stops at the `remove()` line, so the program does not run to the end.
- **D is correct.** The title in the list is "Blue Window", and `remove()` needs an exact match, so correct the name in the `remove()` line and leave the list alone (SP-1.5, SP-0.6).

## Q9 - Answer: C

- A: A student choosing this thinks one leftover check line is harmless. The end state says the six lines and nothing else.
- B: A student choosing this thinks counting from 0 matches index counting, so numbering can start there (SP-1.1, SP-1.7). The spec says 1 to 4.
- **C is correct.** The name of a counter does not change the output. Starting at 1 and adding after the `print()` line gives 1 to 4, and the lab says other counter designs are fine if the output matches.
- D: A student choosing this thinks adding first is the same as adding after. The first line would print 2 and the last 5.

## Q10 - Answer: a program that appends, removes by name, and prints `Tasks: 3`, `First task: Read chapter`, then three numbered lines

Model answer:

```python
tasks = ["Read chapter", "Math sheet", "Essay draft"]
tasks.append("Science quiz")
tasks.remove("Math sheet")
print("Tasks:", len(tasks))
print("First task:", tasks[0])
number = 1
for task in tasks:
    print(number, task)
    number = number + 1
```

Output: `Tasks: 3`, `First task: Read chapter`, `1 Read chapter`, `2 Essay draft`, `3 Science quiz`. Three tasks, plus one from `append()`, minus one from `remove()`, leaves three. The wording of the label text may differ if the output is consistent. Accept any counter name and any equivalent design that prints 1 to 3.

What a learner who pattern-matched the capstone would answer instead: Songs: 4 with song titles, or a count of four, because they copy the capstone's numbers instead of tracing the new list.

Rubric for human grading: the file appends to the end (SP-0.6), removes by exact name (SP-1.5), puts both changes above the lines that print, reads the first task by index 0 (SP-1.1), counts with `len()` (SP-1.3), and starts the counter at 1 and adds after the print (SP-1.6).
