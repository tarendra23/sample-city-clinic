# Sample City Clinic — Frontend Redesign

A responsive, patient-first UI redesign for the **Sample City Clinic** internship task. It preserves the clinic's core information while fixing contrast, mobile layout, action hierarchy, doctor availability states, and form feedback.

## What Changed
- **Responsive layout:** Built for `360px`, `768px`, and `1440px` viewports without horizontal overflow.
- **Light & dark themes:** Dedicated surface, text, and semantic tokens (all normal text targeting ≥ 4.5:1 contrast), persisted in `localStorage`.
- **Doctor directory:** Department filtering, clear availability badges, disabled booking for fully booked doctors, and a **No doctors available** empty state.
- **Appointment form:** Labeled fields, inline validation, focus rings, loading spinner state, reset handling, and a confirmation banner.
- **Emergency clarity:** Separated 24/7 emergency contact details and non-emergency notices from routine booking actions.

## Structure
- `index.html` — Redesigned single-file clinic page, theme system, and interactive states.
- `starter.html` — Original starter file kept for side-by-side comparison.

## Live Demo
Add your Vercel or Netlify URL here after deployment.
