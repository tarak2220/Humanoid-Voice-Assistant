# Humanoid Voice Assistant

**Technical Documentation | Raspberry Pi 4 | Python | Google Gemini AI**

## 1. Project Overview

The Humanoid Voice Assistant is an AI-powered voice interaction system developed using Raspberry Pi 4. It enables users to interact with an AI assistant through voice commands and receive spoken responses.

The system captures user speech through a USB microphone, converts speech into text using Google Speech Recognition, processes questions using Google's Gemini API, and generates spoken responses through a speaker connected to a PAM8406 audio amplifier.

The current implementation uses the phrase **"Hey Alexa"** as a wake phrase through recognized-text matching.

This repository contains the technical documentation of the existing prototype, its hardware and software architecture, limitations, proposed improvements, and future development possibilities.

## 2. Existing Technologies

| Component | Technology |
|---|---|
| Main Controller | Raspberry Pi 4 Model B |
| Programming Language | Python |
| AI Model | Google Gemini API |
| Speech Recognition | Google Speech Recognition |
| Wake Phrase | "Hey Alexa" (text-based matching) |
| Audio Input | USB Microphone |
| Text-to-Speech | pyttsx3 |
| Audio Amplifier | PAM8406 |
| Speaker | DFRobot FIT0502, 3W, 8Ω |
| Audio Connection | 3.5 mm Stereo Audio Cable |
| Body Structure | 3D-Printed PLA |
| Storage | microSD Card |
| Operating System | Raspberry Pi OS |

**Note:** OpenWakeWord, offline speech recognition, local AI models, and advanced wake word detection are not part of the current implementation. They are possible future enhancements.

## 3. Existing System Features

- Voice input through a USB microphone.
- Wake phrase matching using recognized speech text.
- Speech-to-text conversion using Google Speech Recognition.
- AI-powered question answering using the Gemini API.
- Text-to-speech conversion using pyttsx3.
- Audio output through the PAM8406 amplifier and speaker.
- Continuous voice interaction through a Python program loop.

## 4. Hardware Components

The existing prototype uses the following hardware:

- Raspberry Pi 4 Model B
- USB Microphone
- PAM8406 Audio Amplifier
- DFRobot FIT0502 Speaker (3W, 8Ω)
- Raspberry Pi Power Adapter
- Separate Regulated 5V Amplifier Power Supply
- 3.5 mm Stereo Audio Cable
- microSD Card
- Connecting Wires
- 3D-Printed PLA Body

## 5. Documentation Contents

Detailed technical documentation is organized into the following chapters.

### Main Project Documentation

| No. | Chapter | Documentation |
|---|---|---|
| 01 | Project Introduction | [01_Project_Introduction.md](docs/01_Project_Introduction.md) |
| 02 | Problem Statement and Requirements | [02_Problem_Statement_Requirements.md](docs/02_Problem_Statement_Requirements.md) |
| 03 | Existing System | [03_Existing_System.md](docs/03_Existing_System.md) |
| 04 | Hardware Components | [04_Hardware_Components.md](docs/04_Hardware_Components.md) |
| 05 | Software Architecture | [05_Software_Architecture.md](docs/05_Software_Architecture.md) |
| 06 | Working Methodology | [06_Working_Methodology.md](docs/06_Working_Methodology.md) |
| 07 | Limitations, Disadvantages and Solutions | [07_Limitations_Disadvantages_and_Solutions.md](docs/07_Limitations_Disadvantages_and_Solutions.md) |
| 08 | Alternative Technologies | [08_Alternative_Technologies.md](docs/08_Alternative_Technologies.md) |
| 09 | Proposed System Design | [09_Proposed_System_Design.md](docs/09_Proposed_System_Design.md) |
| 10 | Circuit and Power Supply Design | [10_Circuit_and_Power_Supply_Design.md](docs/10_Circuit_and_Power_Supply_Design.md) |
| 11 | Testing and Evaluation | [11_Testing_and_Evaluation.md](docs/11_Testing_and_Evaluation.md) |
| 12 | Cost Estimation | [12_Cost_Estimation.md](docs/12_Cost_Estimation.md) |
| 13 | Safety and Security | [13_Safety_and_Security.md](docs/13_Safety_and_Security.md) |
| 14 | Future Scope | [14_Future_Scope.md](docs/14_Future_Scope.md) |
| 15 | Conclusion and References | [15_Conclusion_and_References.md](docs/15_Conclusion_and_References.md) |

### Supplementary Technical Documentation

