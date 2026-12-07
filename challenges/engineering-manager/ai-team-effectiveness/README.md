# Is AI improving delivery?

You are the Engineering Manager of a team building and operating a customer-facing Go1 product. The team has progressively gained access to AI coding tools. Your product partner wants to know whether AI is helping and what the team should do next.

Use the supplied synthetic exports to prepare for that conversation. Use an LLM and a working environment of your choice. Share your screen, talk through your decisions and checks, and create something the team could inspect and update. You have 30 minutes. Ask the interviewer for context if you need it.

## Context and files

The extracts cover work opened during calendar year 2026; follow-up dates can extend into 2027. The snapshot was taken on 15 January 2027. All people and records are fictional.

AI coding tools were unavailable in January–March. Six people gained access on 1 April; another six on 1 May; the remaining eight on 1 July. Access is not a record of actual tool usage. `people.csv` gives the home region, broad level and access date for each member of the engineering team. `availability.csv` is a monthly estimate of working availability, with 1.0 representing a normal month; it is not a time sheet.

`work_items.csv` contains one record per work item, with its product area, work type and relative size estimate assigned during planning. `queued_on` is when the item entered the team’s queue, `opened` is when work started and `completed` is its first recorded completion. The extract only includes items started during 2026. Size points are approximate, not a measure of customer value. `follow_up` is the type of follow-up recorded by the snapshot, if any; `none` means no follow-up was recorded, not that none occurred. The completion date is the first recorded completion; later reopenings do not update it, and resolution dates are not included. Bug work can be reopened; UI follow-up may concern accessibility or responsive behaviour; and integration follow-up may concern a system contract. These fields do not measure the severity or completeness of follow-up.

`pull_requests.csv` is an export of PR activity, linked to its work item and author. A work item may have multiple PRs. `checkin_comment` is the check-in message as exported. `lines_added` includes `test_lines_added`; both are additions, not net change or an assessment of quality. `rework` marks PRs recorded as needing follow-up, but does not describe severity or capture every defect. Dates are calendar dates and review waits include non-working days.

`deployments.csv` comes from the deployment export. A new reporting system was introduced on 1 July. Dates from the old system use ISO year-month-day; the new system exports day/month/year. An incident is one linked to a deployment within 48 hours. The counts are incomplete measures of quality and the observation window varies near the end of the extract.

`team_comments.csv` contains selected comments from team conversations, not a representative survey or a complete record. The exports are operational records and may contain extraction or recording issues. No individual-level performance ranking is requested.
