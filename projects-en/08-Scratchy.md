# Scratchy

> Project Type: Product Design / EdTech / AI-Assisted Development

An auto-grading site for junior high Scratch homework. It runs each student's project, compares it step by step with a reference solution, and suggests a score. The teacher makes the final call.

![Project cover](../images/Scratchy/index.png "Scratchy teacher login")

---

## Project Snapshot

| Role | Team | Project Duration | Tools | System Scope |
| --- | --- | --- | --- | --- |
| Product Design / Development / Teacher | Solo project (AI-assisted) | 2026/09 - Present | Next.js, scratch-vm, PostgreSQL, Claude Code | 8 eighth-grade classes |

---

## Context

### Project Background

I teach IT at a junior high school, where my 8th graders are using Scratch to learn lists, sorting, and searching. You can't grade a Scratch project just by looking at the file. You have to open each one, click the green flag, and press the right keys to see whether it works.

Code has another complication: **different approaches can be equally correct.** Checking whether the blocks look alike would penalize students who found their own way.

So I built Scratchy to run every submission first, leaving me with the parts that need judgment.

### Target Users

- **Students (8 eighth-grade classes)**: submit from desktop computers during class, and may not remember yet another login.
- **Teacher (me)**: reviews work from 8 classes and is accountable for every score.

### Project Goals

- Judge work by **what it does**, not by how the blocks are arranged
- Let students submit without an account and see a result right away
- Keep the teacher in control, with a clear view of why the system suggested a score

---

## Design Process

### Scoring Model

The score is split into parts a person can read, not just a single total.

| Part | Points | What it checks |
| --- | --- | --- |
| Base | 85 | Is this a Scratch project that can run? |
| Behavior | 10 | After running, how closely do positions, variables, lists, and speech match the reference? |
| Required rules | 5 | Did the student use the blocks this lesson practices? |
| Bonus | Custom | Optional challenges set by the teacher |

"Is the result right?" and "did they use the technique?" are scored separately. In the number-guessing assignment, a student could hard-code the answer. If they happen to pick the right number, the result looks identical, and only the block rule catches it.

### User Flow

1. Create — **Teacher**: upload a reference solution; the system detects which actions to simulate, such as the green flag or the S key.
2. Submit — **Student**: follow the link in the lesson, enter class, seat number, and name, then upload the project and a screenshot of it running.
3. Run — **System**: perform the same actions on both projects, recording and comparing the state at each step.
4. Review — **Teacher**: check the suggested score, the comparison, and the screenshot, and adjust if needed.
5. Release — **Teacher**: publish every score, or only the selected ones.
6. Look up — **Student**: return to the same link to see the released score.

### Key Design Decisions

- **Suggest first, release later**: auto-grading makes mistakes, so the system only gives a "suggested score." It becomes official after the teacher reviews it.
- **Show where things diverge**: with only a number, I would still have to reopen the project to find out why. The timeline shows which step went wrong.
- **No student accounts**: class, seat number, and name identify a student, so there is no extra password to remember.
- **Desktop only**: students submit from the computer lab, so I put the time into the grading flow instead of a mobile version.

---

## Final Design

These screens use demo data. All student names are fictional.

### Submission Page

![Submission page](../images/Scratchy/submit.png "Submission page")

One page, three fields. The file naming rule sits right above the upload area, and a wrong format is flagged before submitting.

### Submission Report

![Submission report](../images/Scratchy/detail.png "Submission report")

This demo project only completes one round of sorting. The green flag step matches fully, and the differences begin after the S key is pressed, consistent with the unfinished list in the screenshot.

### Submissions Overview

![Submissions overview](../images/Scratchy/overview.png "Submissions overview")

I can filter by release status or by whether a score was adjusted, and edit scores in the table without opening each report.

### Student Results

![Student results](../images/Scratchy/results.png "Student results")

Once released, students see the same breakdown and timeline, without the field-match counts only a teacher needs.

---

## Impact

### Changes After Launch

I kept improving Scratchy while teaching with it. Each change came from something I ran into while grading:

| Situation | Change |
| --- | --- |
| Auto-grading isn't always accurate | Students must attach a screenshot of the result, so I can cross-check quickly |
| Small score changes meant opening each report | Scores can be edited right in the overview table |
| The guessing game needs typed answers and random numbers, which stalled the grader | Added simulated player input, so the reference and the student's project get identical input |
| I wanted to release only some students' scores | Selected submissions can be released on their own |

![Simulated input and rules](../images/Scratchy/edit.png "Simulated input and rules")

### What Usability Testing Found

In a usability test of my course site, one task asked 8th graders to go from a lesson to Scratchy and copy the assignment title shown there. **Only 70 of 146 succeeded (48%).** Many copied a file name from the lesson and never clicked through.

The problem wasn't Scratchy's form. Students didn't recognize an unfamiliar page. So I changed the **entry point**: the link became a clear button with a preview of the title they would see on arrival. The full story is in the [course site case study](07-Teaching_Website.en.html).

### Results

- All 8 of my 8th-grade classes submit their Scratch homework through Scratchy
- A retest in January 2027 will check whether students can now find Scratchy from a lesson

---

## Reflection

### Current Limitations

- **Scores don't separate work clearly enough**: with 85 base points, the demo project that sorts only one round still gets a suggested 98.6. By my own rubric it should be 95. I'm still working out how to rebalance the points, so for now every score needs teacher review.
- **Same result doesn't mean same process**: the system only checks the state at the end of each step, so a wrong message that flashes by may be missed.
- **Renaming a sprite costs points**: the code may be right, but the system can't find the sprite to compare. That takes the screenshot and human judgment.

### What I Would Do Differently

- Test the scoring on projects at different stages of completion before settling the point split, to catch sooner that half-finished and complete work score too close together.
- Record why the teacher changes a score, to learn where the system most often gets it wrong.

### Key Learnings

- An automated tool has to show its reasoning, so people know when to trust it and when to check.
- A usable tool isn't enough. How people get to it is part of the experience too.

### Skills Demonstrated

- Product design: scoring model, user flow, and deciding what teachers and students each need to see
- Interface design: comparison timeline, submission form, review dashboard
- Development: Next.js, Scratch engine integration, database, deployment
- AI collaboration: spec first, then phased implementation; scoring rules and product trade-offs were my decisions
