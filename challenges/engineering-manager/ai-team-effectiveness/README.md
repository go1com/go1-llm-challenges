# Is AI improving delivery?

You are the Engineering Manager of a team building and operating a customer-facing Go1 product. The team has progressively gained access to AI coding tools. Your product partner wants to know whether AI is helping and what the team should do next.

Use the supplied synthetic exports to prepare for that conversation. Use an LLM and a working environment of your choice. Share your screen, talk through your decisions and checks, and create something the team could inspect and update. You have 30 minutes. Ask the interviewer for context if you need it.

## Context and files

The exports cover work started during 2026. The snapshot was taken on 15 January 2027, so some events fall in January 2027. All records are fictional. Dates are calendar dates.

| File | What it records |
| --- | --- |
| `people.csv` | Engineering roster with home region, level and the date AI tools became available to each engineer. |
| `availability.csv` | Estimated working availability by engineer and month. A value of 1.0 represents a normal working month. |
| `work_items.csv` | One row per item started in 2026. `queued_on` is queue entry, `opened` is the start of work and `completed` is the first recorded completion. Size points are planning estimates. `follow_up` records any follow-up known at the snapshot date. |
| `pull_requests.csv` | PR activity with work item and author IDs. A work item can have several PRs. `lines_added` includes `test_lines_added`. `rework` indicates recorded follow-up on a PR. |
| `deployments.csv` | Deployment dates and incidents linked within 48 hours. Slash-separated dates use day/month/year. |
| `team_comments.csv` | Selected comments from team conversations. |

Keep your recommendation at team level.
