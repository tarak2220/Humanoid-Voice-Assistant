# Humanoid AI Assistant – Microphone, Speaker and Amplifier Upgrade Proposal

## 1. Project Overview

This document presents the proposed audio hardware upgrade for the Humanoid AI Assistant developed using Raspberry Pi 4 Model B.

The main objective is to select compact audio components that can be integrated inside the humanoid robot while maintaining clear voice capture and understandable speech output.

The proposed upgrade focuses on:

- Selecting a compact digital MEMS microphone.
- Replacing the existing analogue amplifier with a digital I²S amplifier.
- Selecting a smaller speaker suitable for voice output.
- Comparing existing and proposed components based on technical specifications, dimensions, cost and expected sound quality.
- Maintaining the existing Raspberry Pi 4 Model B without replacement.

## 2. Existing Hardware Configuration

| Component | Existing Hardware | Interface |
|---|---|---|
| Main Controller | Raspberry Pi 4 Model B | - |
| Microphone | Existing USB Microphone | USB |
| Amplifier | PAM8406 Audio Amplifier | Analogue Input |
| Speaker | DFRobot FIT0502 | 8Ω, Passive Speaker |

**Note:** The exact model and dimensions of the existing USB microphone have not yet been confirmed. Its specifications are therefore not included in the numerical comparison.

## 3. Proposed Hardware Configuration

The following combination is proposed for prototype evaluation.

| Component | Proposed Model | Interface |
|---|---|---|
| Microphone | INMP441 I²S MEMS Microphone | I²S |
| Amplifier | MAX98357A Class-D Amplifier | I²S |
| Speaker | Multicomp Pro MP000290 | 4Ω, Passive Speaker |
| Main Controller | Existing Raspberry Pi 4 Model B | - |

### Proposed Audio Architecture

```text
          USER VOICE
               |
               v
       INMP441 MEMS
         MICROPHONE
               |
               | I²S Audio Input
               v
       RASPBERRY PI 4
       MODEL B
               |
               | AI Processing
               | Speech Generation
               |
               | I²S Audio Output
               v
       MAX98357A
       AUDIO AMPLIFIER
               |
               | Amplified Audio
               v
       MP000290
       MINIATURE SPEAKER
               |
               v
       VOICE RESPONSE
```

## 4. Microphone Selection

### 4.1 Existing Microphone – USB Microphone

The current humanoid assistant uses a USB microphone connected directly to the Raspberry Pi 4.

**Existing configuration:**
- USB-based audio input.
- Direct connection to the Raspberry Pi.
- Convenient for software development and testing.
- Exact manufacturer, model, dimensions and microphone specifications are currently unknown.

### 4.2 Proposed Microphone – INMP441 I²S MEMS

The INMP441 is a digital omnidirectional MEMS microphone with a 24-bit I²S audio interface.

**Technical Specifications**

| Parameter | Specification |
|---|---|
| Model | INMP441 |
| Microphone Type | MEMS |
| Directionality | Omnidirectional |
| Interface | Digital I²S |
| Resolution | 24-bit |
| Signal-to-Noise Ratio | 61 dBA typical |
| Frequency Response | 60 Hz – 15 kHz |
| Sensitivity | -26 dBFS typical |
| IC Supply Voltage | 1.8V – 3.3V |
| Current Consumption | Approximately 1.4 mA typical |
| IC Package Dimensions | 4.72 × 3.76 × 1.00 mm |
| Breakout Board Dimensions | Varies by manufacturer |

**Advantages**

- Compact MEMS microphone suitable for integration inside the humanoid head.
- Digital audio output through I²S.
- Omnidirectional voice capture.
- Low power consumption.
- No separate analogue microphone preamplifier required.

**Limitations**

- Single-microphone configuration does not provide beamforming.
- Background noise and echo can affect voice recognition.
- Breakout board dimensions are larger than the microphone IC.
- The INMP441 has a legacy/obsolete lifecycle status, so genuine stock and future availability must be verified before procurement.

**Estimated Cost:** ₹117–₹250.

