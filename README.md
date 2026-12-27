<p align="center"><img src="https://aliayanlakhani.github.io/assets/icon.svg" width="64" alt=""></p>

<h1 align="center">A simulation is only as good as its <i>error bar</i>.</h1>

<p align="center"><b>Ali Ayan Lakhani</b> · M.Sc. Computational Mechanics, TUM · Munich<br>
<i>Crash boxes at AUDI. A rotor blade with one sensor. A rescue drone in the Alps.</i> One question every time: how far can we trust the answer?</p>

<p align="center"><a href="https://aliayanlakhani.github.io">Website</a> · <a href="https://aliayanlakhani.github.io/CV_Ali_Ayan_Lakhani_EN.pdf">CV (EN)</a> · <a href="https://aliayanlakhani.github.io/Lebenslauf_Ali_Ayan_Lakhani_DE.pdf">Lebenslauf (DE)</a> · <a href="https://www.linkedin.com/in/ali-ayan-lakhani">LinkedIn</a></p>

### ▶ My work, running

![Wind turbine blade with one MEMS sensor](assets/wind_turbine_pf.gif)

*Figure 1. One MEMS accelerometer on a rotor blade; my bootstrap particle filter recovers rotor azimuth and blade bending from it, starting from an unknown phase. Azimuth RMSE 0.22°, bending RMSE 1.2 mm. TUM × Wölfel Group. Code: [rotating-beam-state-estimation](https://github.com/aliayanlakhani/rotating-beam-state-estimation).*

![VTOL flight](assets/vtol_flight.gif)

*Figure 2. My 3D A\* reference over a 1.34 km corridor, flown by the team's Simscape Multibody VTOL (right: real airframe geometry) through hover, transition and cruise up to 26 m/s. My part of the TUM Software Lab × MathWorks: path planning and perception. Code: [vtol-sar-path-planning-perception](https://github.com/aliayanlakhani/vtol-sar-path-planning-perception).*

### 🔬 Selected work

| Project | What I built | Measured result |
|---|---|---|
| **Rotating beam state estimation**<br>TUM × Wölfel Group | Modal beam + sensor model; bootstrap PF, EKF, UKF and EnKF on the same model; 8 scenarios × 10 Monte Carlo runs; sensor placement study | Azimuth 0.20–0.27°, bending 0.8–1.0 mm. PF fails at 25 Hz sampling (ESS < 1 %), EKF/UKF do not. Best sensor position 0.7–0.8 L. [Code](https://github.com/aliayanlakhani/rotating-beam-state-estimation) |
| [**VTOL rescue drone: path planning & perception**](https://github.com/aliayanlakhani/vtol-sar-path-planning-perception)<br>TUM Software Lab × MathWorks | My part: RGB + thermal YOLOv8 detection and sensor concept; 3D A* planner with obstacle clearance, arc fillets and lookahead braking; integration with gain-scheduled LQI control on the multibody plant; four benchmark scenarios for the controls team | RMS tracking error 0.30–0.42 m in hover scenarios, 1.0 m over the 1.34 km multi-regime corridor; min. obstacle clearance 0.78–2.25 m |
| **Crash box UQ** — B.Sc. thesis<br>AUDI AG | Monte Carlo framework around PAM-CRASH with automated load cases (Python, Bash, LoCo) | Thesis grade 1.5 |
| **Layout machine detection**<br>Krones AG | Rotation-invariant template matching + YOLO / Detectron2 on CAD layout drawings | About 80 % of layout generation automated, human-in-the-loop |
| [fem2d-plane-stress](https://github.com/aliayanlakhani/fem2d-plane-stress) | Q4 plane-stress FEM solver from scratch | Patch test exact; 0.4 % error vs. Timoshenko beam |
| [crashbox-uq-monte-carlo](https://github.com/aliayanlakhani/crashbox-uq-monte-carlo) | MC / LHS, FOSM, Sobol indices on an analytical crash box | P(stroke exceeded) = 1.0 %; σ₀ and t explain 50 % each |
| [openradioss-crash-postprocessing](https://github.com/aliayanlakhani/openradioss-crash-postprocessing) | Energy balance, hourglass and crush force checks for explicit crash results | Gate for DOE batches |

### 🛠️ Methods & tools
**Methods:** FEM · CFD · continuum mechanics · crash simulation · uncertainty quantification · particle filter · UKF / EKF / EnKF · A* · LQR / LQI · computer vision
**Tools:** Python · MATLAB / Simulink / Simscape · C/C++ · PAM-CRASH · ANSA · Animator4 · Ansys · OpenRadioss · OpenCV · YOLO · Detectron2 · CATIA

### 📫 Contact
[Website](https://aliayanlakhani.github.io) · [LinkedIn](https://www.linkedin.com/in/ali-ayan-lakhani) · aliayanlakhani@gmail.com
