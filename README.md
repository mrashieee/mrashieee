# Muhammad Rashid K

I'm a second-year BCA (AI) student in Palakkad, Kerala. I got into code through Scratch on my dad's old Ubuntu laptop, and now I learn by building small tools — mostly AI-enabled web apps, computer vision, Linux, and Cisco networking. I'm working toward DevOps. Outside code, I'm usually gaming.

## Right now

I'm going through Cisco Networking Basics and writing up each module. At the moment I'm on [Module 11: DHCP](https://github.com/mrashieee/studying-cisco-networking/blob/main/modules/module-11.md). The bigger goal is DevOps, so I'm spending most of my time on Linux and learning to run my own tools.

## Selected work

### AirMitra — household air-quality coach for India

<p align="center">
  <a href="https://airmitra-app.vercel.app">
    <img src="https://raw.githubusercontent.com/mrashieee/airmitra/master/docs/screenshots/home.jpg" alt="AirMitra Today screen — live Indian AQI, station median, weather and a household brief" width="720" />
  </a>
</p>

AirMitra turns live Indian AQI into a decision for a specific household, not a city average. It reads CPCB and OpenAQ ground stations, falls back to Open-Meteo CAMS only when no monitor is close, and uses the **median of the official stations** when a city has more than one.

What makes it interesting:

- **Ground first, with receipts.** Every reading shows the source, station, distance and freshness. The station range is visible next to the headline.
- **A household, not a city.** Family, conditions, home inventory and routine shape the Gemini brief and the “if you must go out” fallback. A rule engine returns the same shape if the model is unavailable.
- **Home vs current.** Home is saved in Settings; current is set from the header or GPS and never overwrites home.
- **13 Indian languages.** The interface, brief and answers follow the choice.
- **A card for the family group.** A high-quality story card with best hours, three actions, the impact and one give-back idea. Public city pages need no login.

**Stack:** Next.js, TypeScript, Tailwind, Gemini, CPCB/OpenAQ, Open-Meteo CAMS, Vercel.

[Live](https://airmitra-app.vercel.app) · [Demo](https://mrashieee.github.io/airmitra/) · [Code](https://github.com/mrashieee/airmitra) · [How it works](https://github.com/mrashieee/airmitra#readme)

### Room Check — self-hosted presenter assistant

A presenter tool for polls, surveys and Live Hands without a cloud account or a second screen. The laptop owns the deck; the audience joins by QR. Node.js and WebSocket for live state, a temporary Cloudflare tunnel for the audience page and API only, and no WebRTC or TURN. It's at v3.1.1 and uses the MIT license.

[Code](https://github.com/mrashieee/room-check) · [Full README](https://github.com/mrashieee/room-check#readme)

### Farm Shed Helper — touchless computer vision

A touchless dashboard for a farm shed. Show your palm to lock, point at a box to toggle the motor, light, or door. Python, OpenCV and MediaPipe, with a self-test that runs without a webcam.

[Code](https://github.com/mrashieee/farm-shed-helper-personal)

### Studying Cisco Networking

My notes and Packet Tracer labs from Cisco Networking Basics, plus the same ideas redone on Linux.

[Notes](https://github.com/mrashieee/studying-cisco-networking)

### todo-py

My CS50P final project: a terminal task and habit tracker with XP and levels.

[Code](https://github.com/mrashieee/todo-py)

_AirMitra, Room Check and the demo videos were built with AI assistance. I mention it so I don't overclaim the stack._

## Tools

Python, TypeScript, JavaScript, a little C++. Next.js and React when the project needs a browser. Fedora Linux and Emacs. Cisco Packet Tracer for networking labs.

**Setup:** ASUS TUF Gaming F15, i7-12700H, RTX 4060, Fedora Linux, Emacs

If you want to talk networking, Linux, or tools I host myself, find me on [LinkedIn](https://www.linkedin.com/in/muhammad-rashid-k/).

<sub>Last updated: November 2026</sub>
