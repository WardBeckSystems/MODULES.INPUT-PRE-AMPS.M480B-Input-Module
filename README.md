# M480B Input Module · Input Pre Amps

Ward-Beck Systems M480B, 1980|13. Wiki page: [M480B on WBSps.ca](https://wardbecksystems.github.io/WBSps.ca/WBSps.ca/Github.WardBeckSystems/MODULES.INPUT-PRE-AMPS.M480B-Input-Module/)

| Folder | What is in it | Files |
|---|---|---|
| [SCHEMATICS/](SCHEMATICS/) | electrical drawings: schematics, functional diagrams, component layouts, wiring | 21 |
| [MECHANICAL/](MECHANICAL/) | front panels, cover plates, metalwork, assemblies; the front panel as vectors | 11 |
| [PINOUTS/](PINOUTS/) | the RTO-144 connector: connection sheets, connector layouts, rear views | 5 |
| [MANUALS/](MANUALS/) | manuals, manual pages, price lists, brochures, documents | 129 |
| [PHOTOS/](PHOTOS/) | photographs of the module | 3 |
| [KICAD/](KICAD/) | KiCad schematics traced from the drawings, the symbol, PCB projects | 7 |
| [OCR/](OCR/) | the note of every file: date, origin, title block, OCR text | 57 |

<!-- module data: tools/module_specs.py, tools/forum_quotes.py -->

**On the WBSps forum (2006|39 - 2014|47):** [7 topics](FORUM.md): what owners and technicians said about it.

**For sale:** [3 listings](LISTINGS/README.md) seen on eBay, Reverb and Facebook Marketplace: pictures at full size, price, place and date.

**Rumblings from the factory:** [10 answers](RUMBLINGS.md) from the Beck family: how it was made, bought and looked after.

## Specifications

From the technical data sheet: [1980 - M480B - M480B_Page_03.jpg](MANUALS/1980%20-%20M480B%20-%20M480B_Page_03.jpg) page 1 (read by OCR; check against the page). As data: [`Specifications.json`](Specifications.json).

| | |
|---|---|
| **Input sensitivities** |  |
| &nbsp;&nbsp;Line | Mic: -20 to +10 dBm (ref. 600 ohm source) -70 to -40 dBm ref.150 ohm source) |
| **Frequency response** | +/ -0.25 dB from 30 Hz to 20 kHz _ (Equalizer in bypass position) |
| **Noise** | -125 dB EIN at maximum SENSITIVITY (20 Hz to 20 kHz) _ 75 dB s/N with Sensitivity set to +8 dBm Line in (20 Hz to 20 kHz) |
| **Harmonic distortion** | Less than 0.359 THD from 30 Hz to 20 KHz at +24 dBm or less at insertion point _ Less than 0.1% at kHz at +24 dBm _ Equalizer controls in flat positions or not inserted |
| **Source impedances** |  |
| &nbsp;&nbsp;Line | Mic: 600 ohms or less balanced/unbalanced _ 150 ohms, balanced/unbalanced |
| **Input impedances** |  |
| &nbsp;&nbsp;Line | Mic: 30, O00 ohms _ 750 ohms minimum |
| **Output impedance** | Less than 100 ohms (at insertion point) 30,000 ohms (at module outputs) |
| **Load impedance** | 600 ohms, balanced (at insertion point). Less than 5 ohms (at module outputs). |
| **Output level** | 0 dBm nominal +24 dBm maximum (at insertion point) |
| **Phasing** | Input and Output terminals designated by numbers are in phase. |

## Circuit description

From [1980 - M480B - SCAN.pdf](MANUALS/1980%20-%20M480B%20-%20SCAN.pdf) pages 5-11 (read by OCR; check against the pages). As data: [`CircuitDescription.json`](CircuitDescription.json).

<details><summary>Read it</summary>

The M48OB input module provides the necessary input selection equalization and output assignment for the operation of smal mixing console, primarily the T1202 transportable console_ Input The INPUT SELECTOR switches SW1 SW2 and Sw3 allows choice of input selections between two Line and two microphone inputs_ When operating from microphone source the input impedance of the unit is substantially higher than the source impedance In the LINE position_ the M48OB presents bridging impedance of 30k ohms to the source AII inputs to the module are transformer-coupled to the preamplifier _ Preampl ifiec The secondary side of the input transformer T1 connects to the preampl ifier comprising Q1 02 u1 and their associated components SENSiTiViTY control R54 allows continuous gain adjustment of all input signals over range of 30 dB _ The SENSiTiViTY control thus permits operation with microphone input levels from -70 dBm to -40 dBm and Line input levels from -20 dBm to +10 dBm. Equalizer The signa output from the preamplifier is fed to the equalizer mix amplifier u2 _ This amplifier also receives feeds from the equalizer filter circuitry R20 is the cut/boost control for the HIGH FREQUENCY shelving of the equalizer and feeds an in-phase or out-of-phase proportional signal from the input or the output of u2 to high-pass filter, consisting of u3 and its related components C8 and R16 are the frequency determining components The output from u3 is fed through R19 to the summing input of u2. Depending upon its phase, this signal is either added or subtracted from the main signal through U2, affect ing cut or boost of the high frequency portion of the audio spectrum. Similarly, the cut/boost control R25 for the Low FREQUENCY section feeds signal to the low-pass filter consisting of U4 and iis associated components. The frequency determining components of this fi ter are C12 and R28 _ The output of u4 is fed through R18 to the summing input of u2 to be either added or subtracted from the main signal through u2, affecting cut or boost of the low frequency portion of the audio spectrum.

