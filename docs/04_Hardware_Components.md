# Chapter 04: Hardware Components and Reference Links

## 4.1 Introduction

The Humanoid Voice Assistant uses electronic and mechanical components to support voice input, AI processing, and audio output.

This chapter describes the hardware components currently installed in the prototype, their functions, and their technical reference links.

## 4.2 Existing Hardware Components

The following components are used in the current prototype.

### 1. Raspberry Pi 4 Model B

**Purpose:** Main processing unit.

**Description:** Raspberry Pi 4 executes the Python application, processes audio input, manages the assistant's wake-word logic, and communicates with the Gemini API.

**Reference:** [Official Raspberry Pi 4 Specifications](https://www.raspberrypi.com/products/raspberry-pi-4-model-b/specifications/)

### 2. USB Microphone

**Purpose:** Audio input.

**Description:** Captures the user's voice and provides audio input to the Raspberry Pi.

**Reference:** [Raspberry Pi Audio Documentation](https://probots.co.in/mini-usb-plug-and-play-omnidirectional-microphone.html)

**Note:** The exact microphone manufacturer and model are not yet identified.

### 3. PAM8406 Audio Amplifier

**Purpose:** Audio amplification.

**Description:** The PAM8406 is a Class-D audio amplifier used to amplify the audio signal for speaker output. The board used in the prototype is advertised as a 5W + 5W amplifier operating from a 5V supply.

**Reference:** [PAM8406 Datasheet](https://www.amazon.in/DROK-Amplifier-PAM8406-Digital-Channel/dp/B0CQJPPS27?th=1)

**Note:** The datasheet describes the amplifier IC. The actual output capability depends on the breakout board, supply, speaker impedance, and operating conditions.

### 4. DFRobot FIT0502 Speaker

**Purpose:** Audio output.

**Description:** The speaker produces the assistant's spoken responses. The selected speaker has a rated power of 3W and impedance of 8Ω.

**Reference:** [DFRobot FIT0502 Official Product Page](https://www.dfrobot.com/product-1506.html)

### 5. Power Supplies

**Purpose:** Provide electrical power.

**Description:**
- A dedicated 5V power adapter supplies the Raspberry Pi.
- A separate regulated 5V supply powers the PAM8406 amplifier.

**Reference:** [Raspberry Pi Power and Setup Documentation](https://www.raspberrypi.com/documentation/computers/getting-started.html)

### 6. microSD Card

**Purpose:** Storage.

**Description:** Stores Raspberry Pi OS, Python programs, configuration files, and required software packages.

**Reference:** [Raspberry Pi Getting Started Guide](https://www.raspberrypi.com/documentation/computers/getting-started.html)

### 7. 3D-Printed PLA Body

**Purpose:** Mechanical structure.

**Description:** The PLA body provides the humanoid appearance and supports the placement of the electronic components.

**Reference:** [Prusa 3D Printing Material Guide](https://help.prusa3d.com/materials)

### 8. Connecting Wires

**Purpose:** Electrical connections.

**Description:** Connecting wires are used to establish the required electrical connections between the hardware components.

### 9. 3.5 mm Stereo Audio Cable
### 9. 3.5 mm Stereo Audio Cable

**Purpose:** Audio signal transmission.

**Description:** The 3.5 mm stereo audio cable carries the audio signal from the Raspberry Pi 4's 3.5 mm audio output to the audio input of the PAM8406 amplifier.

**Connection:** Raspberry Pi 4 (3.5 mm audio output) → PAM8406 amplifier (audio input).

**Reference:** [Raspberry Pi Audio Documentation](https://www.amazon.in/RODMED-Cable-Compatible-Headphone-Mobilephone/dp/B0GRGP78RG/ref=asc_df_B0GRGP78RG?mcid=9b06f9b3bffa315689f1820a673eb2d9&tag=googleshopdes-21&linkCode=df0&hvadid=709962856313&hvpos=&hvnetw=g&hvrand=16551388194885378972&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9185412&hvtargid=pla-2491550273188&hvcampaign=21585848553&psc=1&hvocijid=16551388194885378972-B0GRGP78RG-&hvexpln=0&gad_source=1)

**Status:** Existing.
## 4.3 Hardware Summary

| Component | Main Function | Implementation |
|---|---|---|
| Raspberry Pi 4 | Main processing | Existing |
| USB Microphone | Voice input | Existing |
| PAM8406 Amplifier | Audio amplification | Existing |
| DFRobot FIT0502 Speaker | Voice output | Existing |
| Raspberry Pi Power Adapter | Pi power supply | Existing |
| Separate regulated 5V supply | Amplifier power | Existing |
| microSD Card | Software storage | Existing |
| PLA Body | Humanoid structure | Existing |
| Connecting Wires | Electrical connections | Existing |
| 3.5 mm Stereo Audio Cable | Audio signal transmission | Existing |

## 4.4 Proposed Additional Hardware

The following components are possible future additions. They are not installed in the current prototype.

| Component | Possible Purpose | Status |
|---|---|---|
| LED indicators | Visual status feedback | Proposed |
| OLED Display | Display text and system status | Proposed |
| Resistors | Current limiting for LEDs | Proposed |
| Sensors | Environmental interaction | Future |
| ESP32 | Additional hardware control | Proposed |
| Servo Motors | Physical movement | Future |

## 4.5 Hardware Safety Considerations

1. Use a suitable regulated power supply for each component.
2. Verify the voltage and current requirements before connecting hardware.
3. Keep the speaker within its rated power limits.
4. The PAM8406 uses bridge-tied speaker outputs. Do not connect either speaker output terminal to Raspberry Pi ground.
5. Check wiring polarity and connections before powering the system.
6. Avoid short circuits and exposed connections.

## 4.6 Conclusion

The current prototype uses Raspberry Pi 4, a USB microphone, a PAM8406 audio amplifier, a DFRobot FIT0502 speaker, and the required audio and power connections to provide voice-based AI interaction.

Additional hardware components are considered as future improvements and are clearly distinguished from the existing implementation.

---

**Chapter Status:** Existing hardware components, specifications, connections, and reference links documented.
