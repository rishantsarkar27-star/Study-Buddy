# Study Buddy: Smart Study Planner

Study Buddy is a browser-based study planner that turns daily study logs into clear feedback. Students record what they studied, for how long and with what level of confidence. The application then shows where their time goes, which subjects are weak or neglected, and how far they are from a weekly study-hours goal.

The application requires no account, no login and no backend server. All data is stored in the browser using `localStorage`, and the application works on both laptop and phone screens.

## Table of Contents
1. [Features](#features)
2. [Smart Alerts](#smart-alerts)
3. [Additional Features](#additional-features)
4. [Definitions](#definitions)
5. [Design](#design)
6. [Technology](#technology)
7. [Running the Application](#running-the-application)
8. [Deployment](#deployment)
9. [Testing](#testing)
10. [Data and Privacy](#data-and-privacy)

## Features

| Area | Description |
|------|-------------|
| Add a session | A form records the date, subject, optional topic, minutes studied and confidence (1 to 5). Blank required fields, minutes outside 1 to 1440, a missing confidence rating, invalid dates and future dates are rejected with a message beside the field. The subject must be a recognisable subject: random characters (for example "asdfgh") and unknown words are refused, and likely misspellings receive a one-click "Did you mean...?" suggestion. |
| Saved history | Every session is listed newest first and stored in the browser, so records remain after a refresh or when the browser is reopened. |
| Edit and delete | Any record can be corrected or removed. Deleting shows an Undo option. The dashboard, charts, progress bar and alerts update immediately after every change. |
| Filter and search | History can be filtered by subject and by date range (with All, 7-day and 30-day presets) and searched by subject or topic. Selecting a subject in the chart also filters the history. |
| Goal and dashboard | The weekly goal (in hours) is editable. The dashboard shows the hours studied in the last 7 days, the weakest subject, an all-time total, a study streak, a weekly progress bar with the remaining time, a study-time-per-subject chart (last 7 days or all time) and a day-by-day chart of the last 7 days. |
| Smart alerts | Alerts are recalculated from the stored data whenever it changes. See the next section. |

## Smart Alerts

- **Inactivity:** "You haven't studied Science for 3 days. Time to revise it!" appears for any subject last studied three or more days ago and disappears when a recent session is logged.
- **Weekly target:** "You're 7 hours short of this week's target." is calculated from the current week's total and changes to a confirmation message when the goal is met.
- **Low confidence:** a reminder appears when the weakest subject has a latest confidence rating of 1 or 2.
- **Exams:** an alert appears for any exam due within seven days.
- **Daily nudge:** a reminder appears when nothing has been logged today.

Each alert includes a detail line, and where relevant an action button such as "Log Science session" that opens the form with the subject filled in.

## Additional Features

- **Study coach:** recommendations generated from the student's own data (priority revision, confidence boost, weekly pace, exam preparation and subject balance), each with a one-click action.
- **Focus timer:** 15, 25, 45 and 60 minute presets with a progress ring, a countdown in the browser tab title, a completion chime and a button that pre-fills the form with the completed session.
- **Exam countdown:** exams are stored with a date and show the days remaining. Upcoming exams feed the alerts and the study coach.
- **Study streak:** the number of consecutive days with at least one logged session.
- **Living background:** the subjects and topics entered by the student appear as floating words, together with related terms and line sketches (for example, the topic "cells" adds a cell, mitochondria and DNA). The background grows with study time and with the length of the streak, and an item remains until every session that uses it is deleted.
- **Dark mode:** a switch in the header. The application follows the system setting until the user chooses a theme, and the choice is remembered. Colours change with a smooth transition.
- **Collapsible history:** the history section can be minimised and restored, and the state is remembered.
- **Demo and data menu:** loads fictional sample data or clears all entries.

## Definitions

- **This week** means the last 7 days, including today and the 6 days before it.
- **Weakest subject** is the subject whose most recent session has the lowest confidence rating. Ties are resolved in favour of the subject studied least recently.
- **Study streak** counts consecutive days, ending today or yesterday, that contain at least one session.

## Design

The interface uses a complementary colour scheme built around olive `#999900` for content sections.

| Role | Colour | Rationale |
|------|--------|-----------|
| Sections | Olive `#999900` (hue 60) | Key colour. Dark text on it has a contrast ratio of about 5:1. |
| Text and outlines | Deep violet `#241b52` (hue about 250) | Complement of olive, which makes both colours appear more vivid. |
| Buttons and progress | Violet-blue `#4a3df0` (hue about 244) | Complementary accent, used sparingly for actions and progress. |
| Page background | Lavender `#f1ecff`, tinted by the most-studied subject | Light tint of the complement, which lets the olive sections stand out. |
| Summary cards | Butter `#f5f0a6`, lime `#e2efa2`, amber `#ffe0a3` | Analogous to olive and lighter in value, so key figures read as highlights. |
| Alerts | Amber, rose, leaf green and periwinkle pastels | Semantic colours kept at a single pastel value and saturation. |

The proportions follow a 60-30-10 balance: approximately 60 percent light background, 30 percent olive and 10 percent violet accents. Dark mode keeps the same scheme with a deep violet background, dark olive sections, violet outlines and cream text.

The layout adapts from a two-column arrangement on laptops to a single column on phones. Controls are labelled and keyboard accessible, and animations and transitions are disabled for users who prefer reduced motion.

## Technology

| Category | Tool | Purpose |
|----------|------|---------|
| Markup | HTML5 | Page structure, forms and semantic elements |
| Styling | CSS3 (custom properties, grid, flexbox) | Responsive layout, theming and transitions |
| Logic | Vanilla JavaScript | Validation, date calculations, charts, timer, coach and alerts |
| Persistence | Web Storage API (`localStorage`) | Browser-only storage of sessions, goal, exams and preferences |
| Audio | Web Audio API | Completion chime for the focus timer |
| Graphics | Inline SVG and CSS | Sketches, icons, timer ring and bar charts |

No frameworks, external libraries, fonts, CDNs, trackers, passwords or API keys are used. The application is a single `index.html` file and requires no build step. It is designed for current versions of Chrome, Edge, Firefox and Safari.

```text
study-buddy/
├── index.html   Application (markup, styles and scripts)
└── README.md
```

## Running the Application

Open `index.html` in a modern web browser. No installation is required.

## Deployment

1. Push `index.html` and `README.md` to a public GitHub repository.
2. In the repository, open **Settings**, then **Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**, choose the `main` branch and the `/ (root)` folder, and save.
4. The site is published at `https://<username>.github.io/<repository>/` and opens without a login.

## Testing

The following scenarios describe the expected behaviour:

1. Log a Science session dated four days ago. The inactivity alert for Science appears.
2. Log a Science session dated today. The Science alert disappears and the weekly shortfall decreases.
3. Set the weekly goal to 10 hours and log 3 hours in the last 7 days. The alert reports that the student is 7 hours short.
4. Edit and delete a session. Totals, charts, progress and alerts update immediately, and Undo restores a deleted session.
5. Submit blank fields, negative minutes, zero minutes, a future date or an invalid date. Each is rejected with a message.
6. Enter an unrecognisable subject such as "asdfgh". The session is rejected. Enter "Chemestry" and the suggestion "Chemistry" is offered.
7. Refresh the page or reopen the browser. All sessions, the goal, exams and theme are retained.
8. Toggle dark mode. The theme changes smoothly and persists after a refresh.

## Data and Privacy

All data remains in the user's browser and is never transmitted. The sample data supplied with the application is entirely fictional. Clearing the browser's site data removes all stored sessions.