| No. | Chapter | Documentation |
|---|---|---|
| 16 | Project Requirements and Specifications | [16_Project_Requirements_and_Specifications.md](docs/16_Project_Requirements_and_Specifications.md) |
| 17 | System Flowchart | [17_System_Flowchart.md](docs/17_System_Flowchart.md) |
| 18 | Installation and Setup Guide | [18_Installation_and_Setup_Guide.md](docs/18_Installation_and_Setup_Guide.md) |
| 19 | Troubleshooting Guide | [19_Troubleshooting_Guide.md](docs/19_Troubleshooting_Guide.md) |

## 6. System Working Process

The existing Humanoid Voice Assistant follows this sequence:

1. The system starts and initializes the required components.
2. The assistant provides a welcome message.
3. The USB microphone captures audio.
4. Google Speech Recognition converts the audio into text.
5. The program checks whether the recognized text contains "Hey Alexa".
6. After detecting the wake phrase, the assistant asks for a question.
7. The user's question is converted into text.
8. The question is sent to the Gemini API.
9. Gemini generates an AI response.
10. pyttsx3 converts the response into speech.
11. The PAM8406 amplifier drives the connected speaker.
12. The assistant returns to wake phrase listening.

For the detailed workflow, refer to [Chapter 17: System Flowchart](docs/17_System_Flowchart.md).

## 7. Current Implementation Status

| Feature | Status |
|---|---|
| Raspberry Pi-based system | Existing |
| USB microphone input | Existing |
| Text-based wake phrase matching | Existing |
| Google Speech Recognition | Existing |
| Gemini API integration | Existing |
| pyttsx3 voice output | Existing |
| PAM8406 amplifier and speaker | Existing |
| Offline speech recognition | Proposed |
| Local AI model integration | Proposed |
| Advanced wake word detection | Proposed |
| Voice interruption | Proposed |
| Servo-based physical movement | Proposed |
| LED indicators and additional sensors | Proposed |

## 8. Limitations of the Existing System

The current prototype has some limitations:

- Requires an internet connection for Google Speech Recognition and Gemini API communication.
- Depends on external AI service availability and API usage limits.
- Wake phrase detection relies on speech recognition and text matching.
- Does not currently implement explicit conversation-history management.
- Does not support offline AI response generation.
- Does not include motorized physical movement or sensor-based interaction.

Possible solutions and alternative technologies are discussed in the documentation.

## 9. Project Goals

- Improve voice interaction and response reliability.
- Evaluate alternative speech recognition technologies.
- Explore local AI models for offline operation.
- Improve wake phrase detection.
- Reduce dependence on external cloud services.
- Explore additional hardware capabilities.
- Develop a more effective and interactive humanoid assistant.

## 10. Future Development

Possible future enhancements include:

- Offline speech recognition.
- Local AI model integration.
- Improved wake word detection.
- Better voice interaction and interruption handling.
- Servo-based humanoid movement.
- LED indicators and display integration.
- Additional sensors.
- ROS 2 integration.

These features are proposed enhancements and are not part of the existing prototype.

## 11. Repository Structure

```text
Humanoid-Voice-Assistant/
│
├── docs/
│   ├── 01_Project_Introduction.md
│   ├── 02_Problem_Statement_Requirements.md
│   ├── 03_Existing_System.md
│   ├── 04_Hardware_Components.md
│   ├── 05_Software_Architecture.md
│   ├── 06_Working_Methodology.md
│   ├── 07_Limitations_Disadvantages_and_Solutions.md
│   ├── 08_Alternative_Technologies.md
│   ├── 09_Proposed_System_Design.md
│   ├── 10_Circuit_and_Power_Supply_Design.md
│   ├── 11_Testing_and_Evaluation.md
│   ├── 12_Cost_Estimation.md
│   ├── 13_Safety_and_Security.md
│   ├── 14_Future_Scope.md
│   ├── 15_Conclusion_and_References.md
│   ├── 16_Project_Requirements_and_Specifications.md
│   ├── 17_System_Flowchart.md
│   ├── 18_Installation_and_Setup_Guide.md
│   └── 19_Troubleshooting_Guide.md
│
└── README.md
```

## 12. Conclusion

The Humanoid Voice Assistant demonstrates voice-based interaction with an AI service using Raspberry Pi 4 and Python.

This repository provides a structured technical reference for understanding the existing prototype, its hardware and software implementation, operating procedure, limitations, troubleshooting methods, and future improvements.

The documentation clearly distinguishes between implemented features and proposed enhancements to support further development of the project.

---

**Project:** Humanoid Voice Assistant  
**Platform:** Raspberry Pi 4  
**Programming Language:** Python  
**AI Service:** Google Gemini API  
**Documentation:** 19 Chapters
