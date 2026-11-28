# 💣 Room Bomb – Smart Campus Room Assistant

**Challenge 01 · Infineon · Smart Campus Room Assistant**

Rooms on campus are often booked but empty: someone reserves a room, doesn't show up, and nobody else can use it.
**Room Bomb** makes sure a room only stays booked if you actually come.

## How it works

1. **Log in once** with your university username. Your email is `<username>@edu.aau.at`, and all messages go there.
2. **Book up to 4 hours per day.** Split them however you like. Cancelled hours come back.
3. **"Are you coming?"** You get a message 30 minutes before your booking. Say **No** and the room is freed right away, with no penalty.
4. **The bomb starts.** At the start of your booking, the door screen shows a bomb with a 15-minute fuse.
5. **Cut the fuse.** Tap **"I'm here"** on the board within 15 minutes.
   - On time → 🎉 confetti, "Defused!"
   - Late but in time → 😤 "You're late!"
   - Last second → 😅 "Phew!"
6. **BOOM.** Nobody shows up → 💥 explosion, the room turns green and is free for anyone, and the booker gets a strike.
7. **3 strikes** → no bookings until the end of the semester.

## The door screen (on the Infineon PSOC™ Edge E84 board)

| State | Screen |
| --- | --- |
| Free | 😴 green, "Free now until 14:00", tap to book |
| Booking started | 💣 yellow, burning fuse + countdown |
| 5 min left | 🔥 orange, bomb shakes, faster beeps |
| Last minute | 🚨 red flashing, beep every second |
| No-show | 💥 BOOM, then 👻 "Ghost booking!" |
| Checked in on time | 🎉 confetti, "Defused!" |

## Project parts

- **`app.py`**: the booking system (Python + Flask). It holds the rules, the logins, the emails and the strikes, and it serves:
  - `http://localhost:5000`: the student booking page
  - `http://localhost:5000/screen/HS 1`: the animated door screen (preview of the board)
  - `GET /api/rooms/<room>/screen`: what the board should show (state, texts, seconds left)
  - `POST /api/rooms/<room>/checkin`: the board calls this when someone taps "I'm here"
- **Board (ModusToolbox, C)**: the door screen on the PSOC™ Edge E84 touch display, built with LVGL.

## Run it

```
py -m pip install flask
$env:DEMO=1; py app.py        # demo timings: the 15-minute fuse becomes 45 seconds
```

Then open `http://localhost:5000` and log in with `anna`, `ben`, `chiara` or `david` (any password).

Optional real emails: set `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS` (for example, a Gmail app password).

## Demo notes

- Timings are sped up in demo mode (`DEMO=1`).
- The university login and emails are simulated; the challenge allows simulated signals.
- Data is kept in memory and resets on restart.
