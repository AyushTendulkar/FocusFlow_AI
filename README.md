# FocusFlow AI

An offline-first, dark-themed productivity desktop app for students, built with Tauri 2, React, TypeScript and SQLite.

## Current MVP
- Dashboard with task completion, weekly activity and habit check-ins
- Task creation, completion, deletion, category, priority and due dates
- Weekly calendar view
- Habit tracking with completion history
- Pomodoro focus timer (custom focus duration, short/long break modes)
- Basic analytics from local task/session data
- Offline rule-based productivity suggestions (not generative AI)
- Local JSON backup export
- SQLite persistence in the Tauri desktop app, with browser localStorage fallback for web preview

## Requirements (Windows)
- Node.js LTS
- Rust stable (MSVC toolchain)
- Microsoft C++ Build Tools with **Desktop development with C++**
- WebView2 Runtime (normally present on Windows 11)

## Run in development
```powershell
npm install
npm run tauri dev
```

For a browser-only preview (uses localStorage instead of SQLite):
```powershell
npm run dev
```

Build the frontend:
```powershell
npm run build
```

Build Windows installers:
```powershell
npm run tauri build
```

## Important notes
- This is the first functional MVP, not the finished product.
- Google sign-in, Google Calendar sync and Gemini API integration are intentionally not enabled yet. They need OAuth configuration and secure credential handling; never place a Gemini API key in frontend source or a distributed desktop binary.
- The AI assistant page currently uses transparent, local rule-based suggestions. It does not claim to be Gemini.
- Data is stored locally. Use **Settings → Export backup** to create a JSON backup.
- If SQLite cannot initialize, the app logs a warning and retains browser storage as a fallback; the desktop build should be tested on the target Windows machine.

## Next milestones
1. Add editable tasks, recurring tasks and richer calendar events.
2. Add habit streak calculations and monthly heatmap.
3. Add desktop notifications and timer persistence across app restarts.
4. Add guest/Google account linking and optional Calendar sync.
5. Add Gemini through a secure backend/proxy or a user-configured local secret flow.
6. Add tests, accessibility pass, installer validation and college project documentation.
