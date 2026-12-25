# 🍅 Pomodoro Focus Timer

A clean, dark, single-file Pomodoro timer to help you focus in sprints and rest on purpose. No installs, no sign-up, no dependencies — just open it and start.

## ✨ Features

- **Three modes** — Focus (25 min), Short Break (5 min), Long Break (15 min)
- **Smart cycle** — after every 4 focus sessions, the timer automatically suggests a long break; progress dots show where you are in the cycle
- **Circular progress ring** — colour-coded per mode (red = focus, green = short break, blue = long break)
- **Task name** — type what you're working on and it stays visible inside the ring
- **Sound alert** — gentle beeps when a session ends, generated with the WebAudio API (no audio files)
- **Daily stats** — sessions completed today, focus minutes today, and all-time sessions, saved in `localStorage` so they survive reloads
- **Keyboard shortcuts** — `Space` to start/pause, `R` to reset
- **Live tab title** — remaining time shows in the browser tab, so you can glance at it from another tab
- **Mobile responsive** — works comfortably on phone and desktop

## ▶️ How to run

Just open `index.html` in any modern browser:

```bash
# Option 1: double-click index.html
# Option 2: serve it locally
python3 -m http.server 8000
# then visit http://localhost:8000
```

## 🛠️ Tech

- Plain **HTML, CSS, and vanilla JavaScript** — one file, zero dependencies
- **SVG** for the progress ring
- **WebAudio API** for the completion beep
- **localStorage** for persistent daily stats

## 🍅 The Pomodoro Technique

1. Pick a task and start a 25-minute focus session.
2. Work on only that task until the timer rings.
3. Take a 5-minute break.
4. After 4 focus sessions, take a longer 15-minute break.
