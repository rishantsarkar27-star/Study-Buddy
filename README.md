# Study Buddy – Smart Study Planner

A simple browser-based study tracker. Students log daily study sessions and get clear feedback: where their time goes, which subject is weakest, which subject has been neglected, and how far they are from a weekly study-hours goal.

**Live app:** _add your GitHub Pages link here_

## Screenshots
_Add screenshots here (dashboard on laptop, dashboard on phone, add/edit form, filtered history). Tip: use the "load sample data" link in the empty history to get realistic data._

## Features

| # | Feature | How it works |
|---|---------|--------------|
| F1 | Add an entry | Form with date, subject, optional topic, minutes, confidence (1–5). Rejects blank fields, minutes that are not whole numbers from 1 to 1440, confidence outside 1–5, and invalid or future dates. The subject must be a real subject: gibberish such as "asdfgh", random letters and unknown words are rejected, and likely typos get a one-click "Did you mean...?" fix. Topics are checked for obvious random letters. |
| F2 | Saved history | All sessions listed newest first (the History card can be minimized and maximized with an icon, and remembers your choice) and stored in the browser's `localStorage`, so they survive refresh and reopening. No account or server. |
| F3 | Edit and delete | Every record has Edit and Delete buttons. Dashboard, chart, progress and alerts re-render immediately. |
| F4 | Filter and search | Filter by subject and date range, and search by subject or topic. |
| F5 | Goal and dashboard | Weekly goal in hours; total hours for the last 7 days, study time per subject (bar chart), weakest subject, and a progress bar. |
| F6 | Smart alerts | See below. |

**Smart alerts** (recalculated after every add, edit or delete):
- "You haven't studied *Science* for 3 days. Time to revise it!" for any subject whose last session was 3 or more days ago. It disappears when a recent session is added.
- "You're 7 hours short of this week's target." based on the current week's total, or a success message when the goal is met.
- A low-confidence reminder when a subject's latest confidence is 1 or 2.
- A nudge when nothing has been logged today.

**Extras:** a study-streak card, a 7-day activity strip, a "buddy" message that reacts to your weekly progress, and a **living background**: the subjects and topics you log float in the background in their own words, together with themed doodles (equations for Science and Maths, dates for History, code for Computer Science, maps for Geography, and so on). More minutes and longer streaks add more doodles, and the page tint follows your most-studied subject. Your subject and topic names float in the background too, together with related words and hand-drawn style sketches (for example a topic like "cells" brings in a cell, mitochondria and DNA). They grow with study time and stay until the sessions using them are deleted.

**Definitions used**
- "This week" = the last 7 days, including today and the 6 days before it.
- Weakest subject = the subject with the lowest confidence on its most recent session (ties go to the subject studied least recently).
- Study streak (bonus) = consecutive days, ending today or yesterday, with at least one session.

## Layout
App bar with the streak pill, theme switch and a **Demo & Data** menu (load sample data / clear all). Below it: alert cards with one-click "Log <subject> session" actions, four KPI cards (the weekly goal progress has an **Edit goal** button), and the log form beside the subject chart. On phones everything stacks into one column.

## Study tools and detail
- **Smart alerts** have a message plus a detail line, a live "N active" count, and success states (weekly goal achieved, all subjects studied within 3 days). Exams due within 7 days raise their own alert.
- **Study coach:** data-driven tips (priority revision, confidence boost, weekly pace, exam prep, subject balance), each with a one-click action.
- **Focus timer:** 15, 25, 45 or 60 minute presets with a progress ring, tab-title countdown, a gentle chime and a "Log session" button that pre-fills the form.
- **Exam countdown:** add exams with a date; they show days left and feed the alerts.
- **Faster logging:** Today/Yesterday chips, duration presets and confidence buttons labelled Struggling to Confident.
- **History and chart:** All/7d/30d presets, a summary line, friendly dates (Today, Yesterday), an All time / Last 7 days chart toggle, click a chart bar to filter the history, and an Undo toast after deleting.

## Colour theory
| Role | Colour | Why |
|------|--------|-----|
| Sections (cards) | Olive `#999900` (hue 60°, S 100%, L 30%) | Key colour. Dark text on it has about 5:1 contrast (white would only reach 3:1). |
| Text, outlines, shadows | Deep violet `#241b52` (hue ~250°) | Complement of olive (240°), so the pair makes each other look more vivid. |
| Buttons, progress bar, chart columns | Violet-blue `#4a3df0` (hue ~244°) | Complementary accent, used sparingly for actions and progress. |
| Page background | Lavender `#f1ecff`, tinted by your top subject | Light tint of the complement, so olive stands out. |
| Stat cards | Butter `#f5f0a6`, lime `#e2efa2`, amber `#ffe0a3` | Analogous to olive (39° to 70°) but lighter, so key numbers stand out as highlights. |
| Alert notes | Amber, rose, leaf green, periwinkle pastels | Semantic hues kept at one pastel value and saturation so they feel like one family. |

Overall the page follows a 60-30-10 balance: about 60% light lavender, 30% olive, 10% violet accents. Muted text inside sections uses full dark ink and error messages sit in white chips, because red on olive only reaches about 2:1.

**Dark mode:** a sun/moon switch in the header. It follows your system setting until you pick one, then remembers your choice in the browser. The same complementary scheme is kept: deep violet page, dark olive sections, violet outlines and cream text (about 6:1 contrast), with a smooth fade between themes (disabled for people who prefer reduced motion).

## Tools and libraries
- HTML, CSS and vanilla JavaScript in a single file (`index.html`)
- Browser `localStorage` for persistence
- No frameworks, no external libraries, no fonts or CDNs, no API keys or secrets
- The chart is drawn with plain HTML/CSS bars

## Run locally
Open `index.html` in any modern browser.

## Deploy (GitHub Pages)
1. Push `index.html` and `README.md` to a public GitHub repository.
2. Go to **Settings → Pages**, set the source to the `main` branch (root), and save.
3. Open the published link in a private/incognito window to confirm it works without login.

## Data
All data is stored only in your own browser. The sample data is fictional.

## Quick test checklist
1. Add a Science session dated 4 days ago: the "haven't studied Science" alert appears.
2. Add a Science session dated today: the alert disappears.
3. Set the goal to 10 and log 3 hours: the alert says 7 hours short.
4. Edit and delete a session: totals, chart and alerts update at once.
5. Try blank fields, `-5` minutes and a future date: each is rejected with a message.
6. Refresh the page: all data is still there.