The MID-FREQUENCY cut/boOST control R34 derives its signal across the output amplifier formed by u7 Q5 06 and its related components Depending on the setting of R34, an in-phase or out-ofphase proportional signal is fed to the state variable band-pass filter formed by u4, u5 and its associated components. The band-pass center, frequency is determined by C26 and C31 in conjunction with the setting of frequency control R4s/R61. frequency range from 400 Hz to 6400 Hz is covered The bandwidth of the filter maybe altered by switch SWs The Q-factor is set to for HIGH and 1.5 for Low 0. The band-pass filter output is fed back to pin of u7, where it is added or subtracted from the main signal depending upon its phase relationship. Thus, it affects cut or boost of the audio signal in the mid-frequency region of the audio spectrum. Both the HIGH FREQUENCY and the Low FREQUENCY sections of the equalizer provide SHELVING type of equalization with maximum cut or boost of 10 dB at the respective corner frequencies (10 kHz and 100 Hz) The MId FREQUENCY section provides bell-shaped peaking response curve with maximum cut or boost of 10 dB at the selected center frequency With the EQUALIZER INSERT switch SW4 released the filter amplifiers are inactive and u2 and u7 pass an unequalized signal Output Amplifier U7, 05, Q6 and u6, 03, 04 with their associated components form an amplifier with an actively balanced output. This output is subsequently routed to the ATTENUATOR INSERT point, appearing at module connector pins 16 &amp; T. It is also routed to the SOLO/cUE switch Sw6 the PRE/POST switch SW7 of the Aux output and the PEAK indicator circuit. Master Assignment The output from the mixing attenuator is connected to pins 10 &amp; L where it is routed to the master assignment switches Sw8 and Sw9 for M1 and M2 assignment respectively. M1 and M2 outputs are designed as 30k ohm current sources to operate into zero impedance summing nodes

