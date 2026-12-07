# Hi, I'm Thang 👋

Hardware and embedded engineer based in Vietnam, working in consumer electronics manufacturing.
Most of my day goes into circuit design (KiCad), MCU firmware (STM32, ESP32) and the small Python tools
that keep a production line from stopping.

Lately I've been getting into Solana, especially DePIN and anything where real hardware meets on-chain data.

- X: [@akepo1998](https://x.com/akepo1998)
- Superteam Earn: [akepo-1998](https://superteam.fun/earn/t/akepo-1998)

**Tools I use:** Python (PySide, automation), C / C++ (ESP-IDF, STM32), KiCad, J-Link, 3D printing

---

A few things I've built. Most of them were made for internal use at work, so the code stays private —
happy to walk through the design on a call.

## Engineering Assistant Desktop App
A desktop app my team uses every day. It drafts emails and reports, fills Excel templates, runs the
calculations we keep redoing by hand, searches our documents and browses PCB libraries.
There's also a small Chinese speaking/listening trainer built in, running speech models locally.
Everything works offline, so no data leaves the machine.
*Python, PySide, sherpa-onnx*

## Firmware Integrity Checker for Production Line
Production-line tool that reads firmware back from the MCU through J-Link and compares it with the
golden image, so a bad flash gets caught before the unit is packed. Simple operator screen, logging,
and an installer so a new station is set up in one click. It also helped us track down a field failure.
*Python, J-Link, C*

## Remote Test-Station Diagnostic Toolkit
Test PCs on the line break in boring ways — a missing driver, a COM port that moved, an update that
went wrong. This toolkit lets me fix them through a direct USB-LAN cable, no network needed:
PIN-protected agent, file transfer both ways, driver/COM/instrument checks, crash and driver filters,
software install from a catalog, and a live view of the running test.
*Python, Windows*

## 10-Port Smart Charging & Test Box
ESP32 board that charges and checks up to ten wireless devices at the same time. Each port measures
voltage and current and gives a pass/fail, there's a small LCD with three languages, and a desktop app
talks to it over a small custom protocol. I did the PCB and the 3D-printed enclosure as well.
*C, ESP-IDF, KiCad, 3D printing*

---

Open to freelance work: embedded firmware, test tooling, Python automation, hardware + Solana ideas.
Easiest way to reach me is a DM on X.
