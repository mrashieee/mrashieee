<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-clean.svg">
    <img src="assets/banner-light.svg" alt="Muhammad Rashid K, BCA AI student, networking to DevOps" width="100%" />
  </picture>
</div>

<table>
<tr>
<td width="28%" align="center" valign="top">
  <img src="assets/photo.jpg" width="220" alt="Muhammad Rashid K" />
</td>
<td width="72%" valign="top">

I'm a second year BCA (AI) student in Palakkad, Kerala. I learn by building small tools, mostly with Python and Linux, and I'm working through Cisco networking on the way to DevOps.

I'm open to **AI, ML, and DevOps internships** in Kerala, remote, or anywhere.

[Email](mailto:mrashieee@gmail.com) · [Résumé](assets/muhammad-rashid-k-resume.pdf) · [LinkedIn](https://www.linkedin.com/in/muhammad-rashid-k/) · [GitHub](https://github.com/mrashieee) · [YouTube](https://www.youtube.com/@rashocean) · [Instagram](https://www.instagram.com/rashocean/)

</td>
</tr>
</table>

## Featured: Room Check

<p align="center">
  <a href="https://github.com/mrashieee/room-check">
    <img src="https://raw.githubusercontent.com/mrashieee/room-check/main/docs/room-check-promo.png" alt="Room Check promo image: slides on the projector, polls, hands and surveys on every phone" width="720" />
  </a>
</p>

Room Check, shipped in October 2026, is a presenter tool for the room in front of you and the people joining from somewhere else. The laptop owns the deck and the state. The audience joins from a phone by QR for polls, surveys, and Live Hands, while the presenter controls the deck from the phone or the host screen.

- **Local first.** The projector and the deck stay on the presenter laptop.
- **QR audience, no app.** Phones join through a temporary Cloudflare tunnel for the page and API only.
- **No video stack.** No WebRTC, no TURN, no media server. That was on purpose.
- **Tested release.** v3.2.0 with 26 unit tests, 15 Chromium workflows, and CI on Node 22 and 24.

**Stack:** Node, Express, WebSocket, Playwright, GitHub Actions.

[Code](https://github.com/mrashieee/room-check) · [Full README](https://github.com/mrashieee/room-check#readme)

## Also featured: AirMitra

<p align="center">
  <a href="https://mrashieee.github.io/airmitra/">
    <img src="https://raw.githubusercontent.com/mrashieee/airmitra/master/docs/video/Thumbnail_1280x720.jpg" alt="AirMitra promo video thumbnail: AQI is not advice, with live CPCB NAQI, 28 states, 8 UTs and 13 languages" width="720" />
  </a>
</p>

AirMitra, shipped in November 2026, turns live Indian AQI into a decision for a specific household, not a city average. It reads CPCB and OpenAQ ground stations, falls back to Open-Meteo CAMS only when no monitor is close, and uses the median of the official stations when a city has more than one.

What makes it interesting:

- **Ground first, with receipts.** Every reading shows the source, station, distance and freshness. The station range is visible next to the headline.
- **A household, not a city.** Family, conditions, home inventory and routine shape the Gemini brief and the "if you must go out" fallback. A rule engine returns the same shape if the model is unavailable.
- **Home vs current.** Home is saved in Settings; current is set from the header or GPS and never overwrites home.
- **13 Indian languages.** The interface, brief and answers follow the choice.
- **A card for the family group.** A high quality story card with best hours, three actions, the impact and one give back idea. Public city pages need no login.

**Stack:** Next.js, TypeScript, Tailwind, Gemini, CPCB/OpenAQ, Open-Meteo CAMS, Vercel.

[Live](https://airmitra-app.vercel.app) · [Demo](https://mrashieee.github.io/airmitra/) · [Code](https://github.com/mrashieee/airmitra) · [How it works](https://github.com/mrashieee/airmitra#readme)

## Other nodes

| Project | When | What it does | Stack | Status |
| --- | --- | --- | --- | --- |
| **[Farm Shed](https://github.com/mrashieee/farm-shed-helper-personal)** | Nov 2026 | Touchless shed dashboard with palm lock and dwell controls | Python, OpenCV, MediaPipe | Prototype |
| **[Cisco Notes](https://github.com/mrashieee/studying-cisco-networking)** | Oct 2026 | Cisco Networking Basics notes and Packet Tracer labs | Packet Tracer, Linux | In progress |
| **[ToDo Py](https://github.com/mrashieee/todo-py)** | May 2026 | CS50P final project: gamified terminal task tracker | Python | Done |

Room Check, AirMitra, and Farm Shed were built with AI help. Farm Shed was built at TinkerHub Saturday Hack Night with a teammate. I mention this so I don't overclaim the stack.

## How the pieces connect

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/network-map-dark.svg">
  <img src="assets/network-map-light.svg" alt="Project network map: AirMitra reads CPCB, OpenAQ and CAMS for a household brief; Room Check links phones and a projector; Farm Shed turns webcam frames into simulated controls; Cisco Notes turns Packet Tracer labs into Linux practice; ToDo Py stores tasks in JSON." width="100%" />
</picture>

## Recent work

<!-- AUTO:RECENT:START -->
_Updated 07 December 2026_

- **[room-check](https://github.com/mrashieee/room-check)** — chore(release): v3.2.0 (07 Dec 2026) · release `v3.2.0`
- **[studying-cisco-networking](https://github.com/mrashieee/studying-cisco-networking)** — Exam done will be moving to module 12 (06 Dec 2026)
- **[airmitra](https://github.com/mrashieee/airmitra)** — Harden rate limits, brief cache, health, and Gemini budget (05 Dec 2026) · release `v1.0.1`
<!-- AUTO:RECENT:END -->

## Currently

| Destination | Next hop | Status |
| --- | --- | --- |
| DevOps | Linux, networking, running my own tools | learning |
| AI / ML | Python, CS50P, TinyML reading | exploring |
| Cisco Networking Basics | Module 12: Gateways to Other Networks | in progress |

## Writing

Two ALISS seminar papers. Both are student literature reviews, not peer-reviewed publications.

- **[AI on Edge](writing/ai-on-edge.md)** · TinyML and local inference across ESP32, Arduino, and Raspberry Pi. ALISS 2026.
- **[Network Security and Forensic Footprints](writing/network-security-forensics.md)** · How Windows and Linux differ in telemetry, intrusion visibility, and forensic traces. ALISS 2025.

## Receipts

- **CS50P** from Harvard CS50, 2026. [Certificate](https://cs50.harvard.edu/certificates/ef3de967-cda8-46ca-b6cb-fa2f5b976889). Nine problem sets and the final project above.
- **Cisco Packet Tracer** Getting Started certificate, October 2026. [Certificate](assets/cisco-packet-tracer-certificate.pdf).

## Cisco log

I write up each module as I go. Notes through [Checkpoint Exam 3](https://github.com/mrashieee/studying-cisco-networking/blob/main/modules/checkpoint-exam-3.md), covering modules 8 to 11. Module 12: Gateways to Other Networks is next. Also [labs](https://github.com/mrashieee/studying-cisco-networking/tree/main/labs) and the [full repo](https://github.com/mrashieee/studying-cisco-networking).

---

<div align="center">

**Open to AI, ML, and DevOps internships.**

[Email](mailto:mrashieee@gmail.com) · [Résumé](assets/muhammad-rashid-k-resume.pdf) · [LinkedIn](https://www.linkedin.com/in/muhammad-rashid-k/) · [GitHub](https://github.com/mrashieee) · [YouTube](https://www.youtube.com/@rashocean) · [Instagram](https://www.instagram.com/rashocean/)

<sub>Last updated: December 2026</sub>

</div>
