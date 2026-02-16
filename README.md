# Arduino LED Stimulator for Vision Neuroscience

> An inexpensive Arduino-based LED stimulator system for multi-wavelength retinal light stimulation in vision research.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#E8F4FD', 'primaryBorderColor': '#7BA7C9', 'primaryTextColor': '#2C3E50', 'secondaryColor': '#FDF2E9', 'secondaryBorderColor': '#D4A574', 'secondaryTextColor': '#2C3E50', 'tertiaryColor': '#EAFAF1', 'tertiaryBorderColor': '#82C9A1', 'tertiaryTextColor': '#2C3E50', 'lineColor': '#5D6D7E', 'textColor': '#2C3E50', 'background': '#FFFFFF', 'mainBkg': '#E8F4FD', 'nodeBorder': '#7BA7C9', 'clusterBkg': '#F8F9FA', 'clusterBorder': '#BDC3C7', 'fontSize': '14px'}}}%%
flowchart LR
    A[Arduino MCU] --> B[LED Driver]
    B --> C[Multi-wavelength LEDs]
    C --> D[Spectral Output]
    D --> E[Retinal Stimulation]

    style A fill:#FDF2E9,stroke:#D4A574
    style B fill:#E8F4FD,stroke:#7BA7C9
    style C fill:#E8F4FD,stroke:#7BA7C9
    style D fill:#E8F4FD,stroke:#7BA7C9
    style E fill:#EAFAF1,stroke:#82C9A1
```

## Overview

This project provides firmware and control software for a low-cost, Arduino-based LED stimulator designed for vision neuroscience experiments. The system drives multi-wavelength LEDs with precise timing control, enabling studies of retinal photoreceptor responses, pupillary light reflexes, and melatonin suppression. Control interfaces are provided in MATLAB, Python, and LabVIEW, supporting diverse laboratory setups.

Originally hosted on Google Code, this repository preserves the complete codebase for the stimulator described in Teikari et al. (2012).

## Key Features

- **10-bit PWM control** for fine-grained LED intensity modulation
- **Multi-wavelength support** for selective photoreceptor stimulation
- **Heterochromatic flicker** protocols for chromatic adaptation studies
- **Multiple control interfaces** -- MATLAB GUI, Python scripts, and LabVIEW VIs
- **Low cost** -- built entirely from off-the-shelf Arduino components
- **Light cue task** support for behavioral paradigms

## Quick Start

```bash
# Clone the repository
git clone https://github.com/petteriTeikari/arduino-v-neusci.git
cd arduino-v-neusci

# Upload firmware to Arduino
# Open GuiArduinoLED.ino in the Arduino IDE and upload to your board

# Run the MATLAB GUI
matlab -r "GuiArduinoLED"

# Or use the Python interface
python GuiArduinoLED.py
```

## Project Structure

```
arduino-v-neusci/
├── GuiArduinoLED.ino                # Main Arduino firmware
├── GuiArduinoLED.m                  # MATLAB GUI controller
├── GuiArduinoLED.fig                # MATLAB GUI layout
├── GuiArduinoLED.py                 # Python controller
├── GuiArduinoLED.vi                 # LabVIEW controller
├── bit10PWM.ino                     # 10-bit PWM firmware
├── bit10PWM_demo.py                 # 10-bit PWM Python demo
├── heterochromaticFlicker.ino       # Flicker protocol firmware
├── heterochromaticFlicker.py        # Flicker Python controller
├── heterochromaticFlicker.vi        # Flicker LabVIEW controller
├── heterochromaticFlickerExclIncrementDecrements.ino
├── heterochromaticFlicker_digitalIN.vi
└── lightCueTask_demo.py             # Behavioral light cue task
```

## Citation

If you use this stimulator system in your research, please cite:

```bibtex
@article{teikari2012inexpensive,
  title={An inexpensive Arduino-based LED stimulator system for vision research},
  author={Teikari, Petteri and Najjar, Raymond P. and Malkki, Hemi A. I. and Knoblauch, Kenneth and Dumortier, Dominique and Gronfier, Claude and Cooper, Howard M.},
  journal={Journal of Neuroscience Methods},
  volume={211},
  number={2},
  pages={227--236},
  year={2012},
  publisher={Elsevier},
  doi={10.1016/j.jneumeth.2012.09.012}
}
```

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
