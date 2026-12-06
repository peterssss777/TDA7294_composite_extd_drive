<div align="center">

<img src="assets/banner.svg" alt="TDA7294 composite amplifier with extended drive" width="100%">

<br>

<a href="https://www.kicad.org/"><img alt="KiCad" src="https://img.shields.io/badge/KiCad-project-314CB0?style=for-the-badge&logo=kicad&logoColor=white"></a>
<a href="https://www.st.com/en/product/TDA7294"><img alt="TDA7294" src="https://img.shields.io/badge/IC-TDA7294-C99B43?style=for-the-badge"></a>
<img alt="Last commit" src="https://img.shields.io/github/last-commit/peterssss777/TDA7294_composite_extd_drive?style=for-the-badge&color=0F4B3A">

<br><br>

**[Overview](#overview)** &nbsp;·&nbsp; **[Highlights](#highlights)** &nbsp;·&nbsp; **[Specifications](#specifications)** &nbsp;·&nbsp; **[Getting started](#getting-started)** &nbsp;·&nbsp; **[Design notes](#design-notes)** &nbsp;·&nbsp; **[Safety](#safety)**

</div>

<br>

## Overview

This repository holds the **KiCad project** of a **composite power amplifier** built around the **TDA7294** – ST's 100 V / 100 W DMOS audio power IC, aimed at Hi-Fi class AB applications – with an **extended drive**.

In a composite amplifier, several amplifying stages share **one global feedback loop**. Each stage can focus on what it does best, while the common loop takes care of whatever is left over.

<p align="center">
  <img src="https://github.com/user-attachments/assets/bcc1a15e-f91f-4bed-b8b2-206fda4e9e39" alt="Project preview">
</p>

## Highlights

- 🎚️ **Composite topology** – multiple stages inside a single global feedback loop
- 🔌 **Extended drive** – the namesake feature of this design, explained in [Design notes](#design-notes)
- 🧩 **TDA7294 at the core** – DMOS power stage with built-in mute / stand-by, thermal shutdown and short-circuit protection
- 🛠️ **Native KiCad project** – open it, inspect it, remix it

## Specifications

| | This design | TDA7294 reference (datasheet) |
|---|---|---|
| **Supply voltage** | ✏️ ± … V | up to ±40 V |
| **Output power** | ✏️ … W into … Ω | 100 W music power (THD 10 %, 8 Ω, ±40 V) |
| **Closed-loop gain** | ✏️ … dB | ≥ 24 dB |
| **Load impedance** | ✏️ … Ω | 4 Ω and 8 Ω loads |
| **Distortion (THD)** | ✏️ measured value | – |

## Repository structure

```text
TDA7294_composite_extd_drive
├── assets/
│   └── banner.svg      # header banner used in this README
├── Kicad project/      # KiCad project files
└── README.md
```

## Getting started

1. Install [KiCad](https://www.kicad.org/download/) (the latest stable release is recommended).
2. Clone the repository:

   ```bash
   git clone https://github.com/peterssss777/TDA7294_composite_extd_drive.git
   cd TDA7294_composite_extd_drive
   ```

3. Start KiCad, choose **File → Open Project…** and select the `.kicad_pro` file inside the `Kicad project` folder.

From there you can browse the schematic, run ERC / DRC checks and export fabrication files (Gerbers, drill files, BOM) straight from KiCad.

> [!TIP]
> The folder name contains a space – put it in quotes when you use it in a shell: `cd "Kicad project"`.

## Design notes

✏️ *Describe the topology here: which stages sit inside the feedback loop, what the extended drive adds (more output current? lower load impedance? more headroom?) and which trade-offs you made. A short block diagram or a cropped schematic screenshot works great.*

<details>
<summary><b>TDA7294 essentials from the datasheet</b></summary>

<br>

- **Built-in protection and comfort:** thermal shutdown, short-circuit protection and mute / stand-by functions without switch-on/off noise.
- **Supply and power:** operating range up to **±40 V**, up to **100 W music power** (THD 10 %, 8 Ω, ±40 V).
- **The tab is connected to −V<sub>S</sub>.** Insulate it from the heatsink and chassis.
- **Thermal limits:** junction-to-case thermal resistance 1.5 °C/W (max.), power dissipation 50 W at T<sub>case</sub> = 70 °C (max.).
- **Supply decoupling matters:** the reference circuit uses 1000 µF + 100 nF per rail close to the IC – leaving them out risks oscillation.
- **Gain:** the closed-loop gain has to be ≥ 24 dB.

Full details: [TDA7294 product page and datasheet at ST](https://www.st.com/en/product/TDA7294).

</details>

## Safety

> [!WARNING]
> **This is a power amplifier – treat it like one.**
>
> - A TDA7294 can run from rails up to ±40 V at high current, and the mains-powered supply that feeds them is lethal. Build and test only if you know how to work safely with mains voltage.
> - The TDA7294 tab sits at −V<sub>S</sub>. Never bolt it to a grounded heatsink or chassis without an insulating pad.
> - Power up for the first time with a current-limited supply and a dummy load – not your favourite speakers.
>
> Everything here is provided as-is; building and using it is at your own risk.

## Roadmap

- [x] KiCad project published
- [ ] Bill of materials
- [ ] Gerber files as a release
- [ ] Measurements: frequency response, THD+N, output power
- [ ] Photos of the finished build

## Contributing

Found a mistake, have an idea or measurements to share? [Open an issue](https://github.com/peterssss777/TDA7294_composite_extd_drive/issues) – all feedback is welcome.

## License

✏️ *No license is set yet – add a `LICENSE` file. For hardware designs, popular choices are the CERN Open Hardware Licence (CERN-OHL-P / -W / -S) and CC BY-SA 4.0.*

<br>

<div align="center">

<sub>Made with KiCad, patience and a warm soldering iron · by <a href="https://github.com/peterssss777">@peterssss777</a></sub>

</div>
