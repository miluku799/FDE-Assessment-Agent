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

Terms used in this quiz. A list keeps items in order between square brackets. An index is an item's position, counted from 0. A method is a function you call with a dot after a value. A loop variable is the name that holds the current item on each pass of a `for` loop. A counter is a variable you change yourself to count. An `IndexError` is Python's error for an index that does not exist. A `ValueError` is Python's error for a value that is not acceptable at that place.

In the questions about the class playlist, the starting list is this one.

```python
songs = ["Sunrise Walk", "Blue Window", "Paper Planes", "Night Bus"]
```

## Question 1

<!-- item: Q1 | outcome: LO-2 | difficulty: basic -->

The class playlist in `playlist.py` is the four-song list above. Which expression gives the first song, "Sunrise Walk"?

A. `songs[1]`
B. `songs[4]`
C. `songs[0]`
D. `len(songs)`

## Question 2

<!-- item: Q2 | outcome: LO-2 | difficulty: basic -->

`playlist.py` holds the four-song list above and nothing has changed it. The program then runs this line.

```python
print("First song:", songs[4])
```

What happens?

A. Python prints `First song: Night Bus`.
B. Python stops at that line with an `IndexError`.
C. Python prints `First song: None` and keeps going.
D. Python stops at that line with a `ValueError`.

## Question 3

<!-- item: Q3 | outcome: LO-3 | difficulty: basic -->

In the class playlist, a learner starts with the four-song list and runs this line.

```python
result = songs.append("Garden Song")
```

What do `result` and `songs` hold afterwards?

A. `result` holds the list of five songs, and `songs` is unchanged.
B. `result` holds `None`, and `songs` still has four items.
C. `result` holds `"Garden Song"`, and `songs` has five items.
D. `result` holds `None`, and `songs` has five items.

## Question 4

<!-- item: Q4 | outcome: LO-4 | difficulty: basic -->

The finished `playlist.py` ends with this loop, and `songs` holds Sunrise Walk, Paper Planes, Night Bus, and Garden Song, in that order.

```python
for song in songs:
    print(song)
```

On the first pass through the loop, what does `song` hold?

A. The text `"Sunrise Walk"`
B. The number 0
C. The number 1
D. The whole list of four songs

## Question 5

<!-- item: Q5 | outcome: LO-2 | difficulty: basic -->

`playlist.py` starts with the four-song list, then runs these lines in this order.

```python
songs.append("Garden Song")
songs.remove("Blue Window")
print("Songs:", len(songs))
```

What number does the last line print after `Songs:`?

A. 3
B. 5
C. 4
D. 6

## Question 6

<!-- item: Q6 | outcome: LO-3 | difficulty: standard -->

A learner wants to drop "Blue Window" from the class playlist and writes this line, thinking that "Blue Window" sits at position 1. The list is the four-song list above.

```python
songs.remove(1)
```

What happens?

A. Python removes "Blue Window", because it is at index 1.
B. Python stops at that line with a `ValueError`, because no item in the list equals 1.
C. Python removes "Sunrise Walk", because it is the first item.
D. Python does nothing and the list stays the same, because 1 is not a song.

## Question 7

<!-- item: Q7 | outcome: LO-4 | difficulty: standard -->

**Requirement:** The numbered printout of the class playlist must show one line per song, in list order, and the numbers must run 1 to 4. This comes from the lab's expected-output block, a written specification. At the moment of the loop, `songs` holds Sunrise Walk, Paper Planes, Night Bus, and Garden Song, in that order.

A classmate's loop looks like this.

```python
number = 0
for song in songs:
    print(number, song)
    number = number + 1
```

The output below was traced by hand from the code and the list. It is not captured from a run.

```text
0 Sunrise Walk
1 Paper Planes
2 Night Bus
3 Garden Song
```

What does this output prove, and what does it not prove?

## Question 8

<!-- item: Q8 | outcome: LO-5 | difficulty: standard -->

A learner runs the starter's `remove()` line in the class playlist.

```python
songs.remove("Blue Windows")
```

Python stops at that line with a `ValueError`, and the `print()` lines below it never run. The written specification fixes the four starting titles, which include "Blue Window", and says four songs must remain with no error. Which change fixes the program?

A. Change the list item to `"Blue Windows"` so that it matches the `remove()` line.
B. Delete the `remove()` line.
C. Move the `remove()` line below the `print()` lines.
D. Change the name in the `remove()` line to `"Blue Window"`.

## Question 9

<!-- item: Q9 | outcome: LO-1 | difficulty: stretch -->

Four classmates each submit a `playlist.py`. Every file starts with the four-song list, appends "Garden Song", removes "Blue Window" with the right name, and prints the `Songs:` line and the `First song:` line. The files differ only in the code below. The capstone passes only if the file prints the lab's six expected lines and nothing else: `Songs: 4`, `First song: Sunrise Walk`, then `1 Sunrise Walk` to `4 Garden Song`. Which file passes?

A. The numbered loop is right, but the file still ends with `print("setup ok")`.
B. The counter starts at 0 and goes up by one after the `print()` line.
C. The counter is named `n`, starts at 1, and goes up by one after the `print()` line.
D. The counter starts at 1 and goes up by one before the `print()` line.

## Question 10

<!-- item: Q10 | outcome: LO-1 | difficulty: stretch -->

**Transfer.** A student keeps a homework list in a new program, `homework.py`. The list starts as `tasks = ["Read chapter", "Math sheet", "Essay draft"]`. The program must add "Science quiz" to the end, drop "Math sheet" by name, then print the number of tasks, the first task, and every task numbered from 1. Write the program, then write the exact output it prints.

## Predict and reflect

**Predict.** Before you run Step 3 of the lab, write what you expect to see when you turn on the starter's `remove()` line exactly as written. Say whether the two `print()` lines below it will print anything, and which line of the file you expect Python to name.

**Reflect.** After the step, write what actually happened and whether your prediction held. Neither answer is graded for being right.
