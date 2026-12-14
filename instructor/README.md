# Instructor kit

Use this kit to run Jira Flight School with up to 20 students at the same time.

## The three-part training environment

| Space / board | Who writes? | Purpose |
|---|---|---|
| **FLY · Flight Deck Digital (Training)** | Nobody except the instructor | Read-only reference aircraft: Golden-Template-style workflow, sprint history, bounce-backs, regressions and deliberate data-quality traps. Every JQL answer on the site is verified against it. |
| **HGR · Hangar (Student Practice)** | Students, each in their own seat | Seats 01–20. Each seat has a label `seat-NN`, an epic `SNN · Meal Pre-order`, a 14-item backlog (60 points) and its own Scrum board. |
| **Velocity Forensics (read-only)** board in HGR | Nobody | Six engineered sprints (`FOR-2026.q3.1`–`.6`), one per velocity mechanic: clean, scope creep, re-estimation, carry-over, Ready-for-Release and sub-task trap, backdated start. |
| **DTP · Digital Portfolio (Training)** | Nobody except the instructor | Holds the Initiatives above the FLY epics: DTP-1 Day-of-Travel Self-Service (FLY-1, FLY-2, FLY-4, FLY-6), DTP-2 Baggage Transparency (FLY-3), DTP-3 Ops Platform Modernization (FLY-5). Needs the Premium Initiative level. |
| **Jetstream Release Plan** (Plans) | Learners in their own scenario only; nobody saves | Sources: FLY board 3 + DTP. Story points, Target start/end, team Jetstream at 24 points per sprint, Scenarios + Auto-scheduler + Releases. |

## Permissions to set before class
- **FLY:** students get *Browse projects* only. Optionally allow *Add comments* if you run the Rovo summary demos live.
- **HGR:** students get *Browse*, *Create*, *Edit*, *Transition*, *Schedule*, *Link* and **Manage sprints**. Manage sprints is needed for the Velocity Lab sprint missions.
- **DTP:** students get *Browse projects* only.
- Don't give students *Administer projects*. They don't need it.

## Plans (Premium trial)

The sandbox runs on a **Jira Premium trial**. Trials expire, so confirm a paid Premium training site before the pilot.

- **Plan:** *Jetstream Release Plan*, `/jira/plans/2/scenarios/2/timeline` (Baseline). Team **Jetstream** is an Atlassian team (Scrum, linked to board 3, capacity **24** points per sprint), and every FLY work item has Team = Jetstream.
- **Hierarchy:** Settings → Work items → Work type hierarchy has Initiative above Epic. This applies to every company-managed space on the site.
- **Your demo scenario:** *DEMO storm (Jetstream 17)* sets JET-2026.q4.4 capacity from 24 to 17 and shows **23 / 17 points allocated, 135%**. Leave it unsaved.
- **The scenario rule:** every learner or crew creates `S{SEAT} storm` (Scenario menu → Manage scenarios → Create a new scenario → Copy of Baseline), works only there, opens **Unsaved changes** to review, unticks **Send update notifications**, then presses **Discard**. **Nobody presses Save.** A save from any scenario rewrites FLY sprints for everyone and breaks the verified answers.
- **Team-field JQL gotcha:** `Team = "Jetstream"` is valid but returns nothing. JQL needs the team id: `Team = d34deb10-a7d1-4776-8f7e-428d488ef44b`.
- **Reference dashboard:** *JFS · Jetstream Flight Deck* (`/jira/dashboards/10001`) and its eight `JFS ·` filters. Don't let students edit it. They build their own `S{SEAT} ·` copies.

## Seat assignment
Hand out seat numbers 01–20 on the attendee list. Learners pick their seat in the site's top bar. Every `{SEAT}` in lab text and JQL then becomes their number, and **Open my seat board ↗** links to their own board.

