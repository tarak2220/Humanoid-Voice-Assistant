# Humanoid AI Assistant – Complete Audio Hardware Selection and Upgrade Proposal

**Project:** Humanoid AI Assistant  
**Controller:** Raspberry Pi 4 Model B  
**Document Purpose:** Hardware selection, component comparison, size and cost analysis, alternatives and mentor review  
**Status:** Proposed components for prototype evaluation

---

## 1. Project Overview

This document presents the proposed microphone, speaker and amplifier upgrade for the Humanoid AI Assistant.

The main objective is to reduce the physical size of the audio components while maintaining clear voice capture and understandable speech output.

The upgrade focuses on:

- Selecting a compact digital MEMS microphone.
- Selecting a suitable digital audio amplifier.
- Selecting a miniature speaker for voice output.
- Comparing existing and proposed components.
- Evaluating component dimensions and estimated costs.
- Comparing alternative components.
- Identifying technical limitations and hardware compatibility.
- Retaining the existing Raspberry Pi 4 Model B without replacement.

## 2. Existing Hardware Configuration

| Component | Existing Model | Interface |
|---|---|---|
| Main Controller | Raspberry Pi 4 Model B | - |
| Microphone | Existing USB microphone (exact model unknown) | USB |
| Amplifier | PAM8406 | Analogue input |
| Speaker | DFRobot FIT0502 | Passive, 8Ω |

### Existing Speaker Specifications – FIT0502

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

