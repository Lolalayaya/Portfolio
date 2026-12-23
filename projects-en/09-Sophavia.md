# Sophavia

> Project Type: Product Design / Gamification / AI-Assisted Development

A learning manager that keeps goals, study plans, notes, and resources in one place. This case study follows how I used my own experience, round by round, to answer one question: I built the tool, so why did I still not want to open it?

![Project cover](../images/Sophavia/index.png "The wisdom forest on the Sophavia home page, and the fruit collection")

---

## Project Snapshot

| Role | Team | Project Duration | Tools | System Scope |
| --- | --- | --- | --- | --- |
| Product Design / Research / Development | Solo project (AI-assisted) | 2026/08 - Present | Figma, Google Stitch, Next.js, Supabase, Claude Code | Live website |

---

## Context

### Project Background

When you teach yourself, nobody sets your schedule or checks your progress. Goals stall at "when I have time," notes and progress scatter across tools, and the plan fades away.

[Sophavia](https://sophavia.vercel.app) (sign-up required) brings goals, study plans, notes, and resources together, then tries to give people a reason to come back.

### Target Users

Self-directed learners preparing for an exam or picking up a new skill, who have to plan their own progress.

**I'm the first user.** The only interview completed so far is with myself, and the persona is based on it. This is a self-study project, so its findings can't yet speak for other learners.

### Project Goals

- Make it easier to start studying each day
- Use gamification to sustain motivation without turning the tool into a source of pressure
- Test the design through my own use, then decide what to change next

---

## Research & Insights

### Key Findings / Main Problems

1. **Low motivation stood out most**: two interview questions weren't about motivation, yet both answers came back to it: "I often feel unmotivated" and "I need to find motivation to keep learning."
2. **Not knowing where to start**: the obstacle wasn't a lack of resources, but not knowing the first step.
3. **Fear of the tool becoming a burden**: it should be "a helper, not the cause of the trouble."

### Key Insights

The first and third findings pull against each other. **The stronger the nudge, the better it brings people back, and the more likely it is to feel like pressure.** Every round since has worked on that trade-off.

---

## Design Process

### Round 1: Connect the Learning Flow

I started with four modules: goals, study plans, resources, and notes. The only game mechanic was a daily streak, because it could be calculated from completed study tasks without adding any steps.

During visual design, I checked text contrast across the palette. White text on the amber button measured only 2.93:1, below WCAG AA, so I switched to dark navy text and raised it to 5.72:1.

### Round 2: Make Starting Easier

I assumed I wasn't opening Sophavia because I forgot, or because starting took too much effort. So I added:

- **Today's tasks**: see what to do as soon as the home page opens
- **Just 5 minutes**: start a timer without deciding what to study first
- **Streak freezes**: cover a missed day or two automatically, so one gap doesn't end everything
- **Calendar subscription**: bring study plans into a calendar I already check

![Today's tasks and the 5-minute start](../images/Sophavia/today.png "Today's tasks and the 5-minute start")

### Round 3: Let the Reminder Come to Me

About 10 days after launch, I still didn't feel motivated to open it every day.

The problem wasn't missing features. **Every mechanic lived inside the site, so none of them could reach me unless I opened it.** Round 3 added two things:

- **A Taiwan golden rain tree that can wither**: it grows when I study and droops or yellows when I don't, but it never dies, and it recovers once I return
- **Evening reminders through LINE or browser push**: sent only if I haven't studied that day, with a message about how the tree is doing

![The wisdom tree and daily streak](../images/Sophavia/tree.png "The Round 3 wisdom tree and daily streak")

### Round 4: From Fear of Loss to Visible Growth

After using it, I found a single tree wasn't clear enough. It looked much the same every day and didn't show which goal my time had gone to.

So I redesigned it as a **wisdom forest**: one tree per goal, growing taller with study time and slowly aging once it reaches full height. Each goal can have its own color, so the trees are easy to tell apart.

Trees no longer yellow or wither either. After a few days without studying, the whole forest just bows slightly, then lifts again as I return. Growth already earned never shrinks.

![The wisdom forest](../images/Sophavia/forest.png "The wisdom forest: one tree per goal")

After launch, I brought other study records onto the trees too:

- **Notes hang lanterns, finished milestones bloom**, so a tree remembers what I did, not just how many hours I put in
- **Overdue tasks become fallen leaves under the tree**: a reminder only, never affecting the tree itself. Hiding overdue tasks in settings hides the leaves as well
- **A "This week" view**: either a nursery (one row per goal, a sapling for each day I study) or tree rings (one ring per week, wider the more I study)
- **Growth animation**: when I finish a task, the tree grows and the ring widens, so studying today is something I can see
- **Marimba sounds**: finishing a task, writing a note, or reaching a milestone plays a short real marimba recording. Sound is off by default and can be turned on in settings

I also reorganized the home page. The forest, the week view, and the streak now share one card, with today's tasks right below, so opening the site shows what to do today.

![This week as tree rings](../images/Sophavia/rings.png "This week, shown as tree rings: one ring per week")

The forest went live on December 21, 2026, and these additions followed the next day. It's too early to tell how well they work.

### Round 5: Let Finished Goals Stay

Reviewing the design with the Octalysis framework, I noticed the tool had nothing for what happens after a goal is done. Once a goal was achieved, its tree simply left the forest, and the effort seemed to go with it.

I prototyped two directions: turning the tree into a fruit for a collection, or moving the whole tree to a separate forest. I liked the fruit but didn't want the tree to disappear, so I kept both:

- **A fruit in the collection**: its size, color depth, and pattern come from total study time, notes, and milestones, so no two fruits look alike
- **The tree moves to a distant hillside**: a finished goal becomes a small tree behind the forest, with its fruit on a branch
- **A record for each goal**: clicking a hillside tree or a fruit shows the start and end dates, total study time, and the tree as it was on the day the goal was finished

![The fruit collection](../images/Sophavia/collection.png "The collection: one fruit for each finished goal")

![A finished goal's record](../images/Sophavia/record.png "Opening a fruit shows the goal's record")

The collection **doesn't show a row of empty slots**, just one "next one" slot at the end. Empty slots can spark the urge to collect, but they can also turn into pressure.

The fruit collection went live on December 23, 2026.

### Key Design Decisions

**Mechanics that create pressure are allowed, but users must be able to turn them off.**

Streaks, overdue tasks, fallen leaves, and a bowing tree all rely on not wanting to lose something. I considered avoiding them entirely, but that would leave the biggest problem, low motivation, mostly unsolved. I also didn't want to use every trick available just to bring people back.

The rule I settled on: every mechanic like this ships with an off switch. Turning it off only hides it or stops the reminders. The record stays.

![Gamification controls](../images/Sophavia/settings.png "Gamification controls")

---

## Impact

### Results

- The site is live, with sign-up by email or Google account
- All five rounds are live, the latest turning finished goals into fruit
- Every game mechanic is listed with the motivation it uses and how to turn it off

This is what I've built. **It isn't yet evidence that people keep learning for longer.** I'm still observing that.

### Testing Approach

Each feature has a recorded launch date, so I can compare completed tasks and actual study time across periods. Pre- and post-surveys are ready too, covering motivation, pressure, and whether anyone turned a mechanic off.

During the observation period, the free database paused itself and the site was down for about a week. I'll exclude that time so an outage isn't mistaken for lost motivation. A daily job now keeps it from pausing again.

---

## Reflection

### Current Limitations

- I'm the only research participant so far, and also the designer, so full objectivity is hard.
- No one else has done a usability test yet.
- Some features launched on the same day, which makes their effects hard to separate.

### What I Would Do Differently

- Interview at least two or three other learners before building more features.
- Launch one major mechanic at a time, for clearer before-and-after comparisons.

### Key Learnings

- "It works" and "I want to open it" are different things. Design for retention has to show up where people already look.
- Stronger gamification isn't always better. Letting people decide how much pressure to accept is part of the design.

### Skills Demonstrated

- Product design: turning usage feedback into iterations, feature trade-offs, and prioritization
- Gamification: analyzing motivation with the Octalysis framework and setting an opt-out rule
- Research planning: period comparison, pre- and post-surveys, documented limitations
- Development: Next.js, Supabase, LINE reminders, browser push
