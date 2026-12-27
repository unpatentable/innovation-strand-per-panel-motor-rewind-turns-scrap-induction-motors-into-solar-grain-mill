# Strand-Per-Panel Motor Rewind Turns Scrap Induction Motors into Solar Grain Mill Drives

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Agriculture & Food Systems](https://unpatentable.org/innovation/?domain=agriculture-food-systems)
**Subdomain:** [Decentralized Infrastructure](https://unpatentable.org/innovation/?domain=agriculture-food-systems&subdomain=decentralized-infrastructure)

---

### Why We Invented This Technology
Docket: open problem #12664 from the problem list (no invention yet). Multi sibling 2/3.

### The Innovation
## Abstract
A salvaged three-phase motor is rewound so that it, rather than an electronic power cabinet, combines the output of many solar panels. The rewinder lays eight wire strands together in the usual pattern but never joins them. Each strand becomes a separate low-voltage winding fed by one panel through one small, cheap board. All eight share the same magnetic flux, so their power adds by inductive coupling, and each board synchronises by sensing that flux. No battery, high-voltage string or data cable is needed. A miller keeps her existing hammer mill, starts with three panels beside the diesel engine, and adds panels as savings allow. Failed boards drop out while the mill keeps running.

## Background & Prior Work
Most millers use diesel hammer mills. The best-known small solar alternative, Agsol's MicroMill, is [rated at 55–65 kg/h of maize flour](https://agsol.com/wp-content/uploads/2025/03/Agsol-Product-Catalogue-2025.pdf), and a full system is [budgeted at $1,500](https://reeep.org/wp-content/uploads/2024/11/SOARING-fact-sheet-grain-milling.pdf). Expected margin: no fuel during sunny milling, against diesel's fuel cost on every kilogram, for about $680 to start and $130 per added panel (estimates).

Two-array pump drives already [track two isolated PV sources through one open-end winding](https://www.sciencedirect.com/science/article/pii/S2215098616305481), and [modular control of multi-three-phase induction machines](https://ieeexplore.ieee.org/document/9187548/) is published. Neither, as far as the excerpts show, uses co-wound strands with one panel per strand set, or lets independent boards coordinate only through motor flux.

## Competitive Landscape & Strategic Edge
Agsol sells an efficient integrated mill, while pump-drive makers sell inverters that suit standard motors. A conventional 400 V drive needs roughly 540 V DC, or about 13 large panels in series, before it works properly. That creates a large first purchase, a lethal DC voltage and one point of failure. The blind spot is treating the motor as a fixed load that electronics must serve. Reversing this assumption, the motor is altered to suit the panel. Motor rewinders already work in West African towns, so the critical custom part is made with an existing trade, ordinary enamelled wire and no factory. The existing mill, belts and engine all stay in use.

## Core Concept
**Winding.** The reference machine is a scrap 4 kW, 400 V, four-pole, 36-slot induction motor with a sound rotor and bearings. Its original winding has about 33 turns per coil and six coils per phase. The new winding keeps the same slots, coil span and connections, but has two turns per coil. Each turn is a ribbon of eight strands, each 2.5 mm² (two 1.25 mm wires). At the end, the strands are *not* paralleled. Each strand's three phases get their own isolated star point and three leads, giving eight complete windings, or "sets", in the same slots. A lamp or multimeter sorts the strands, and coloured sleeves mark them. The sizing rule is:

*new turns per coil = original turns × 14 V ÷ original phase voltage*

Any rounding is absorbed by adjusting the volts-per-hertz setting. Here 33 × 14 ÷ 230 ≈ 2. Total copper is about 4 kg, and slot copper is about 40 mm², close to the original.

**One panel, one board, one set.** Each 550 W panel (about 41 V at maximum power, 37 V when hot, and below 60 V open-circuit) feeds one board containing:
- a series Schottky or ideal diode, preventing backfeed into a shaded panel
- a 1,000 µF, 63 V capacitor
- six 80–100 V MOSFETs of 4 mΩ or less, switching at 16 kHz
- current sensing and a low-cost microcontroller
- a 100 µH, 30 A choke in each phase
- a 30 A, 58 V-rated blade fuse in each phase

A 37 V supply gives up to 37/√6 ≈ 15 V rms per phase, matching the 14 V winding without a boost converter. The chokes are essential. Co-wound strands have very little leakage inductance between them, so unsynchronised switching would otherwise drive large circulating currents. With 100 µH, estimated ripple is about 3 A peak-to-peak on an 18 A peak phase current.

**Flux as the only link.** Every set encloses the same flux, so the flux a board measures already includes the contribution of all the others. Each board computes:

*ψ = ∫(v − R·i)dt − L_choke·i*

This gives the common flux angle without a shaft sensor. The board then resolves its own current into *i_q* (torque) and *i_d* (flux) and applies three local rules:

1. **Panel tracking.** A proportional-integral loop raises *i_q* when panel voltage exceeds its target and lowers it when voltage falls below. The target starts at 0.80 of open-circuit voltage and is refined by small perturbations.
2. **Flux sharing.** Set *i_d* = 0.55·*i_q*, with a 3 A minimum, reduced when inverter output reaches 95% of its limit. Total flux then rises roughly with the square root of torque. This approximates minimum copper loss for any number of working panels, although no board knows that number.
3. **Speed cap.** Taper *i_q* to zero between 50 and 51.5 Hz.

**Starting and joining.** A board first listens to its unpowered winding. If it senses voltage, it matches amplitude, frequency and phase, then connects at zero current. If the winding is silent, it waits a random 1–10 s, listens again, and ramps from 1 to 20 Hz at limited current. If two boards start together, the current limit trips both and each draws a new delay. The motor starts with its belt slackened by a jockey-pulley lever, because one board produces only about 4% of rated torque. The operator tightens the belt after at least three boards have joined. If the diesel is already turning the motor, the first board sweeps down from 52 Hz to find shaft speed.

**Mill integration.** The motor drives the existing hammer mill through a roughly 1:2 belt, giving about 2,900 rpm. A second pulley groove accepts the diesel. When both run, the engine governor cuts fuel as solar torque arrives. One board also switches a vibrating feed tray, on above 92% speed and off below 85%, so a passing cloud slows feeding instead of stalling the mill. This also keeps hammer speed, and therefore flour texture, within a band.

**Fault behaviour.** A shorted transistor would make its set behave like a shorted transformer secondary, carrying an estimated 190 A. The phase fuses open, that set goes idle, and the rest continue. Repair means swapping one board and its fuses.

**Expected output (calculated estimates).**

| Panels working, hot full sun | DC input | Current per set | Efficiency | Shaft power |
|---|---|---|---|---|
| 3 | 1.4 kW | 21 A | 66% | 0.95 kW |
| 8 | 3.8 kW | 13 A | 78% | 3.0 kW |

At 20–35 Wh/kg, eight panels grind about 85–150 kg/h.

**Flour quality.** A magnet below the screen catches hammer-wear iron. For pearl millet, whose flour turns rancid through lipase activity, a changeover switch reconnects each board during idle hours to three 1.4 Ω star-connected heaters. A fan circulates air at no more than 105 °C through an insulated perforated grain bin. Warming 100 kg to about 95 °C needs roughly 4–5 kWh, or about 1.5 hours of full output including losses. Grain is held hot, cooled, then milled. Hold time must be validated locally.

## Physics & Logical Feasibility
Eight sets with two conductors per slot at 13 A give 208 ampere-conductors. The original winding gives about 280 at 4 kW. The ratio (0.74) matches the 3 kW output, so the rotor and iron stay within their design loading. At full output, losses are roughly 7% in stator copper, with the remaining 15% split among rotor, iron, friction, chokes and electronics. With three panels, stator copper loss is similar in total watts, so heating stays near rated level, but efficiency falls.

Power is conserved: shading one panel removes only its contribution. Three assumptions are critical: panels remain electrically isolated from each other, chokes do not saturate below 35 A, and the salvaged rotor is undamaged. Output still follows sunlight, so the diesel, where working, covers dark or heavily overcast periods.

## Implementation Readiness & Key Constraints
Every component exists today; the untested parts are the co-wound stator with independent boards and the flux-only coordination.

1. **Months 0–6:** bench-test two, then eight sets, measuring circulating current, joining and fuse clearing.
2. **Months 6–14:** publish firmware, board files and a winding table for common 2.2–7.5 kW frames.
3. **Months 12–24:** install about ten mills with Senegalese rewinders and women's milling groups.
4. **Months 24–36:** train repairers and complete electrical and food-safety checks.

A planning budget of $400,000–600,000 stays below the $1 million ceiling. The main challenges are flux estimation below 3 Hz, inconsistent scrap motors and dust-proof board cooling. Boards may initially be imported in batches, with through-hole power parts so that local shops can replace them.

## Utility & Purpose
The design serves women-run milling micro-businesses that face fuel bills, broken engines and equipment priced as one large purchase. A shop with a working diesel can cut fuel use from the first three panels. A shop with a dead engine can run its mill on sunlight alone, slowly at first and then at rates approaching a [150 kg/h diesel comparison figure](https://www.clasp.ngo/wp-content/uploads/2021/01/SolarMilling_Market-Requirements.pdf). Each repairable part belongs to a trade already found locally: motor winding, welding, belt fitting or phone-style electronics repair. Consistent hammer speed, iron removal and millet heat treatment address the quality barriers between custom milling and packaged flour for shops or export.

## Potential Applications & Impact
The same rewind can power threshers, dehullers, oil presses, irrigation pumps, workshop tools and fans. It suits any belt-driven machine that tolerates variable solar output. Research groups could use it as an inexpensive testbed for inverters that coordinate without communication, since the motor behaves like a tiny AC grid.

The wider effect is to turn burnt-out motors, normally sold for copper, into an enabling platform for incremental electrification. Voltage below 60 V also allows more of the wiring to be handled by trained local technicians. If winding tables and firmware remain public, a region can develop competing suppliers instead of depending on one manufacturer. In the longer term, motor makers could offer strand-separated stators as a standard option, with little change to their winding process.

## Market/Adoption Feasibility (If Applicable)
Estimated costs are $80 for a used motor, $110 for rewinding, $90 for belts, feed tray and magnet, and $130 per panel step ($90 panel, $22 board, $18 mounting and cable). Three panels therefore cost about $670–680, and eight about $1,320–1,350, excluding the existing mill and an optional $100 grain warmer. At 12 kWh of shaft work daily, 0.4 L of diesel per kWh and $1.20 per litre, a fully used system avoids about $5–6 per day, suggesting payback in roughly 250 milling days. Low utilisation lengthens this. Savings groups can finance single panel steps. Senegalese import duty, copper prices and board availability are the main cost uncertainties.

## Risk & Counterarguments
A critic could say that a standard solar inverter is simpler. For a buyer able to fund a full high-voltage array, it may be, and it will usually be more efficient. This design wins on entry cost, partial operation and repair. Poor rewinding could cross-connect strands, so an isolation test between all sets is mandatory. Three-panel operation wastes about a third of its input. High currents can burn loose terminals, requiring crimped, torqued lugs. Diesel and motor belts need guards, and flour dust demands sealed boards and good housekeeping. Overheated grain may lose quality, so export claims require laboratory testing. Packaged flour must also meet Senegalese food and labelling rules.

## Open Questions & Future Research Directions
How many independent boards can share one flux before their control loops interact? Can choke size fall if boards align switching by sensing ripple through the coupled windings? What current-sharing error arises when strands differ in length or temperature? Tests should also compare the fixed 0.55 flux ratio with measured loss minima for different motors. Millet trials must map grain moisture, temperature and hold time against free fatty acids, colour and taste. A further embodiment could let the diesel-driven motor generate power for lighting through a spare set, but it needs overvoltage protection. Radiation-shielding methods offered no better route and were not used.

## Novelty Threshold Justification
**Medium Novelty.** This is a cross-domain synthesis, not a new motor principle. The closest item found is [EP3695507A1](https://patents.google.com/patent/EP3695507A1/en), where one motor has two galvanically isolated windings on separate supplies. [US4550267](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/4550267) gives redundant channels separate stator sectors, and [US7365504](https://patents.google.com/patent/US7365504) sums torque from deliberately uncoupled winding sets. What appears new is the combination of unjoined co-wound strands made by ordinary rewinding, one panel matched directly to each set, wire-free joining through sensed flux, and a local *i_d/i_q* rule that adjusts total flux to an unknown number of panels. Only search excerpts were reviewed, so a full claims search remains necessary.

## References & Prior Art Checks
- [Dual-MPPT open-end winding pump drive](https://www.sciencedirect.com/science/article/pii/S2215098616305481)
- [Modular multi-three-phase control](https://ieeexplore.ieee.org/document/9187548/)
- [EP3695507A1](https://patents.google.com/patent/EP3695507A1/en), [US4550267](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/4550267), [US7365504](https://patents.google.com/patent/US7365504)
- [Agsol catalogue](https://agsol.com/wp-content/uploads/2025/03/Agsol-Product-Catalogue-2025.pdf), [REEEP](https://reeep.org/wp-content/uploads/2024/11/SOARING-fact-sheet-grain-milling.pdf), [CLASP](https://www.clasp.ngo/wp-content/uploads/2021/01/SolarMilling_Market-Requirements.pdf)
- From recall, not searched: Arora, Sehgal and Kawatra (2002), dry-heat treatment and pearl millet flour shelf life, *Nutrition and Health*.

**Prior art searched:**
1. "multi-three-phase winding induction motor each winding set fed by separate photovoltaic panel inverter independent MPPT no DC bus power summed in motor". Used: the dual-MPPT pump drive and IEEE 9187548.
2. "patent motor stator multiple isolated low-voltage windings strands in hand, each connected to its own solar panel and inverter, magnetically combining power on common rotor". Used: EP3695507A1, US4550267 and US7365504.
3. "solar powered hammer mill maize millet price USD throughput kg/h Agsol MicroMill solar milling affordability Africa diesel mill retrofit". Used: Agsol, REEEP and CLASP.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/strand-per-panel-motor-rewind-turns-scrap-induction-motors-into-solar-grain-mill-drives)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-strand-per-panel-motor-rewind-turns-scrap-induction-motors-into-solar-grain-mill-drives)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-strand-per-panel-motor-rewind-turns-scrap-induction-motors-into-solar-grain-mill-drives)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Strand-Per-Panel-Motor-Rewind-Turns-Scrap-Induction-Motors-into-Solar-Grain-Mill-Drives.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Strand-Per-Panel-Motor-Rewind-Turns-Scrap-Induction-Motors-into-Solar-.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Strand-Per-Panel-Motor-Rewind-Turns-Scrap-Induction-Motors-into-Sola.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/rOTwo1ayFy6bc7xhuSruy2DyBZvZ9MFj0sHbCWWc2Qk)
- [View Implementation Guide on Arweave](https://arweave.net/dhrii-QjBJQwIK-fhg7Lt2QHiRlozZ8PPdM82W8nzEo)

**Suggested Citation:**
> Unpatentable.org (2026). *Strand-Per-Panel Motor Rewind Turns Scrap Induction Motors into Solar Grain Mill Drives.* Defensive Publication Series.
> https://unpatentable.org/innovation/strand-per-panel-motor-rewind-turns-scrap-induction-motors-into-solar-grain-mill-drives

---

```json
{
  "domain": "Agriculture & Food Systems",
  "subdomain": "Decentralized Infrastructure",
  "published": "2026-12-27",
  "arweave_main_tx": "rOTwo1ayFy6bc7xhuSruy2DyBZvZ9MFj0sHbCWWc2Qk",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "dhrii-QjBJQwIK-fhg7Lt2QHiRlozZ8PPdM82W8nzEo",
  "value_unlocked": "$0.07B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
