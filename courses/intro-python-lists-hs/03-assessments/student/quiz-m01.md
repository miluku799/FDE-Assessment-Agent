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

Python runs a file from the top line to the bottom line. An error stops the program at the line that causes it. A list is a group of items kept in order between square brackets, and an index is an item's position in the list.

## Question 1

<!-- item: Q1 | outcome: LO-2 | difficulty: basic -->

The file `playlist.py` starts with this list.

```python
songs = ["Sunrise Walk", "Blue Window", "Paper Planes", "Night Bus"]
```

Which line prints the first song, `Sunrise Walk`?

A. `print(songs[1])`
B. `print(songs[0])`
C. `print(len(songs))`
D. `print(songs[4])`

## Question 2

<!-- item: Q2 | outcome: LO-2 | difficulty: basic -->

In `playlist.py`, the list `songs` holds four items. The function `len()` returns the number of items in a list. Which statement is true?

A. `len(songs)` gives 4, the last valid index is 4, and `songs[4]` gives `Night Bus`.
B. `len(songs)` gives 4, the last valid index is 3, and `songs[4]` gives `None`.
C. `len(songs)` gives 4, the last valid index is 3, and `songs[4]` stops the program with an `IndexError`.
D. `len(songs)` gives 3, the last valid index is 3, and `songs[4]` stops the program with an `IndexError`.

## Question 3

<!-- item: Q3 | outcome: LO-3 | difficulty: basic -->

A method is a function you call with a dot after a value. In `playlist.py`, `songs` holds four songs. A learner runs this line.

```python
x = songs.append("Garden Song")
```

What do `songs` and `x` hold after that line runs?

A. `songs` still holds four songs, and `x` holds a new list of five songs.
B. `songs` still holds four songs, and `x` holds the text `Garden Song`.
C. `songs` holds five songs, and `x` holds the same five-song list.
D. `songs` holds five songs, and `x` holds `None`, which means nothing was handed back.

## Question 4

<!-- item: Q4 | outcome: LO-3 | difficulty: standard -->

In `playlist.py`, after the `append()` line, `songs` holds five items in this order: `Sunrise Walk`, `Blue Window`, `Paper Planes`, `Night Bus`, `Garden Song`. The file then runs this line.

```python
songs.remove(1)
```

What happens?

A. Python stops with a `ValueError`, because no item in the list equals the number 1.
B. Python removes `Blue Window`, because 1 is the index of the second song.
C. Python removes `Sunrise Walk`, because 1 means the first song.
D. Nothing changes and the program carries on, because there is nothing to remove.

## Question 5

<!-- item: Q5 | outcome: LO-5 | difficulty: standard -->

**Requirement:** The four starting titles stay as written in the list, and the finished program ends with four songs and no error.

A classmate runs this version of `playlist.py`. The line numbers are not part of the file.

```python
1  songs = ["Sunrise Walk", "Blue Window", "Paper Planes", "Night Bus"]
2  songs.append("Garden Song")
3  songs.remove("Blue Windows")
4  print("Songs:", len(songs))
5  print("First song:", songs[0])
```

Nobody has captured a real run of this file, so no error text is shown. Use what you know about `remove()` to judge the classmate's notes. Which set of notes gives the error type, the failing line, and the right next step?

A. `IndexError` on line 5. Change `songs[0]` to `songs[1]`.
B. `ValueError` on line 3. Compare the name in `remove()` with the list, letter by letter, and fix the name in line 3 only.
C. `ValueError` on line 3. Change `Blue Window` in line 1 to `Blue Windows`, so the two names match.
D. `ValueError` on line 3, but lines 4 and 5 still print before the program stops.

## Question 6

<!-- item: Q6 | outcome: LO-4 | difficulty: basic -->

A `for` loop repeats its indented lines once for each item in a list. The loop variable is the name that holds the current item. In `playlist.py`, `songs` now holds `Sunrise Walk`, `Paper Planes`, `Night Bus`, and `Garden Song`, in that order. The file runs this loop.

```python
for song in songs:
    print(song)
```

What does `song` hold on the second pass of the loop?

A. The number 1, because it counts positions from 0.
B. The number 2, because it counts passes from 1.
C. `Paper Planes`
D. `Sunrise Walk`, because the loop variable keeps the first item.

## Question 7

<!-- item: Q7 | outcome: LO-4 | difficulty: standard -->

**Requirement:** The numbered lines must run from 1 to 4, one line per song, in list order. This is the written specification for the playlist.

A learner writes this loop. A counter is a variable you change yourself to count. In `playlist.py`, `songs` holds `Sunrise Walk`, `Paper Planes`, `Night Bus`, and `Garden Song`, in that order.

```python
number = 0
for song in songs:
    print(number, song)
    number = number + 1
```

The program runs to the end with no error. Worked out by hand from the code, not captured from a run, it prints these four lines.

```text
0 Sunrise Walk
1 Paper Planes
2 Night Bus
3 Garden Song
```

What does this output prove, and what does it not prove? Give your verdict against the requirement.

## Question 8

<!-- item: Q8 | outcome: LO-1 | difficulty: stretch -->

**Transfer.** A student keeps a homework to-do list in a Python file. The list starts like this.

```python
tasks = ["Math worksheet", "Read chapter 3", "Science report"]
```

Write the lines that do all of these, in an order that works.

1. Add `History essay` to the end of the list.
2. Remove `Read chapter 3` by name.
3. Print the word `Tasks:` and then the number of tasks.
4. Print the words `First task:` and then the first task.
5. Print every task on its own line, numbered from 1.

Then write the lines the program prints, worked out by hand.

## Predict and reflect

**Predict.** Before you run Step 3 of the lab, write what you expect to see when you turn on the starter's `remove()` line exactly as written. Write whether the two print lines below it will print anything.

**Reflect.** After the step, write what actually happened and whether your prediction held. Neither answer is graded for being right.
