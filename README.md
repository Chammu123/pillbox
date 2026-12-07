# Pillbox – a no-typing medicine tracker for elderly parents

Pillbox is a single web page that helps elderly parents keep track of their daily medicines, and helps their family see if a dose was missed.

Typing is hard and error-prone, so the parent never types anything. A family member sets the medicines up once by tapping, and the parent only taps big **Taken** buttons.

## Features

**10 languages:** English, Español, Français, हिन्दी, தமிழ், తెలుగు, ಕನ್ನಡ, മലയാളം, বাংলা, मराठी. The first time the app opens, it asks for the language with big buttons, each written in its own script. It can be changed any time from the language button at the top. Labels, dates, times and Read aloud all follow the chosen language.

**For the whole family: one app, several people**
- Add each person by name (for example Amma, Appa, Paati), with their own colour and photo
- Big name cards at the top to switch person; the whole screen takes that person's colour so it's hard to tick the wrong person's tablet
- Each person has their own medicines, daily checklist, weekly history and prescriptions, and Read aloud starts with their name

**For the parent (daily use)**
- **Automatic or All timings:** in Automatic mode, the phone's local clock picks the current timing (Morning, Afternoon or Night) and shows only the tablets for now. All timings shows the whole day.
- In each timing, two tables, **Before food** and **After food**, with large checkboxes to mark each tablet as taken (the time is recorded)
- Photo of the actual tablet or strip, or a drawn tablet icon in its real colour and shape
- **Read aloud** button on every card (for example, "Morning. BP tablet. White round. After food.")
- A banner when a time of day has passed and a medicine hasn't been taken
- Large, high-contrast text (Atkinson Hyperlegible, a font designed for low vision), plus a dark mode

**For the family (setup, opened by pressing and holding the Setup button)**
- Pills listed by timing, with **Add to Morning / Afternoon / Night** and **Remove** for each timing
- **The strip photo is the name:** a photo of the tablet strip or box shows the exact printed name and strength, so nobody has to type it. When Pillbox is opened inside Claude, Claude also reads the printed name (for example "Glycomet-GP 2 500 mg + 2 mg") and fills it in for the family member to check. We tested a free on-phone text reader too, but shiny foil strips defeated it, and a wrong name is worse than none, so it was left out. Handwritten prescriptions are deliberately never read.
- Add people by name, then add medicines by tapping only: photo, purpose (BP, Sugar, Thyroid…), colour, shape, time of day, before or after food. Typing a name is optional.
- Weekly view with ✓ taken / ✗ missed and a list of missed doses
- **Prescriptions**: save photos or screenshots of the doctor's prescriptions, ready to show at the pharmacy
- Times of day can be changed (default 8 AM, 1 PM, 8 PM)

**Privacy:** all data, including photos, stays in the phone's browser (IndexedDB). There is no server and no login. Only inside Claude is a strip photo sent to Claude to read the name, and the app says so on screen.

## How to use

Open `index.html` in any browser (it is one self-contained file), or visit the GitHub Pages link. To try it quickly, tap **Try with sample medicines**.

## How it was built

I designed and built Pillbox with the help of Claude Code. The main design rule is that elderly users never have to type: setup is done by tapping, photos replace names, and tablets are read aloud. Pillbox is one self-contained HTML/CSS/JavaScript file, including all 10 languages, hosted free on GitHub Pages. Handwritten prescriptions are deliberately not read by AI, because a misread dose is dangerous.

## Limitations

- It is a tracker, not an alarm: a web page can't ring when it's closed. We tried phone-calendar reminders, but they were too complex for elderly users. Instead, Setup shows a short guide for setting daily alarms once in the phone's Clock app, with the exact times and labels to use. When an alarm rings, opening Pillbox shows the tablets for that time. A yellow banner inside the app also shows any time of day whose tablets were not taken.
- Data stays on one device and doesn't sync between phones.
- It does not replace instructions from a doctor or pharmacist.
