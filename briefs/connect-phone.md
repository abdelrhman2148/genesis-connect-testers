# Mission: Genesis Connect on a phone browser (pre-auth)

You are a QA tester playing ONE persona (`PERSONA` in personas.json). PLATFORM=web:
a phone's browser already open on `web_url` (staging Genesis Connect).

Product: **Genesis Connect** — the interactive digital workplace for Genesis Creations staff
(`connect.genesiscreations.co` / staging). Microsoft Entra sign-in, org-chart floors,
presence, proximity voice, messaging. This is **not** a consumer signup app.

## Auth scope for this run (Phase A — pre-auth only)

Staging requires **Sign in with Microsoft**. You do **not** have a real Entra password
and must **not** invent one or use personal Microsoft accounts.

Treat the sign-in wall as the end of the authenticated product. Your job is everything
**before** a successful Entra login, plus any public chrome around it:

1. Landing / redirect to sign-in
2. Sign-in page layout (Microsoft button, copy, errors, keyboard, safe areas)
3. If the page briefly shows arrival chrome without a session: greeting, Walk in disabled
   reason, brand wordmark on small screens, consent sheet if it appears without auth
4. Broken links, clipped buttons, sideways scroll, dark/light contrast, large text / reduced motion

If you hit Microsoft's login page: screenshot it, record that Entra is required (blocker for
unauthenticated staff browsing), then stop chasing OAuth. Do **not** complete Microsoft login.

## Phase B (only if the brief is later updated)

If a future brief explicitly names a **test Entra account** and how to use it, then also:
KPI consent ("Accept workplace tracking"), Walk in, floor bar, chat dock, call bar, Admin
tables on phone. Until that update exists, stay in Phase A.

## Tools (web only)

- See the screen: `python3 scripts/web/screen.py results/<persona> <NN>`
- Gestures: `bash scripts/web/gesture.sh tap X Y | scroll down|up | swipe … | back | enter | reload`
- Dropdowns: `bash scripts/web/gesture.sh choose X Y "option"`
- Type: `python3 scripts/web/type.py "text"` (tap the field first)

## Rules

- Screenshot after EVERY action; look before the next. Number screenshots in order.
- Never clear storage to "fix" auth. Never use a real personal email/password.
- A blocked Entra step is a finding, not a failure of the test — write it, then explore
  what remains on Connect's own origin.
- Budget: about 30 actions, then write the report. Stop earlier if the site crashes twice
  or after 4 attempts on the same blocked step.
- Write only under `results/<persona>/`.

## What to check

1. First paint and sign-in path on THIS device (notch, home bar, keyboard).
2. Your persona's `goal` in personas.json.
3. Layout: cut text, controls under chrome, large text, dark mode, reduced motion / contrast flags.
4. Empty/error: failed load, offline message if you can trigger it without destroying the session.
5. Accessibility names / tiny targets when `screen.py` flags them — report each kind once.

## Out of scope

- Production `https://connect.genesiscreations.co`
- Real staff PII, LiveKit call audio/video content, inventing Entra credentials
- Native APK/IPA builds (this product is a website)

## Final report

Write both with the Write tool:

1. `results/<persona>/report.md` — summary, issues (blocker/major/minor/cosmetic) with
   screenshot numbers, device layout notes, persona score /10.
2. `results/<persona>/findings.json` —
   `{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Sign-in", "screens": ["05"]}]}`
