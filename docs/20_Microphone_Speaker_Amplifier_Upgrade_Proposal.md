# Humanoid AI Assistant – Complete Audio Hardware Selection and Upgrade Proposal

**Project:** Humanoid AI Assistant  
**Controller:** Raspberry Pi 4 Model B  
**Document Type:** Hardware Selection and Upgrade Proposal  
**Status:** Proposed – Mentor Review and Prototype Evaluation  
**Purpose:** Compare existing and proposed microphones, speakers and amplifiers based on technical specifications, physical dimensions, cost, sound quality and compatibility.

---

# 1. Project Overview

This document presents the proposed audio hardware upgrade for the Humanoid AI Assistant.

The current system uses a USB microphone, a PAM8406 audio amplifier and a DFRobot FIT0502 speaker connected to the Raspberry Pi 4 Model B.

The objective is to select smaller and more suitable audio components that can be integrated inside the humanoid robot while maintaining clear voice capture and understandable speech output.

The proposed upgrade focuses on:

- Selecting a compact digital MEMS microphone.
- Replacing the existing analogue amplifier with a digital I²S amplifier.
- Selecting a miniature speaker for voice output.
- Comparing existing and proposed components.
- Evaluating technical specifications and audio performance.
- Comparing physical dimensions for mechanical integration.
- Estimating component costs in India.
- Evaluating alternative microphones, amplifiers and speakers.
- Retaining the existing Raspberry Pi 4 Model B.

# 2. Existing Hardware Configuration

The existing humanoid assistant uses the following audio hardware.

| Component | Existing Hardware | Interface |
|---|---|---|
| Main Controller | Raspberry Pi 4 Model B | - |
| Microphone | USB 2.0 Mini Microphone | USB |
| Amplifier | PAM8406 | Analogue audio input |
| Speaker | DFRobot FIT0502 | Passive, 8Ω |

## 2.1 Existing Microphone – USB 2.0 Mini Microphone

**Product description:** USB 2.0 Mini Microphone – Voice Recognition Portable Studio Speech Mic Audio Adapter for PC/Laptop.

The existing microphone is a USB-connected mini microphone used for voice input and voice-recognition applications.

### Available Specifications

| Parameter | Existing Microphone |
|---|---|
| Product Description | USB 2.0 Mini Microphone |
| Application | Voice recognition and speech input |
| Microphone Type | Not confirmed |
| Interface | USB 2.0 |
| Connectivity | USB |
| Directionality | Not specified |
| Signal-to-Noise Ratio | Not specified |
| Frequency Response | Not specified |
| Sensitivity | Not specified |
| Audio Resolution | Not specified |
| Supported Sample Rates | Not confirmed |
| Supported Channels | Not confirmed |
| Operating Voltage | Not confirmed |
| Physical Dimensions | Not confirmed |
| Weight | Not confirmed |
| Manufacturer | Not identified |
| Exact Model Number | Not identified |
| Purchase Price | Not available |

### Advantages

- Direct USB connectivity to the Raspberry Pi.
- Convenient for voice-assistant development.
- Does not require separate I²S wiring.
- Can be detected as a USB audio input device when supported by the operating system.
- Simple to replace or connect during software development.

### Limitations

- USB connector and physical installation requirements may be inconvenient for a compact robot head.
- Exact audio-performance specifications are not available.
- Physical dimensions and mounting requirements have not been confirmed.
- USB connectivity alone does not establish microphone quality or noise performance.

**Important:** The product description is not sufficient to establish its actual microphone specifications. The manufacturer, model, USB audio capabilities and physical dimensions must be confirmed before making a numerical performance comparison.

## 2.2 Existing Amplifier – PAM8406

| Parameter | Specification |
|---|---|
| Model | PAM8406 |
| Amplifier Type | Class-D |
| Input | Analogue audio |
| Output | Stereo |
| Advertised Output | Commonly marketed as 5W + 5W |
| Digital I²S Input | No |
| Integrated I²S DAC | No |
| Module Dimensions | Depends on the actual breakout board |
| Estimated Module Price | Approximately ₹60–₹150 |

The PAM8406 is an analogue-input Class-D amplifier. Its advertised output power depends on supply voltage, speaker impedance and distortion limits.

It cannot directly receive digital I²S playback data from the Raspberry Pi.

## 2.3 Existing Speaker – DFRobot FIT0502