SOLO/CUE Output SOLO/cuE Output is provided and appears at pins &amp; Eat the module connector This output is designed as sok ohm current source and operates into the zero impedance summing node of the SOLO/cuE summing bus_ The SOLO/cUE switch SW6 also provides dc control contact to effect control of external circuitry_ AuX Output An AuX output is provided to feed an auxiliary mixing bus With the PRE/ Post Sw tch SW7 the signal can be picked up either ahead of the attenuator (PRE) or after the attenuator (PosT) SdB loss pad in the PREposition of SW7 reduces the signal level in the PREposition to that of the POST-position (nominal attenuator in-hand setting is 1SdB) Aux level control R87 provides level control for the Aux channel and switch SW10 is the AuX channel assignment switch. The AuX output, appearing at pins &amp; Dat the module connector is designed as 20K ohm current source and operates into the zero impedance summing node of the AUX summing bus PEAK Indicator The signal for the PEAK indicator is picked up at the output of the output amplifier and is rectified with diodes CR7 and CR8. u8 with its associated components forms voltage comparator which compares the rectified audio signal with an externally supplied reference voltage _ With the reference voltage ranging from to approximately +10 volts; calibration of the overload point from -6dBm to +24dBm is possible_ PEAK overload is indicated with LED DS2 _ Power Supply Decoupl ing CRI CRZ, C1 to C4 with R10 and R11 provide the decoupling network from the +/ -25 volts power supply bus [0 operate the internal amplifier circuitry at nominal +/ -16 volts_ CRI and CR2 guard against the inadvertent application of reverse power supply voltages

**FREQUENCY RESPONSE CHARACTERISTICS**

ML8oB INPUT MODULE EQUALIZER

Low FREQUENCY section BosT/cut: +/ -10 dB _ FREQUENCY: 100 Hz _ 20Hz 10OHz 1kHz 10k 20k 30k

HIGH FREQUENCY section BoosT/cut: +/ -10 dB _ FREQUENCY: 10 kHz.

-12 20Hz 100Hz 1kHz 10k 20k 30k

FREQUENCY RESPONSE CHARACTERISTiCS M48OB inPUT MODULE EQUALIZER

Mid FREQUENCY section BoosT/cut: +/ -10 dB. -12 FREQUENCY: 0.4 to 6.4 kHz: Z0Hz Q: 1.5 10OHz IkHz 10k 20k 30k

Mid FREQUENCY section ~10 BoosT/cuT: +/-10 dB _ 0.4 6.4 kHz _ ~12 FREQUENCY: to ZOHz Q: 100Hz IkHz 10k 20k 30k

**PEAK INDICATOR CHARACTERISTICS**

M48oB INPUT MODULE

OdBm

**SV 6V**

LEVEL Vs CONTROL VOLTAGE TABLE LEVEL (dBm) CONTROL VOLTAGE (volts) +0.15 +0.39 +0.70 +1.15 +2.00 +2.75 +3.50 +4.80 +7.50 +4 +8 +10 +14 +16 +18 +20 +22 NOTE: Level measured at preamplifier output

</details>

<!-- /module data -->

## Photos

_Photographs of the module itself: front, back, inside, racked._

<table>
<tr><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKdE5fYnVkSUFGMms/view?resourcekey=0-C7yDE_QkGTMYJee3U8QfZg" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKdE5fYnVkSUFGMms&resourcekey=0-C7yDE_QkGTMYJee3U8QfZg" width="240" alt="1980 - M480B - Preamp.jpg"></a><br><sub>1980|13 · Preamp</sub></td></tr>
</table>

Shared privately on Google Drive (opens after sign-in): [1980|13 · wbsps - module - m480b preamp_small](https://drive.google.com/file/d/0B0yR0b5T78SKQnpXeUM2SHloZEU/view?resourcekey=0-VOkbmERDt5LuFL4u-5fR-w)

## Mechanical

_Mechanical drawings: front panels, cover plates, metalwork and hardware (-03- drawings), AutoCAD files, each with its `(EXTRACTED).svg` vectors; `<module> - front panel.svg` is the front panel as vectors._

<table>
<tr><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKd3htMjFWWUMwek0/view?resourcekey=0-zXN8QpRzVCM5xzB7yy3-Cw" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKd3htMjFWWUMwek0&resourcekey=0-zXN8QpRzVCM5xzB7yy3-Cw" width="240" alt="1980 - M480B - 480-04-002 - INPUT MODULE FRONT PANEL SCELE.jpg"></a><br><sub>1980|13 · 480-04-002 - INPUT MODULE FRONT PANEL SCELE · <a href="MECHANICAL/1980%20-%20M480B%20-%20480-04-002%20-%20INPUT%20MODULE%20FRONT%20PANEL%20SCELE%20(EXTRACTED).svg">vectors</a></sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKU0Q4aVNjUWszeWs/view?resourcekey=0-vcF2pLmLAq8ds9DeUajW-g" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKU0Q4aVNjUWszeWs&resourcekey=0-vcF2pLmLAq8ds9DeUajW-g" width="240" alt="1980 - M480B - 480-04-002 - INPUT MODULE.jpg"></a><br><sub>1980|13 · 480-04-002 - INPUT MODULE · <a href="MECHANICAL/1980%20-%20M480B%20-%20480-04-002%20-%20INPUT%20MODULE%20(EXTRACTED).svg">vectors</a></sub></td></tr>
</table>

## 3-D model

[`MECHANICAL/M480B.stl`](MECHANICAL/M480B.stl) (GitHub turns it in 3-D) · [view, change and generate it on WBSps.ca](https://wardbecksystems.github.io/WBSps.ca/2026/stl.html?m=M480B)

- **Size:** 39.08 × 189.99 mm panel, 165 mm deep, 3.2 mm plate (the drawing sheet, taken as drawn 1:1)
- **From the drawing:** 13 holes and cut-outs, 0 knobs (front panel: `MECHANICAL/M480B - front panel.svg`)
- the drawn panel is 0.15 wide to high, the size 0.21: placed by its height
- Made by `tools/module_models.py` (→ `MECHANICAL/M480B.model.json`) and `tools/stl/make_stl.mjs` in [WBSps.ca](https://github.com/WardBeckSystems/WBSps.ca); the site makes the same STL from the same JSON.

## Schematics

_Electrical drawings: schematics (-02-), functional diagrams (-01-), component layouts (-06-), wiring (-09-), PCB files (.pcb .dsn), and beside each scan its `(EXTRACTED).svg`: the vectors traced from it._

<table>
<tr><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKTE9ZUkl6UXBFZnM/view?resourcekey=0-mpXBisL03M7rTFneruTEIQ" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKTE9ZUkl6UXBFZnM&resourcekey=0-mpXBisL03M7rTFneruTEIQ" width="240" alt="1980 - M480B - 480-01-001 - SOLO CONTROL PEAK EXTERNAL PEAK CALIBRATION.jpg"></a><br><sub>1980|13 · 480-01-001 - SOLO CONTROL PEAK EXTERNAL PEAK CALIBRATION · <a href="SCHEMATICS/1980%20-%20M480B%20-%20480-01-001%20-%20SOLO%20CONTROL%20PEAK%20EXTERNAL%20PEAK%20CALIBRATION%20(EXTRACTED).svg">vectors</a></sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKdWNndGViZFZkYlU/view?resourcekey=0-CytUr4cgaJs9116tq6Otkw" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKdWNndGViZFZkYlU&resourcekey=0-CytUr4cgaJs9116tq6Otkw" width="240" alt="1980 - M480B - 480-01-001 - W-IG INPUT MODULE.jpg"></a><br><sub>1980|13 · 480-01-001 - W-IG INPUT MODULE · <a href="SCHEMATICS/1980%20-%20M480B%20-%20480-01-001%20-%20W-IG%20INPUT%20MODULE%20(EXTRACTED).svg">vectors</a></sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKdldQdnNWMUtqQ1E/view?resourcekey=0-sgcuYelz6k6HbMGmZIv09g" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKdldQdnNWMUtqQ1E&resourcekey=0-sgcuYelz6k6HbMGmZIv09g" width="240" alt="1980 - M480B - 480-02-003 - INPUT MODULE SCHEMATIC CHASSIS.jpg"></a><br><sub>1980|13 · 480-02-003 - INPUT MODULE SCHEMATIC CHASSIS · <a href="SCHEMATICS/1980%20-%20M480B%20-%20480-02-003%20-%20INPUT%20MODULE%20SCHEMATIC%20CHASSIS%20(EXTRACTED).svg">vectors</a></sub></td></tr>
<tr><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKU2hXdVN4WTNOQkk/view?resourcekey=0-4mmsu6iZIHOBxI4p-V_pdg" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKU2hXdVN4WTNOQkk&resourcekey=0-4mmsu6iZIHOBxI4p-V_pdg" width="240" alt="1980 - M480B - 480-06-002 - INPUT MODULE COMPONENT LAYOUT.jpg"></a><br><sub>1980|13 · 480-06-002 - INPUT MODULE COMPONENT LAYOUT · <a href="SCHEMATICS/1980%20-%20M480B%20-%20480-06-002%20-%20INPUT%20MODULE%20COMPONENT%20LAYOUT%20(EXTRACTED).svg">vectors</a></sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/1Sqj23Z4O3ft5gDFAmzsdZjG-9cg6X3JC/view" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=1Sqj23Z4O3ft5gDFAmzsdZjG-9cg6X3JC" width="240" alt="1980 - M480B - Input Module Schematic.pdf"></a><br><sub>1980|13 · Input Module Schematic</sub></td></tr>
</table>

## Pinouts

_Pinouts: the RTO-144 edge connector (connection sheets, connector layouts and rear views, strapping), and the pinout / connections drawings made from them. The module root `RTO.json` lists every contact._

## RTO-144 pinout

21 contacts. Every contact, with where it was read: [`RTO.json`](RTO.json).

| Pin | Signal | Kind | Pair | Confidence |
|---|---|---|---|---|
| 1 | MIC IN B | in | A1 + | high |
| 4 | AUX | audio | B2 + | high |
| 5 | CUE SOLO | audio | B1 + | high |
| 6 | M1 OUT | out | A3 + | high |
| 7 | M2 OUT | out | A4 + | high |
| 10 | FADER RETURN | in | B4 - | high |
| 13 | LINE IN B | in | A2 + | high |
| 16 | FADER SEND | out | B3 - | high |
| 19 | -25 V | power |  | high |
| 20 | COMMON | ground |  | high |
| 21 | +25 V | power |  | high |
| A | MIC IN B | in | A1 - | high |
| D | AUX | audio | B2 - | high |
| E | CUE SOLO | audio | B1 - | high |
| F | M1 OUT | out | A3 - | high |
| H | M2 OUT | out | A4 - | high |
| L | FADER RETURN | in | B4 + | high |
| P | LINE IN B | in | A2 - | high |
| T | FADER SEND | out | B3 + | high |

## Manuals and documents

_Manuals and manual pages, price lists, RTO-144 connection sheets, brochures, ads and other document scans._

<table>
<tr><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKNnRZTmtWRFdIdGM/view?resourcekey=0-vls5CCRh64iK2hsbHJIQ_A" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKNnRZTmtWRFdIdGM&resourcekey=0-vls5CCRh64iK2hsbHJIQ_A" width="240" alt="1980 - M480B - 480B-02-003.jpg"></a><br><sub>1980|13 · 480B-02-003</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKc1dQMnUzQmtvR0k/view?resourcekey=0-0PYAl5vOV9NYgKY9CpXxbw" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKc1dQMnUzQmtvR0k&resourcekey=0-0PYAl5vOV9NYgKY9CpXxbw" width="240" alt="1980 - M480B - 480B-06-002.jpg"></a><br><sub>1980|13 · 480B-06-002 · <a href="MANUALS/1980%20-%20M480B%20-%20480B-06-002%20(EXTRACTED).svg">vectors</a></sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKaTdiWG1YNmhnTWc/view?resourcekey=0-cqJfqKfogTUjC8BSpNGq5w" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKaTdiWG1YNmhnTWc&resourcekey=0-cqJfqKfogTUjC8BSpNGq5w" width="240" alt="1980 - M480B - M480B_Page_01.jpg"></a><br><sub>1980|13 · M480B_Page_01</sub></td></tr>
<tr><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKRm4xbE1lR0FxYm8/view?resourcekey=0-lczqQZj0wMEEz-kVn0XK5g" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKRm4xbE1lR0FxYm8&resourcekey=0-lczqQZj0wMEEz-kVn0XK5g" width="240" alt="1980 - M480B - M480B_Page_02.jpg"></a><br><sub>1980|13 · M480B_Page_02</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKLXZ1Vm40UVRuT0E/view?resourcekey=0-Wgdt3ka0g2DbLzCrrEp-RA" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKLXZ1Vm40UVRuT0E&resourcekey=0-Wgdt3ka0g2DbLzCrrEp-RA" width="240" alt="1980 - M480B - M480B_Page_03.jpg"></a><br><sub>1980|13 · M480B_Page_03</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKWVdmQ21CR05nYjQ/view?resourcekey=0-oqTacYG07yaoo4vvz2steg" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKWVdmQ21CR05nYjQ&resourcekey=0-oqTacYG07yaoo4vvz2steg" width="240" alt="1980 - M480B - M480B_Page_04.jpg"></a><br><sub>1980|13 · M480B_Page_04</sub></td></tr>
<tr><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKcm1YejFiMEtFSnc/view?resourcekey=0-5QJtJdNrpCzHAWMrMM0rzQ" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKcm1YejFiMEtFSnc&resourcekey=0-5QJtJdNrpCzHAWMrMM0rzQ" width="240" alt="1980 - M480B - M480B_Page_05.jpg"></a><br><sub>1980|13 · M480B_Page_05</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKd243NTRMS3pMQ28/view?resourcekey=0-Au3vmYL-qAt6qkHILpEC_A" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKd243NTRMS3pMQ28&resourcekey=0-Au3vmYL-qAt6qkHILpEC_A" width="240" alt="1980 - M480B - M480B_Page_06.jpg"></a><br><sub>1980|13 · M480B_Page_06</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKNS1kdmJreXlhQmc/view?resourcekey=0-8pYAxPQs-IQyhg-zFPMysw" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKNS1kdmJreXlhQmc&resourcekey=0-8pYAxPQs-IQyhg-zFPMysw" width="240" alt="1980 - M480B - M480B_Page_07.jpg"></a><br><sub>1980|13 · M480B_Page_07</sub></td></tr>
<tr><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKeFJkMm1yNjllWlk/view?resourcekey=0-Fthc9WBrsWM-dB3nbt9IAA" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKeFJkMm1yNjllWlk&resourcekey=0-Fthc9WBrsWM-dB3nbt9IAA" width="240" alt="1980 - M480B - M480B_Page_08.jpg"></a><br><sub>1980|13 · M480B_Page_08</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKOWF1bzk4OENiOUk/view?resourcekey=0-S5AHYhfumz_2jPs7FPtfaw" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKOWF1bzk4OENiOUk&resourcekey=0-S5AHYhfumz_2jPs7FPtfaw" width="240" alt="1980 - M480B - M480B_Page_09.jpg"></a><br><sub>1980|13 · M480B_Page_09</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKdXhrWDZIQWhQREk/view?resourcekey=0-bdhIeXoZA6jrTkYojNaG1g" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKdXhrWDZIQWhQREk&resourcekey=0-bdhIeXoZA6jrTkYojNaG1g" width="240" alt="1980 - M480B - M480B_Page_10.jpg"></a><br><sub>1980|13 · M480B_Page_10</sub></td></tr>
<tr><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKNHducjEtSnRIY2M/view?resourcekey=0-b4PucJK0nALsr2S-ekd9XA" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKNHducjEtSnRIY2M&resourcekey=0-b4PucJK0nALsr2S-ekd9XA" width="240" alt="1980 - M480B - M480B_Page_11.jpg"></a><br><sub>1980|13 · M480B_Page_11</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKQmtsaFlZbXg3RE0/view?resourcekey=0-U_K1kj19fHCWNQUIIT1nWw" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKQmtsaFlZbXg3RE0&resourcekey=0-U_K1kj19fHCWNQUIIT1nWw" width="240" alt="1980 - M480B - M480B_Page_12.jpg"></a><br><sub>1980|13 · M480B_Page_12</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKZ0xtUlFYbzBHTU0/view?resourcekey=0-bhZ3UvHwFveturoOoQaDMw" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKZ0xtUlFYbzBHTU0&resourcekey=0-bhZ3UvHwFveturoOoQaDMw" width="240" alt="1980 - M480B - M480B_Page_13.jpg"></a><br><sub>1980|13 · M480B_Page_13</sub></td></tr>
<tr><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKSXJNQU1RWllXd1U/view?resourcekey=0-ZQvFliqnJa_OzBOHVDkHPg" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKSXJNQU1RWllXd1U&resourcekey=0-ZQvFliqnJa_OzBOHVDkHPg" width="240" alt="1980 - M480B - M480B_Page_14.jpg"></a><br><sub>1980|13 · M480B_Page_14</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKOTlBbFM4b2diZFE/view?resourcekey=0-_n9D2kIeJ9NF8ECQuf4IfQ" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKOTlBbFM4b2diZFE&resourcekey=0-_n9D2kIeJ9NF8ECQuf4IfQ" width="240" alt="1980 - M480B - M480B_Page_15.jpg"></a><br><sub>1980|13 · M480B_Page_15</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKNm44V3loelZlTHc/view?resourcekey=0-1iEfUyjVXW3Sx4hiRmuPgg" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKNm44V3loelZlTHc&resourcekey=0-1iEfUyjVXW3Sx4hiRmuPgg" width="240" alt="1980 - M480B - M480B_Page_16.jpg"></a><br><sub>1980|13 · M480B_Page_16</sub></td></tr>
<tr><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKQjlnVmpKNlFvUkU/view?resourcekey=0-0tqqi83BRbawvpIKtxPO3w" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKQjlnVmpKNlFvUkU&resourcekey=0-0tqqi83BRbawvpIKtxPO3w" width="240" alt="1980 - M480B - M480B_Page_17.jpg"></a><br><sub>1980|13 · M480B_Page_17</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKZFQ3YndEOEhLcXM/view?resourcekey=0-uTX5CtInIefi5-xyKd2t-g" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKZFQ3YndEOEhLcXM&resourcekey=0-uTX5CtInIefi5-xyKd2t-g" width="240" alt="1980 - M480B - M480B_Page_18.jpg"></a><br><sub>1980|13 · M480B_Page_18</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKQnlfeGxpWXVzZUk/view?resourcekey=0-pdAxglCOVOk_ePx2_ASEpw" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKQnlfeGxpWXVzZUk&resourcekey=0-pdAxglCOVOk_ePx2_ASEpw" width="240" alt="1980 - M480B - M480B_Page_19.jpg"></a><br><sub>1980|13 · M480B_Page_19</sub></td></tr>
<tr><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKejVCS2JVQUh4NjQ/view?resourcekey=0-VB0uAgV1bdM_qEg_Pk9yrA" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKejVCS2JVQUh4NjQ&resourcekey=0-VB0uAgV1bdM_qEg_Pk9yrA" width="240" alt="1980 - M480B - M480B_Page_20.jpg"></a><br><sub>1980|13 · M480B_Page_20</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKMms2enltanJDRHc/view?resourcekey=0-msZujDB1sTzKFjy9njlZBA" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKMms2enltanJDRHc&resourcekey=0-msZujDB1sTzKFjy9njlZBA" width="240" alt="1980 - M480B - M480B_Page_21.jpg"></a><br><sub>1980|13 · M480B_Page_21</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKbFhKU0Y5TmxMWGs/view?resourcekey=0-kciyVAqFxfIYrf_zc_I3YA" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKbFhKU0Y5TmxMWGs&resourcekey=0-kciyVAqFxfIYrf_zc_I3YA" width="240" alt="1980 - M480B - M480B_Page_22.jpg"></a><br><sub>1980|13 · M480B_Page_22</sub></td></tr>
<tr><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKd215Y3BuUjlTWXM/view?resourcekey=0-qYfV9BeNjn00_KApUMu4ZA" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKd215Y3BuUjlTWXM&resourcekey=0-qYfV9BeNjn00_KApUMu4ZA" width="240" alt="1980 - M480B - SCAN.pdf"></a><br><sub>1980|13 · SCAN</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKMm1COFkzeEdSRDQ/view?resourcekey=0-TfRtjQqYEp927aBAJHR6PQ" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKMm1COFkzeEdSRDQ&resourcekey=0-TfRtjQqYEp927aBAJHR6PQ" width="240" alt="1980 - M480B - complete_Page_01.jpg"></a><br><sub>1980|13 · complete_Page_01</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKenk0c1FBb213a00/view?resourcekey=0-_3cjP_H75-QFx8Q2r2HP6w" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKenk0c1FBb213a00&resourcekey=0-_3cjP_H75-QFx8Q2r2HP6w" width="240" alt="1980 - M480B - complete_Page_02.jpg"></a><br><sub>1980|13 · complete_Page_02</sub></td></tr>
<tr><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKY0R0OFFKSDNxYU0/view?resourcekey=0-dBWBAT24xx1TETx9EryXGQ" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKY0R0OFFKSDNxYU0&resourcekey=0-dBWBAT24xx1TETx9EryXGQ" width="240" alt="1980 - M480B - complete_Page_03.jpg"></a><br><sub>1980|13 · complete_Page_03</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKVERZRDltYW9iMlk/view?resourcekey=0-9PPhbrFiszADCfjcRGdOnA" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKVERZRDltYW9iMlk&resourcekey=0-9PPhbrFiszADCfjcRGdOnA" width="240" alt="1980 - M480B - complete_Page_04.jpg"></a><br><sub>1980|13 · complete_Page_04</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKWVVPQTctUDhzY1E/view?resourcekey=0-HCTp5n120NYgutI_ldGkWA" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKWVVPQTctUDhzY1E&resourcekey=0-HCTp5n120NYgutI_ldGkWA" width="240" alt="1980 - M480B - complete_Page_05.jpg"></a><br><sub>1980|13 · complete_Page_05</sub></td></tr>
<tr><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKRHB5cWhzT0hqc0E/view?resourcekey=0-T2Uuf5u2AIqjRjxk5XK0yA" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKRHB5cWhzT0hqc0E&resourcekey=0-T2Uuf5u2AIqjRjxk5XK0yA" width="240" alt="1980 - M480B - complete_Page_06.jpg"></a><br><sub>1980|13 · complete_Page_06</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKM29IMVRQTkNwZDg/view?resourcekey=0-W6GfAb5oUOyGMtGF0zWQqA" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKM29IMVRQTkNwZDg&resourcekey=0-W6GfAb5oUOyGMtGF0zWQqA" width="240" alt="1980 - M480B - complete_Page_07.jpg"></a><br><sub>1980|13 · complete_Page_07</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKMWl6QWM0UFFVVmM/view?resourcekey=0-RYIMQoA6-RZSAsajMrXc5g" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKMWl6QWM0UFFVVmM&resourcekey=0-RYIMQoA6-RZSAsajMrXc5g" width="240" alt="1980 - M480B - complete_Page_08.jpg"></a><br><sub>1980|13 · complete_Page_08</sub></td></tr>
<tr><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKWU5FandubXJiazQ/view?resourcekey=0-OqI6zNt_vMqXpGzg8KiJVA" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKWU5FandubXJiazQ&resourcekey=0-OqI6zNt_vMqXpGzg8KiJVA" width="240" alt="1980 - M480B - complete_Page_09.jpg"></a><br><sub>1980|13 · complete_Page_09</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKRzBCYlBqLWtnMzQ/view?resourcekey=0-30wEyVeJITBYu4-mp_AG_A" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKRzBCYlBqLWtnMzQ&resourcekey=0-30wEyVeJITBYu4-mp_AG_A" width="240" alt="1980 - M480B - complete_Page_10.jpg"></a><br><sub>1980|13 · complete_Page_10</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKb29WcWxycS15NTQ/view?resourcekey=0-qEbQ-goBBmJpPqJkQubY8A" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKb29WcWxycS15NTQ&resourcekey=0-qEbQ-goBBmJpPqJkQubY8A" width="240" alt="1980 - M480B - complete_Page_11.jpg"></a><br><sub>1980|13 · complete_Page_11</sub></td></tr>
<tr><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKVXgtQV8zdnhfNTA/view?resourcekey=0-TA1LdNjp-kREPqTrMz2WGQ" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKVXgtQV8zdnhfNTA&resourcekey=0-TA1LdNjp-kREPqTrMz2WGQ" width="240" alt="1980 - M480B - complete_Page_12.jpg"></a><br><sub>1980|13 · complete_Page_12</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKdzBUZ1Nsc3ZPREU/view?resourcekey=0-VoSl_yo-99UWZFyTN65fgQ" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKdzBUZ1Nsc3ZPREU&resourcekey=0-VoSl_yo-99UWZFyTN65fgQ" width="240" alt="1980 - M480B - complete_Page_13.jpg"></a><br><sub>1980|13 · complete_Page_13</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKN19NUlFQUGFobkk/view?resourcekey=0-yjmx8StOCfaF2WipvNjLqg" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKN19NUlFQUGFobkk&resourcekey=0-yjmx8StOCfaF2WipvNjLqg" width="240" alt="1980 - M480B - complete_Page_14.jpg"></a><br><sub>1980|13 · complete_Page_14</sub></td></tr>
<tr><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKZnVjbzhYYjJpeDg/view?resourcekey=0-4PCwkyo9tl7iMtS5MzOXRg" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKZnVjbzhYYjJpeDg&resourcekey=0-4PCwkyo9tl7iMtS5MzOXRg" width="240" alt="1980 - M480B - complete_Page_15.jpg"></a><br><sub>1980|13 · complete_Page_15</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKX29FaTJpMGtMdTA/view?resourcekey=0-cBiNgQh_OGvNaMF4zPavqQ" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKX29FaTJpMGtMdTA&resourcekey=0-cBiNgQh_OGvNaMF4zPavqQ" width="240" alt="1980 - M480B - complete_Page_16.jpg"></a><br><sub>1980|13 · complete_Page_16</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKN3dmR21aN2VjOEE/view?resourcekey=0-14j_MeNfA-8V2_Bo4Mon8w" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKN3dmR21aN2VjOEE&resourcekey=0-14j_MeNfA-8V2_Bo4Mon8w" width="240" alt="1980 - M480B - complete_Page_17.jpg"></a><br><sub>1980|13 · complete_Page_17</sub></td></tr>
<tr><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKRXloc09OVFpvRWs/view?resourcekey=0-h4x4ha7kKU_ByZ0C4n-NUw" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKRXloc09OVFpvRWs&resourcekey=0-h4x4ha7kKU_ByZ0C4n-NUw" width="240" alt="1980 - M480B - complete_Page_18.jpg"></a><br><sub>1980|13 · complete_Page_18</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKZ3lYTXNGV3JQOU0/view?resourcekey=0-kLN0mTobMxM05TNLNduAhg" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKZ3lYTXNGV3JQOU0&resourcekey=0-kLN0mTobMxM05TNLNduAhg" width="240" alt="1980 - M480B - complete_Page_19.jpg"></a><br><sub>1980|13 · complete_Page_19</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKWllHQzJPM2tMb28/view?resourcekey=0-H4iGbxZxExWhEVDLSlt7qQ" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKWllHQzJPM2tMb28&resourcekey=0-H4iGbxZxExWhEVDLSlt7qQ" width="240" alt="1980 - M480B - complete_Page_20.jpg"></a><br><sub>1980|13 · complete_Page_20</sub></td></tr>
<tr><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKOWRNdkI1YzhZQzg/view?resourcekey=0-f-Dcp8U1IHKYNcY5Dmer8A" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKOWRNdkI1YzhZQzg&resourcekey=0-f-Dcp8U1IHKYNcY5Dmer8A" width="240" alt="1980 - M480B - complete_Page_21.jpg"></a><br><sub>1980|13 · complete_Page_21</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKVWE5ZFd1cEZVaHc/view?resourcekey=0-C2h2qSdcnWTqSA-5-S46cA" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKVWE5ZFd1cEZVaHc&resourcekey=0-C2h2qSdcnWTqSA-5-S46cA" width="240" alt="1980 - M480B - complete_Page_22.jpg"></a><br><sub>1980|13 · complete_Page_22</sub></td></tr>
</table>

## KiCad

_KiCad: a schematic (`.kicad_sch`) traced from each electrical drawing, the module symbol (`.kicad_sym`) and its PCB projects. Traced schematics are the line work only: redraw with symbols over them._

- [1980 - M480B - 480-01-001 - SOLO CONTROL PEAK EXTERNAL PEAK CALIBRATION.kicad_sch](KICAD/1980%20-%20M480B%20-%20480-01-001%20-%20SOLO%20CONTROL%20PEAK%20EXTERNAL%20PEAK%20CALIBRATION.kicad_sch)
- [1980 - M480B - 480-01-001 - W-IG INPUT MODULE.kicad_sch](KICAD/1980%20-%20M480B%20-%20480-01-001%20-%20W-IG%20INPUT%20MODULE.kicad_sch)
- [1980 - M480B - 480-02-003 - INPUT MODULE SCHEMATIC CHASSIS.kicad_sch](KICAD/1980%20-%20M480B%20-%20480-02-003%20-%20INPUT%20MODULE%20SCHEMATIC%20CHASSIS.kicad_sch)
- [1980 - M480B - SCAN p24.kicad_sch](KICAD/1980%20-%20M480B%20-%20SCAN%20p24.kicad_sch)
- [1980 - M480B - SCAN p25.kicad_sch](KICAD/1980%20-%20M480B%20-%20SCAN%20p25.kicad_sch)
- [2021 - M480B - Input module (APK Eagle, converted)](KICAD/2021%20-%20M480B%20-%20Input%20module%20(APK%20Eagle%2C%20converted))
- [M480B.kicad_sym](KICAD/M480B.kicad_sym)

---
Archive: Anthony Peter Kuzub · [WBSps.ca](https://WBSps.ca) · [WBSps.Kuzub.com](https://WBSps.Kuzub.com)