**Reference:**
- [INMP441 Datasheet](https://www.mouser.com/datasheet/2/400/INMP441-1112508.pdf)
- [TDK Manufacturer Information](https://product.tdk.com/en/search/sw_piezo/mic/mems-mic/info?part_no=INMP441)

## 5. Speaker Selection

### 5.1 Existing Speaker – DFRobot FIT0502

The existing humanoid assistant uses the DFRobot FIT0502 passive enclosed speaker.

**Technical Specifications**

| Parameter | Specification |
|---|---|
| Model | FIT0502 |
| Type | Passive Enclosed Speaker |
| Impedance | 8Ω |
| Rated Power | 2W |
| Maximum Power | 3W |
| Dimensions | 70 × 30 × 16 mm |
| Frequency Response | 450 Hz – 20 kHz |
| Sensitivity | 86 dBA at 1W/500mm |
| Weight | Approximately 24g |

**Advantages**

- Larger enclosed speaker design.
- Wider published frequency response.
- Higher rated power than the proposed miniature speaker.
- Potentially fuller speech reproduction.

**Limitations**

- Requires more physical space inside the robot.
- Larger enclosure makes mechanical integration more difficult.
- Its size may limit flexibility when designing a compact humanoid head.

**Reference:**
- [DFRobot FIT0502 Product Information](https://www.dfrobot.com/product-1506.html)
- [DigiKey Product Listing](https://www.digikey.in/en/products/detail/dfrobot/FIT0502/25558517)

### 5.2 Proposed Speaker – Multicomp Pro MP000290

The MP000290 is a compact miniature speaker proposed to reduce the space required for audio output hardware.

**Technical Specifications**

| Parameter | Specification |
|---|---|
| Model | MP000290 |
| Manufacturer | Multicomp Pro |
| Type | Miniature Speaker |
| Impedance | 4Ω ±15% |
| Rated Noise Power | 1.5W |
| Maximum Short-Term Power | 2W |
| Dimensions | 30 × 11 × 3 mm |
| Frequency Response | 500 Hz – 10 kHz |
| Sensitivity | 95 dB SPL ±3 dB under specified test conditions |

**Advantages**

- Significantly smaller than the existing FIT0502.
- Thin profile makes it easier to integrate inside the humanoid head.
- Suitable for speech-focused audio output.
- Lower physical space requirement.

**Limitations**

- Lower rated power compared with the existing speaker.
- Narrower published frequency response.
- May produce less full-sounding audio, particularly at lower frequencies.
- Requires proper mounting and an appropriate acoustic cavity.

**Estimated Cost:** Approximately ₹442.

**Reference:**
- [MP000290 Datasheet](https://www.farnell.com/datasheets/3176070.pdf)
- [Element14 India Product Listing](https://in.element14.com/multicomp-pro/mp000290/speaker-500hz-to-10khz-4ohm-95db/dp/3106921)

### 5.3 Existing vs Proposed Speaker Comparison

| Parameter | Existing FIT0502 | Proposed MP000290 |
|---|---:|---:|
| Impedance | 8Ω | 4Ω |
| Rated Power | 2W | 1.5W |
| Maximum Power | 3W | 2W short-term |
| Dimensions | 70 × 30 × 16 mm | 30 × 11 × 3 mm |
| Frequency Response | 450 Hz – 20 kHz | 500 Hz – 10 kHz |
| Sensitivity | 86 dBA | 95 dB SPL ±3 dB |
| Physical Size | Larger | Much Smaller |
| Intended Application | General audio output | Compact voice output |

**Sound Quality Assessment**

The existing FIT0502 has a wider published frequency response and higher rated power. It has better potential for fuller audio reproduction.

The proposed MP000290 is designed for a more compact installation. Its frequency range covers much of the speech band, making it a candidate for voice assistant applications.

However, the sensitivity figures cannot be compared directly because their published measurement conditions differ. The MP000290 should not be assumed to be louder based on the higher numerical sensitivity figure alone.

The final sound quality must be evaluated using the actual robot enclosure, amplifier and listening distance.

### 5.4 Physical Size Comparison

| Measurement | FIT0502 | MP000290 |
|---|---:|---:|
| Length | 70 mm | 30 mm |
| Width | 30 mm | 11 mm |
| Thickness | 16 mm | 3 mm |
| Bounding-Box Volume | 33,600 mm³ | 990 mm³ |

The proposed MP000290 has approximately **97% lower bounding-box volume** than the existing FIT0502.

This represents a significant reduction in the speaker's physical installation space. It does not imply an equivalent improvement in sound quality.

## 6. Amplifier Selection

### 6.1 Existing Amplifier – PAM8406

The existing audio system uses a PAM8406 analogue-input Class-D stereo amplifier.

**General Characteristics**

| Parameter | Existing PAM8406 |
|---|---|
| Model | PAM8406 |
| Amplifier Type | Class-D |
| Input | Analogue Audio |
| Channels | Stereo |
| Advertised Output | Commonly marketed as 5W + 5W |
| Digital I²S Input | Not directly supported |
| DAC | External digital-to-analogue conversion required for I²S sources |

The actual output power depends on supply voltage, speaker impedance and distortion limits.

### 6.2 Proposed Amplifier – MAX98357A

The MAX98357A is a digital I²S-input Class-D mono amplifier with an integrated DAC.

**Technical Specifications**

| Parameter | Specification |
|---|---|
| Model | MAX98357A |
| Amplifier Type | Class-D |
| Input Interface | I²S |
| Output | Mono |
| Supply Voltage | 2.5V – 5.5V |
| Maximum Output | Up to 3.2W into 4Ω at 5V under specified conditions |
| Integrated DAC | Yes |
| Supported Audio Formats | 16-bit, 24-bit and 32-bit |
| Selectable Gain | Yes |
| Protection | Thermal and short-circuit protection |

**Advantages**

- Direct digital audio input from the Raspberry Pi.
- Integrated DAC.
- Compact amplifier architecture.
- Suitable for a small mono speaker.
- No separate audio DAC required.

**Limitations**

- Mono output rather than stereo.
- Requires I²S configuration.
- Maximum amplifier output exceeds the proposed speaker's rated power, so gain and volume must be controlled.
- Simultaneous microphone capture and speaker playback must be validated.

**Estimated Cost:** Approximately ₹131–₹250.

**Reference:**
- [Analog Devices MAX98357A](https://www.analog.com/en/products/max98357a.html)

### 6.3 Amplifier Comparison

| Parameter | PAM8406 | MAX98357A |
|---|---|---|
| Amplifier Type | Class-D | Class-D |
| Input Interface | Analogue | Digital I²S |
| Output | Stereo | Mono |
| Integrated DAC | No | Yes |
| Direct Pi I²S Input | No | Yes |
| Application | Analogue audio amplification | Digital audio amplification |

**Selection Reason:** MAX98357A is selected because the proposed microphone and playback architecture uses the Raspberry Pi's I²S interface. It provides a direct digital audio path without requiring a separate DAC.

## 7. Overall Component Comparison

| Component | Existing Component | Proposed Component | Main Improvement |
|---|---|---|---|
| Microphone | USB Microphone | INMP441 | Compact digital MEMS design |
| Amplifier | PAM8406 | MAX98357A | Direct I²S digital audio |
| Speaker | FIT0502 | MP000290 | Reduced physical size |
| Main Controller | Raspberry Pi 4 | Raspberry Pi 4 | No change |

## 8. Estimated Component Cost

The following prices are indicative Indian online listing prices and may change depending on availability, seller and shipping.

| Proposed Component | Estimated Price |
|---|---:|
| INMP441 Microphone | ₹117–₹250 |
| MAX98357A Amplifier | ₹131–₹250 |
| MP000290 Speaker | Approximately ₹442 |
| **Estimated Total** | **₹690–₹942** |

The estimated total excludes shipping, wiring, mounting materials and additional power-supply requirements.

## 9. Raspberry Pi 4 I²S Connection

The proposed microphone and amplifier use the Raspberry Pi's PCM/I²S interface.

### GPIO Connection Table

| Raspberry Pi GPIO | Physical Pin | Function | Connected Component |
|---|---:|---|---|
| GPIO18 | 12 | PCM_CLK / BCLK | INMP441 SCK and MAX98357A BCLK |
| GPIO19 | 35 | PCM_FS / LRCLK | INMP441 WS and MAX98357A LRC |
| GPIO20 | 38 | PCM_DIN | INMP441 SD |
| GPIO21 | 40 | PCM_DOUT | MAX98357A DIN |
| 3.3V | 1 | Power | INMP441 VDD, if supported by breakout |
| 5V | 2 or 4 | Power | MAX98357A VIN, if supported by breakout |
| GND | Ground | Common Ground | Both modules |

### Important Electrical Considerations

- Verify the supply-voltage requirements of the actual breakout boards.
- INMP441 microphone data must connect to Raspberry Pi PCM_DIN.
- MAX98357A data input must connect to Raspberry Pi PCM_DOUT.
- Both modules share the I²S clock lines.
- The MAX98357A uses a bridge-tied speaker output. Neither speaker terminal should be connected to ground.
- Use a suitable gain setting and limit playback volume to protect the 1.5W speaker.
- Configure and test simultaneous audio capture and playback through ALSA and the appropriate Raspberry Pi device-tree configuration.

## 10. Expected Benefits of the Upgrade

1. Reduced speaker installation space.
2. Compact microphone integration inside the humanoid head.
3. Digital microphone audio capture.
4. Digital I²S speaker playback.
5. Integrated DAC in the proposed amplifier.
6. Reduced dependence on the existing analogue audio path.
7. More flexibility for compact internal hardware arrangement.

## 11. Limitations and Risks

| Area | Risk | Proposed Action |
|---|---|---|
| INMP441 availability | Legacy component lifecycle | Verify genuine stock before purchase |
| Microphone performance | Background noise and echo | Test voice capture in the robot enclosure |
| MP000290 speaker | Reduced low-frequency output | Perform listening tests |
| Amplifier output | Risk of overdriving the speaker | Configure gain and volume limits |
| I²S configuration | Capture/playback conflicts | Validate ALSA and driver configuration |
| Mechanical integration | Acoustic obstruction | Provide an appropriate sound opening |

## 12. Prototype Testing Plan

The proposed components should be tested before final installation.

1. Verify all module models and electrical specifications.
2. Connect and test the INMP441 microphone independently.
3. Record voice samples and evaluate capture quality.
4. Configure MAX98357A playback at a low volume.
5. Test MP000290 speech clarity and distortion.
6. Test microphone capture while the speaker is playing.
7. Evaluate feedback and echo.
8. Install the speaker inside the proposed humanoid enclosure.
9. Compare the existing FIT0502 and proposed MP000290 using the same audio recording, listening distance and test environment.
10. Validate continuous operation of the complete voice assistant.

## 13. Final Recommendation

The proposed hardware combination is:

| Component | Final Selection |
|---|---|
| Microphone | INMP441 I²S MEMS |
| Amplifier | MAX98357A I²S Class-D |
| Speaker | Multicomp Pro MP000290, 4Ω, 1.5W |
| Main Controller | Existing Raspberry Pi 4 Model B |

This combination is recommended for prototype evaluation because it offers a compact digital audio architecture.

The proposed MP000290 speaker provides a major physical-size reduction compared with the existing FIT0502. However, the existing FIT0502 has higher rated power and a wider published frequency response. Therefore, final speaker selection should depend on actual listening tests inside the robot enclosure.

**Decision Requested from Mentor:**

Approval to procure and test the proposed INMP441 microphone, MAX98357A amplifier and MP000290 speaker while retaining the existing Raspberry Pi 4 Model B.

## 14. References

1. [INMP441 Datasheet – Mouser](https://www.mouser.com/datasheet/2/400/INMP441-1112508.pdf)
2. [INMP441 Manufacturer Information – TDK](https://product.tdk.com/en/search/sw_piezo/mic/mems-mic/info?part_no=INMP441)
3. [MAX98357A – Analog Devices](https://www.analog.com/en/products/max98357a.html)
4. [MAX98357A Module – KTRON](https://capi.ktron.in/product/max98357a-audio-amplifier-module-i2s/)
5. [MP000290 Datasheet – Farnell](https://www.farnell.com/datasheets/3176070.pdf)
6. [MP000290 Product Listing – Element14 India](https://in.element14.com/multicomp-pro/mp000290/speaker-500hz-to-10khz-4ohm-95db/dp/3106921)
7. [FIT0502 – DFRobot](https://www.dfrobot.com/product-1506.html)
8. [FIT0502 – DigiKey India](https://www.digikey.in/en/products/detail/dfrobot/FIT0502/25558517)

---

**Document Status:** Proposed Hardware Upgrade  
**Project:** Humanoid AI Assistant  
**Main Controller:** Raspberry Pi 4 Model B  
**Purpose:** Mentor Review and Prototype Component Selection
