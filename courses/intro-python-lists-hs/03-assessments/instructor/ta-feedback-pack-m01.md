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

People grade this work, not the TA agent. Use this pack to help a student think, never to tell them a result.

## What each quiz item measures

| Item | Outcome | What it checks | Common confusion, explained without the answer |
| --- | --- | --- | --- |
| Q1 | LO-2 | Reading one item of a list by its index | Everyday counting starts at one, so learners name the position they would say aloud. Ask how many songs sit before the first one. |
| Q2 | LO-2 | What Python does when an index does not exist in a four-item list | Learners mix up the count of items with the last position. They also mix up the two error types the course names. |
| Q3 | LO-3 | What `append()` changes and what it hands back | Learners expect every method to return the finished list, or expect a method that returns nothing to change nothing. These are two separate questions. |
| Q4 | LO-4 | What the loop variable holds on a pass of a `for` loop | Learners expect the loop to count for them, so they guess a number. Ask what the lab's loop printed before any counter existed. |
| Q5 | LO-2 | Tracing a count through one `append()` and one `remove()` | Learners confuse the count with an index, or apply only one of the two changes. Suggest tracing the list line by line on paper. |
| Q6 | LO-3 | How `remove()` finds what to delete | The brackets and number look like an index, so learners carry the shape of `songs[1]` over. Ask what the item in the brackets is compared with. |
| Q7 | LO-4 | Judging printed output against a written requirement | Learners see tidy output and an error-free run and call it finished. Ask them to read the requirement's numbers first, then the output's numbers. Also ask which lines of the run the shown output does not cover. |
| Q8 | LO-5 | Choosing which side of a mismatch to change, using the specification | Learners change whatever is quickest. Ask which of the two spellings the written specification fixes, and what Python does at the failing line. |
| Q9 | LO-1 | Checking a whole file against the six-line expected-output block | Learners check the loop alone and skip the rest of the block. Ask them to write each file's full output line by line, then compare with the block, including the last line. |
| Q10 | LO-1 | Applying the playlist steps to a new list without copying the capstone's numbers | Learners reuse the capstone's titles or its count. Ask them to trace the new list by hand before they write code. |

## Lab rubric criteria

Use these for the Build playlist.py lab deliverable. Each is something a person can see in the file or in its run. A human grader applies them.

- Running `python playlist.py` (or the browser run button) prints six lines that match the lab's expected-output block line by line, with nothing before or after.
- The output has no `setup ok` line and no error text.
- The count line shows the number of songs by calling `len()` on the list, not by typing a number.
- The first-song line reads the item from the list by an index, not by typing the title.
- The line that adds "Garden Song" sits above the lines that print the count and the first song.
- The `remove()` line names the song exactly as the list spells it, and the list's four starting titles are unchanged.
- The numbered lines use a `for` loop over the list, and the learner's own counter is set before the loop and changed inside it.
- The numbers on the last four lines run from 1 to 4, one per song, in list order.
- The file does not use `enumerate()`, `range()`, `if`, `try`, or `except`, which the lab rules out.
- Predictions in the lab are written before each run. A prediction that did not hold is not marked down.

## Hints that do not give the answer

- Which line does the error name? Open that line. What does it ask Python to find, and what is in the list?
- Compare the quoted text with the list, letter by letter, capital letters and spaces included. Where do the two differ?
- Check the specification first. Which parts of it are fixed, and which part is the learner free to change?
- Trace the list on paper after each line, writing its items in order. How many items are there at the end?
- What does the loop variable hold on pass one? Write it down before you look at the output.
- Which lines run first, the ones that change the list or the ones that print? What does a print line see when it runs?
- Write your counter's value next to each printed line. What is its value on the first print, and what is it on the last?
- Count the lines in your output and in the expected-output block. Do they match in number and in content?
- When a question gives a new list, what are the starting items? Apply each step to that list, not to the playlist.
- Is the thing you are reading a result the run actually produced, or a trace made by hand? What does the label say?