| Parameter | Specification |
|---|---|
| Manufacturer | DFRobot |
| Model | FIT0502 |
| Type | Passive enclosed speaker |
| Impedance | 8Ω |
| Rated Power | 2W |
| Maximum Power | 3W |
| Dimensions | 70 × 30 × 16 mm |
| Frequency Response | 450 Hz–20 kHz |
| Sensitivity | 86 dBA at 1W/500mm |
| Weight | Approximately 24g |
| Cable Length | Approximately 42cm |

### Advantages

- Larger enclosed speaker.
- Wider published frequency response.
- Higher rated power than the proposed miniature speaker.
- Better potential for fuller audio reproduction.

### Limitations

- Requires more internal space.
- Larger enclosure makes compact head integration more difficult.
- Mechanical mounting may restrict the internal layout.

**Reference:** [DFRobot FIT0502](https://www.dfrobot.com/product-1506.html)

---

# 3. Proposed Hardware Configuration

The following combination is proposed for prototype evaluation.

| Component | Proposed Model | Interface |
|---|---|---|
| Microphone | INMP441 I²S MEMS | I²S |
| Amplifier | MAX98357A Class-D | I²S |
| Speaker | Multicomp Pro MP000290 | Passive, 4Ω |
| Main Controller | Existing Raspberry Pi 4 Model B | - |

## 3.1 Proposed Audio Architecture

```text
                 USER VOICE
                      |
                      v
             INMP441 MICROPHONE
                  (I²S)
                      |
                      v
             RASPBERRY PI 4
                 MODEL B
                      |
               AI PROCESSING
               SPEECH GENERATION
                      |
                      v
             MAX98357A AMPLIFIER
                  (I²S)
                      |
                      v
             MP000290 SPEAKER
                      |
                      v
                 VOICE OUTPUT
```

The microphone captures the user's voice and sends digital audio to the Raspberry Pi. The assistant processes the input and generates a response. The MAX98357A amplifies the digital playback signal and drives the speaker.

---

# 4. Microphone Selection and Alternatives

## 4.1 Primary Proposed Microphone – INMP441

The INMP441 is a digital omnidirectional MEMS microphone with a 24-bit I²S output.

### Technical Specifications

| Parameter | Specification |
|---|---|
| Manufacturer | InvenSense / TDK |
| Model | INMP441 |
| Microphone Type | MEMS |
| Directionality | Omnidirectional |
| Interface | Digital I²S |
| Audio Resolution | 24-bit |
| Signal-to-Noise Ratio | 61 dBA typical |
| Frequency Response | 60 Hz–15 kHz |
| Sensitivity | -26 dBFS typical |
| Supply Voltage | 1.8–3.3V |
| Current Consumption | 1.4 mA typical |
| IC Package Dimensions | 4.72 × 3.76 × 1.00 mm |
| Example Breakout Dimensions | Approximately 22 × 18 mm; varies by manufacturer |
| Indicative Indian Price | ₹117–₹283 |

### Advantages

- Compact MEMS microphone.
- Digital I²S audio output.
- Omnidirectional voice capture.
- Low power consumption.
- No separate analogue microphone preamplifier required.
- Suitable for integration inside a humanoid head.

### Limitations

- A single microphone does not provide beamforming.
- Background noise and echo can affect voice recognition.
- The complete breakout board is larger than the microphone IC.
- Availability and product lifecycle should be checked before purchasing.

### Selection Reason

The INMP441 is selected as the primary low-cost prototype candidate because it provides digital audio output, low power consumption and a compact microphone package.

**References:**

- [INMP441 Datasheet – TDK/InvenSense](https://invensense.tdk.com/wp-content/uploads/2015/02/INMP441.pdf)
- [INMP441 Product Information – TDK](https://product.tdk.com/en/search/sw_piezo/mic/mems-mic/info?part_no=INMP441)
- [INMP441 Module – Robocraze](https://robocraze.com/products/inmp441-mems-high-precision-omnidirectional-microphone-module-i2s)

## 4.2 Microphone Alternative 1 – Knowles SPH0645LM4H-1

The SPH0645LM4H-1 is a digital omnidirectional MEMS microphone with an I²S interface.

### Technical Specifications

| Parameter | Specification |
|---|---|
| Manufacturer | Knowles |
| Model | SPH0645LM4H-1 |
| Microphone Type | MEMS |
| Directionality | Omnidirectional |
| Interface | I²S |
| Output | Digital |
| Signal-to-Noise Ratio | Approximately 65 dBA |
| Supply Voltage | 1.6–3.6V |
| Current Consumption | Approximately 600 µA |
| IC Package Dimensions | 3.50 × 2.65 × 0.98 mm |
| Breakout Dimensions | Depends on board |
| Indicative Indian Listing | Approximately ₹2,038 on an import marketplace |

### Advantages

- Higher published SNR than INMP441.
- Lower typical current consumption.
- Very small IC package.
- Digital I²S interface.

### Limitations

- Breakout-board availability needs confirmation.
- Import-marketplace prices may include additional shipping and duties.
- Check lifecycle and stock before selecting.

**Reference:** [Knowles SPH0645 Datasheet](https://cdn-shop.adafruit.com/product-files/3421/i2S%20Datasheet.PDF)

## 4.3 Microphone Alternative 2 – TDK/InvenSense ICS-43434

The ICS-43434 is a digital MEMS microphone with a 24-bit I²S interface.

### Technical Specifications

| Parameter | Specification |
|---|---|
| Manufacturer | TDK/InvenSense |
| Model | ICS-43434 |
| Microphone Type | MEMS |
| Directionality | Omnidirectional |
| Interface | I²S |
| Output | 24-bit digital |
| Signal-to-Noise Ratio | Approximately 65 dBA |
| Frequency Response | 60 Hz–20 kHz |
| Current Consumption | Approximately 490 µA in high-performance mode |
| IC Package Dimensions | 3.50 × 2.65 × 0.98 mm |
| Example Module Dimensions | Approximately 13 × 13 mm; verify actual board |
| Indicative Indian Price | Approximately ₹1,425 |

### Advantages

- Higher published SNR than INMP441.
- Wider published frequency response.
- Small IC package.
- Low-power operating modes.

### Limitations

- More expensive than INMP441.
- Module availability may be limited.
- Verify the exact module and its lifecycle status before procurement.

**References:**

- [ICS-43434 Datasheet](https://cdn.sparkfun.com/assets/a/9/c/9/1/DS-000069-ICS-43434-v1.2.pdf)
- [Hubtronics Product Listing](https://hubtronics.in/index.php?route=product%2Fsearch&tag=i2s)

## 4.4 Advanced Microphone Alternative – Seeed reSpeaker Flex XVF3800 Linear-4

The reSpeaker Flex XVF3800 is a multi-microphone audio system using four digital PDM MEMS microphones and an XMOS XVF3800 audio processor.

It is not a direct single-microphone replacement. It is an advanced audio-processing alternative.

### Technical and Physical Specifications

| Parameter | Specification |
|---|---|
| Manufacturer | Seeed Studio |
| Model | reSpeaker Flex XVF3800 Linear-4 |
| Microphone Count | 4 |
| Microphone Type | Digital PDM MEMS |
| Array Arrangement | Linear |
| Microphone Spacing | 33 mm |
| Array Dimensions | Approximately 110 × 12 mm |
| Core Board Dimensions | Approximately 52.3 × 70.5 mm |
| Processor | XMOS XVF3800 |
| Interface | USB or I²S depending on firmware/configuration |
| Audio Features | AEC, AGC, DoA, beamforming, VAD and noise suppression |
| Indicative Indian Price | Approximately ₹7,029 |

### Advantages

- Four-microphone capture.
- Advanced noise suppression.
- Acoustic echo cancellation.
- Beamforming.
- Direction-of-arrival processing.
- Designed for voice-interaction and robotics applications.

### Limitations

- Much larger than a single MEMS microphone.
- More expensive.
- Requires more complex integration.
- Different software and hardware architecture.

**References:**

- [Seeed Studio reSpeaker Flex](https://www.seeedstudio.com/)
- [reSpeaker Flex Technical Documentation](https://wiki.seeedstudio.com/respeaker_flex_introduction/)
- [Robu India Listing](https://robu.in/)

## 4.5 Microphone Comparison Summary

| Feature | INMP441 | SPH0645LM4H-1 | ICS-43434 | reSpeaker Flex |
|---|---|---|---|---|
| Microphones | 1 | 1 | 1 | 4 |
| Interface | I²S | I²S | I²S | USB / I²S, configuration dependent |
| SNR | 61 dBA | ~65 dBA | ~65 dBA | Advanced array processing |
| IC Dimensions | 4.72 × 3.76 × 1 mm | 3.50 × 2.65 × 0.98 mm | 3.50 × 2.65 × 0.98 mm | Four-microphone array |
| Module Dimensions | ~22 × 18 mm example | Not confirmed | ~13 × 13 mm example | Array: 110 × 12 mm; core: 52.3 × 70.5 mm |
| Indicative Price | ₹117–₹283 | ~₹2,038 | ~₹1,425 | ~₹7,029 |
| Main Advantage | Affordable digital microphone | Higher SNR and low power | Higher SNR and wider response | Advanced noise processing |

### Microphone Selection Decision

| Component | Selection Status | Reason |
|---|---|---|
| INMP441 | Primary proposed | Affordable and compact digital microphone |
| SPH0645LM4H-1 | Alternative | Higher published SNR and low power |
| ICS-43434 | Alternative | Higher published SNR and wider frequency response |
| reSpeaker Flex XVF3800 | Advanced alternative | Multi-microphone processing and noise suppression |

**Recommendation:** Retain INMP441 as the primary prototype choice. Evaluate ICS-43434 or SPH0645 if availability and cost justify the upgrade. Consider reSpeaker Flex only if advanced voice pickup becomes a major requirement.

---

# 5. Speaker Selection and Alternatives

## 5.1 Existing Speaker – DFRobot FIT0502

| Parameter | Specification |
|---|---|
| Manufacturer | DFRobot |
| Model | FIT0502 |
| Type | Passive enclosed speaker |
| Impedance | 8Ω |
| Rated Power | 2W |
| Maximum Power | 3W |
| Dimensions | 70 × 30 × 16 mm |
| Frequency Response | 450 Hz–20 kHz |
| Sensitivity | 86 dBA at 1W/500mm |
| Weight | Approximately 24g |

### Existing Speaker Advantages

- Larger enclosed design.
- Wider published frequency response.
- Higher rated power than the proposed miniature speaker.
- Better potential for fuller voice reproduction.

### Existing Speaker Limitations

- Larger physical footprint.
- Requires more space inside the robot.
- Less convenient for a compact head design.

**Reference:** [DFRobot FIT0502](https://www.dfrobot.com/product-1506.html)

## 5.2 Primary Proposed Speaker – Multicomp Pro MP000290

The MP000290 is a compact miniature speaker selected to reduce the physical size of the robot's audio output system.

### Technical Specifications

| Parameter | Specification |
|---|---|
| Manufacturer | Multicomp Pro |
| Model | MP000290 |
| Type | Miniature speaker |
| Impedance | 4Ω ±15% |
| Rated Noise Power | 1.5W |
| Maximum Short-Term Power | 2W |
| Dimensions | 30 × 11 × 3 mm |
| Frequency Response | 500 Hz–10 kHz |
| Sensitivity | 95 dB SPL ±3 dB under specified test conditions |
| Indicative Indian Price | ₹441.87 |

### Advantages

- Very compact physical dimensions.
- Thin profile.
- Suitable candidate for speech-focused output.
- Easier integration inside a small humanoid head.

### Limitations

- Lower rated power than the existing FIT0502.
- Narrower published frequency response.
- May produce less full-sounding audio.
- Requires proper mounting and an acoustic cavity.

**References:**

- [MP000290 Datasheet](https://www.farnell.com/datasheets/3176070.pdf)
- [Element14 India Product Listing](https://in.element14.com/multicomp-pro/mp000290/speaker-500hz-to-10khz-4ohm-95db/dp/3106921)

## 5.3 Additional Speaker Alternative – Compact 4Ω, 3W Speaker

A compact 4Ω, 3W speaker can also be investigated if the MP000290 does not provide sufficient loudness or fullness.

| Parameter | Available Information |
|---|---|
| Speaker Type | Compact miniature speaker |
| Impedance | 4Ω |
| Advertised Power | 3W |
| Exact Model | Not finalized |
| Manufacturer | Not confirmed |
| Dimensions | Not confirmed |
| Frequency Response | Not confirmed |
| Price | Not confirmed |

This is a candidate category rather than an approved model. An exact manufacturer and datasheet are required before purchasing.

## 5.4 Speaker Technical Comparison

| Parameter | FIT0502 | MP000290 |
|---|---:|---:|
| Impedance | 8Ω | 4Ω |
| Rated Power | 2W | 1.5W |
| Maximum Power | 3W | 2W short-term |
| Dimensions | 70 × 30 × 16 mm | 30 × 11 × 3 mm |
| Frequency Response | 450 Hz–20 kHz | 500 Hz–10 kHz |
| Sensitivity | 86 dBA | 95 dB SPL ±3 dB |
| Physical Size | Larger | Much smaller |

### Speaker Sound Quality Comparison

**Existing FIT0502**

- Wider published frequency response.
- Higher rated power.
- Better potential for fuller speech reproduction.
- Larger enclosure and mounting requirements.

**Proposed MP000290**

- Smaller and thinner.
- Covers much of the speech frequency range.
- Suitable candidate for spoken responses.
- May sound thinner, especially in lower frequencies.

**Important:** The published sensitivity measurements use different conditions. The 95 dB figure for MP000290 must not be interpreted as proof that it is louder than the FIT0502.

### Physical Size Comparison

| Measurement | FIT0502 | MP000290 |
|---|---:|---:|
| Length | 70 mm | 30 mm |
| Width | 30 mm | 11 mm |
| Thickness | 16 mm | 3 mm |
| Bounding-Box Volume | 33,600 mm³ | 990 mm³ |

The MP000290 has approximately 97% lower bounding-box volume than the existing FIT0502.

This is a geometric size comparison, not a prediction of sound performance.

### Speaker Selection Decision

The MP000290 is the primary compact prototype candidate.

The existing FIT0502 should be retained for A/B sound testing. If the MP000290 sounds too thin or quiet inside the robot enclosure, evaluate an exact compact 4Ω speaker with a higher rated power and confirmed dimensions.

---

# 6. Amplifier Selection and Alternatives

## 6.1 Existing Amplifier – PAM8406

| Parameter | Specification |
|---|---|
| Model | PAM8406 |
| Amplifier Type | Class-D |
| Input | Analogue |
| Output | Stereo |
| Advertised Output | Commonly 5W + 5W |
| Direct I²S Input | No |
| Integrated DAC | No |
| Board Dimensions | Depends on module |
| Indicative Price | ₹60–₹150 |

The PAM8406 can continue to work with an analogue audio signal. It is not a direct I²S-input amplifier.

## 6.2 Primary Proposed Amplifier – MAX98357A

The MAX98357A is a digital I²S-input Class-D mono amplifier with an integrated DAC.

### Technical Specifications

| Parameter | Specification |
|---|---|
| Manufacturer | Analog Devices |
| Model | MAX98357A |
| Amplifier Type | Class-D |
| Input | Digital I²S |
| Output | Mono |
| Supply Voltage | 2.5–5.5V |
| Maximum Output | Up to 3.2W into 4Ω at 5V under specified conditions |
| Integrated DAC | Yes |
| Supported Audio Data | 16-bit, 24-bit and 32-bit |
| Selectable Gain | Yes |
| Protection | Thermal and short-circuit protection |
| Module Dimensions | Depends on breakout |
| Example Module Weight | 4.5g |
| Indicative Indian Price | ₹131 |

### Advantages

- Direct digital I²S input.
- Integrated DAC.
- Compact Class-D architecture.
- Suitable for a single mono speaker.
- No separate DAC required.

### Limitations

- Mono output.
- Requires I²S and ALSA configuration.
- Maximum amplifier output exceeds the proposed speaker's rated power.
- Gain and playback volume must be controlled.

**References:**

- [MAX98357A Manufacturer Specifications](https://www.analog.com/en/products/max98357a.html)
- [KTRON MAX98357A Module Listing](https://capi.ktron.in/product/max98357a-audio-amplifier-module-i2s/)

## 6.3 Amplifier Alternative – MAX98360A

The MAX98360A is another digital Class-D amplifier option.

| Parameter | Specification |
|---|---|
| Manufacturer | Analog Devices |
| Model | MAX98360A |
| Amplifier Type | Class-D |
| Input | I²S / Left-Justified |
| Output | Mono |
| Supply Voltage | 2.5–5.5V |
| Maximum Output | Up to 3.2W into 4Ω at 5V under specified conditions |
| Integrated DAC | Yes |
| IC Price Reference | Approximately ₹170.06 |
| Breakout Board Price | Not confirmed |
| Breakout Dimensions | Not confirmed |

### Advantages

- Digital audio input.
- Integrated DAC.
- Similar application to MAX98357A.
- Compact IC-level implementation.

### Limitations

- Confirm the exact module interface before purchasing.
- IC-only price does not include a breakout PCB.
- Module availability and board dimensions must be checked.

**Reference:** [MAX98360A – Analog Devices](https://www.analog.com/en/products/max98360a.html)

## 6.4 Amplifier Comparison

| Feature | PAM8406 | MAX98357A | MAX98360A |
|---|---|---|---|
| Input | Analogue | I²S | I²S / Left-Justified |
| Output | Stereo | Mono | Mono |
| Integrated DAC | No | Yes | Yes |
| Direct Pi I²S Playback | No | Yes | Yes |
| Main Application | Analogue amplification | Digital amplification | Digital amplification |
| Selection Status | Existing | Primary proposed | Alternative |

### Amplifier Selection Decision

MAX98357A is the primary proposed amplifier because it supports the required I²S digital playback architecture and has an affordable breakout-module option.

MAX98360A is an alternative if a suitable module is available.

The existing PAM8406 can be retained only if the audio architecture continues to provide an analogue output to it.

---

# 7. Complete Component Alternatives Summary

| Category | Primary Choice | Alternative 1 | Alternative 2 | Advanced Option |
|---|---|---|---|---|
| Microphone | INMP441 | SPH0645LM4H-1 | ICS-43434 | reSpeaker Flex XVF3800 |
| Amplifier | MAX98357A | MAX98360A | Existing PAM8406 | - |
| Speaker | MP000290 | Compact 4Ω, 3W candidate | Existing FIT0502 | - |

### Selection Considerations

- INMP441: Affordable single-microphone prototype.
- SPH0645LM4H-1: Alternative with higher published SNR and low current consumption.
- ICS-43434: Alternative with higher published SNR and wider frequency response.
- reSpeaker Flex: Advanced multi-microphone option with beamforming and noise processing.
- MAX98357A: Primary digital amplifier.
- MAX98360A: Alternative digital amplifier.
- MP000290: Compact speaker candidate.
- Compact 4Ω, 3W speaker: Further investigation if better output is required.
- FIT0502: Existing reference speaker for sound-quality testing.

---

# 8. Component Cost Comparison – India

The following are indicative online listing prices observed during research. Prices can change based on stock, seller, shipping and taxes.

## 8.1 Primary Proposed Combination

| Component | Model | Indicative Price |
|---|---|---:|
| Microphone | INMP441 | ₹117 |
| Amplifier | MAX98357A module | ₹131 |
| Speaker | MP000290 | ₹441.87 |
| **Total** | | **₹689.87** |

Rounded estimated total: **₹690**, excluding shipping and installation materials.

### Price References

- [INMP441 – Robocraze](https://robocraze.com/products/inmp441-mems-high-precision-omnidirectional-microphone-module-i2s)
- [MAX98357A – KTRON](https://capi.ktron.in/product/max98357a-audio-amplifier-module-i2s/)
- [MP000290 – Element14 India](https://in.element14.com/multicomp-pro/mp000290/speaker-500hz-to-10khz-4ohm-95db/dp/3106921)

## 8.2 Microphone Alternative Costs

| Microphone | Indicative Price | Size Information |
|---|---:|---|
| INMP441 | ₹117–₹283 | IC: 4.72 × 3.76 × 1 mm; example breakout: 22 × 18 mm |
| SPH0645LM4H-1 | ~₹2,038 | IC: 3.50 × 2.65 × 0.98 mm; board size unconfirmed |
| ICS-43434 | ~₹1,425 | IC: 3.50 × 2.65 × 0.98 mm; example board: 13 × 13 mm |
| reSpeaker Flex XVF3800 | ~₹7,029 | Array: 110 × 12 mm; core: 52.3 × 70.5 mm |

## 8.3 Amplifier Alternative Costs

| Amplifier | Indicative Price | Size Information |
|---|---:|---|
| PAM8406 | ₹60–₹150 | Depends on existing module |
| MAX98357A | ₹131 | Module dimensions not confirmed |
| MAX98360A | ~₹170.06 | IC-only listing; breakout cost not confirmed |

## 8.4 Speaker Costs

| Speaker | Indicative Price | Dimensions |
|---|---:|---|
| DFRobot FIT0502 | Verify current supplier price | 70 × 30 × 16 mm |
| Multicomp Pro MP000290 | ₹441.87 | 30 × 11 × 3 mm |
| Generic 4Ω, 3W candidate | Not confirmed | Not confirmed |

### Cost Comparison Notes

1. An IC-only price is not equivalent to a complete breakout-board price.
2. Imported product listings may have additional shipping and import costs.
3. The existing microphone's original purchase price has not been confirmed.
4. The existing PAM8406 module price is not necessarily its original purchase price.
5. The estimated total is for the three proposed components only.

---

# 9. Physical Size and Mechanical Integration

The complete module dimensions are more important than the individual IC package dimensions when designing the robot's head.

| Component | Existing / Proposed | Physical Dimensions |
|---|---|---|
| Existing USB microphone | Existing | Not confirmed |
| INMP441 IC | Proposed | 4.72 × 3.76 × 1 mm |
| INMP441 breakout | Proposed | Approximately 22 × 18 mm example |
| SPH0645 IC | Alternative | 3.50 × 2.65 × 0.98 mm |
| ICS-43434 IC | Alternative | 3.50 × 2.65 × 0.98 mm |
| reSpeaker Flex array | Alternative | 110 × 12 mm |
| reSpeaker Flex core | Alternative | 52.3 × 70.5 mm |
| Existing PAM8406 board | Existing | Measure actual board |
| MAX98357A board | Proposed | Verify actual breakout |
| MAX98360A IC | Alternative | Verify package and breakout |
| FIT0502 speaker | Existing | 70 × 30 × 16 mm |
| MP000290 speaker | Proposed | 30 × 11 × 3 mm |

### Mechanical Design Recommendations

- Position the microphone near an unobstructed opening in the humanoid head.
- Do not block the microphone's acoustic port.
- Keep the microphone away from the speaker to reduce acoustic feedback.
- Provide a dedicated sound outlet for the speaker.
- Keep I²S wires short.
- Provide mechanical support for the speaker.
- Avoid mounting the microphone directly against vibrating servo or motor structures.
- Reserve enough room for connectors, wiring and PCB mounting.

---

# 10. Raspberry Pi 4 I²S Connection Plan

The proposed microphone and amplifier use the Raspberry Pi's PCM/I²S interface.

## GPIO Connection Table

| Raspberry Pi GPIO | Physical Pin | Function | Connection |
|---|---:|---|---|
| GPIO18 | 12 | PCM_CLK / BCLK | INMP441 SCK and MAX98357A BCLK |
| GPIO19 | 35 | PCM_FS / LRCLK | INMP441 WS and MAX98357A LRC |
| GPIO20 | 38 | PCM_DIN | INMP441 SD |
| GPIO21 | 40 | PCM_DOUT | MAX98357A DIN |
| 3.3V | 1 | Power | INMP441 VDD, subject to breakout requirements |
| 5V | 2 or 4 | Power | MAX98357A VIN, if supported by breakout |
| GND | Ground | Common ground | Both modules |

### Electrical Precautions

- Verify the exact pin labels and voltage requirements of the breakout boards.
- INMP441 data output connects to Raspberry Pi PCM_DIN.
- MAX98357A data input connects to Raspberry Pi PCM_DOUT.
- Both devices share the I²S clock lines.
- Use a common ground.
- Do not connect either MAX98357A speaker output to ground.
- Connect the speaker across the amplifier's two output terminals.
- Start with low amplifier gain and playback volume.
- Ensure the speaker is not exposed to output power beyond its rating.

### Software Configuration Requirements

The Raspberry Pi requires appropriate device-tree and ALSA configuration.

The following must be validated:

1. I²S microphone detection.
2. Audio capture.
3. Speaker playback.
4. Simultaneous microphone capture and speaker playback.
5. Supported audio formats and sample rates.
6. Feedback and echo behavior.

Sharing I²S clocks does not automatically guarantee simultaneous capture and playback. The selected driver and audio configuration must be tested.

---

# 11. Expected Benefits of the Proposed Upgrade

| Area | Expected Benefit |
|---|---|
| Microphone | Compact digital MEMS integration |
| Speaker | Significant reduction in installation space |
| Amplifier | Digital I²S playback |
| Audio Architecture | More direct digital audio path |
| Mechanical Design | Greater flexibility inside the robot head |
| Controller | Existing Raspberry Pi 4 retained |

The main improvement is physical integration and digital audio architecture. Better sound quality is not guaranteed until the proposed hardware is tested.

---

# 12. Limitations and Technical Risks

| Area | Potential Risk | Proposed Action |
|---|---|---|
| Existing USB microphone | Exact specifications unknown | Identify exact model |
| INMP441 | Product availability and lifecycle | Confirm supplier stock |
| SPH0645 | Breakout availability and cost | Verify exact module |
| ICS-43434 | Higher cost | Evaluate performance against price |
| reSpeaker Flex | Larger footprint and cost | Use only if advanced processing is needed |
| MAX98357A | Output can exceed speaker rating | Configure gain and volume |
| MAX98360A | Breakout availability | Verify exact module |
| MP000290 | Reduced low-frequency output | Conduct listening test |
| I²S | Simultaneous capture/playback configuration | Validate ALSA and drivers |

---

# 13. Prototype Testing Plan

The proposed components should be tested before final installation.

### Microphone Testing

1. Identify the existing USB microphone model.
2. Record its actual supported sample rates, channel count and audio formats.
3. Connect and test the INMP441.
4. Record voice samples at different distances.
5. Compare background noise and voice clarity.
6. Test voice capture from different directions.

### Speaker and Amplifier Testing

1. Configure the MAX98357A at low volume.
2. Test MP000290 speech output.
3. Check distortion and output clarity.
4. Compare MP000290 against FIT0502.
5. Use the same recording and listening distance.
6. Test the speaker inside the intended humanoid enclosure.

### Complete System Testing

1. Test simultaneous microphone capture and speaker playback.
2. Check acoustic feedback and echo.
3. Verify the power supply remains stable.
4. Test continuous voice-assistant operation.
5. Confirm mechanical mounting and wiring.
6. Finalize the hardware only after successful testing.

---

# 14. Final Recommendation

## Primary Proposed Combination

| Component | Model | Selection |
|---|---|---|
| Microphone | INMP441 I²S MEMS | Primary proposed |
| Amplifier | MAX98357A I²S Class-D | Primary proposed |
| Speaker | Multicomp Pro MP000290, 4Ω, 1.5W | Primary proposed |
| Controller | Raspberry Pi 4 Model B | Retain existing |

### Engineering Assessment

The INMP441, MAX98357A and MP000290 combination provides a compact digital audio architecture for prototype evaluation.

The MP000290 offers a substantial physical-size reduction compared with the existing FIT0502. However, the FIT0502 has higher rated power and a wider published frequency response.

The INMP441 is a low-cost digital microphone candidate. SPH0645LM4H-1 and ICS-43434 are alternatives with higher published SNR figures, while reSpeaker Flex XVF3800 offers advanced multi-microphone processing at a larger size and higher cost.

The existing USB microphone must also be tested before concluding that the INMP441 provides better voice quality.

### Decision Requested from Mentor

Approval to procure and test the proposed INMP441 microphone, MAX98357A amplifier and MP000290 speaker while retaining the existing Raspberry Pi 4 Model B.

The final selection will be confirmed after evaluating:

- Voice-capture quality.
- Speech-output clarity.
- Physical size and mechanical integration.
- Electrical compatibility.
- Simultaneous audio capture and playback.
- Continuous operation.

---

# 15. References and Datasheets

## Existing Hardware

1. [DFRobot FIT0502 Product Information](https://www.dfrobot.com/product-1506.html)
2. [DFRobot FIT0502 Distributor Listing](https://www.digikey.in/en/products/detail/dfrobot/FIT0502/25558517)

## Microphones

3. [INMP441 Datasheet – TDK/InvenSense](https://invensense.tdk.com/wp-content/uploads/2015/02/INMP441.pdf)
4. [INMP441 Product Listing – Robocraze](https://robocraze.com/products/inmp441-mems-high-precision-omnidirectional-microphone-module-i2s)
5. [INMP441 Product Information – TDK](https://product.tdk.com/en/search/sw_piezo/mic/mems-mic/info?part_no=INMP441)
6. [SPH0645LM4H-1 Datasheet – Knowles](https://cdn-shop.adafruit.com/product-files/3421/i2S%20Datasheet.PDF)
7. [ICS-43434 Datasheet](https://cdn.sparkfun.com/assets/a/9/c/9/1/DS-000069-ICS-43434-v1.2.pdf)
8. [ICS-43434 Retail Listing – Hubtronics](https://hubtronics.in/index.php?route=product%2Fsearch&tag=i2s)
9. [reSpeaker Flex Documentation – Seeed Studio](https://wiki.seeedstudio.com/respeaker_flex_introduction/)

## Amplifiers

10. [MAX98357A – Analog Devices](https://www.analog.com/en/products/max98357a.html)
11. [MAX98357A Module – KTRON](https://capi.ktron.in/product/max98357a-audio-amplifier-module-i2s/)
12. [MAX98360A – Analog Devices](https://www.analog.com/en/products/max98360a.html)

## Speakers

13. [MP000290 Datasheet – Farnell](https://www.farnell.com/datasheets/3176070.pdf)
14. [MP000290 Product Listing – Element14 India](https://in.element14.com/multicomp-pro/mp000290/speaker-500hz-to-10khz-4ohm-95db/dp/3106921)

---

**Document Status:** Proposed Audio Hardware Upgrade  
**Project:** Humanoid AI Assistant  
**Main Controller:** Raspberry Pi 4 Model B  
**Purpose:** Mentor Review, Component Comparison and Prototype Selection
