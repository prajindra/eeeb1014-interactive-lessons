# Lecturer dashboard

`dashboard/index.html` is a single HTML file that analyses Moodle **Interactions reports** from the lesson activities. Everything happens in the browser: the report is never uploaded anywhere.

## What it shows

- **Summary:** how many students opened the lesson, have not started, completed it, or need attention, plus the average and median mark.
- **Subtopic grid:** one row per student and one column per subtopic, coloured by first-try accuracy. For the adaptive lesson, each cell shows the mastery state: mastered, needs practice, completed with review, in progress, or not started.
- **Subtopic filter:** choose one or more subtopics, or "Subtopics 1 to N", and every figure, chart, table and export is recalculated for just those subtopics.
- **Mark distribution** and the **hardest questions** (lowest first-try success), with each question's text and answer.
- **Students table:** search, filter (in progress, completed, needs attention, no answers yet) and sort. Click a student for their full record by subtopic and by question.
- **Exports:** copy the email addresses of the students shown (for reminders), a summary CSV, a CSV of every answer, and print.
- **All topics tab:** a cross-topic overview when several reports are loaded.

## How it recognises a report

The dashboard knows the subtopics and questions of all nine lessons. It identifies a report by "Topic N" in the activity name, by the number of questions (unique for every lesson), or by keywords such as Python, MATLAB or Arduino.

## Notes

- Staff accounts (addresses ending in `@uniten.edu.my`) are left out of the student statistics. To change the domain, edit `isStaff` in the file.
- A student's mark is the share of questions right on the first try. In the adaptive lesson, it's the share of subtopics mastered.
- `demo/T3_demo_interactions_report.csv` is a demo report with fictional students, for trying the dashboard.