## Watching the room
- `project = HGR AND updated >= -15m ORDER BY updated DESC`: live activity feed.
- A dashboard **Two-Dimensional Filter Statistics** gadget on `project = HGR`, with Labels as the X axis and Status as the Y axis, shows progress per seat.
- `project = FLY AND updated >= -1h`: should stay empty during class. If it doesn't, someone wrote to the reference aircraft. A saved Plans scenario is the most likely cause on a Plans day.
- Open the plan's **Unsaved changes** dialog with *Last modified by: All* now and then, to see whose scenario is collecting drafts.

## Running the quick checks
Each big idea is followed by a **Picture to remember** and a 30-second **inline quick check** (one question). Every lesson then ends with **Key takeaways** and a short **Quick check** (usually two questions). Together they tell you, before the missions, whether the idea landed.
- **Use the inline checks as pulse checks.** When you reach one, read the question aloud and give the room 30 seconds before anyone clicks. If hands split, re-teach with the picture just above it.
- **Pause after each lesson.** Give the room two minutes, then ask for a show of hands on any question that took more than one try. Re-teach that point with the lesson's screenshot.
- **Wrong answers teach.** A wrong pick explains the misconception and lets the learner try again. Nothing is graded; first-try answers earn 10 miles each.
- **Recap before the checkride.** Each level page has a recap that gathers every lesson's takeaways. Give learners a minute with it, then run the checkride (pass mark 80%).
- Progress is saved in each learner's browser. The table of contents shows a quick-check meter and ticks each lesson whose checks are solved.

## Present the slides
Each level has a deck: [`slides-l1.html`](../slides-l1.html), [`slides-l2.html`](../slides-l2.html), [`slides-l3.html`](../slides-l3.html). They run in any browser, with no app or login.
- **Move:** → or Space for the next step (fragments appear one by one, then a poll's answer is revealed), ← to go back. Click the right of a slide to advance.
- **G** shows every slide, grouped by lesson, so you can jump anywhere. **N** opens speaker notes with the demo clicks, an elapsed-time counter and the next slide's title. **F** goes full screen.
- **Polls:** ask for a show of hands, then press → (or click an answer) to reveal it with the reason.
- **Handouts:** **P** prints one slide per page; choose *Save as PDF* to share a copy.
- Link to a lesson's slides with its id, for example `slides-l1.html#gs-3`.

The [cheat sheet](../cheatsheet.html) and the [study guide](../study-guide.html) (practice exam and flashcards) are for learners after class. The study guide is generated from the lesson pages: after editing lessons, run `python3 courses/_shared/build_study_guide.py .` from the workspace root.

## Reset between cohorts
Run [`reset-seats.js`](reset-seats.js) from the browser console while signed in as an admin. It's non-destructive:
1. Original seat items go back to To Do with their original points and come out of sprints.
2. Anything students created is relabeled `archived-seat-NN`, so it leaves the board but stays searchable.
3. A fresh board is created per seat, so the next cohort's velocity chart starts empty.
4. It prints a new `SEAT_BOARDS` map. Paste that into `assets/js/site.js` and push.

Then clean up Plans by hand:
5. In the *Jetstream Release Plan*, open Scenario menu → **Manage scenarios** and **delete every `S{SEAT} storm` scenario**. Keep Baseline and *DEMO storm (Jetstream 17)*.
6. Switch to Baseline and check **Unsaved changes** is empty. If it isn't, discard. Never save.
7. Run `project = FLY AND updated >= -1d` to confirm nobody saved a scenario into FLY. If something did change, revert it from the item history.

## Related courses: the Crew Academy series

Three standalone one-day courses, built around a fictional Crew Scheduling team in its own CRW training space:

- 101 Beginner, *Getting to Know Jira and Rovo*: https://varoonsahgal.github.io/jira-crew-beginner/
- 201 Intermediate, *Managing Team Delivery in Jira*: https://varoonsahgal.github.io/jira-crew-intermediate/
- 301 Advanced, *Jira Planning Analytics and Connected Work*: https://varoonsahgal.github.io/jira-crew-advanced/
