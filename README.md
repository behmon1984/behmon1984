### Hi, I'm Behrang

Systems engineer based in Denmark. 18 years across industrial automation, embedded
hardware, full-stack software and Linux infrastructure. Co-founder and CTO of
Strovela ApS, the company behind LeakSense, a connected water-leak detector for homes.

Most of my code is now written by AI coding agents that I direct and review. I run
them like a small engineering team:

- a written decision record before any design change,
- one branch and one pull request per task, with CI on every pull request,
- a security review on anything that touches login, permissions or personal data,
- shared project memory and a task tracker, so the next session starts where the last one stopped.

My commits carry `Co-Authored-By: Claude` lines. That is how the work gets done.

## Open source

**[OpenDong](https://github.com/opendong/opendong)** (app name: Dongino)
Android app and self-hostable server for splitting the costs of trips and
gatherings with friends: households, guests, share weights, several payers per
expense, receipt photos. Flutter, FastAPI, PostgreSQL with row-level security.
AGPL-3.0. Pilot: [dongino.tarava.online](https://dongino.tarava.online)
<!-- TODO: Cafe Bazaar link once the listing is live -->

**[SwapOS](https://github.com/swapos-dev/swapos)** (early preview, pre-alpha)
Self-hosted appliance for running AI coding agents on your own server. A daemon
supervises agent jobs and resumes them after usage limits or restarts, YAML
policies allow, ask or deny tool calls, and large command output is stored and
shortened before it reaches the model. Ships as an Alpine VM image. Go, Apache-2.0.

## Private work

The code below is company or client work and stays private.

- **LeakSense hardware simulator** (Strovela). Checks the device design before the
  hardware is built: the real firmware runs against part and sensor models derived
  from datasheets, fed with real recorded data. So far it found a power fault caused
  by a wrongly selected part, exposed three errors in the signal-analysis algorithms
  through long-running model training, and changed one hardware design decision.
- **Hardware design agent** (Strovela). Works out schematic logic from datasheets
  and application notes, checks it against the netlist, then reviews the drawn
  schematic and the finished PCB.
- **LeakSense platform** (Strovela). Firmware on ESP32 and nRF91, a FastAPI backend
  with MQTT over mutual TLS and PostgreSQL, and a Flutter app.
- **Payar** ([payar.pro](https://payar.pro)). Installment sales app with an in-app
  admin, identity checks through a KYC API, credit checks and document intake.
- **PetYar** ([petyar.online](https://petyar.online)). Multi-tenant management app
  for pet boarding centres, built in one week.
- **Zanbilak**. Offline Flutter app for a weaving workshop, built in three days.

All projects with build times: [behmon.online/ai](https://behmon.online/ai)

## Tools I use daily

Go · Python (FastAPI) · Dart / Flutter · C for embedded · PostgreSQL · MQTT · Docker ·
Linux · Claude Code with MCP servers, Qdrant memory and Plane

## Contact

[behmon.online](https://behmon.online) · [LinkedIn](https://www.linkedin.com/in/behrang-mz)
