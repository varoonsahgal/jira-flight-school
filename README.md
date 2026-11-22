# Jira Flight School ✈

Course site for **Working with Jira** for Digital Technology teams, served with GitHub Pages.

| Page | What it is |
|---|---|
| `index.html` | Home: departures board, levels, pilot logbook, pre-flight checklist |
| `syllabus.html` | Full syllabus: modules, objectives, durations, formats, prerequisites, demo and sandbox plan, asks |
| `ground-school.html` | Level 1: Getting to Know Jira, plus the Rovo readiness checkride |
| `first-officer.html` | Level 2: Golden Template, planning, JQL, dashboards, Zephyr essentials |
| `captain.html` | Level 3: advanced JQL, Plans, eazyBI, Zephyr at scale, automation and agents, MCP, Git |
| `rovo.html` | Rovo Flight Manual (all levels) |
| `jql-simulator.html` | Interactive JQL challenges against the sandbox (39, including three Premium hierarchy challenges) |
| `mcp.html` | Claude + Atlassian MCP handbook and Co-Pilot Protocol |
| `missions.html` | Mission Control and the IROPS Day capstone |

## Sandbox

Missions run against the **FLY – Flight Deck Digital (Training)** space. Every JQL block has a **Run in Jira ↗** button. To point it at another Jira site, use the field in the site footer (the setting is saved per browser).

The sandbox runs on a **Jira Premium trial**, so these are live:

- **Plans:** *Jetstream Release Plan* (`/jira/plans/2/scenarios/2/timeline`). Sources: Jetstream - Sprint Board (FLY board 3) and the DTP space. Story points, Target start/end dates, team **Jetstream** (Atlassian team, Scrum, 24 points per sprint), with Scenarios, Auto-scheduler and Releases turned on. Used in Captain CP-2, CP-M2, CP-M7 and the IROPS capstone.
- **Scenario rule:** every learner or crew copies Baseline into its own scenario `S{SEAT} storm`, reviews **Unsaved changes** (with update notifications unticked) and then discards. **Nobody presses Save**, because saving rewrites FLY sprints for everyone.
- **Initiative level:** Initiative → Epic → Story → Subtask. The **DTP · Digital Portfolio (Training)** space holds DTP-1 to DTP-3 above the FLY epics, so `portfolioChildIssuesOf()` works.
- **Reference dashboard:** *JFS · Jetstream Flight Deck* (`/jira/dashboards/10001`) on eight shared `JFS ·` filters, toured in First Officer FO-4.

Still not installed: eazyBI, Zephyr, Confluence and a Git integration. Those lessons run as demos or walkthroughs.

Trials expire. Confirm a paid Premium training site before the pilot.

## Local preview

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

Mission Control's index is built by fetching the level pages, so it needs http(s). It won't load from `file://`.

Progress (miles, checklists, quiz results) is stored in each learner's browser with `localStorage`. Nothing is sent to a server.

## The Crew Academy series

Three standalone one-day courses, built around a fictional Crew Scheduling team in its own CRW training space:

- 101 Beginner, *Getting to Know Jira and Rovo*: https://varoonsahgal.github.io/jira-crew-beginner/
- 201 Intermediate, *Managing Team Delivery in Jira*: https://varoonsahgal.github.io/jira-crew-intermediate/
- 301 Advanced, *Jira Planning Analytics and Connected Work*: https://varoonsahgal.github.io/jira-crew-advanced/
