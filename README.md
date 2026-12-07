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
- **Daily reminders that never need changing:** one reminder per time of day (Morning, Afternoon, Night) in the phone's calendar – one tap adds it to Google Calendar as a daily repeating event, or download a calendar file for any other calendar app. The phone notifies at that time every day, even when Pillbox is closed. The reminder doesn't list tablets: tapping it opens Pillbox straight to the tablets for right now. So when tablets are added or removed, nobody has to touch the calendar – important for elderly users. No server and no cost.

**Privacy:** all data, including photos, stays in the phone's browser (IndexedDB). There is no server and no login. Only inside Claude is a strip photo sent to Claude to read the name, and the app says so on screen.

## How to use

Open `index.html` in any browser (it is one self-contained file), or visit the GitHub Pages link. To try it quickly, tap **Try with sample medicines**.

## How it was built

I designed the idea with Claude in the Claude.ai chat, starting from a bill splitter and changing direction to a medicine tracker. While we talked it through, I pointed out that elderly users shouldn't have to type. That shaped the main design: setup by tapping, photos instead of names, read-aloud, and a separate family setup. Claude wrote the page as one self-contained HTML/CSS/JavaScript file, including the translations, and it was published as a Claude artifact and on GitHub Pages. We first built an AI prescription reader, then removed it: doctors' handwriting is too easy to misread, and a wrong dose is dangerous. Reading the printed name on the strip is safer and still removes the typing.

## Limitations

- Reminders come from the phone's calendar (a web page can't ring by itself when closed). They only need changing if the times of day themselves change.
- Data stays on one device and doesn't sync between phones.
- It does not replace instructions from a doctor or pharmacist.
