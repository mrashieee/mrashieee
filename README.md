# Muhammad Rashid K

I'm a second year BCA (AI) student in Palakkad, Kerala. I got into code through Scratch on my dad's old Ubuntu laptop, and now I learn by building small tools. Most of that is computer vision in Python, Linux, and Cisco networking. I'm working toward DevOps. Outside code, I'm usually gaming.

## Right now

I'm going through Cisco Networking Basics and writing up each module. At the moment I'm on [Module 11: DHCP](https://github.com/mrashieee/studying-cisco-networking/blob/main/modules/module-11.md). I'm also playing with OpenCV and MediaPipe; the latest thing I made is [Farm Shed Helper](https://github.com/mrashieee/farm-shed-helper-personal). The bigger goal is DevOps, so I'm getting more comfortable with Linux and running my own tools.

## Projects

### AirMitra

Live AQI for a household instead of a dashboard. It reads CPCB, OpenAQ, and CAMS data and tells you what to do today, in 13 Indian languages. Built for PromptWars Challenge 06.

[Live](https://airmitra-app.vercel.app) · [Code](https://github.com/mrashieee/airmitra-challenge6)

### Room Check

A presenter tool for polls, surveys, and Live Hands without a cloud account or a second screen. The laptop owns the deck; people join by QR.

[Code](https://github.com/mrashieee/room-check)

### Farm Shed Helper

A touchless dashboard for a farm shed. Show your palm to lock, point at a box to toggle the motor, light, or door. Python, OpenCV, and MediaPipe.

[Code](https://github.com/mrashieee/farm-shed-helper-personal)

### Studying Cisco Networking

My notes and Packet Tracer labs from Cisco Networking Basics, plus the same ideas redone on Linux.

[Notes](https://github.com/mrashieee/studying-cisco-networking)

### todo-py

My CS50P final project: a terminal task and habit tracker with XP and levels.

[Code](https://github.com/mrashieee/todo-py)

_AirMitra and Room Check were built with AI help. I mention it so I don't overclaim the stack._

## A closer look at Room Check

<p align="center">
  <img src="https://raw.githubusercontent.com/mrashieee/room-check/main/docs/host-stage.png" alt="Room Check projector screen showing a QR join code and live poll results" width="640" />
</p>

Room Check started with one constraint: the presenter's laptop should own the deck and the state, even when the room's WiFi is flaky. The audience joins from a phone by QR. Under the hood it uses Node.js and WebSocket for live updates, plus a temporary Cloudflare tunnel for the audience page and API only. No video, no WebRTC, no TURN. That was on purpose. It's at v3.1.1 and uses the MIT license.
[Code](https://github.com/mrashieee/room-check) · [Full README](https://github.com/mrashieee/room-check#readme)

## Tools

Python and a little C++. Fedora Linux and Emacs. Cisco Packet Tracer for networking labs, and OpenCV or MediaPipe for computer vision.

**Setup:** ASUS TUF Gaming F15, i7-12700H, RTX 4060, Fedora Linux, Emacs

If you want to talk networking, computer vision, or tools I host myself, find me on [LinkedIn](https://www.linkedin.com/in/muhammad-rashid-k/).

<sub>Last updated: November 2026</sub>
