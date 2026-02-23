# SDLC Diagnostic Interview Tool

Single-file, offline-first SDLC diagnostic application for consultants.
No login, no backend, no cloud dependency.

## Start in 30 Seconds

1. Open `sdlc-diagnostic.html` in a modern browser.
2. Create or select an engagement.
3. Use **Interview** mode to answer guided questions.
4. Review findings in **Dashboard** mode.
5. Export structured data in **Export** mode.

## What This Tool Does

- Guides consultant interviews with profile-aware branching questions
- Adapts flow for hardware and/or offshore delivery models
- Surfaces constraints, bottlenecks, and contradiction signals
- Tracks open unknowns explicitly
- Suggests next probes to increase confidence
- Exports structured JSON for offline AI analysis

## What This Tool Is Not

- Not client-facing reporting software
- Not a maturity scoring or traffic-light dashboard
- Not a replacement for consultant judgment
- Not dependent on Jira/Azure/other live integrations

## UX/Accessibility Standards

- Bootstrap 5 native components for consistency and responsiveness
- Mobile-first layout with keyboard-accessible controls
- Blue/grey professional palette with warning semantics
- WCAG 2.1 AA-oriented design choices:
  - meaningful labels and relationships
  - keyboard operability
  - visible focus behavior
  - color not used as sole status signal
  - contrast-friendly visual design

## Data & Portability

- State persists in browser `localStorage`
- Supports multiple engagements on one machine
- JSON export includes profile, responses, flags, unknowns, probes, and notes
- JSON import restores prior exports locally

## Project Structure

```
sdlc-diagnostic.html      -- Single-page diagnostic application
README.md                 -- Usage and operating guide
docs/
  understanding.md        -- Architecture and design rationale
  question-bank.md        -- Full phase/topic question catalog
```

## Notes

- Recommended browsers: current Chrome, Edge, Firefox, Safari.
- For strongest workflow, run interviews in full-screen and use Dashboard for synthesis before export.
