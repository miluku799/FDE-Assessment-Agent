---
course: intro-python-lists-hs
stage: 03-assessments/student
module: 01
author: assessment-designer
date: 2026-11-16
outcomes: LO-1, LO-2, LO-3, LO-4, LO-5
---

# Quiz: build playlist.py, a numbered playlist you can add to and remove from

Answer every question. Each multiple choice question has exactly one correct answer.

Words used in this quiz: a **list** keeps items in order inside square brackets. An **item** is one value in a list. An **index** is the number in square brackets that picks one item, such as `songs[2]`. A **method** is a function you call with a dot after the list, such as `songs.append("x")`. `None` is Python's value that means "no value". An `IndexError` is the error Python gives when an index does not exist in the list. A `ValueError` is the error Python gives when a value is not acceptable for the call. A **loop variable** is the name after `for`, which holds the current thing on each pass. A **counter** is a variable you change yourself to count.

The class playlist program, `playlist.py`, starts with this list. Questions 1 to 7 use it.

```python
songs = ["Sunrise Walk", "Blue Window", "Paper Planes", "Night Bus"]
```

## Question 1

<!-- item: Q1 | outcome: LO-2 | difficulty: basic -->

The class wants `playlist.py` to print the first song in `songs`. Which expression gives "Sunrise Walk"?

A. `songs[1]`

B. `songs[0]`

C. `len(songs)`

D. `songs.first()`

## Question 2

<!-- item: Q2 | outcome: LO-2 | difficulty: basic -->

The list `songs` holds four songs and nothing has been added or removed. Which statement about it is true?

A. `len(songs)` is 4, the last index is 4, and `songs[4]` gives "Night Bus".

B. `len(songs)` is 3, the last index is 3, and `songs[3]` gives "Night Bus".

C. `len(songs)` is 4, the last index is 3, and `songs[4]` raises an `IndexError`.

D. `len(songs)` is 4, the last index is 3, and `songs[4]` gives `None`.

## Question 3

<!-- item: Q3 | outcome: LO-3 | difficulty: basic -->

The class adds a song, then prints two things.

```python
result = songs.append("Garden Song")
print(len(songs))
print(result)
```

What do the two `print()` lines show?

A. The first line shows 5 and the second line shows `None`.

B. The first line shows 5 and the second line shows the new five-song list.

C. The first line shows 4 and the second line shows `None`.

D. The first line shows 5 and the second line shows the text Garden Song.

## Question 4

<!-- item: Q4 | outcome: LO-3 | difficulty: standard -->

A student wants to drop "Paper Planes", which sits at index 2, so they write this line on the starting four-song list.

```python
songs.remove(2)
```

What happens when Python runs this line?

A. It removes "Paper Planes", because 2 is the index of that song.

B. It removes "Blue Window", because 2 counts the songs from one.

C. It changes nothing and the program carries on to the next line.

D. It stops with a `ValueError`, because no item in the list equals 2.

## Question 5

<!-- item: Q5 | outcome: LO-5 | difficulty: standard -->

**Requirement:** This is the class's written specification. Running the program below must print `Songs: 4` and `First song: Sunrise Walk`, and it must end with no error.

Here is the program, with line numbers on the left. The numbers are not part of the code.

```text
1  songs = ["Sunrise Walk", "Blue Window", "Paper Planes", "Night Bus"]
2  songs.append("Garden Song")
3  songs.remove("Blue Windows")
4  print("Songs:", len(songs))
5  print("First song:", songs[0])
```

When you run it, Python stops on line 3 and reports a `ValueError`. The program prints no lines at all. This output was worked out by hand from the code.

Does this output meet the requirement? What does it show, and what does it not show?

## Question 6

<!-- item: Q6 | outcome: LO-4 | difficulty: basic -->

A student writes a `for` loop over the four-song list.

```python
for song in songs:
    print(song)
```

What does this loop print?

A. The numbers 0, 1, 2, and 3, one per line.

B. The numbers 1, 2, 3, and 4, one per line.

C. The four song titles, one per line, in list order.

D. The word `song`, four times, one per line.

## Question 7

<!-- item: Q7 | outcome: LO-4 | difficulty: standard -->

After one song is added and one is removed, the list holds Sunrise Walk, Paper Planes, Night Bus, and Garden Song, in that order. The class's written specification says the numbers must run from 1 to 4. A student runs this code.

```python
number = 0
for song in songs:
    print(number, song)
    number = number + 1
```

It prints these four lines. This output was worked out by hand from the code.

```text
0 Sunrise Walk
1 Paper Planes
2 Night Bus
3 Garden Song
```

Which single change makes the output match the specification?

A. Change `print(number, song)` to `print(song, number)`.

B. Change `number = 0` to `number = 1`.

C. Move `number = number + 1` above the loop and keep `number = 0`.

D. Change `for song in songs:` to `for number in songs:`.

## Question 8

<!-- item: Q8 | outcome: LO-1 | difficulty: stretch -->

**Transfer.** A student keeps homework in a list instead of songs.

```python
tasks = ["Math sheet", "Essay draft", "Lab report", "Math sheet"]
```

The student wants a short program that does these jobs, in this order:

1. Drop a finished "Math sheet" task, using one `remove()` line with the name `"Math sheet"`.
2. Add "Read chapter 4" to the end of the list.
3. Print `Tasks:` and how many tasks are left.
4. Print `Last task:` and the last task in the list. This line must still show the last task if more tasks are added to the list later.
5. Print every task on its own line, numbered from 1.

Write the program. Then write the six lines it prints, in order.

## Predict and reflect

These two prompts are not graded.

**Predict.** Before you turn on the starter's `remove()` line in Lab Step 3, write what you expect to see when you run it. Write whether the two `print()` lines below it will show anything, and which line of the file you expect Python to name.

**Reflect.** After the step, write what actually happened. Say whether your prediction matched, and what you would check first the next time Python stops with an error.
