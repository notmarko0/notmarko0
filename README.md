# Marko Batur

Final year undergraduate at FER, University of Zagreb, and a professional footballer. I build mobile apps and tools around AI, and I work with AI coding agents every day.

## Main projects

### SelfPeak
AI training planner for the gym and football, live on the App Store. It builds a personal plan from your goals, equipment and level.

React Native, Expo, TypeScript, Supabase, Gemini API

[App Store](https://apps.apple.com/app/id6799457809) | [Website](https://selfpeak.fit)

![SelfPeak: weekly plan, home screen, live workout and watch app](images/selfpeak.png)

### GlasFlow

Dictation app for Mac and iPhone. On the Mac it grows out of the notch while you talk, then cleans up the text and types it where the cursor is.

Swift, SwiftUI, Metal, Whisper

![GlasFlow opening on Control + Space, listening, transcribing and pasting in the MacBook notch](images/glasflow.webp)

![GlasFlow activity overview, demo content](images/glasflow-overview.png)

### Maestro

Study system that does the preparation for me. In the evening a server turns lectures and past exams into a complete study unit in OneNote. In the morning the plan for the day is on my phone, and in the evening one tap per topic adjusts the next one. Running every day since October, for six courses.

Courses are ranked by how much study time is left per day until the next exam. The server then runs headless Claude Code on a schedule, with a limit on new units per day, and rejects answers it cannot parse. I built it with Claude Code in Claude Grid: a written spec and plan first, then subagents, with the full test suite as the gate.

Python, Claude Code, Microsoft Graph, Telegram, systemd

![Maestro: what happens at 22:30, 07:30 and 21:00, how I built it with Claude Code and subagents, and how it runs on my server](images/maestro.png)

### Engage #2 hackathon
Predicting which task an air traffic controller is working on, from recorded task lists. Team of three, 4th place overall and the best placed Croatian team.

Python, LightGBM, Kaggle

### Claude Grid
Runs several Claude Code, Codex and Gemini sessions side by side in one terminal window, each in its own git worktree. Works on Mac, Linux and Windows through WSL.

Shell, tmux, git

[Code](https://github.com/notmarko0/claude-grid)

![Claude Grid with Claude Code, Codex and Gemini panels, demo content](images/claude-grid.png)

### Drive Mode

Hands-free voice control for Claude Code, in Croatian and English. One Flic button does everything: a click starts the dictation, a second click sends the prompt, and the answer is read aloud. A hook saves a git checkpoint before every prompt, so holding the button undoes the last change, and another hook blocks pushes and deploys, since I am not looking at the screen.

Shell, Lua, Python, Hammerspoon, Wispr Flow, Azure Speech, Claude Code hooks

![Drive Mode: a spoken prompt, the answer read aloud and the three Flic button actions, demo content](images/drive-mode.png)

### Termini

iPhone app for booking and tracking appointments, in real use since November. All data stays on the phone, with no account and no cloud. It keeps clients, earnings and referrals in one place.

React Native, Expo, TypeScript, SQLite

![Termini: week overview, appointments, a client with referrals and the client list, demo content](images/termini.png)

## Smaller tools

- **Home server**: an old laptop that blocks ads, keeps encrypted backups and runs local language models. Docker, llama.cpp

Some of the code is private. I am happy to walk through it.
