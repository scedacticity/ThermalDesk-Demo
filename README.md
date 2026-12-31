# Thermal Desk

**Scientific instrumentation and experimental physics education · Active development**

*Big Science from a Small Camera*

[Open Thermal Desk](https://scedacticity.github.io/ThermalDesk-Demo/) · [Explore Boltzmann populations and Wien’s law](https://scedacticity.github.io/ThermalDesk-Demo/physics.html)

Thermal Desk is a macOS application for acquiring and analyzing infrared images from Seek Thermal cameras. It turns a small camera into a tool for teaching thermal physics through measurement.

[![Support scedacity on Ko-fi](scedacity/tip.svg)](https://scedacticity.github.io/ThermalDesk-Demo/scedacity/support.html#tip)

Contributions are optional. [All projects](https://scedacticity.github.io/ThermalDesk-Demo/scedacity/) · [Get help](https://scedacticity.github.io/ThermalDesk-Demo/scedacity/support.html) · [Privacy](https://scedacticity.github.io/ThermalDesk-Demo/scedacity/privacy.html) · [Terms](https://scedacticity.github.io/ThermalDesk-Demo/scedacity/terms.html)

## Browser simulation

Explore five synthetic scenes without a camera or sign-in. Try these experiments to see how display settings, detector noise and temperature relate.

1. Freeze the hot mug and switch between Linear and Log. Watch how contrast changes while the mean detector count stays fixed.
2. Resume, choose Uniform field and compare spatial SD with processed SD as you increase averaging. Both are in simulated counts.
3. Open the physics experiment. At 37 °C compare the broad blackbody peak with the 10.6 µm CO₂ laser line.

## What the numbers mean

Center, Low and High show simulated temperatures. Select °F, °C or Counts. The simulation uses a simple teaching model of 20 differential counts per degree Celsius above a 20 °C reference. This is not a calibration for a physical camera.

Try the two reference scenes to practice temperature calibration. The separate NUC and flat-field controls use automatic simulated uniform targets. The physics lab uses ideal models.

Snapshots, window captures and video download through your browser. The desktop software handles camera access, raw recording, location and instrument logging separately.

scedacity, project lead · GPT-6.3, AI co-investigator

The original desktop work builds on [OpenThermal/libseek-thermal](https://github.com/OpenThermal/libseek-thermal) by Maarten Vandersteegen and contributors. This demo contains no camera driver or experimental recordings.
