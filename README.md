# FreelanceHub v2

A full-featured freelance marketplace built with React, Redux Toolkit, React Bootstrap, React Hook Form, and React Router v6. All data persists via localStorage — no backend required.

## Getting Started

```bash
npm install
npm start       # dev server → localhost:3000
npm run build   # production build
```

## Demo Accounts

| Role | Email | Password |
|------|-------|----------|
| Freelancer | alex@example.com | password |
| Client | morgan@company.com | password |

Use the shortcut buttons on the Login page to auto-fill.

## Tech Stack

- React 18 + React Router v6
- Redux Toolkit (authSlice, jobsSlice, applicationsSlice, uiSlice)
- React Bootstrap (Navbar, Modal, Form, Badge, ProgressBar, Tabs, Tooltip, Toast…)
- React Hook Form (Login, Register, PostJob, Apply Modal, Profile, Portfolio)
- localStorage persistence with seeded demo data

## Extra Features

- Saved Jobs (bookmarked per user)
- Bid amounts on proposals
- View counter on job detail
- Profile completeness progress bar
- Badge counters in nav/sidebar for pending apps
- Bar charts on dashboards (pure CSS)
- Activity feeds on dashboards
- Reviews/ratings on Profile
- Contact search + typing indicator in Messages
- ScrollToTop on route change
