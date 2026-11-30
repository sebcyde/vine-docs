# Getting started

Vine adds a Gantt chart to every Jira project. It plans with the issues,
dates and links you already have. There is nothing to import and no second
copy of your data.

## Open the plan

After Vine is installed, open any Jira project and choose **Vine** in the
project's navigation. You might find it under **More** or **Apps**. Vine shows
every issue in the project:

- **Bars** run from each issue's Start date to its Due date.
- **Rows** follow the hierarchy: epics, then their issues, then subtasks. Parents
  show a bracket that spans their children.
- **Arrows** show "blocks" links. A red dashed arrow and a red **!** mean an issue
  starts before something blocking it ends.
- **Gold diamonds** along the top are your project's release dates.
- **Shaded columns** are weekends; **hatched** ones are holidays.
- **The green line** is today.

Click an issue key, or double-click its bar, to open it in Jira.

## Find your way around

| Control | What it does |
|---|---|
| Days · Weeks · Months · Quarters | Zoom the timeline |
| Today | Scroll back to today |
| Filter issues or people | Show only matching issues (their parents stay visible for context) |
| ▸ / ▾ next to a parent | Collapse or expand its children |
| Capacity | Show or hide the team capacity rows |
| Baseline | Compare the plan with a saved snapshot |
| *n* unscheduled | Issues with no dates, ready to schedule |
| Undo · Redo arrows | Undo and redo the last change |
| Export | Download the plan as Excel or CSV |
| Views | Open or save a layout (zoom, filter, collapsed rows, capacity, baseline) for the team |
| Settings | Capacity, working days and holidays for this project |
| ? | Opens this guide |

## Who can do what

Vine uses Jira's own permissions. Every change is made as you, so Jira's
rules always apply.

| You can… | If you have… |
|---|---|
| See the plan | Browse projects (you only see issues you can see in Jira) |
| Move and resize bars, schedule issues | Edit issues **and** Schedule issues |
| Draw dependencies | Link issues |
| Change settings, save or delete baselines | Edit issues |

People without edit rights see the plan read-only, with a note explaining
why.

## Dates Vine uses

Vine reads and writes Jira's **Start date** and **Due date** fields. If your
site has no Start date field, Vine plans with due dates only and says so at the
top of the plan. To plan start dates too, add the Start date field to your
issue screens.

An issue with only a due date shows as a one-day bar on that date.

## Next steps

- [Planning and dependencies](planning.md): move work and keep dependent issues in order
- [Team capacity](capacity.md): see who is overloaded, week by week
- [Baselines and export](baselines-and-export.md): track slip and share the plan
