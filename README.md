# FocusFlow AI

<p align="center">
  <strong>An offline-first productivity desktop application for students.</strong><br />
  Plan your day, build habits, stay focused, and understand your progress — all in one place.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Tauri-2.x-24C8DB?logo=tauri&logoColor=white" alt="Tauri 2" />
  <img src="https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black" alt="React" />
  <img src="https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Storage-SQLite-003B57?logo=sqlite&logoColor=white" alt="SQLite" />
  <img src="https://img.shields.io/badge/Status-MVP-orange" alt="MVP" />
</p>

## Overview

**FocusFlow AI** is a dark-themed desktop productivity app designed to help students organize everyday tasks and study sessions. It combines task management, a weekly calendar, habit tracking, a Pomodoro timer, and progress analytics in a lightweight desktop experience.

The application is built with **Tauri 2, React, TypeScript and SQLite**. It is designed to work offline, with local persistence in the desktop app and a browser-storage fallback for web preview.

> **Project status:** Functional MVP. Some planned integrations, including Google sign-in, Google Calendar synchronization and Gemini-powered responses, are not implemented yet. The current suggestions are local, rule-based recommendations.

## Features

- **Productivity dashboard** — See task completion, weekly activity and habit check-ins.
- **Task management** — Create, complete and delete tasks; organize them by category and priority, and set due dates.
- **Weekly calendar** — Review your tasks and plan your week.
- **Habit tracker** — Check in on habits and review their completion history.
- **Pomodoro focus timer** — Set a focus duration and switch between focus, short-break and long-break modes.
- **Progress analytics** — View summaries based on locally stored task and focus-session data.
- **Productivity suggestions** — Get basic offline, rule-based suggestions based on your activity.
- **Local data storage** — SQLite persistence in the Tauri desktop app, with localStorage fallback in the browser preview.
- **Backup export** — Export your local data as a JSON file from Settings.

## Screenshots

Screenshots are not currently included in the repository. Add genuine screenshots of the running application to `docs/screenshots/`, then uncomment and update the image entries below.

<!--
### Dashboard
![FocusFlow AI dashboard](docs/screenshots/dashboard.png)

### Tasks and calendar
![Tasks and calendar](docs/screenshots/tasks-calendar.png)

### Habits and focus timer
![Habits and focus timer](docs/screenshots/habits-timer.png)

### Analytics
![Productivity analytics](docs/screenshots/analytics.png)
-->

## Tech Stack

| Technology | Purpose |
| --- | --- |
| [Tauri 2](https://v2.tauri.app/) | Desktop application shell |
| [React](https://react.dev/) | User interface |
| [TypeScript](https://www.typescriptlang.org/) | Type-safe application code |
| [Vite](https://vite.dev/) | Frontend development and build tooling |
| [SQLite](https://www.sqlite.org/) | Local desktop data persistence |
| [Tauri SQL Plugin](https://v2.tauri.app/plugin/sql/) | SQLite integration |
| [Recharts](https://recharts.org/) | Data visualization |
| [date-fns](https://date-fns.org/) | Date utilities |
| [Lucide React](https://lucide.dev/) | Interface icons |

## Requirements

For Windows development:

- Windows 10/11
- [Node.js LTS](https://nodejs.org/)
- [Rust stable](https://www.rust-lang.org/tools/install)
- Microsoft C++ Build Tools with **Desktop development with C++**
- [WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) (normally available on Windows 11)

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/AyushTendulkar/FocusFlow_AI.git
cd FocusFlow_AI
```

### 2. Install dependencies

```bash
npm install
```

### 3. Run the desktop application

```bash
npm run tauri dev
```

### Run in a browser (preview)

```bash
npm run dev
```

The browser preview uses localStorage as its storage fallback; it is not the same as testing the packaged desktop application.

## How to Use

1. **Launch FocusFlow AI** using the desktop development command or a built installer.
2. **Open the dashboard** to get an overview of tasks, weekly activity and habit check-ins.
3. **Add tasks** with a category, priority and due date. Mark tasks complete as you finish them.
4. **Plan your week** using the weekly calendar view.
5. **Track habits** by recording check-ins and reviewing their history.
6. **Start a focus session** with the Pomodoro timer. Choose a focus period or a short/long break.
7. **Review your progress** in the analytics area and use the local suggestions to reflect on your productivity.
8. **Back up your data** from Settings → Export backup and keep the generated JSON file somewhere safe.

*Exact labels and available controls may vary as the MVP evolves.*

## Build

Check the frontend TypeScript and create a production build:

```bash
npm run build
```

Build the Windows desktop application and installer:

```bash
npm run tauri build
```

## Data, Privacy and Integrations

- The current MVP is designed around local data storage and offline use.
- Use **Settings → Export backup** to export a JSON backup.
- The browser preview uses localStorage; the Tauri desktop app uses SQLite when the database initializes successfully.
- Google sign-in and Google Calendar sync are planned, but are not enabled in this MVP.
- Gemini integration is also planned. Current productivity suggestions are rule-based and run locally; they are not generated by Gemini.
- Never commit API keys, OAuth client secrets, passwords or other credentials to the repository. Any future Gemini integration should use a secure backend or a carefully designed user-managed secret flow.

## Roadmap

- [ ] Editable tasks and recurring tasks
- [ ] Richer calendar events
- [ ] Habit streaks and a monthly activity heatmap
- [ ] Desktop notifications and timer persistence across restarts
- [ ] Optional Google account linking and Calendar synchronization
- [ ] Secure Gemini-powered assistance
- [ ] Automated tests, accessibility improvements and installer validation

## Resources

- [Tauri 2 documentation](https://v2.tauri.app/)
- [Tauri SQL plugin](https://v2.tauri.app/plugin/sql/)
- [React documentation](https://react.dev/learn)
- [TypeScript documentation](https://www.typescriptlang.org/docs/)
- [Vite documentation](https://vite.dev/guide/)
- [SQLite documentation](https://www.sqlite.org/docs.html)
- [Recharts documentation](https://recharts.org/en-US/)

## Contributing

Suggestions and improvements are welcome. For substantial changes, consider opening an issue first to discuss the proposed feature.

## License

No license has been specified for this repository yet. Until a license is added, the default copyright restrictions apply.

---

<p align="center">Built as a student productivity project by <strong>Ayush Tendulkar</strong>.</p>