**Reference:** [DFRobot FIT0502](https://www.dfrobot.com/product-1506.html)

### Existing Amplifier – PAM8406

| Parameter | Specification |
|---|---|
| Amplifier Type | Class-D |
| Input | Analogue audio |
| Output | Stereo |
| Advertised Output | Commonly marketed as 5W + 5W |
| Direct I²S Input | No |
| Board Dimensions | Depends on the module; measure the actual board |
| Estimated Module Price | Approximately ₹60–₹150, depending on board and seller |

The advertised amplifier output is not necessarily the continuous output available with the actual power supply, speaker load and distortion limits.

The exact existing USB microphone and PAM8406 board dimensions should be measured before final mechanical comparison.

---

## 3. Recommended Hardware Combination

The following combination is proposed for prototype testing.

| Component | Selected Model | Main Purpose |
|---|---|---|
| Microphone | INMP441 I²S MEMS | Voice input |
| Amplifier | MAX98357A I²S Class-D | Digital audio amplification |
| Speaker | Multicomp Pro MP000290 | Voice output |
| Controller | Existing Raspberry Pi 4 Model B | Audio processing and AI execution |

### Proposed Audio Architecture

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

---

## 4. Microphone Selection and Comparison

### 4.1 Primary Selection – INMP441

The INMP441 is a digital omnidirectional MEMS microphone with a 24-bit I²S output.

| Parameter | Specification |
|---|---|
| Model | INMP441 |
| Microphone Type | MEMS |
| Directionality | Omnidirectional |
| Interface | Digital I²S |
| Audio Resolution | 24-bit |
| Signal-to-Noise Ratio | 61 dBA typical |
| Frequency Response | 60 Hz–15 kHz |
| Sensitivity | -26 dBFS typical |
| Supply Voltage | 1.8–3.3V at the IC |
| Current Consumption | Approximately 1.4 mA typical |
| IC Package Dimensions | 4.72 × 3.76 × 1.00 mm |
| Example Breakout Dimensions | Approximately 14 × 14 mm; verify the actual board |
| Estimated Indian Price | ₹117–₹250 |

**Advantages**

- Compact MEMS microphone.
- Digital I²S audio output.
- Omnidirectional voice capture.
- Low power consumption.
- Suitable for integration inside a humanoid head.

**Limitations**

- A single microphone does not provide beamforming.
- Background noise and echo can affect voice recognition.
- Breakout-board dimensions vary by manufacturer.
- The INMP441 has a legacy/obsolete lifecycle status, so genuine stock and future availability must be checked before purchasing.

**References:**
- [INMP441 Datasheet](https://www.mouser.com/datasheet/2/400/INMP441-1112508.pdf)
- [TDK Product Information](https://product.tdk.com/en/search/sw_piezo/mic/mems-mic/info?part_no=INMP441)
- [Example Indian Retail Listing](https://www.rytronics.in/product/inmp441-mems-omnidirectional-microphone-module-high-precision-snr-low-power-i2c-interface-supports-esp32/)

### 4.2 Microphone Alternative 1 – Knowles SPH0645LM4H-B

The SPH0645LM4H-B is a digital omnidirectional MEMS microphone with an I²S output.

| Parameter | Specification |
|---|---|
| Manufacturer | Knowles |
| Model | SPH0645LM4H-B |
| Interface | I²S |
| Output Format | 24-bit word, 18-bit data precision |
| Signal-to-Noise Ratio | 65 dB(A) typical |
| Current Consumption | 600 µA typical |
| Supply Voltage | 1.62–3.6V |
| Package Dimensions | 3.50 × 2.65 × 0.98 mm |
| Breakout Dimensions | Depends on breakout board |
| Indian Breakout Price | No reliable current local module price confirmed |

**Advantages**

- Higher published SNR than INMP441.
- Lower typical current consumption.
- Very small microphone IC package.
- Digital I²S interface.

**Limitations**

- Exact breakout-board availability and price need verification.
- The IC is a surface-mount component, so a suitable breakout is needed for convenient prototyping.
- Lifecycle and stock should be checked before selection.

**References:**
- [Knowles SPH0645 Datasheet](https://cdn-shop.adafruit.com/product-files/3421/i2S%20Datasheet.PDF)
- [Robu Datasheet Copy](https://robu.in/wp-content/uploads/2021/07/i2SDatasheet.pdf)

### 4.3 Microphone Alternative 2 – TDK/InvenSense ICS-43434

The ICS-43434 is a 24-bit digital I²S MEMS microphone.

| Parameter | Specification |
|---|---|
| Manufacturer | TDK/InvenSense |
| Model | ICS-43434 |
| Interface | I²S |
| Output | 24-bit digital |
| Signal-to-Noise Ratio | 65 dBA in high-performance mode |
| Frequency Response | 60 Hz–20 kHz |
| Current Consumption | 490 µA typical in high-performance mode |
| Low-Power Current | 230 µA typical |
| IC Package Dimensions | 3.50 × 2.65 × 0.98 mm |
| Example Module Dimensions | Approximately 13 × 13 mm; depends on board |
| Indian Breakout Price | Approximately ₹719–₹1,425 in surfaced retail listings |

**Advantages**

- Higher published SNR than INMP441.
- Wider published frequency response.
- Very small IC package.
- Low-power operating modes.

**Limitations**

- Breakout boards can be considerably more expensive.
- Check module availability and chip lifecycle before purchase.
- The package dimensions are not the dimensions of the complete breakout.

**References:**
- [ICS-43434 Datasheet](https://cdn.sparkfun.com/assets/a/9/c/9/1/DS-000069-ICS-43434-v1.2.pdf)
- [Robu India Listing](https://robu.in/)
- [Hubtronics Listing](https://hubtronics.in/index.php?route=product%2Fsearch&tag=i2s)

### 4.4 Microphone Alternative 3 – Seeed reSpeaker Flex XVF3800 Linear-4

This is an advanced four-microphone array with an XMOS XVF3800 audio processor. It is a different architecture from a single MEMS microphone.

| Parameter | Specification |
|---|---|
| Manufacturer | Seeed Studio |
| Model | reSpeaker Flex XVF3800 Linear-4 |
| Microphones | 4 digital MEMS PDM microphones |
| Microphone Arrangement | Linear |
| Pickup Angle | 180° |
| Microphone Spacing | 33 mm |
| Main Board Dimensions | 52.3 × 70.5 mm |
| Microphone Array Dimensions | 110 × 12 mm |
| Interface | USB or I²S, depending on firmware/configuration |
| Processing | XMOS XVF3800 |
| Audio Features | AEC, AGC, DoA, beamforming, VAD and noise suppression |
| Indicative Indian Price | Approximately ₹5,337–₹7,029 |

**Advantages**

- Four-microphone voice capture.
- Advanced noise suppression.
- Acoustic echo cancellation.
- Beamforming and direction-of-arrival features.
- Designed for robotics and voice-interaction applications.

**Limitations**

- Larger physical installation than a single MEMS microphone.
- More expensive.
- More complex integration.
- Not a direct single-microphone replacement.
- Requires a different software and hardware integration approach.

**References:**
- [Seeed Studio Product Information](https://www.seeedstudio.com/)
- [Seeed Flex XVF3800 Datasheet](https://www.mouser.com/datasheet/3/1361/1/100099135.pdf)
- [DigiKey India Listing](https://www.digikey.in/en/products/detail/seeed-technology-co-ltd/100099135/29810642)
- [Technical Dimensions and Features](https://botland.store/microphones-and-sound-detection/29878-respeaker-flex-xvf3800-linear-4-linear-4-microphone-usb-i2s-array-for-ai-voice-recognition-seeedstudio-100099135.html)

### 4.5 Microphone Comparison Summary

| Feature | INMP441 | SPH0645LM4H-B | ICS-43434 | reSpeaker Flex XVF3800 |
|---|---:|---:|---:|---:|
| Microphone Count | 1 | 1 | 1 | 4 |
| Interface | I²S | I²S | I²S | USB / I²S depending on configuration |
| SNR | 61 dBA | 65 dBA | 65 dBA | Advanced array processing |
| IC Dimensions | 4.72 × 3.76 × 1 mm | 3.50 × 2.65 × 0.98 mm | 3.50 × 2.65 × 0.98 mm | Four-mic array |
| Board Dimensions | ~14 × 14 mm example | Not confirmed | ~13 × 13 mm example | 110 × 12 mm array + 52.3 × 70.5 mm core board |
| Approximate Cost | ₹117–₹250 | Not confirmed | ₹719–₹1,425 | ₹5,337–₹7,029 |
| Main Advantage | Low cost and compact | Higher SNR, low power | Higher SNR and wide response | Beamforming and noise processing |

**Microphone Selection Decision**

- **INMP441:** Primary low-cost prototype candidate.
- **SPH0645LM4H-B:** Alternative for higher SNR and low power, subject to availability.
- **ICS-43434:** Alternative for wider frequency response and higher SNR.
- **reSpeaker Flex XVF3800:** Advanced option if noise suppression and far-field pickup become major requirements.

The INMP441 remains the primary proposed choice, but its supply lifecycle must be resolved before committing to a long-term design.

---

## 5. Speaker Selection and Comparison

### 5.1 Existing Speaker – DFRobot FIT0502

| Parameter | Specification |
|---|---|
| Model | FIT0502 |
| Impedance | 8Ω |
| Rated Power | 2W |
| Maximum Power | 3W |
| Dimensions | 70 × 30 × 16 mm |
| Frequency Response | 450 Hz–20 kHz |
| Sensitivity | 86 dBA at 1W/500mm |
| Weight | Approximately 24g |
| Estimated Indian Price | Varies by seller; check current distributor quotation |

**Advantages**

- Larger enclosed speaker.
- Wider published frequency response.
- Higher rated power than the proposed miniature speaker.
- Potentially fuller speech reproduction.

**Limitations**

- Requires more space.
- Less convenient for compact head integration.
- Mechanical mounting may restrict internal layout.

**Reference:** [DFRobot FIT0502](https://www.dfrobot.com/product-1506.html)

### 5.2 Primary Proposed Speaker – Multicomp Pro MP000290

| Parameter | Specification |
|---|---|
| Manufacturer | Multicomp Pro |
| Model | MP000290 |
| Type | Miniature Speaker |
| Impedance | 4Ω ±15% |
| Rated Noise Power | 1.5W |
| Maximum Short-Term Power | 2W |
| Dimensions | 30 × 11 × 3 mm |
| Frequency Response | 500 Hz–10 kHz |
| Sensitivity | 95 dB SPL ±3 dB under specified test conditions |
| Indicative Indian Price | Approximately ₹442 |

**Advantages**

- Very small physical dimensions.
- Thin profile.
- Suitable candidate for spoken responses.
- Easier integration inside a compact robot head.

**Limitations**

- Lower rated power than the existing speaker.
- Narrower published frequency response.
- May sound thinner, especially at lower frequencies.
- Requires suitable mounting and an acoustic cavity.

**References:**
- [MP000290 Datasheet](https://www.farnell.com/datasheets/3176070.pdf)
- [Element14 India Product Listing](https://in.element14.com/multicomp-pro/mp000290/speaker-500hz-to-10khz-4ohm-95db/dp/3106921)

### 5.3 Speaker Alternative – Compact 4Ω, 3W Miniature Speaker

A compact 4Ω, 3W miniature speaker is another option worth investigating if the MP000290 does not provide sufficient loudness or fullness.

| Parameter | Current Information |
|---|---|
| Type | Compact miniature speaker |
| Impedance | 4Ω |
| Advertised Power | 3W |
| Dimensions | Exact model not yet confirmed |
| Indicative Listing Price | Approximately ₹335 for one generic listing |
| Status | Candidate only; not approved |

**Advantages**

- Potentially higher power rating than MP000290.
- Could provide more amplifier headroom.
- May provide a better compromise between physical size and sound output.

**Limitations**

- The listing is not sufficient to establish an exact manufacturer/model.
- Dimensions and frequency response must be confirmed.
- A 3W rating alone does not guarantee better sound quality.

**Selection requirement:** Do not order this alternative until an exact manufacturer, model number, datasheet, impedance and dimensions have been confirmed.

### 5.4 Speaker Sound Quality Comparison

| Listening Aspect | FIT0502 | MP000290 |
|---|---|---|
| Speech clarity | Potentially good | Suitable for speech |
| Lower-frequency fullness | Better potential | More limited |
| Published frequency range | Wider | Narrower |
| Rated power | 2W | 1.5W |
| Maximum power | 3W | 2W short-term |
| Physical integration | Larger | Much easier |
| Main advantage | Fuller audio potential | Compact size |

**Important Sensitivity Note:** The FIT0502 sensitivity is specified at 1W/500mm, while the MP000290 sensitivity is specified at 2.45V/0.1m at 2kHz in a 2cc box. These measurement conditions differ, so the 95dB figure must not be interpreted as proof that the MP000290 is louder than the FIT0502.

### 5.5 Physical Size Comparison

| Measurement | Existing FIT0502 | Proposed MP000290 |
|---|---:|---:|
| Length | 70 mm | 30 mm |
| Width | 30 mm | 11 mm |
| Thickness | 16 mm | 3 mm |
| Bounding-Box Volume | 33,600 mm³ | 990 mm³ |

The proposed speaker has approximately **97% lower bounding-box volume** than the existing speaker.

This is a significant reduction in geometric installation space. It does not represent a 97% reduction in the complete audio system size or a corresponding change in sound quality.

**Speaker Selection Decision:** MP000290 is the primary compact prototype candidate. Retain FIT0502 as the reference speaker until the proposed speaker passes the enclosure listening test.

---

## 6. Amplifier Selection and Comparison

### 6.1 Existing Amplifier – PAM8406

| Parameter | Specification |
|---|---|
| Model | PAM8406 |
| Amplifier Type | Class-D |
| Input | Analogue audio |
| Output | Stereo |
| Advertised Power | Commonly marketed as 5W + 5W |
| Digital I²S Input | No |
| Board Dimensions | Varies by module |
| Estimated Module Price | Approximately ₹60–₹150 |

The PAM8406 is suitable for an analogue audio signal. It cannot directly receive the Raspberry Pi's digital I²S playback stream.

### 6.2 Primary Proposed Amplifier – MAX98357A

| Parameter | Specification |
|---|---|
| Model | MAX98357A |
| Amplifier Type | Class-D |
| Input | Digital I²S |
| Output | Mono |
| Supply Voltage | 2.5–5.5V |
| Maximum Output | Up to 3.2W into 4Ω at 5V under specified conditions |
| Integrated DAC | Yes |
| Supported Audio Data | 16-bit, 24-bit and 32-bit |
| Sample Rates | 8–96 kHz |
| Example Breakout Dimensions | Varies by manufacturer |
| Indicative Indian Price | Approximately ₹131–₹250 |

**Advantages**

- Direct digital I²S audio input.
- Integrated DAC.
- Compact Class-D design.
- Suitable for a single mono speaker.
- No separate DAC required.

**Limitations**

- Mono output.
- Requires I²S and ALSA configuration.
- Output power can exceed the proposed speaker's rated power.
- Gain and playback volume must be controlled.

**References:**
- [Analog Devices MAX98357A](https://www.analog.com/en/products/max98357a.html)
- [Example Indian Module Listing](https://ktron.in/)

### 6.3 Amplifier Alternative – MAX98360A

The MAX98360A is another digital Class-D amplifier option from Analog Devices.

| Parameter | Specification |
|---|---|
| Model | MAX98360A |
| Amplifier Type | Class-D |
| Input | Digital I²S / Left-Justified |
| Output | Mono |
| Supply Voltage | 2.5–5.5V |
| Maximum Output | Up to 3.2W into 4Ω at 5V under specified conditions |
| Integrated DAC | Yes |
| Breakout Dimensions | No specific module dimensions confirmed |
| Indicative IC Listing Price | Approximately ₹170 for the IC; not a breakout-board price |

**Advantages**

- Digital audio input.
- Integrated DAC.
- Similar application to MAX98357A.
- Compact IC-level implementation.

**Limitations**

- Confirm the exact module interface before buying.
- The IC listing price does not include a breakout board.
- Module availability and board dimensions must be checked.

**Reference:** [Analog Devices MAX98360A](https://www.analog.com/en/products/max98360a.html)

### 6.4 Amplifier Comparison

| Feature | PAM8406 | MAX98357A | MAX98360A |
|---|---|---|---|
| Input | Analogue | I²S | I²S / Left-Justified |
| Output | Stereo | Mono | Mono |
| Integrated DAC | No | Yes | Yes |
| Direct Pi I²S Playback | No | Yes | Yes |
| Main Application | Analogue amplification | Digital amplification | Digital amplification |
| Selection Status | Existing | Primary proposed | Alternative |

**Amplifier Selection Decision:** MAX98357A is the primary proposed amplifier because it provides the required digital I²S input and has readily available breakout-module options. MAX98360A is an alternative that should be evaluated if a suitable module can be sourced.

---

## 7. Complete Alternatives Summary

| Category | Primary Choice | Alternative 1 | Alternative 2 | Advanced / Other Option |
|---|---|---|---|---|
| Microphone | INMP441 | SPH0645LM4H-B | ICS-43434 | reSpeaker Flex XVF3800 |
| Amplifier | MAX98357A | MAX98360A | PAM8406 (existing analogue path) | - |
| Speaker | MP000290 | Compact 4Ω, 3W candidate | Existing FIT0502 | - |

### Alternative Selection Considerations

- Select INMP441 when low cost and simple prototyping are priorities, subject to lifecycle checks.
- Consider ICS-43434 or SPH0645 when their performance and verified availability justify the extra cost.
- Consider reSpeaker Flex when far-field voice capture and noise suppression are more important than minimum size and budget.
- Consider MAX98360A if a compatible breakout module is available.
- Consider a compact 4Ω, 3W speaker if the MP000290 does not provide satisfactory speech output.
- Keep the existing FIT0502 available for direct sound-quality comparison.

---

## 8. Estimated Cost Comparison

Prices below are indicative online listing values found during research. They are not guaranteed quotations. Prices and availability may change.

### 8.1 Primary Proposed Combination

| Component | Estimated Cost |
|---|---:|
| INMP441 Microphone | ₹117–₹250 |
| MAX98357A Amplifier Module | ₹131–₹250 |
| MP000290 Speaker | Approximately ₹442 |
| **Estimated Total** | **₹690–₹942** |

The estimate excludes shipping, wires, connectors, mounting materials and any additional power-supply requirements.

### 8.2 Alternative Microphone Costs

| Microphone | Indicative Indian Price | Size Information |
|---|---:|---|
| INMP441 | ₹117–₹250 | IC: 4.72 × 3.76 × 1 mm; example board: 14 × 14 mm |
| SPH0645LM4H-B | No reliable local breakout price confirmed | IC: 3.50 × 2.65 × 0.98 mm |
| ICS-43434 | ₹719–₹1,425 for surfaced breakout listings | IC: 3.50 × 2.65 × 0.98 mm; example board: 13 × 13 mm |
| reSpeaker Flex XVF3800 Linear-4 | ₹5,337–₹7,029 | Array: 110 × 12 mm; core: 52.3 × 70.5 mm |

### 8.3 Alternative Amplifier Costs

| Amplifier | Indicative Cost | Size Information |
|---|---:|---|
| PAM8406 | ₹60–₹150 | Depends on module |
| MAX98357A | ₹131–₹250 | Depends on breakout |
| MAX98360A | Approximately ₹170 for IC only | Breakout size and price not confirmed |

### 8.4 Speaker Costs

| Speaker | Indicative Cost | Size Information |
|---|---:|---|
| DFRobot FIT0502 | Varies by retailer | 70 × 30 × 16 mm |
| Multicomp Pro MP000290 | Approximately ₹442 | 30 × 11 × 3 mm |
| Generic 4Ω, 3W candidate | Approximately ₹335 | Exact model and dimensions unconfirmed |

**Cost Note:** IC-only prices, breakout-board prices and complete module prices are different categories. They should not be compared as if they were equivalent products.

---

## 9. Physical Design and Integration Considerations

The final mechanical design should consider the complete module rather than only the IC package.

| Component | Physical Design Consideration |
|---|---|
| INMP441 | Allow room for breakout PCB, pins and microphone acoustic port |
| SPH0645 | Small IC, but requires a compatible PCB |
| ICS-43434 | Small IC and compact breakout options |
| reSpeaker Flex | Requires space for a separate microphone array and core board |
| MAX98357A | Allow room for breakout board, wiring and speaker output |
| MAX98360A | IC-level dimensions are small, but a practical module needs a PCB |
| MP000290 | Thin speaker; needs proper mounting and sound opening |
| FIT0502 | Larger enclosed unit requiring more internal space |

### Recommended Mechanical Arrangement

- Place the microphone near an unobstructed opening in the robot's head.
- Avoid placing the microphone directly beside the speaker.
- Provide a separate speaker outlet to prevent acoustic blockage.
- Keep amplifier and speaker wiring short.
- Provide suitable ventilation and mechanical support.
- Avoid mounting the microphone directly against a vibrating motor or servo structure.

---

## 10. Raspberry Pi 4 I²S Connection Plan

The proposed microphone and amplifier use the Raspberry Pi 4's PCM/I²S interface.

| Raspberry Pi GPIO | Physical Pin | Function | Connection |
|---|---:|---|---|
| GPIO18 | 12 | PCM_CLK / BCLK | INMP441 SCK and MAX98357A BCLK |
| GPIO19 | 35 | PCM_FS / LRCLK | INMP441 WS and MAX98357A LRC |
| GPIO20 | 38 | PCM_DIN | INMP441 SD |
| GPIO21 | 40 | PCM_DOUT | MAX98357A DIN |
| 3.3V | 1 | Power | INMP441 VDD, subject to breakout requirements |
| 5V | 2 or 4 | Power | MAX98357A VIN, subject to breakout requirements |
| GND | Ground | Common Ground | Both modules |

### Electrical Precautions

1. Verify the exact breakout-board pin labels and voltage requirements.
2. Connect INMP441 data output to Raspberry Pi PCM_DIN.
3. Connect MAX98357A data input to Raspberry Pi PCM_DOUT.
4. Share BCLK and LRCLK between the microphone and amplifier.
5. Use a common signal ground.
6. Do not connect either MAX98357A speaker output terminal to ground.
7. Connect the speaker across the amplifier's two speaker terminals.
8. Configure amplifier gain and volume to protect the 1.5W speaker.
9. Use a stable power supply suitable for the amplifier.

### Software Configuration

The Raspberry Pi requires appropriate device-tree and ALSA configuration for I²S operation.

Simultaneous microphone capture and speaker playback must be tested because both devices share the Raspberry Pi PCM/I²S clock interface.

The hardware should not be considered fully compatible until the following are validated:

- Microphone capture.
- Speaker playback.
- Simultaneous capture and playback.
- Audio format and sample-rate compatibility.
- Echo and feedback behavior.

---

## 11. Expected Benefits of the Proposed Upgrade

1. Smaller microphone integration footprint.
2. Significantly smaller speaker installation space.
3. Digital microphone audio input.
4. Digital I²S speaker playback.
5. Integrated DAC in the proposed amplifier.
6. Improved flexibility for internal hardware arrangement.
7. Retention of the existing Raspberry Pi 4 Model B.

## 12. Limitations and Technical Risks

| Area | Potential Risk | Proposed Action |
|---|---|---|
| INMP441 | Legacy lifecycle and supply availability | Verify genuine stock and alternative sourcing |
| SPH0645 | Breakout availability | Confirm module and supplier |
| ICS-43434 | Higher breakout cost | Compare price against performance |
| reSpeaker Flex | Larger dimensions and higher cost | Use only if advanced voice processing is required |
| MAX98357A | Output power can exceed speaker rating | Set suitable gain and volume |
| MAX98360A | Breakout availability | Confirm board-level compatibility |
| MP000290 | Reduced low-frequency output | Conduct listening test |
| I²S | Simultaneous audio capture/playback configuration | Validate ALSA and device-tree setup |

---

## 13. Prototype Testing Plan

Before final installation, the proposed components should be tested in the following order.

1. Verify all component models and electrical specifications.
2. Inspect the actual breakout-board dimensions.
3. Connect and test the INMP441 microphone independently.
4. Record voice samples and evaluate capture quality.
5. Configure MAX98357A playback at low volume.
6. Test MP000290 speech clarity and distortion.
7. Test microphone capture while the speaker is playing.
8. Check echo and feedback.
9. Install the speaker in the intended humanoid enclosure.
10. Compare the existing FIT0502 and proposed MP000290 using identical recordings, listening distance and test conditions.
11. Verify continuous operation of the complete voice assistant.
12. Finalize the mechanical layout after successful tests.

---

## 14. Final Component Recommendation

| Component | Selected Model | Status |
|---|---|---|
| Microphone | INMP441 I²S MEMS | Primary proposed |
| Amplifier | MAX98357A | Primary proposed |
| Speaker | Multicomp Pro MP000290 | Primary proposed |
| Main Controller | Raspberry Pi 4 Model B | Retain existing |

### Final Engineering Assessment

The INMP441, MAX98357A and MP000290 combination is a compact digital audio architecture suitable for prototype evaluation.

The MP000290 offers a substantial physical-size reduction compared with the FIT0502. However, the existing FIT0502 has higher rated power and a wider published frequency response. Therefore, the smaller speaker must pass an actual listening test before final approval.

The INMP441 is an affordable microphone candidate, but its lifecycle status must be considered. The ICS-43434 and SPH0645LM4H-B are possible single-microphone alternatives, while the reSpeaker Flex XVF3800 is an advanced multi-microphone solution with a larger footprint and higher cost.

### Decision Requested from Mentor

Approval to procure and test the proposed INMP441 microphone, MAX98357A amplifier and MP000290 speaker while retaining the existing Raspberry Pi 4 Model B.

The final component selection will be confirmed after testing voice capture, speech clarity, physical integration, electrical compatibility and continuous operation.

---

## 15. Component Datasheets and References

### Microphones

1. [INMP441 Datasheet – Mouser](https://www.mouser.com/datasheet/2/400/INMP441-1112508.pdf)
2. [INMP441 Manufacturer Information – TDK](https://product.tdk.com/en/search/sw_piezo/mic/mems-mic/info?part_no=INMP441)
3. [SPH0645LM4H-B Datasheet – Knowles](https://cdn-shop.adafruit.com/product-files/3421/i2S%20Datasheet.PDF)
4. [ICS-43434 Datasheet](https://cdn.sparkfun.com/assets/a/9/c/9/1/DS-000069-ICS-43434-v1.2.pdf)
5. [reSpeaker Flex XVF3800 – Seeed Studio](https://www.seeedstudio.com/)

### Amplifiers

6. [MAX98357A – Analog Devices](https://www.analog.com/en/products/max98357a.html)
7. [MAX98360A – Analog Devices](https://www.analog.com/en/products/max98360a.html)

### Speakers

8. [DFRobot FIT0502](https://www.dfrobot.com/product-1506.html)
9. [MP000290 Datasheet – Farnell](https://www.farnell.com/datasheets/3176070.pdf)
10. [MP000290 Product Listing – Element14 India](https://in.element14.com/multicomp-pro/mp000290/speaker-500hz-to-10khz-4ohm-95db/dp/3106921)

---

**Document Status:** Proposed Hardware Upgrade  
**Project:** Humanoid AI Assistant  
**Controller:** Raspberry Pi 4 Model B  
**Purpose:** Mentor Review, Component Comparison and Prototype Selection
