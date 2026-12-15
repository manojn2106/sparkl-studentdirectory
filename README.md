# Project SparkL — Student Directory & Multi-Year Profile

> **Notice:** All student records in `students.json` and `data.js` are **simulated sample data** created for Task 2 prototype testing. No real children's data is included.

## Features Implemented
- **Subtask 2 — Student Directory & Search:** Displays simulated student cards and filters in real time by **Name** or **UID**, with a clear empty state.
- **Subtask 3 — Centre Filtering:**
  - Dynamic **Filter by Centre** dropdown populated from the centres in `students.json` (`Centre 1 - Koramangala`, `Centre 2 - Hebbal`, `Centre 3 - Indiranagar`).
  - **All Centres** / **Clear Filters** restores all simulated records.
  - **Combined Filter + Search:** `getFilteredStudents()` evaluates `matchesCentre && matchesQuery` together so centre selection and Name/UID search never override each other.
- **Subtask 4 — Multi-Year Student Profile:** Opens personal fields and separate academic-year cards (`2024-25`, `2025-26`, `2026-27`) with `Not recorded` for missing fields.
- **Task 3, Subtask 2 — Attendance Views:** Student profiles include yearly and monthly attendance views using simulated attendance entries. Academic years display July through June, month names are human-readable, and changing the period updates the entries, present/absent totals, and attendance rate. Periods without entries show an empty state.
- **Task 3, Subtask 3 — Learning Levels and Assessments:** Each academic-year record shows starting and ending levels for Kannada, English, and Mathematics in separate columns. Periodic assessment results appear in a separate table with their period labels and each subject's recorded level. Missing assessment data is shown as `Not recorded`; level labels remain marked as placeholders from the sample data and are not inferred.
- **Structured Educator Observations:** Student profiles include a dated form for general development, behaviour, memory, language proficiency, comprehension, and conceptual understanding. Saved observations appear with their selected category and date and are stored in browser local storage under the simulated student UID. The form limits text to 500 characters and reminds educators not to enter sensitive or identifying details.
