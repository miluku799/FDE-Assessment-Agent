---
course: intro-python-lists-hs
stage: 03-assessments/instructor
module: 01
author: assessment-designer
date: 2026-11-16
outcomes: LO-1, LO-2, LO-3, LO-4, LO-5
---

# TA feedback pack: module 01

Safe for the ta-agent. Contains criteria and misconception explanations only. No literal answers,
no solutions, no answer letters. Write it assuming a student will read it.

Quiz instruments are for human grading. The TA helps a student think, and never marks a quiz.

## What each quiz item measures

| Item | Outcome | What it checks | Common confusion, explained without the answer |
| --- | --- | --- | --- |
| Q1 | LO-2 | Reading an item from a list by its index | Everyday counting starts at one, so some learners carry that habit into brackets. Others mix up the first item with the last, or use round brackets as for a function. |
| Q2 | LO-2 | How `len()` relates to the indexes a list accepts, and what a missing index does | `len()` gives a count, which looks like a position. Some learners expect Python to forgive an index that is too big, or to hand back an empty value. |
| Q3 | LO-3 | What `append()` changes and what it hands back | Many functions give back a result, so learners expect to keep one here. The change to the list and the value the call returns are two separate things. |
| Q4 | LO-3 | What `remove()` takes as its input, and what happens with no match | The brackets look like the ones used for an index, so some learners read the number as a position. Others assume a delete that finds nothing is harmless. |
| Q5 | LO-5 | Judging a failing run against a written requirement, and separating what the result shows from what it leaves open | Learners may fix the wrong side, changing the list instead of the call. Others read one error as proof that every line is faulty, or look at the wrong line. |
| Q6 | LO-4 | What the loop variable holds on each pass | Learners expect a loop to hand them a number. The loop hands them something else, and numbering needs a separate tool. |
| Q7 | LO-4 | Judging numbered output against a stated range, using a counter | Output that looks tidy can still break the stated range. Learners may blame the loop when the cause is in one setting before it. Check the first line against the requirement. |
| Q8 | LO-1 | Assembling the whole sequence of steps for a new list with different sizes | Learners copy the numbers from the playlist instead of working from the new list. Count the items after each change, step by step. |

## Lab rubric criteria

Source of truth for the lab: the expected-output block and the four starting titles in the lab guide.

- The file is named `playlist.py` and, when run, prints six lines that match the expected-output block line by line, with nothing before or after.
- The line `print("setup ok")` is no longer in the file.
- The starting list still holds the four original titles, spelled as in the starter file. The list was not edited to match the starter's remove line.
- The song count line gets its number from `len()` and does not use a typed number.
- The first-song line reads the song from the list by an index and does not type the title.
- The add-a-song call sits on its own line above the print lines, and its result is not printed or stored.
- The remove call names a title that matches an item in the list letter for letter, and the program runs to the end with no error.
- The numbered output uses a `for` loop over the list. The counter is set before the loop and changed inside the loop.
- The numbers printed run from 1 to 4, one per song, in list order.
- The file does not use `if`, `enumerate()`, `range()`, `try`, or `except`.
- The learner's Step 3 prediction is written down before the run, and the learner's reflection says what happened. Whether the prediction held does not count.

## Hints that do not give the answer

- Q1 and Q2: Look at your list written out. Which position would you say the first item sits in if you counted steps from the start?
- Q2: How many items does the list hold, and what is the largest position you can name that still has an item?
- Q3: Which two things does the call do? Name the change it makes, then name what it hands back to the variable on the left.
- Q4: Read the documentation sentence for `remove()`. What does it say the call compares?
- Q5: Which line does the error name? Which words in the requirement say what must stay fixed, the list or the call?
- Q5: Which lines ran before the stop, and which never started? What can you say about lines that never ran?
- Q6: Write the loop out on paper. On pass two, what is the next thing taken from the list?
- Q7: Read the first printed line against the first number the requirement names. Which line in the code sets that value, and where does the change happen?
- Q8: After each step, write the items now in the list. How many are there? What changes if you start from three items and not four?
- Lab Step 3: Compare the name in quotes with the list title, letter by letter. What does the requirement say you may and may not edit?
- Lab Step 4: Before you run, write the first number your counter will print. Where in the loop does it change?
