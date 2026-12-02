# Chapter 02: Problem Statement and System Requirements

## 2.1 Problem Statement

Many conventional computer-based information systems require users to interact through keyboards, touchscreens, or predefined commands.

These interaction methods may not always provide a natural and convenient user experience.

The proposed Humanoid Voice Assistant aims to provide a voice-based interaction system that allows users to ask questions naturally and receive AI-generated spoken responses.

The system integrates wake-word detection, audio input, artificial intelligence processing, and audio output using Raspberry Pi 4.

## 2.2 System Requirements

The system requirements are divided into three categories:

- Hardware requirements
- Software requirements
- Functional and non-functional requirements

## 2.3 Hardware Requirements

The following hardware components are used in the existing prototype.

| S. No. | Component | Purpose |
|---|---|---|
| 1 | Raspberry Pi 4 | Main processing unit |
| 2 | USB Microphone | Captures user voice |
| 3 | PAM8406 Amplifier | Amplifies audio output |
| 4 | DFRobot FIT0502 Speaker (3W, 8Ω) | Plays assistant responses |
| 5 | Raspberry Pi Power Adapter | Supplies power to Raspberry Pi |
| 6 | Separate regulated 5V supply | Powers the audio amplifier |
| 7 | 3D-printed PLA Body | Provides humanoid structure |
| 8 | microSD Card | Stores operating system and software |
| 9 | Connecting Wires | Electrical connections |

**Note:** LEDs, resistors, OLED displays, additional sensors, and motors are not installed in the current prototype.

## 2.4 Software Requirements

| S. No. | Software / Technology | Purpose |
|---|---|---|
| 1 | Raspberry Pi OS | Operating system |
| 2 | Python | Main programming language |
| 3 | OpenWakeWord | Wake-word detection |
| 4 | Google Gemini API | AI-based response generation |
| 5 | Audio processing libraries | Audio input and output |
| 6 | Internet Connection | Communication with the Gemini API |

**Note:** The exact speech-to-text and text-to-speech libraries should be identified from the current Python implementation before documenting their names.

## 2.5 Functional Requirements

Functional requirements describe what the assistant should do.

1. The system must start and initialize its required software components.
2. The system must continuously monitor audio for the configured wake word.
3. The system must activate voice interaction after detecting the wake word.
4. The system must capture the user's spoken query.
5. The system must process the query and obtain an AI-generated response.
6. The system must convert the response into audio.
7. The system must play the audio response through the speaker.
8. The system should handle API or network errors appropriately.

## 2.6 Non-Functional Requirements

Non-functional requirements describe the expected quality and performance of the system.

| Requirement | Description |
|---|---|
| Performance | Responses should be generated with minimal delay |
| Reliability | The assistant should handle temporary failures |
| Usability | Voice interaction should be simple |
| Accuracy | Wake-word detection and speech recognition should be reliable |
| Security | API credentials must be protected |
| Maintainability | Software should be easy to update and improve |
| Scalability | The system should support future hardware and software extensions |

## 2.7 Operating Requirements

The existing assistant requires:

- A working Raspberry Pi 4.
- A compatible power supply.
- A functioning USB microphone.
- A properly connected amplifier and speaker.
- A working internet connection for Gemini API communication.
- Valid API credentials and available API quota.
- Required Python packages and software configuration.

## 2.8 Limitations Related to Requirements

The existing prototype depends on internet connectivity and the availability of the Gemini API.

Its response speed and reliability may vary depending on network quality, API availability, audio processing, and speech generation.

Additional hardware capabilities such as visual indicators, sensors, and physical movement are outside the current implementation.

---

**Chapter Status:** Problem statement and system requirements documented.
