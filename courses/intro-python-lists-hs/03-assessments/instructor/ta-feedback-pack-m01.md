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

This pack supports human grading. Nothing here grades a student's work.

## What each quiz item measures

| Item | Outcome | What it checks | Common confusion, explained without the answer |
| --- | --- | --- | --- |
| Q1 | LO-2 | Reading the first item of a list by its index | Everyday counting starts at one, so some learners carry that habit into list positions. Others reach for a number they have just seen, such as the count of items. |
| Q2 | LO-2 | How the item count, the last valid index, and a missing index relate | Learners often treat the count and the last position as one number. Others expect a missing position to give an empty value instead of stopping the program. |
| Q3 | LO-3 | What `append()` changes and what it hands back | Many functions give a result, so learners expect the same here. A method can change a list without handing anything useful back. Ask what the change is and what the return value is, as two separate things. |
| Q4 | LO-3 | What kind of input `remove()` takes | The shape of a number in brackets after a list name looks like a position. Some learners assume a delete that finds nothing is harmless. The question is what `remove()` compares against. |
| Q5 | LO-5 | Reading an error for its type and line, and deciding which side of a mismatch is wrong | Learners may fix whichever side is easier to edit. The written requirement in the item decides which side holds the mistake. Others expect lines below a failing line to still run. |
| Q6 | LO-4 | What the loop variable holds on a given pass | Learners who have seen numbers in loops elsewhere expect the variable to count. The loop variable is a name, and the item asks what it refers to. |
| Q7 | LO-4 | Judging output against a written requirement, including what a clean run does not show | A run with no error feels like a pass. The item asks learners to compare each printed number with the requirement and to say what the output does and does not establish. |
| Q8 | LO-1 | Applying the five capstone steps to a new list in a new context | Learners may copy the shape of `playlist.py` without checking each piece against the new names and labels. Ask them to trace their own lines by hand and compare the result with the five tasks listed. |

## Lab rubric criteria

Grade `playlist.py` against the lab's expected-output block, by a human, line by line.

- Running the file produces exactly six lines of output and nothing else, with no `setup ok` line left over.
- The run reaches the last line of the file without an error.
- The list line still holds the four starting titles from the starter file.
- The count line is produced by calling `len()` on the list, not by typing a number.
- The first-song line is produced by reading the list by its index, not by typing the title.
- The new song is added by a method call on its own line, placed above the lines that print.
- The song is dropped by naming it in a `remove()` call, and the name matches a list item letter for letter.
- A `for` loop visits every song, and the print line inside it is indented under the loop.
- The numbers on the numbered lines run 1 to 4, one per line, in list order.
- The counter variable is set before the loop and changed on its own line inside the loop.
- The learner can say, in their own words, what `append()` and `remove()` each change in the list.
- The Step 3 prediction and the later note on what happened are both written, whether or not the prediction held.
- If the learner used their own titles as the extension, they compared against the expected-output block only with the original titles.

## Hints that do not give the answer

- Q1: Point at the first title in the list and ask how many titles come before it. Which number does that give?
- Q1 and Q2: Look at the diagram of four cells on slide 4. What number sits above the last cell, and what does `len()` report for the same list?
- Q2: Write the valid positions for a four-item list on paper. Is the number in the question on your list?
- Q3: Treat the change and the handed-back value as two questions. After the line runs, what does `songs` hold, and what does the left-hand name hold? Slide 7 shows both.
- Q4: What does `remove()` compare with each item? Read the first bullet on slide 9 and decide whether a number could equal a song title.
- Q5: Which source decides whether the list or the name is wrong? Read the requirement at the top of the item again.
- Q5: Python runs lines from the top. Which line does it reach first that cannot finish, and what happens to the lines below it? Compare your guess with the Step 3 prediction you wrote in the lab.
- Q6: Pick the first pass and write down what the loop variable holds. Then do the same for the second pass. Slide 13 shows each pass.
- Q7: Write the number the requirement allows on the first line. Then write the number the output shows. Do they match?
- Q7: Ask two separate questions. What did the loop do with the songs? What did it do with the numbers? A run with no error answers neither.
- Q8: Trace your own lines by hand on paper, with the list written out after each line that changes it. Does your count match the list you ended with?
- Q8: Which of your lines change the list, and which only print? Slide 8 explains why the order matters.
- Lab Step 3: Read the last line of the error for its type, then the line number it names. What is on that line, and which source in the lab says what that line must do?
- Lab Step 4: Trace pass one by hand. What does the counter hold when the print line runs, and when does it change? Slide 17 compares three counter designs.
