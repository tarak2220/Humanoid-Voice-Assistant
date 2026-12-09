# Chapter 04: Hardware Components and Reference Links

## 4.1 Introduction

The Humanoid Voice Assistant uses electronic and mechanical components to support voice input, AI processing, and audio output.

This chapter describes the hardware components currently installed in the prototype, their functions, and their technical reference links. It also describes possible hardware upgrades for improving audio input, audio output, and real-time voice interaction using Gemini Live API.

## 4.2 Existing Hardware Components

The following components are used in the current prototype.

### 1. Raspberry Pi 4 Model B

**Purpose:** Main processing unit.

**Description:** Raspberry Pi 4 executes the Python application, processes audio input, manages the assistant's wake-word logic, and communicates with the Gemini API.

**Reference:** [Official Raspberry Pi 4 Specifications](https://www.raspberrypi.com/products/raspberry-pi-4-model-b/specifications/)

### 2. USB Microphone

**Purpose:** Audio input.

**Description:** Captures the user's voice and provides audio input to the Raspberry Pi.

**Reference:** [USB Microphone Product Reference](https://probots.co.in/mini-usb-plug-and-play-omnidirectional-microphone.html)

**Note:** The exact microphone manufacturer and model are not yet identified.

### 3. PAM8406 Audio Amplifier

**Purpose:** Audio amplification.

**Description:** The PAM8406 is a Class-D audio amplifier used to amplify the audio signal for speaker output. The board used in the prototype is advertised as a 5W + 5W amplifier operating from a 5V supply.

**Reference:** [PAM8406 Amplifier Board](https://www.amazon.in/DROK-Amplifier-PAM8406-Digital-Channel/dp/B0CQJPPS27?th=1)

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

**Purpose:** Audio signal transmission.

**Description:** The 3.5 mm stereo audio cable carries the audio signal from the Raspberry Pi 4's 3.5 mm audio output to the audio input of the PAM8406 amplifier.

**Connection:** Raspberry Pi 4 (3.5 mm audio output) → PAM8406 amplifier (audio input).

**Reference:** [3.5 mm Stereo Audio Cable](https://www.amazon.in/RODMED-Cable-Compatible-Headphone-Mobilephone/dp/B0GRGP78RG/)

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

The following components are possible future additions or alternatives for improving voice input, audio output, and interaction capabilities. They are not installed in the current prototype.

| Component | Possible Purpose | Status |
|---|---|---|
| INMP441 I2S Digital Microphone | Digital voice input | Proposed |
| MAX98357A I2S Audio Amplifier | Digital audio output amplification | Proposed |
| LED Indicators | Visual status feedback | Proposed |
| OLED Display | Display text and system status | Proposed |
| Resistors | Current limiting for LEDs | Proposed |
| Sensors | Environmental interaction | Future |
| ESP32 | Additional hardware control | Proposed |
| Servo Motors | Physical movement | Future |

### 4.4.1 INMP441 I2S Digital Microphone

**Purpose:** Digital voice input.

**Description:** The INMP441 is a digital MEMS microphone that uses the I2S interface to transmit captured audio data to a compatible processor. It is a possible alternative to the existing USB microphone.

**Possible Advantages:**

- Digital audio transmission.
- Direct I2S interface.
- Compact module.
- Suitable for embedded audio applications.

**Reference:** [INMP441 Microphone Module](https://www.amazon.in/ROBODUINO-Omnidirectional-Microphone-Precision-Electronics/dp/B0GBZJSSWQ)

**Status:** Proposed.

### 4.4.2 MAX98357A I2S Audio Amplifier

**Purpose:** Digital audio output amplification.

**Description:** The MAX98357A is a digital Class-D audio amplifier that accepts audio through an I2S interface and drives a compatible speaker. It is a possible alternative to the existing PAM8406 amplifier.

**Possible Advantages:**

- Direct digital audio input through I2S.
- Compact amplifier module.
- Suitable for Raspberry Pi audio projects.
- Can simplify the audio output signal path.

**Reference:** [MAX98357A I2S Amplifier Module](https://www.amazon.in/OceanLabz-Development-Board-Interface-Compatible/dp/B0D5VG962Q)

**Status:** Proposed.

**Note:** The existing 3W, 8Ω speaker may be reusable if it is electrically compatible with the selected amplifier board and its operating conditions.

### 4.4.3 I2S Audio Interface Considerations

I2S is a digital audio communication interface that can be used to connect compatible microphones and audio amplifiers to the Raspberry Pi.

The commonly used Raspberry Pi 4 GPIO signals for I2S include:

| Raspberry Pi GPIO | I2S Signal |
|---|---|
| GPIO 18 | Bit Clock (BCLK) |
| GPIO 19 | Word Select (LRCLK) |
| GPIO 20 | Audio Data Input (DIN) |
| GPIO 21 | Audio Data Output (DOUT) |

The INMP441 microphone and MAX98357A amplifier can use the I2S interface for digital audio input and output, respectively.

**Important Considerations:**

- Appropriate GPIO connections must be configured.
- The Raspberry Pi audio interface and software drivers must support the selected modules.
- The microphone and amplifier require compatible voltage levels and power connections.
- The microphone and amplifier must be configured correctly for simultaneous audio input and output.
- I2S integration must be tested before replacing the existing audio hardware.

**Status:** Proposed.

### 4.4.4 ESP32-Based Voice Assistant Prototype (Reference Design)

**Purpose:** Alternative embedded voice-assistant architecture.

The following image shows an example of an ESP32-based voice assistant prototype. It is included as a reference for exploring alternative hardware architectures for voice interaction.

**Reference Image:**

![ESP32-Based Voice Assistant Prototype](ESP32_Voice_Assistant_Reference.png)

**Figure 4.1: Example of an ESP32-Based Voice Assistant Prototype**

The visible arrangement includes:

- ESP32 development board.
- Small display.
- Speaker.
- Breadboard.
- Connecting wires.
- Additional electronic and audio-related modules.
- USB connection.

**Possible Applications:**

- Wireless communication using Wi-Fi.
- Managing compatible audio input and output modules.
- Displaying assistant status and information.
- Communicating with cloud-based AI services.
- Controlling compatible external hardware.

An ESP32-S3 development board with PSRAM may be explored as a possible controller for embedded audio applications. However, the exact ESP32 model and additional module models shown in the reference image have not been confirmed.

**Proposed Use:** To study an alternative embedded voice-assistant architecture and compare it with the existing Raspberry Pi 4 implementation.

**Status:** Reference design only; not currently installed in the Humanoid Voice Assistant.

**Reference:** [Espressif ESP32-S3 Documentation](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/)

**Note:** This image is included only as a reference design. It does not represent the currently implemented Raspberry Pi 4 hardware configuration.

### 4.4.5 LED Indicators

**Purpose:** Visual status feedback.

LED indicators may be added to show the operating status of the voice assistant.

**Possible Functions:**

- Indicating power status.
- Indicating voice-listening status.
- Indicating processing status.
- Indicating errors.

**Status:** Proposed.

### 4.4.6 OLED Display

**Purpose:** Display text and system status.

A small OLED display may be added to provide visual information during voice interaction.

**Possible Functions:**

- Displaying assistant status.
- Showing listening and processing indicators.
- Displaying short text responses.
- Showing Wi-Fi connection status.

**Status:** Proposed.

### 4.4.7 Resistors

**Purpose:** Current limiting for LEDs.

Resistors may be used with LED indicators to limit current and protect the LEDs and connected GPIO pins.

**Status:** Proposed.

### 4.4.8 Sensors

**Purpose:** Environmental interaction.

Additional sensors may be considered for future development.

**Possible Sensors:**

- Ultrasonic distance sensor.
- Infrared sensor.
- Temperature sensor.

**Possible Functions:**

- Detecting nearby objects.
- Measuring distance.
- Collecting environmental information.

**Status:** Future.

### 4.4.9 Servo Motors

**Purpose:** Physical movement.

Servo motors may be added if the project is extended from a voice assistant into a physically interactive humanoid robot.

**Possible Functions:**

- Head movement.
- Arm movement.
- Gesture-based interaction.
- Other controlled mechanical movements.

**Status:** Future.

## 4.5 Proposed Hardware Considerations for Gemini Live API

Gemini Live API is being considered as an upgrade to provide real-time conversational voice interaction.

The proposed upgrade does not require replacing the existing Raspberry Pi 4, USB microphone, audio amplifier, or speaker.

The existing hardware can be reused with suitable audio configuration and software integration.

### 4.5.1 Required Hardware and Connectivity

| Component | Purpose | Status |
|---|---|---|
| Raspberry Pi 4 Model B | Runs the Python application and manages audio streaming | Existing |
| USB Microphone | Captures the user's voice | Existing |
| PAM8406 Audio Amplifier | Amplifies received audio output | Existing |
| DFRobot FIT0502 Speaker | Plays the AI-generated voice response | Existing |
| Power Supplies | Provide power to the Raspberry Pi and amplifier | Existing |
| Wi-Fi or Ethernet | Connects the Raspberry Pi to Gemini Live API | Required for proposed upgrade |

### 4.5.2 Proposed Working Process

1. OpenWakeWord detects the configured wake phrase.
2. The Raspberry Pi activates the voice conversation.
3. The microphone captures the user's speech.
4. The Raspberry Pi streams audio to Gemini Live API through an internet connection.
5. Gemini processes the audio and generates a spoken response.
6. The Raspberry Pi receives the generated audio.
7. The audio is played through the PAM8406 amplifier and connected speaker.

### 4.5.3 Hardware Requirements and Considerations

- A stable Wi-Fi or Ethernet connection is required for communication with Gemini Live API.
- The existing USB microphone must be configured for audio capture.
- The audio playback device must be configured correctly.
- The amplifier and speaker must operate within their supported voltage and power limits.
- Audio input and output must be tested to avoid feedback and unwanted noise.
- The Raspberry Pi must have a suitable power supply during continuous operation.

**Important:** Gemini Live API performs AI processing through Google's hosted service. The Raspberry Pi handles audio capture, network communication, and playback. A separate AI processing board is not required for this proposed upgrade.

**Implementation Status:** Proposed. The existing hardware has not been changed for Gemini Live API.

## 4.6 Hardware Safety Considerations

1. Use a suitable regulated power supply for each component.
2. Verify the voltage and current requirements before connecting hardware.
3. Keep the speaker within its rated power limits.
4. The PAM8406 uses bridge-tied speaker outputs. Do not connect either speaker output terminal to Raspberry Pi ground.
5. Check wiring polarity and connections before powering the system.
6. Avoid short circuits and exposed connections.
7. Keep audio cables and power connections properly arranged.
8. Ensure adequate ventilation around the Raspberry Pi during continuous operation.
9. Check voltage compatibility before connecting I2S modules to Raspberry Pi GPIO pins.
10. Avoid connecting or disconnecting hardware while the Raspberry Pi is powered.

## 4.7 Conclusion

The current prototype uses Raspberry Pi 4, a USB microphone, a PAM8406 audio amplifier, a DFRobot FIT0502 speaker, and the required audio and power connections to provide voice-based AI interaction.

The proposed Gemini Live API upgrade can reuse the existing hardware to support real-time conversational voice interaction. A stable internet connection and appropriate audio configuration will be required.

The INMP441 I2S microphone and MAX98357A I2S audio amplifier are possible future upgrades for digital audio input and output. These components are not part of the current prototype and must be tested before implementation.

The ESP32-based voice assistant image provides an example of an alternative embedded hardware architecture. It is included for reference and comparison, not as a component of the existing Raspberry Pi 4 prototype.

Additional hardware components are considered as future improvements and are clearly distinguished from the existing implementation.

## 4.8 Reference Links

1. Raspberry Pi 4 Model B: https://www.raspberrypi.com/products/raspberry-pi-4-model-b/specifications/
2. USB Microphone: https://probots.co.in/mini-usb-plug-and-play-omnidirectional-microphone.html
3. PAM8406 Audio Amplifier: https://www.amazon.in/DROK-Amplifier-PAM8406-Digital-Channel/dp/B0CQJPPS27?th=1
4. DFRobot FIT0502 Speaker: https://www.dfrobot.com/product-1506.html
5. Raspberry Pi Getting Started Guide: https://www.raspberrypi.com/documentation/computers/getting-started.html
6. PLA Material Guide: https://help.prusa3d.com/materials
7. INMP441 Microphone Module: https://www.amazon.in/ROBODUINO-Omnidirectional-Microphone-Precision-Electronics/dp/B0GBZJSSWQ
8. MAX98357A I2S Amplifier Module: https://www.amazon.in/OceanLabz-Development-Board-Interface-Compatible/dp/B0D5VG962Q
9. ESP32-S3 Documentation: https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/

---

**Chapter Status:** Existing hardware components, specifications, connections, and reference links documented. Proposed I2S audio hardware, ESP32 reference design, and Gemini Live API hardware considerations included.
