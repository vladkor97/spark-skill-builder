---
name: weekly-report
description: Generate a weekly status report HTML file from a list of completed tasks. Use when the user wants a weekly report, status summary, or sprint recap as a downloadable file.
---

# Weekly Report Generator

Turns a list of completed tasks into a clean one-page HTML status report.

## Workflow

1. Ask the user for the week's completed tasks, blockers, and next-week priorities (if not already provided).
2. Generate a single self-contained HTML file styled as a one-page report.
3. Save the file to `/mnt/user-data/outputs/weekly_report_<date>.html`.
4. Call `present_files` to surface it to the user.
5. Tell the user they can open it in a browser and print to PDF.

## Style

- Clean, professional, single page (fits on one screen / one printed page).
- Three sections: Done, Blockers, Next Week.
- Inline CSS only; no external dependencies except a Google Fonts link.

## Notes

- Keep it to one file.
- If the user gives a long task list, group by project.
