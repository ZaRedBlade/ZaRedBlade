![Adham Elzorkani](docs/cover.png)

![What the projects output: a mapped room with a planned route, a log spectrum, two step responses, and the first bytes of four files](docs/projects-sheet.png)

![The same work, in motion](docs/projects-reel.gif)

# Adham Elzorkani

AI engineering student in Egypt, working mostly on embedded systems (ESP32, Arduino),
computer vision, and small tools that answer a question I could not answer quickly any
other way.

Almost everything here started at a bench or in a terminal: a board that needed to react
to light, a serial log that needed to make sense, a site whose headers I wanted read out
loud. Each README says what was tested and what was not, because that is the part I look
for when I open someone else's project.

## Three worth opening

**[AdhamGet](https://github.com/ZaRedBlade/AdhamGet)** is a download manager for Windows in
the spirit of IDM, written in Go with no third party packages: segmented downloads over
32 connections, pause and resume across restarts, a queue, an edit-link feature that keeps
the bytes already on disk, a browser extension for Chromium and Firefox, and an Arabic
interface. The engine has real tests; the Windows installer is the part still waiting for a
proper machine to be tested on.

**[binary-triage](https://github.com/ZaRedBlade/binary-triage)** reads an ELF or PE file
without ever running it and says what it looks like: entropy per section, imports grouped
by risk, packer signatures, overlay data, and a verdict with the reasons listed. 73 tests,
standard library only. The "never executes" claim is enforced by an AST test, not by a
promise in the README.

**[passive-web-audit](https://github.com/ZaRedBlade/passive-web-audit)** does the same trick
for a website: security headers, TLS, cookies, disclosure and well-known files, gathered
with ordinary GET, HEAD and OPTIONS requests and nothing else. It produces a Markdown report
you can hand to someone. 40 tests, including one that asserts no other module in the package
can even import a network library.

## Hardware, with the code from the video

- [solar-tracker](https://github.com/ZaRedBlade/solar-tracker): two LDRs and one servo, on an ESP32 or an Uno, with both pin maps.
- [motion-light](https://github.com/ZaRedBlade/motion-light): PIR, relay and LDR, with the night threshold and hold timer explained line by line.
- [esp32-crash-decoder](https://github.com/ZaRedBlade/esp32-crash-decoder): paste a panic log, get the crash explained in plain English.
- [EngTecks-ESP32-Projects](https://github.com/ZaRedBlade/EngTecks-ESP32-Projects): the older sketches behind the EngTecks channel.

## Android, as companions to the boards

[pulse-monitor](https://github.com/ZaRedBlade/pulse-monitor) rings like a call when the
heart-rate device crosses a limit, with a live waveform and a CSV log.
[doorguard](https://github.com/ZaRedBlade/doorguard) does the same for a door sensor.

## Contact

Elbrensh9@gmail.com for anything about these projects, bugs included.
