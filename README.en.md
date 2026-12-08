# ReturnPlay

[العربية](README.md)

ReturnPlay is an offline-first web app that helps coaches draft rehabilitation
programs for injured athletes and track their progress from injury to return to
play. The app is Arabic-first and includes illustrations and videos for exercises.

## Run the app

Open [`index.html`](index.html) directly in Chrome or Edge, or open a hosted
copy. Use the same browser on the same device to return to locally saved
athlete records. The app stores records in the browser.

## Install it as an app

On the Backup screen, choose **Install on this device**, or use the browser's
install or add-to-home-screen command. The installed app can run offline
after its first visit.

## Draft a program

Choose the option for an injured athlete and follow the guided steps.

1. **Where is the problem?** Select up to four affected areas on the body
   diagram. Muscle and joint icons identify the area types.
2. **Describe the injury.** Enter a description in Arabic and attach an image
   or PDF if you have one. Review and correct the type, severity, side, pain,
   restrictions, and proposed phase extracted by the app.
3. **Generate the draft.** Review exercises for the selected areas and phase.
   Adjust the program before saving or printing it.

### Optional report analysis

The local analyzer reads typed descriptions and text PDFs offline. Image and
scanned-report analysis uses Google AI Studio when you enable it with an API
key. The Backup screen explains how to configure this option. It sends the
selected report to Google for analysis.

## Features

- More than 75 illustrated exercises across 13 body areas, from early
  rehabilitation to advanced movement and sport-specific drills.
- Guidance for muscle strains, sprains, tendon injuries, overuse, postoperative
  cases, and bone injuries across four phases.
- A timeline that estimates phase lengths and marks the athlete's current
  position according to injury type and severity.
- Phase suggestions after three sessions with stable pain scores, plus prompts
  to review load when recorded pain increases.
- Return-to-play checklists with area-specific and general tests, a readiness
  percentage, and completion dates.
- A printable session sheet with a QR code linking to the program and exercise videos.
- Read-only program links that can be copied or shared through WhatsApp.
  The program is encoded in the link and can be opened by anyone who has it.
- A PDF report for the medical team summarizing injuries, pain trends, programs,
  and readiness checks.
- Five group prevention programs covering general warm-up, hamstrings, knees,
  adductors, and ankles.
- YouTube search, saved video links, and local video uploads stored in IndexedDB.
- An athlete log with post-session pain and perceived-exertion tracking.
- A weekly backup reminder, JSON export and import, and custom exercises.

## Files

| File | Purpose |
| --- | --- |
| [`index.html`](index.html) | Page structure and screens |
| [`data.js`](data.js) | Exercise library, phases, analysis data, timelines, tests, and prevention programs |
| [`app.js`](app.js) | Application logic |
| [`style.css`](style.css) | Styles and print layouts |
| [`qrcode.min.js`](qrcode.min.js) | Local QR-code generation |
| [`manifest.json`](manifest.json), [`sw.js`](sw.js), and `icon-*.png` | Installable app and offline support |
| [`serve.js`](serve.js) | Local development server |

## Host the app

Upload the static files to a static web host. The service worker makes them
available offline after the first visit. When deploying changes, update the
`CACHE` version in [`sw.js`](sw.js), for example from `returnplay-v2` to
`returnplay-v3`.

## Limits

ReturnPlay produces program drafts and readiness checklists. The athlete's
doctor or physiotherapist decides which exercises, doses, and return-to-play
steps are appropriate. YouTube videos require an internet connection. The app
supports offline use with locally uploaded videos and local report analysis.

## License

ReturnPlay is released under the [MIT License](LICENSE).
