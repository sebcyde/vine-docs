# FAQ and troubleshooting

**Where is Vine in my project?**
In the project's navigation, as **Vine**. It may be under **More** or
**Apps** if the navigation is full.

**Does Vine copy my issues anywhere?**
No. Vine reads issues from Jira each time you open the plan, and every change
is written straight to the issue. The only things Vine stores are your plan
settings and baselines, inside Atlassian's cloud. See
[Security and data handling](data-security.md).

**Why can't I move bars?**
You need both the *Edit issues* and *Schedule issues* permissions in the
project. The note at the top of the plan says what's missing. If your Vine
licence isn't active, the plan is read-only until it is renewed.

**Why are some issues not on the chart?**
Issues with no start or due date are under the **unscheduled** button. Done
issues without dates are left out. You only see issues you can see in Jira.

**My site has no Start date field.**
Vine then plans with due dates only, and each issue shows as a one-day bar.
Jira Software sites usually have a Start date field; add it to your issue
screens so Vine can use it.

**Which links count as dependencies?**
Jira's standard **Blocks** link type ("blocks" / "is blocked by").

**Moving an issue pushed other issues. How do I get them back?**
Press **Undo**. It restores every issue the move changed. To move just one
issue, untick **Move dependent issues** first, or choose **Move only** in the
preview.

**Capacity looks low or empty.**
Check that issues are assigned and estimated in the unit you chose in
Settings. The capacity row says how many of a person's issues have no
estimate. Done issues and parent issues aren't counted.

**Can I plan across several projects?**
Not yet. Vine plans one project at a time. Cross-project plans are on our
roadmap.

**Does Vine work in dark mode?**
Yes. Vine follows Jira's light and dark themes.

**Something else?**
See [Support](support.md).
