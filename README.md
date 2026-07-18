# Echocardiography Educational Simulators

Interactive, browser-based teaching tools for core echocardiography concepts.
Each simulator is a single self-contained HTML file (no build step, no dependencies) —
open `index.html`, or any simulator file, directly in a browser.

**English edition** of the Korean `echo-sim` project.

## Simulators

| File | Topic |
|---|---|
| `doppler_simulator.html` | Doppler aliasing / Nyquist limit — velocity, transmit frequency, depth, beam angle, baseline, PW vs CW |
| `pisa_simulator.html` | PISA / regurgitation quantification — EROA and regurgitant volume; radius-squared error amplification |
| `frame_rate_simulator.html` | Frame-rate trade-offs — sector width, depth, and focal zones vs temporal/spatial resolution |
| `as_simulator.html` | Aortic stenosis severity — continuity-equation AVA/AVAi/DVI/SVI, flow-gradient classification (ASE 2017 / ESC 2021) |
| `co_simulator.html` | Cardiac output / stroke volume — LVOT cylinder model (SV, SVI, CO, CI) and the squared sensitivity to LVOT diameter |
| `diastolic_simulator.html` | LV diastolic function (2025 ASE) — E/A, annular e′, E/e′, TR velocity, LA reservoir strain; grading for normal-EF, non-valvular patients |

## Usage

Open the files locally, or serve the folder with any static host (e.g. GitHub Pages).
No server-side code is required.

## Disclaimer

Educational and decision-support use only. These tools do not replace formal
studies, image quality control, or the clinician's comprehensive assessment.
Automated classifications are simplified for teaching and must not be used for
individual patient decisions.
