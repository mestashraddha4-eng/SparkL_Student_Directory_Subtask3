# SparkL Student Directory — Task 2, Subtask 3

A browser-based prototype continuing the Student Directory created for Task 2 Subtask 2. This update focuses on **Add Centre Filtering**, while retaining the same simulated student records and profile workflow.

## What changed for Subtask 3

- Added a **Centre Overview** section with one selectable card for All Centres and each centre represented in the sample dataset.
- Each centre card shows the number of sample learners assigned to that centre.
- Selecting a centre card applies the same centre filter as the dropdown; both controls stay synchronised.
- Added an active-filter status line showing the selected centre and/or current name/UID search.
- Kept combined filtering as an AND condition: a record must match both the selected centre and the name/UID query.
- Clear Filters resets both controls and restores the complete directory.
- Kept the student profile view and the existing Subtask 1-compatible data unchanged.

## Subtask 3 acceptance checks

| Check | Expected result with the current sample data |
|---|---|
| Centre A | Student A and Student C (2 learners) |
| Centre B | Student B (1 learner) |
| Centre C | Student D (1 learner) |
| All Centres / Clear Filters | All 4 learners |
| Centre A + Student A | Student A only |
| Centre A + `SPK-SIM-001` | Student A only |
| A centre + a non-matching name/UID | Clear “No matching students found” state |

## Run locally

1. Install Python 3 if it is not already installe.d.
2. Open a terminal in this folder.
3. Run `py -m http.server 8000` on Windows (or `python -m http.server 8000`).
4. Open `http://localhost:8000` in a browser.

No packages or build step are required. Stop the server with Ctrl+C.

## Data integrity

- The four simulated learner UIDs and three centre IDs are retained from Subtask 1.
- Student A's illustrative 2026–27 attendance summary remains unchanged.
- Unavailable assessment values remain unentered. No grades, dates, observations, or progress values are fabricated.
- Demo sign-in is a visual prototype gate only, not real authentication.
