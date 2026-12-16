# Humanoid AI Assistant – Microphone and Speaker Upgrade Proposal

**Platform:** Raspberry Pi 4 Model B  
**Purpose:** Improve voice capture and speaker output using compact audio components.  
**Status:** Proposed – Pending Mentor Review

## 1. Objective

The purpose of this upgrade is to improve the voice-input and audio-output quality of the existing humanoid assistant.

Only the microphone, speaker and audio amplifier arrangement are considered for replacement. The Raspberry Pi 4 Model B and all other major robot hardware will remain unchanged.

## 2. Existing vs Proposed Components

| Component | Existing component | Proposed component |
|---|---|---|
| Microphone | Existing USB microphone (manufacturer/model not confirmed) | Seeed Studio reSpeaker Flex XVF3800 Linear-4 |
| Speaker | DFRobot FIT0502, 3W, 8Ω | Multicomp Pro MP000290, 1.5W, 4Ω |
| Audio amplifier | PAM8406, 5W + 5W | Built-in amplifier on reSpeaker Flex |
| Main controller | Raspberry Pi 4 Model B | No change |

## 3. Proposed Microphone

### Seeed Studio reSpeaker Flex XVF3800 Linear-4

**Why this microphone is selected**

The reSpeaker Flex is a four-microphone array designed for voice-enabled devices and robotics. It includes an audio-processing chip that improves speech capture.

**Main features:**

- Four digital MEMS microphones.
- XMOS XVF3800 audio-processing chip.
- USB audio connectivity.
- Acoustic Echo Cancellation (AEC).
- Noise Suppression.
- Automatic Gain Control (AGC).
- Voice Activity Detection (VAD).
- Beamforming and direction-of-arrival detection.
- Linear microphone arrangement with approximately 180° directional pickup.

**What these features mean:**

- **AEC:** Helps reduce the robot speaker's sound being captured again by its microphones.
- **Noise Suppression:** Reduces unwanted background noise.
- **AGC:** Automatically adjusts microphone recording levels.
- **VAD:** Helps identify when a person is speaking.
- **Beamforming:** Helps focus microphone pickup towards the speaker's direction.

**Advantages over the existing USB microphone:**

- Four microphones instead of relying on a single microphone.
- Dedicated audio processing.
- Better features for handling background noise and speaker echo.
- USB connectivity for Raspberry Pi integration.

**Official product information:**  
https://www.seeedstudio.com/reSpeaker-Flex-XVF3800-Linear-4-p-6738.html

## 4. Proposed Speaker

### Multicomp Pro MP000290 Miniature Speaker

**Why this speaker is selected**

This is a very small speaker intended for space-constrained electronic devices. Its small dimensions make it a candidate for installation inside the humanoid robot.

**Specifications:**

| Specification | Value |
|---|---|
| Model | MP000290 |
| Dimensions | 30 × 11 × 3 mm |
| Impedance | 4Ω |
| Nominal power | 1.5W |
| Maximum power | 2W |
| Frequency range | 500Hz–10kHz |
| Sensitivity | 95dB SPL |

**Advantages over the existing speaker:**

- Smaller physical size.
- Lower space requirement inside the robot.
- Suitable for compact voice-output applications.

**Important consideration:** This speaker has a lower power rating than a typical 3W speaker. Its voice loudness and clarity must be tested inside the final robot enclosure before approval.

**Product information:**  
https://in.element14.com/

Search for model: **MP000290**

## 5. Amplifier Selection and Compatibility

### Existing amplifier: PAM8406

The existing PAM8406 is a Class-D audio amplifier rated up to 5W + 5W under specified operating conditions.

### Proposed amplifier: Built-in reSpeaker Flex amplifier

The reSpeaker Flex XVF3800 includes a Texas Instruments TPA3139D2 Class-D amplifier. The manufacturer specifies support for speakers up to 10W at 4Ω.

**Why changing the amplifier may be beneficial:**

- The microphone-processing board already includes an amplifier.
- A separate PAM8406 board may no longer be necessary.
- Fewer separate audio components and shorter speaker wiring.
- A simpler audio arrangement inside the robot.

**Final amplifier decision:**

Use the reSpeaker Flex's built-in amplifier with the proposed 4Ω speaker, subject to confirming the speaker's power compatibility and the board's required power supply.

The proposed speaker is rated at 1.5W nominal. The amplifier output must therefore be limited to a safe level. Do not apply the amplifier's full rated output to this speaker.

The existing PAM8406 should be removed from the proposed audio path only after the new board and speaker have been tested successfully.

## 6. Proposed Audio Architecture

### Microphone connection

reSpeaker Flex XVF3800 Linear-4  
→ USB connection  
→ Raspberry Pi 4 Model B  
→ Existing voice-assistant software

### Speaker connection

Raspberry Pi 4 Model B  
→ USB audio connection to reSpeaker Flex  
→ Built-in amplifier  
→ MP000290 speaker

The reSpeaker Flex supports USB audio and has a separate speaker connector. Its microphone and speaker functions must be configured correctly in Raspberry Pi OS.

## 7. Comparison and Final Selection

| Requirement | Existing setup | Proposed setup |
|---|---|---|
| Voice capture | Existing USB microphone | Four-microphone array |
| Noise handling | Depends on existing microphone and software | Dedicated noise-suppression processing |
| Echo handling | Depends on existing setup | Hardware audio echo cancellation |
| Speaker size | Existing DFRobot speaker | 30 × 11 × 3 mm miniature speaker |
| Amplifier | Separate PAM8406 | Built-in reSpeaker Flex amplifier |
| Raspberry Pi | Raspberry Pi 4 | Raspberry Pi 4 – unchanged |
| Internal wiring | Separate microphone and amplifier connections | Simplified audio arrangement |

## 8. Final Recommended Components

| No. | Component | Selected model |
|---|---|---|
| 1 | Microphone | Seeed Studio reSpeaker Flex XVF3800 Linear-4 |
| 2 | Speaker | Multicomp Pro MP000290 |
| 3 | Amplifier | Built-in reSpeaker Flex TPA3139D2 amplifier |

**Raspberry Pi 4 Model B will remain unchanged.**

## 9. Testing Before Final Installation

1. Connect the reSpeaker Flex to Raspberry Pi 4 through USB.
2. Verify that Raspberry Pi OS detects the microphone and audio output.
3. Test voice recording in a quiet environment.
4. Test voice recording with background noise.
5. Test the echo-cancellation feature while the speaker is playing.
6. Connect the proposed speaker to the board's speaker output.
7. Start with low volume and check sound clarity and distortion.
8. Verify that the speaker does not overheat or exceed its rated power.
9. Confirm that the components fit inside the humanoid robot.

## 10. Mentor Review and Approval

This component selection is submitted for mentor review before purchasing.

The final selection will be confirmed after reviewing:

- Microphone size and placement.
- Speaker size and voice-output quality.
- Amplifier compatibility.
- Power requirements.
- Raspberry Pi 4 USB audio compatibility.

**Procurement status:** Pending approval  
**Hardware integration status:** Not started
