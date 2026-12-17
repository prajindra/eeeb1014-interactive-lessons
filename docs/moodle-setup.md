# Using the lessons in Moodle

Each lesson in `downloads/scorm/` is a SCORM 1.2 package. Moodle records the score, completion, each answer (as an *interaction*) and each subtopic (as an *objective*).

## Add a lesson

1. Turn **Edit mode** on, then **Add an activity or resource → SCORM package**.
2. Name it, for example *Topic 3: Structured Programming (interactive notes)*. Keeping "Topic N" in the name helps the dashboard recognise the report.
3. Under **Package file**, upload the `.zip`.
4. Recommended settings:

| Setting | Value | Why |
|---|---|---|
| Display package | **Current window** | A new window is often blocked as a pop-up. |
| Force new attempt | **No** | Students continue where they stopped. |
| Number of attempts | Unlimited | It's self-study, not an exam. |
| Grading method | Highest grade | |

5. Save. Students should click **Enter**, not **Preview**: Preview saves nothing.

## Update a lesson

Open the activity's **Settings → Package file**, delete the old `.zip`, upload the new one and save. Students' progress is kept.

## Track the class

1. Open the activity, then **Reports → Interactions report**.
2. Download it as Excel or CSV.
3. Open the [lecturer dashboard](../dashboard/index.html) and drop the file in.

To keep the dashboard inside Moodle, add it as a **File** resource that is hidden from students, with Display: *Open*.
