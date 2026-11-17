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

## What each quiz item measures

| Item | Outcome | What it checks | Common confusion, explained without the answer |
| --- | --- | --- | --- |
| Q1 | LO-2 | Picking one item out of a list by its index | Learners often carry an everyday habit of counting into the brackets. Others mix up a count of items with a position. Ask them to compare what Lab Step 1 printed with what they predicted. |
| Q2 | LO-2 | Relating the number of items, the range of valid indexes, and what happens outside that range | Learners treat the count and the last position as the same number, or expect a missing index to give a quiet result instead of stopping the program. |
| Q3 | LO-3 | What `append()` changes and what it gives back | Many functions hand back a result, so learners expect the same here. Encourage them to separate the effect on the list from the value that comes back. Lab Step 2 shows a case where a printed result surprises people. |
| Q4 | LO-3 | What `remove()` looks at when it searches | The square brackets and the number look like a position, so learners carry the idea of a position into the method. The lab's Step 3 sentence on what `remove()` takes is the place to look. |
| Q5 | LO-5 | Reading an error report, linking it to the line, and saying what the run does and does not show | Learners stop at "there is an error" and skip the line number and the cause. Others expect later lines to still run. Some want to change the list to fit the typo, but the written specification fixes the list. |
| Q6 | LO-4 | What the loop variable holds on each pass | Learners expect a loop to hand out numbers, as loops do in other languages or in maths. Remind them to read the line `for song in songs` aloud and say what each word names. |
| Q7 | LO-4 | Reading numbered output and finding why the numbers are off | Learners change something that looks related, such as the order of the printed values, without tracing where the counter starts and where it changes. Ask them to trace the counter by hand for the first two passes. |
| Q8 | LO-1 | Planning and writing a whole program for a new list, using several list tools together | Learners copy the playlist steps line by line and skip the new conditions in the stem. Common slips are the wrong tool for a position near the end, a counter that starts in the wrong place, and a wrong picture of what `remove()` does when a name appears twice. |

## Lab rubric criteria

The lab deliverable is `playlist.py`. A human grader checks each of these by running the file and reading it.

- Running `python playlist.py` prints exactly six lines and nothing else. There is no `setup ok` line and no error.
- The first printed line starts with `Songs:` and shows the number of songs after one song is added and one is removed.
- The second printed line starts with `First song:` and shows the first song. The code gets it with an index, not by typing the title again.
- The count in the first line comes from `len()` applied to the list, not from a typed number.
- The song "Garden Song" is added by a method call on its own line, and that line sits above the lines that print the count and the first song.
- The `remove()` line names a song that matches a list item letter for letter, and the run reaches the end without a `ValueError`. The list itself keeps its original four titles.
- The numbered lines come from a `for` loop over the list, one line per song, with the number first and the song after it.
- The numbers on those lines run from 1 up by one, and the counter is changed inside the loop, on its own line.
- The program does not use `enumerate()`, `range()`, `if`, `try`, or `except`.
- In the debrief, the learner states the error type and the line number Python reported when the starter's `remove()` line first ran, in their own words.
- The learner's Step 3 prediction is written down before the run. The prediction is not graded for being right.

## Hints that do not give the answer

- Q1 and Q2: Which line of Lab Step 1 printed the first song? What did you write down as the index before you ran it, and what did the run show?
- Q2: How many items does the list hold? Count the index values you could use if you started from the first item and moved one item at a time. Which of those did you use in Step 1?
- Q3: Where in Lab Step 2 do you see what `append()` hands back? Which two things does the question ask you to look at separately?
- Q4: What does Lab Step 3 say `remove()` takes as input? Look at the list and ask whether the value you gave appears among its items.
- Q5: Which words in the report name the error type? Which line does it point to? Read that line and the list side by side, letter by letter.
- Q5: If an error stops the program at one line, which later lines get to run?
- Q6: In `for song in songs`, which name is the list and which name is the loop variable? What did Lab Step 4 print when you put only the loop variable in `print()`?
- Q7: Write out the counter's value at the start of the first pass, at the print, and after the add-one line. Does the number you see at the print match what the specification wants?
- Q8: Which Lab Step shows how to get one item by its index? What fact from Q2 tells you which index belongs to the last item of any list? Before you run anything, work out by hand what the list holds after each of the first two jobs.
- Q8: What does the lab say `remove()` does when more than one item matches the name?
- Lab Step 3: Which line did Python name? What is the exact title in the list, and what is the exact title in your `remove()` line? Do they match character by character?
- Lab Step 4: Where does your counter start, and does it change before or after the `print()` line? Trace the first two passes by hand.
