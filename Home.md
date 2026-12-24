<p align="center">
  <img src="https://raw.githubusercontent.com/Tinman-FP/tinmans-tuning-guide/main/assets/tinmans-tuning-guide-cover.png"
       alt="Tinmans Tuning Guide in the bright Airframe design with the Tinman mascot and calibration rings"
       width="100%">
</p>

# Tinmans Tuning Guide

A practical, evidence-based handbook for tuning FFF/FDM filament profiles,
written alongside real tuning runs on real printers.

**[Read the Tinmans Tuning Guide Wiki](https://github.com/Tinman-FP/tinmans-tuning-guide/wiki)**
· **[Download the complete linked PDF](https://github.com/Tinman-FP/tinmans-tuning-guide/blob/main/output/pdf/Tinmans-Tuning-Guide.pdf)**

Slicer downloads:

- [Download the latest official OrcaSlicer release](https://github.com/OrcaSlicer/OrcaSlicer/releases/latest)
- [Download public Tinman](https://github.com/Tinman-FP/Tinman/releases)
- [Download PrusaSlicer](https://github.com/prusa3d/PrusaSlicer/releases)
  ([using this guide with PrusaSlicer](27-prusaslicer))

**Since edition 1.3.0.** The pages here are newer than the 1.3.0 PDF. They cover
Tinman Preview 9 (`v2026.12.14-preview.9`), what Tinman has gained since, and
OrcaSlicer 2.5.4, reviewed on 2026-12-23. New are the
[adaptive pressure advance](04-pressure-advance) and
[adaptive layer height](12-quality-tab) tests,
[mixed nozzle sizes](16-multimaterial-tab#mixed-nozzle-sizes),
[where to put the prime tower](16-multimaterial-tab#where-the-tower-stands),
[material slots](23-application-and-project-help#material-slots-at-send-time),
[Max layer time step](08-seams-and-surfaces#max-layer-time-step), and
lessons from a nylon and a PC-PBT run that are still open. The
[changelog](https://github.com/Tinman-FP/tinmans-tuning-guide/blob/main/CHANGELOG.md) lists everything.

**December 2026 edition (1.3.0).** That edition was written for Tinman
Preview 8 (`v2026.12.12-preview.8`), on the same OrcaSlicer 2.5.1 base,
checked against Tinman's source on 2026-12-12, with OrcaSlicer 2.5.2 and 2.5.3
reviewed for differences. It added what three weeks of tuning runs on a
Creality K2 Plus, a Prusa CORE One+ INDX, a Prusa CORE One L+, a Qidi Plus 4
and a Snapmaker U1 taught: bridge sag measured two ways, walls printed over
bridges, a third dimensional error model, annealed parts, VAL01 on new
materials and a 0.6 mm nozzle, and a stop rule for checks that keep failing.
Twelve tests that those runs created, and two slice-only checks, now have
their own sections with pass marks, and Tinman's **Calibration > Tuning Guide tests** menu builds the
guide's own test parts. A new chapter covers
[using this guide with PrusaSlicer](27-prusaslicer). See the
[changelog](https://github.com/Tinman-FP/tinmans-tuning-guide/blob/main/CHANGELOG.md) for everything that changed. Public Tinman previews
older than Preview 7 may show different dialogs; see
[Slicer Upgrades](21-slicer-upgrades-and-calibration-changes).

This guide explains what to tune, why the order matters, how to read each test,
and how to keep enough evidence that a good profile can be reproduced instead of
rediscovered. It is written for ordinary Cartesian, CoreXY, delta, bedslinger,
direct-drive, Bowden, single-tool, and multi-tool printers. Slicer and firmware
names vary, but the physical problems are the same.

## Start Here

![The tuning path, steps 0 to 10: what each step decides, the Tinman Calibration menu item it uses, and the value it keeps. Original diagram, CC BY 4.0.](https://raw.githubusercontent.com/Tinman-FP/tinmans-tuning-guide/main/assets/tuning-path.png)

If the printer is mechanically sound, this is the whole process on one page.
Each step keeps one value; the next step builds on it. Follow the links for the
detail.

**0. Decide what "good enough" means.** Write three to five pass marks before
printing anything: bonding, stringing, bridges, dimensions.
[How](00-how-to-use-this-guide#step-0-decide-what-good-enough-means)

1. **Prove the baseline.** Clean nozzle, clean plate, a first layer you have
   measured with calipers, and the right nozzle selected in the slicer. With a
   new filament, the first print is a stock 3DBenchy at 100 %, graded with
   [chapter 24](24-benchy-inspection-and-measurement).
   [Foundations](01-foundations) ·
   [profile identity](20-profile-integrity-and-experimental-resets)
2. **Dry the spool and name it.** Record how it was dried. A new roll or a new
   color is a new filament until a test print says otherwise.
   [Conditioning](02-conditioning-and-temperature)
3. **Temperature:** **Calibration > Temperature** over the maker's range plus a
   step each way. Keep the coolest band that bonds well and is not an end
   band. [Temperature](02-conditioning-and-temperature#run-the-tower-in-tinman)
4. **Maximum volumetric speed:** **Calibration > Max flowrate**. Keep
   0.90–0.95 of the flow where defects start.
   [Volumetric flow](03-volumetric-flow)
5. **Pressure advance:** a **PA Tower** to find the band, then a **PA
   Pattern** at your real speeds and accelerations. Keep the lowest value with
   sharp corners. [Pressure advance](04-pressure-advance)
6. **Flow ratio:** **Calibration > Flow ratio > YOLO**. New value = current
   **plus** the best coupon's label. If all coupons look the same, keep the
   current value. [Flow ratio](05-flow-ratio)
7. **Cooling, bridges, retraction:** **Calibration > Tuning Guide tests >
   Cooling and bridges**, then **Calibration > Retraction**, confirmed on a
   real part. Measure bridge sag against the ends of each span.
   [Cooling and retraction](06-cooling-and-retraction)
8. **Dimensions:** **Calibration > Tuning Guide tests > Dimensional
   accuracy** (DIMS01): frames of several sizes. Proportional error goes in
   **Shrinkage (XY)**; a constant error goes in contour compensation; an error
   with both parts needs both.
   [Dimensional accuracy](07-dimensional-accuracy)
9. **Seams and surfaces**, one change per print.
   [Seams and surfaces](08-seams-and-surfaces) ·
   [motion tests](19-motion-diagnostics) if the texture depends on
   speed or direction
10. **Validate and release** with [VAL01](09-validation#val01-functional-bracket-and-fit-coupon),
    the functional bracket and fit coupon, sliced fresh from the saved profile.
    Only when every check passes, rename `CANDIDATE` to `TUNED`.
    [Validation](09-validation)

**Before your first calibration in Tinman,** read the one-page
[safe recipe](25-running-tinman-calibrations#the-safe-recipe): the
tests change the filament you last opened for editing, and since Preview 8
they print from that filament's slot. Don't move them afterwards.

A step that fails sends you back to the earliest step that could cause the
failure, not forward. When a step shows nothing (every coupon looks the same,
no strings at any length), that is a result: keep the current value and move
on.

For a symptom-first route, use the [diagnostic matrix](diagnostic-matrix).
For unfamiliar terms, use the [glossary](glossary). For every slicer
control, start with the [settings reference](11-orca-tinmanx1-settings-reference).

## Five Rules That Prevent Most Tuning Mistakes

1. Verify the physical tool, nozzle, resolved profiles, and final G-code agree.
2. Change one causal variable at a time after any broad search.
3. Keep a control sample and record the complete conditions.
4. Tune extrusion quality before dimensional compensation.
5. Use the setting that matches the error model.

That fifth rule is crucial:

- Use flow ratio to correct how much material is deposited.
- Use pressure advance to correct pressure lag during speed changes.
- Use shrinkage compensation for proportional cooled-part scale error.
- Use contour or hole compensation for near-constant offsets.
- When the error has both a proportional and a constant part, fit both.
- Use elephant-foot compensation only for enlarged bottom layers.
- Do not alter axis calibration to hide filament shrinkage.

## What This Guide Does Not Promise

There is no universal best temperature, flow ratio, retraction distance, or
pressure-advance value. The result depends on the exact filament, color, lot,
moisture state, nozzle, hotend, extruder, layer geometry, speed, acceleration,
cooling, and chamber conditions. The worked examples show this plainly: one
PCTG product tuned to four different temperatures, MVS values and PA values on
four printers. This guide provides a method for finding and defending a value
for a defined setup.

## Safety

- Treat hotends, beds, chambers, and freshly printed parts as burn hazards.
- Keep hands, tools, hair, and clothing clear of moving machinery.
- Follow the filament manufacturer's safety data and ventilation guidance.
- Do not leave an unproven material or profile unattended.
- Some materials release irritating or hazardous emissions. Use suitable local
  exhaust or enclosure ventilation for the material and environment.
- Dry filament only within the limits of its spool, packaging, and manufacturer.
- Wear eye protection when breaking test parts.

## Repository Contents

| File | Purpose |
| --- | --- |
| [How to use this guide](00-how-to-use-this-guide) | Pass marks, test design, evidence, and stop rules |
| [Foundations](01-foundations) | Mechanical, slicer, first-layer, and bed-adhesion baseline |
| [Conditioning and temperature](02-conditioning-and-temperature) | Drying, temperature towers, a simple bond check |
| [Volumetric flow](03-volumetric-flow) | Melt-capacity ceiling and speed conversion |
| [Pressure advance](04-pressure-advance) | Tower, pattern, chamber effects, firmware notes |
| [Flow ratio](05-flow-ratio) | YOLO and Pass tests, their arithmetic, feature flow |
| [Cooling and retraction](06-cooling-and-retraction) | Cooling model, bridges, retraction towers that never string |
| [Dimensional accuracy](07-dimensional-accuracy) | Shrinkage versus offsets, holes, elephant foot |
| [Seams and surfaces](08-seams-and-surfaces) | Seam tests and top-surface path defects |
| [Validation](09-validation) | Acceptance, naming, versioning, and release |
| [Material families](10-material-families) | Material priorities with field results |
| [Settings reference and versions](11-orca-tinmanx1-settings-reference) | Scope, version basis, and difference labels |
| [Quality tab](12-quality-tab) | Geometry, walls, surfaces, seams, and precision |
| [Strength tab](13-strength-tab) | Shells, infill, structural paths, and Strength Lens |
| [Speed tab](14-speed-tab) | Feature speeds, acceleration, jerk, and transitions |
| [Support tab](15-support-tab) | Conventional, tree, raft, and TinmanX1 Wave Overhang support |
| [Multimaterial tab](16-multimaterial-tab) | Prime towers, mixed nozzle sizes, assignments, purge, and interlocking |
| [Others tab](17-others-tab) | Adhesion, special modes, output, and scripts |
| [TinmanX1 fiber and strength tools](18-tinmanx1-fiber-and-strength-tools) | Process, filament, and machine fiber controls |
| [Motion diagnostics](19-motion-diagnostics) | Acceleration towers, input shaping, VFA, and a worked field example |
| [Profile integrity and experimental resets](20-profile-integrity-and-experimental-resets) | Tool/nozzle identity, false baselines, machine-specific profiles |
| [Slicer upgrades and calibration changes](21-slicer-upgrades-and-calibration-changes) | The OrcaSlicer 2.5.1 base, OrcaSlicer 2.5.2 to 2.5.4, Tinman changes, re-testing after updates |
| [Filament and printer settings](22-filament-and-printer-settings) | Material identity, thermal settings, machine contracts, scripts, tools |
| [Application and project help](23-application-and-project-help) | Profile sync, import/export, changes, and preferences |
| [3DBenchy inspection and measurement](24-benchy-inspection-and-measurement) | Official features, nominal dimensions, and evidence-based grading |
| [Running Tinman's calibration tests](25-running-tinman-calibrations) | Every Calibration-menu test, the Tuning Guide tests, the safe recipe, and known issues by build |
| [Worked examples](26-worked-examples) | Nine tuning runs on four printers, wrong turns included |
| [Using this guide with PrusaSlicer](27-prusaslicer) | Where each tuned value lives in PrusaSlicer, and how to run the guide's tests there |
| [Diagnostic matrix](diagnostic-matrix) | Symptom-to-cause triage |
| [Glossary](glossary) | Definitions and formulas |
| [Experiment log](experiment-log) | Reusable test record |
| [Release checklist](profile-release-checklist) | Final profile audit |
| [Sources](SOURCES) | Primary references and further reading |
| [Credits](CREDITS) | Attribution and authorship |
| [Complete PDF](https://github.com/Tinman-FP/tinmans-tuning-guide/blob/main/output/pdf/Tinmans-Tuning-Guide.pdf) | Single-file publication with linked contents and cross-references |

## Evidence Standard

Every accepted value should have:

- a dated experiment record;
- the exact printer, tool, nozzle, material, and filament condition;
- the exact project or sliced G-code;
- a list of fixed variables and the one changed variable;
- photographs in a repeatable orientation, or caliper readings;
- measurements taken after the part fully cooled;
- an explicit decision: `candidate`, `accepted`, `rejected`, or `superseded`.

The [experiment template](experiment-log) is designed for this.

## Rebuild the PDF and Wiki

The [wiki publication instructions](https://github.com/Tinman-FP/tinmans-tuning-guide/blob/main/wiki/README.md) describe how to keep the
GitHub Wiki and Tinman's setting-help destinations synchronized with this source.

The PDF is generated from the repository's Markdown sources so the web and
single-file editions stay synchronized.

```bash
python3 -m pip install -r requirements-pdf.txt
python3 scripts/build_pdf.py
```

The finished publication is written to
`output/pdf/Tinmans-Tuning-Guide.pdf`.

## License and Attribution

The original text and diagrams in this repository are licensed under
[CC BY 4.0](https://github.com/Tinman-FP/tinmans-tuning-guide/blob/main/LICENSE). Source projects retain their own licenses. See
[CREDITS.md](CREDITS) and [SOURCES.md](SOURCES) for attribution.

Project initiated and experimentally informed by the Tinman project's maintainer. Researched,
written, organized, and published with Codex by OpenAI; the November 2026
edition was revised with Claude by Anthropic. No source author, project, or
company listed here has endorsed this guide.
