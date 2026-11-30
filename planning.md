# Planning and dependencies

## Move and resize work

- **Drag a bar** to move the issue. It keeps its length.
- **Drag either end** of a bar to change its start or due date.
- Dates snap to whole days. Each change is saved to Jira straight away.

Parents that roll up their children's dates (shown as a bracket) can't be
dragged themselves. Move their children instead.

## Undo and redo

Every change can be undone with **Undo** (⌘Z or Ctrl+Z) and redone with
**Redo** (⇧⌘Z or Ctrl+Shift+Z). Undo writes the old dates back to Jira, so
it works even after the change has been saved. The confirmation message
after each change also has an **Undo** button.

## Dependencies

Vine shows Jira's **Blocks** links as arrows from the blocking issue to the
blocked one.

**To add a dependency**, hover over a bar. A small circle appears at its right
end. Drag from the circle onto the issue it blocks. Vine creates an ordinary
"blocks" link in Jira, so it shows on both issues too.

If the new link means the blocked issue now starts too early, Vine offers to
move it.

### Conflicts

When an issue starts on or before the day something blocking it ends, Vine
draws the arrow red and dashed, and marks the issue with a red **!**. Hover
over the marker to see which issues it's waiting for.

## Moving dependent issues

With **Move dependent issues** ticked, moving an issue later also pushes back
the issues it blocks. They're pushed far enough to start on the next working day
after it ends, and so on down the chain.

Before saving a move that affects other issues, Vine shows every change it
will make. You can choose **Move all** or move only the issue you dragged.

Vine never pulls dependent issues earlier, and it doesn't move issues that
already start late enough. Due-date-only issues keep having only a due date.

## Working days

Durations and pushes count working days only. Weekends, public holidays and
company holidays are skipped, as set in **Settings**.

## Scheduling issues with no dates

The **unscheduled** button lists issues with neither a start nor a due date
(done issues and parents are left out). **Schedule** gives an issue three
working days starting today (or the next working day), and you can then drag it into
place.

## Large projects

Vine loads up to 5,000 issues per project, 100 at a time. With more, it shows
the first 5,000 in rank order and tells you so.
