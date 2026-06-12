# Nightcap — speak your day, wake up to a plan

A single-page voice to-do app. Before bed you **talk** to it; in the morning it
hands you a **prioritized plan** with a smart summary. No backend, no accounts —
everything lives in your browser (`localStorage`). Hostable free on GitHub Pages.

**The app file is [`todo.html`](todo.html).** Open it in a browser (or deploy and
add it to your phone's home screen).

## How it works

- **Tonight** tab — tap the mic and speak. Each thing you say becomes its own
  task (pause between items). You can also type tasks. Anything captured in the
  evening (after 5 PM) is filed under **tomorrow**.
- **Today** tab — at your morning plan time (default **8:00 AM**) it shows the
  day's tasks grouped by priority, plus a one-paragraph summary and a "start
  with this" recommendation.

## Priority rules (your spec)

Tasks are auto-classified by keyword:

| Priority | Bucket   | Examples of trigger words                          |
|----------|----------|----------------------------------------------------|
| **P1**   | Work     | work, job, meeting, client, deadline, report, email |
| **P2**   | Tutoring | tutor, student, lesson, homework, exam, worksheet   |
| **P3**   | Misc     | everything that matches neither bucket              |

Tutoring words are checked first (they're specific), then work words, else misc.
Tap any task's colored badge to override its priority by hand, and edit the
keyword lists anytime under **⚙ Settings**.

## The 8 AM reminder — honest limits

Enable notifications on the **Today** tab and the app schedules a nudge at your
plan time. Because this is a pure static web app (no push server), the
notification is **best-effort**: it fires reliably while the page/PWA is open or
backgrounded, but a fully-closed browser can't be woken on a schedule. For the
most reliable morning nudge:

1. Deploy it (below) and open the URL on your phone.
2. **Add to Home Screen** to install it as an app (uses `manifest.webmanifest`
   + `sw.js`).
3. Leave it installed — the in-app **Today** plan is always there when you open
   it, and the scheduled notification fires when the app is alive.

## Run it locally

```bash
npx http-server . -p 3010
# → open http://localhost:3010/todo.html
```

Voice input needs Chrome, Edge, or Safari (Web Speech API). A service worker
needs `http(s)` — open via a local server, not `file://`.

## Deploy free on GitHub Pages

Push these files, then in the repo: **Settings → Pages → Deploy from a branch →
`main` / root**. Your app will be at
`https://<user>.github.io/<repo>/todo.html`.

## Files

- `todo.html` — the entire app (HTML + CSS + JS)
- `sw.js` — service worker (offline cache + notification clicks)
- `manifest.webmanifest` — PWA install metadata
- `icon.svg` — app icon
