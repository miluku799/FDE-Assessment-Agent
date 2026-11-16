---
course: intro-python-lists-hs
stage: 03-assessments/student
module: 01
author: assessment-designer
date: 2026-11-16
outcomes: LO-1, LO-2, LO-3, LO-4, LO-5
---

# Quiz: Build playlist.py, a numbered playlist you can add to and remove from

Answer every question. Multiple choice questions have one correct answer unless stated.

Most questions use the class playlist from the lab. In `playlist.py`, the list `songs` starts as `["Sunrise Walk", "Blue Window", "Paper Planes", "Night Bus"]`. An index is an item's position in a list. A method is a function you call with a dot after the list, such as `songs.append("x")`.

No output in this quiz comes from a real run. Where a question shows output, it is worked out by hand from the code shown.

## Question 1

<!-- item: Q1 | outcome: LO-2 | difficulty: basic -->

In `playlist.py`, `songs` holds four titles in order, and "Sunrise Walk" is first. Which expression gives the first song?

A. `songs[1]`
B. `songs[0]`
C. `songs[len(songs)]`
D. `songs(0)`

## Question 2

<!-- item: Q2 | outcome: LO-2 | difficulty: basic -->

The `songs` list in `playlist.py` holds four items. `len()` returns the number of items in a list. An `IndexError` is the error Python gives when an index does not exist in the list. Which statement is true?

A. `len(songs)` is 4, the last index is 3, and `songs[4]` gives "Night Bus".
B. `len(songs)` is 4, the last index is 4, and `songs[4]` raises an `IndexError`.
C. `len(songs)` is 4, the last index is 3, and `songs[4]` raises an `IndexError`.
D. `len(songs)` is 4, the last index is 3, and `songs[4]` gives `None`.

## Question 3

<!-- item: Q3 | outcome: LO-3 | difficulty: basic -->

The `songs` list holds four songs. A learner runs these lines.

```python
result = songs.append("Garden Song")
print(result)
print(len(songs))
```

What do the two `print()` lines show?

A. `None`, then 5
B. `Garden Song`, then 5
C. The whole five-song list, then 5
D. `None`, then 4

## Question 4

<!-- item: Q4 | outcome: LO-3 | difficulty: standard -->

The `songs` list holds four titles, and all four are text. A learner wants to drop the second song and runs this line.

```python
songs.remove(1)
```

A `ValueError` is the error Python gives when a value is not acceptable for the call. What happens?

A. It removes "Sunrise Walk", because counting starts at 1.
B. It removes "Blue Window", because the number 1 is its position.
C. Nothing changes and the program carries on with no error.
D. Python raises a `ValueError` and the list stays as it was, because no item equals the number 1.

## Question 5

<!-- item: Q5 | outcome: LO-5 | difficulty: standard -->

**Requirement:** After one song is added and "Blue Window" is removed by name, four songs remain, and the program ends with no error. The four starting titles are fixed and must not change.

This is the starter's code with line numbers. The line numbers are not part of the program.

```text
1  songs = ["Sunrise Walk", "Blue Window", "Paper Planes", "Night Bus"]
2  songs.append("Garden Song")
3  songs.remove("Blue Windows")
4  print("Songs:", len(songs))
5  print("First song:", songs[0])
```

What Python reports, worked out from the rules and not captured from a run: the program stops at line 3 with a `ValueError`, and lines 4 and 5 print nothing.

Which statement says what this result proves and does not prove?

A. It proves the list title is wrong and should change to "Blue Windows". It does not prove anything about `len()`.
B. It proves `remove()` found no item equal to the name in line 3. It does not prove lines 4 and 5 are right, because they never ran.
C. It proves the `append()` call in line 2 failed. It does not prove the starting titles are right.
D. It proves lines 2 to 5 are all wrong. It does not prove which line caused the error.

## Question 6

<!-- item: Q6 | outcome: LO-4 | difficulty: basic -->

A `for` loop visits each item of a list in order. The loop variable is the name that holds the current item. Here is a loop over the playlist.

```python
for song in songs:
    print(song)
```

The list is `["Sunrise Walk", "Blue Window", "Paper Planes", "Night Bus"]`. On the second time the loop body runs, what does `song` hold?

A. The number 1, the index of the second item
B. The number 2, the count of how many times the body has run
C. The text "Blue Window"
D. The text "Sunrise Walk", because `song` always holds the first item

## Question 7

<!-- item: Q7 | outcome: LO-4 | difficulty: standard -->

**Requirement:** The playlist prints one line per song, in list order, and the numbers run 1, 2, 3, 4. A counter is a variable you change yourself, here with `number = number + 1`.

At this point `songs` holds, in order, "Sunrise Walk", "Paper Planes", "Night Bus", and "Garden Song". A learner wrote this loop.

```python
number = 0
for song in songs:
    print(number, song)
    number = number + 1
```

Output worked out by hand from this code, not captured from a run:

```text
0 Sunrise Walk
1 Paper Planes
2 Night Bus
3 Garden Song
```

What does this output prove, and what does it not prove? Judge it against the requirement.

## Question 8

<!-- item: Q8 | outcome: LO-1 | difficulty: stretch -->

**Transfer.** A teacher asks for a program, `homework.py`, that keeps a homework list. It starts with three tasks: "Read chapter 4", "Math sheet", and "Essay draft". It adds "Science report", drops "Math sheet" by name, then shows how many tasks there are, which task is first, and every task numbered from 1.

1. Write the program. Use `print()` with commas, as in `playlist.py`. Use no `if`, `enumerate()`, or `range()`.
2. Write the exact output lines your program prints, in order.
3. State the last valid index of the final list.

## Predict and reflect

**Predict.** Before you run Step 3 of the lab, write what you expect to see when you turn on the starter's `remove()` line, and which line of the file you expect Python to name.

**Reflect.** After the step, write what actually happened and whether your prediction held. Neither answer is graded for being right.
