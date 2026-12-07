# CLAUDE.md – Pillbox

Guide for Claude (and humans) working on this repo.

## What this is
Pillbox is a no-typing medicine tracker for elderly parents. A family member sets up medicines once by tapping; the parent only ticks checkboxes. It supports several people (each with a name, colour and photo) and 10 languages.

## Files
- `index.html` – the whole app in one file: HTML, CSS, JavaScript and all translations. No build step, no framework, no server.
- Translations live in the first `<script>` block ("Translations (10 languages)"): `window.LANGS` (picker order) and `window.T[code]` (strings per language). Later blocks there add keys to every language.
- `README.md` – project description for GitHub and the submission.

## How it works
- **Storage:** IndexedDB (`pillbox` database, `kv` store), with an in-memory fallback. Shared keys: `people`, `pid`, `times`, `mode`, `lang`. Per-person keys: `meds:<personId>`, `log:<personId>`, `rx:<personId>`.
- **Medicine:** `{id, photo, purpose, color, shape, slots:['m','a','n'], food:'before'|'after', name, created}`. Purpose, colour and shape are stored as English keys and translated only for display.
- **Log:** `log[YYYY-MM-DD]["<medId>|<slot>"] = "HH:MM"` (local time when ticked).
- **Automatic timing:** the current slot comes from the phone's local clock, using the halfway points between the Morning, Afternoon and Night times. Just after midnight it still shows the previous night.
- **Setup** opens only with a 1.5-second press-and-hold, so the parent can't change things by accident.
- **Daily reminders:** `renderRem()` builds one Google Calendar "add event" link per time of day that has tablets (daily repeat, phone's time zone); `downloadIcs()` makes the same events as a `.ics` file with an on-time alarm. On purpose, reminders do **not** list tablets – they contain a link to the app with `#now`, which opens the automatic (current time) view – so they never go out of date when tablets change. Elderly users must never have to edit or delete calendar events.
- **Strip-name reader (inside Claude only):** after a strip photo is taken in Setup, `readStrip()` asks Claude via `claude.use('sample')` (declared as `{sample:{images:true}}`) and fills the Name field only if it is empty or was auto-filled; the user checks it. Outside Claude nothing is read: the photo identifies the tablet. A free OCR (Tesseract.js) was tried and dropped because it misread foil strips. Prescriptions are never read: handwriting is too risky.

## Rules when changing it
- Keep it one self-contained `index.html`; no dependencies beyond Google Fonts.
- **Every new piece of text goes in the translations block for all 10 languages** (en, es, fr, hi, ta, te, kn, ml, bn, mr – in the picker order). Check with:
  `python3 -c "import re;open('/tmp/l.js','w').write(re.search(r'/\* ===== Translations.*?</script>',open('index.html').read(),re.S).group(0)[:-9])" && node -e "global.window={};require('/tmp/l.js');const T=window.T,en=Object.keys(T.en);for(const l in T)console.log(l,en.filter(k=>!(k in T[l])).join(',')||'ok')"`
- The parent must never need to type. Typing is allowed only in Setup (person names, optional medicine name).
- Big touch targets (44px or more), large text, and clear colours: the users are elderly.
- Escape any user-entered text before putting it into HTML (`esc()`).
- Data never leaves the phone (inside Claude, the strip photo is sent to Claude to read the name, and the app says so). Don't add servers, analytics or other uploads.
- It is a tracker, not an alarm, and not medical advice. Keep the footer disclaimer.

## Testing
Open `index.html` in a browser, choose a language, tap **Try with sample medicines**, then check each tab in a few languages, on a phone-width window (about 390px).
