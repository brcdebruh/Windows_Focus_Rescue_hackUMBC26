# Windows Focus Rescue

A screen-time manager for Windows: tracks foreground app time, sets per-app
daily limits, and blocks an app with an overlay once its limit is hit.

Windows-only (uses `pywin32` and the Windows registry).

---

## The Problem

In a modern age where attention is largely geared towards screens and app usage, there is a prominent epidemic of time being wasted as well unconsciously reduced focus. This application is largely geared towards those who want to take back their focus and keep track of their usage of other applications. We also drew inspiration from the screen-time feature of IOS and mac, so we decided to make a version for Windows. This project is ultimately to help those get away from excessive screens to being in the outside world living the experience that truly makes us happy.

---

## Technologies

- Python 3.10+
- Tkinter + `ttk`
- `psutil` -> process monitoring
- `pywin32` -> foreground window detection
- Windows Registry -> installed-apps list, system theme detection

---

## how to set up, build, or run it

```bash
git clone https://github.com/RamezElhadad/windows-focus-rescue.git
cd windows-focus-rescue
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python main.py
```

---

## Key Features

- **Foreground-only tracking**:- counts time only when an app is focused
  and you're actually active (idle detection via last input time)
- **Per-app daily limits**:- set individual minute limits, enabled per app
- **Blocking overlay**:- covers the app when its limit is reached, with:
  - "+5 More Minutes" (requires the parent password)
  - "Close App"
- **Parent lock**:- password-protected limit settings, hashed with salted PBKDF2
- **Theming**:- Dark / Light / Match Windows, plus 11 color palettes
- **Statistics**:- today / this week / this month totals, per-app breakdown

---

## My role

I lead the team of 4 in coming up with the ideas for the layout and features of the app. I worked on the overlay block portion for the desired apps/websites to block.

---

## Screenshots

[[---](https://devpost.com/software/windows-os-screen-time)](https://devpost.com/software/windows-os-screen-time)

---



## Project Structure

```text
windows-focus-rescue/
├── main.py             # Entry point
├── config.py           # File paths, timing intervals, security constants
├── theme.py            # Palettes + dark/light/system mode resolution
├── process_utils.py    # Windows process discovery and naming
├── tracker.py          # AppTimeTracker — background foreground-time tracker
├── app.py              # ScreenTimeApp — window, tabs, parent-lock, blocker overlay
├── requirements.txt
├── README.md
└── screentime_data.json  # auto-generated on first run
```

---

## How to Test it

1. **Set a parent password** — Dashboard → "Who is using the PC"
2. **Set app limits** — App Limits tab (parent password required), enable an
   app, set its daily minute limit
3. **Track usage** — Tracking tab shows live foreground time and running apps
4. **View stats** — Statistics tab shows daily/weekly/monthly totals and
   per-app limit status
5. **When a limit is hit** — a blocking overlay appears over that app's window

