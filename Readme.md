# S-IT SSD-Check

Universal test tool for SSD, NVMe, hard disk and USB storage — in plain language.

The program checks every drive, whether SSD, HDD or USB. It assesses the
condition in plain language – with reasoning and a recommendation, red only
with evidence. It also checks what the manufacturer values read from the
drive cannot tell on their own:

- **Counterfeit capacity** – measures whether the stated storage is really there
- **Reset counters** – detects used drives sold as new
- **Speed** – rated against the connection type, from USB stick to NVMe
- **History** – shows what has changed since the last check

For your own PC and laptop and for external USB drives. Useful for
second-hand and auction goods – with a printable report.

![Drive overview](screenshots_en/screenshot-overview.png)

## Features

- **Every drive** – SSD (2.5" SATA, M.2 SATA, M.2 NVMe), hard disk and USB
  storage, internal or via USB adapter or docking station. SSDs and hard
  disks are rated by their own rules
- **Check at start-up** – all drives are checked when the program starts
  (can be switched off); the drive overview shows each one with its traffic
  light, capacity and drive letters
- **Comprehensible assessment** – verdict, reasoning and recommendation,
  below them every value with a plain-language assessment
- **Capacity check** – measures whether the stated capacity is really there
  and detects counterfeit USB sticks, memory cards and SSDs
- **Plausibility check** – finds contradictions between running time, wear
  and amount written already at the first measurement; with earlier
  measurements in the history, a counter that has become smaller is
  detected as well
- **Speed** – reading and writing, rated against the connection type
- **History and pool** – records the key figures at every check; earlier
  reports and diagnostic archives can be imported
- **Short and full report** – set up for A4, can be saved as PDF; reports
  show a check number, the serial number only if you want it
- **Nine languages** – Deutsch, English, Nederlands, Français, Español,
  Italiano, Polski, Hrvatski and Čeština for interface, report and help
- **Six colour modes** – from dark to light
- **Nothing leaves the computer** – no telemetry, no registration, no
  outgoing connections
- **Setup for both** – installs the program or sets it up as a portable
  version, for example on a USB stick
- Windows 10 / 11

## Screenshots

### Drive details
![Drive details](screenshots_en/screenshot-zustand.png)

### Authenticity: the capacity check finds a counterfeit USB stick
![Authenticity](screenshots_en/screenshot-echtheit.png)

### Measurement history
![History](screenshots_en/screenshot-verlauf.png)

### Full report
![Report](screenshots_en/screenshot-report.png)

### Dark view
![Dark view](screenshots_en/screenshot-dunkel.png)

## How the rating works

Five principles decide what the program says. They are disclosed in the
help (section 4) so that every verdict can be understood — and questioned:

1. **Wear and defect are two different things.** The remaining life says
   nothing about whether a drive is losing sectors right now.
2. **Red only with evidence.** Reallocated, pending or uncorrectable
   sectors, reported read errors, a failed self-test — a low wear value
   alone is not enough. A false alarm costs a working drive.
3. **Implausible values are discarded, not asserted.** A disclosed gap is
   better than a confident wrong number.
4. **SSDs and hard disks are rated differently.** Hard disks have no flash
   wear; what is rated is the actual error state.
5. **Gaps in the data are disclosed**, including why.

The full basis of the rating, including the limits of the program, is
described on the page
[Grundlage der Bewertung](https://sattlerit.github.io/sit-ssd-check/bewertungsgrundlage.html)
(in German).

## Download & documentation

- Download: https://github.com/SattlerIT/sit-ssd-check/releases/latest
- Project page: https://sattlerit.github.io/sit-ssd-check/
- Online help: https://sattlerit.github.io/sit-ssd-check/S-IT-SSD-Check-Help.html
- Manual (PDF): [English](Manual/S-IT-SSD-Check-Manual.pdf) · [Deutsch](Manual/S-IT-SSD-Check-Handbuch.pdf)

Unpack the zip completely and start `S-IT-SSDCheck-Setup.exe`.

Checksum (SHA-256) of `sit-ssdcheck_latest.zip`:

```
29155f6bf4e2059eed59950d64dc538d9cb092d41682812b670a4a9470d66a9a
```

To check it in PowerShell, in the folder of the file: `Get-FileHash .\sit-ssdcheck_latest.zip`

## Third Party Components

This software includes the following open-source program, redistributed
unchanged:

**smartctl.exe** – from the smartmontools project, used to read the
drives' SMART data.
- smartmontools: https://www.smartmontools.org
- License: GNU GPL v2

Full license texts are provided in the `3rd-Party-Licenses` folder.

## License

Freeware © 2026 Sattler IT-Service  
Author: Hans Udo Sattler

[Disclaimer](Disclaimer.txt)
