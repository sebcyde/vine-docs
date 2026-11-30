# Security and data handling

How Vine handles your data, for security reviews and questionnaires. Every
answer describes how the app actually works today.

| Question | Answer |
|---|---|
| Platform | Atlassian Forge. All code runs on Atlassian's infrastructure. |
| Runs on Atlassian eligible? | Yes, confirmed by the Forge CLI on deploy. |
| Does the app store end-user data? | Yes, a little. Per-project plan settings and baselines, in Forge storage for your site (see the privacy policy). Issue data is read from Jira when the plan is shown and not stored. |
| Where is data stored? | Inside Atlassian, following the site's data residency. No external storage. |
| Does the app send data outside Atlassian? | No. There are no egress permissions or remotes in the manifest. |
| Personal data stored | Atlassian account IDs of people given their own capacity or time off, with their weekly capacity and time-off dates. No names, emails or avatars. |
| Personal data reporting | Vine reports the account IDs it stores to Atlassian's personal data reporting API weekly, and deletes data for closed accounts. |
| Data read but not stored | Issue summary, type, status, assignee, parent, start and due dates, estimates and "blocks" links; project versions; the current user's project permissions. |
| Data written to Jira | Start and due dates of issues the user moves or schedules, and "blocks" issue links the user draws. Nothing else is changed. |
| Scopes requested | `read:jira-work`, `write:jira-work`, `read:jira-user`, `storage:app`, `report:personal-data` |
| Access control | Jira reads and writes run as the signed-in user, so Jira enforces their permissions. Changing settings or baselines requires permission to edit issues in the project, checked on the server. Projects' settings and baselines are kept apart. |
| Content safety | Issue text is rendered as text, never as HTML. Spreadsheet exports neutralise formula injection. |
| Isolation between customers | Forge storage is isolated per installation. |
| Data retention | Settings and baselines are kept until changed or deleted by users, or until the app is uninstalled (per Forge's retention policy). |
| Analytics or tracking | None. |
| Third-party sub-processors | None besides Atlassian. |
| Logging | Forge app logs hold only counts from the weekly personal data report and platform errors. They never include issue content or account IDs. |
| Vulnerability reporting | sebcyde@hotmail.com |
| Developer access to customer data | None. |
