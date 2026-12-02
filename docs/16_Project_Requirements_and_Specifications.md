# Chapter 16: Project Requirements and Specifications

## 16.1 Introduction

This chapter describes the hardware, software, functional, and non-functional requirements of the Humanoid Voice Assistant project.

The system is designed to provide voice-based interaction between a user and an AI-powered assistant. It uses a Raspberry Pi as the main processing unit, a USB microphone for capturing voice input, Google Speech Recognition for speech-to-text conversion, the Gemini API for generating AI responses, and a speaker connected through a PAM8406 audio amplifier for voice output.

This chapter focuses on the requirements of the existing prototype. Proposed enhancements are identified separately.

## 16.2 Project Overview

The Humanoid Voice Assistant is a voice-controlled AI assistant developed using a Raspberry Pi and Python-based software.

The user can activate the assistant by saying the configured wake phrase, "Hey Alexa". After activation, the system accepts a voice question, converts it into text, sends the question to the Gemini API, receives an AI-generated response, and speaks the response through the connected speaker.

### Main Features

- Voice input through a USB microphone.
- Wake phrase detection through recognized-text matching.
- Speech-to-text conversion using Google Speech Recognition.
- AI response generation using the Gemini API.
- Text-to-speech output using pyttsx3.
- Audio playback through a PAM8406 amplifier and speaker.
- Repeated voice interaction through a continuous Python program loop.

## 16.3 Hardware Requirements

The following hardware components are used in the existing prototype.

| S.No. | Component | Purpose |
|---|---|---|
| 1 | Raspberry Pi 4 Model B | Main processing and control unit |
| 2 | USB Microphone | Captures user voice commands |
| 3 | PAM8406 Audio Amplifier | Amplifies audio output |
| 4 | DFRobot FIT0502 Speaker (3W, 8Ω) | Produces voice responses |
| 5 | Raspberry Pi Power Adapter | Supplies power to the Raspberry Pi |
| 6 | Separate Regulated 5V Power Supply | Supplies power to the amplifier |
| 7 | microSD Card | Stores the operating system and project files |
| 8 | 3.5 mm Stereo Audio Cable | Transfers audio from the Raspberry Pi to the amplifier |
| 9 | Connecting Wires | Provides electrical connections |
| 10 | 3D-Printed PLA Body | Provides the humanoid structure |

**Note:** The existing prototype does not include LEDs, resistors, OLED displays, additional sensors, or servo motors.

## 16.4 Software Requirements

The following software technologies and libraries are required for the existing implementation.

| S.No. | Software / Library | Purpose |
|---|---|---|
| 1 | Raspberry Pi OS | Operating system |
| 2 | Python 3 | Main programming language |
| 3 | SpeechRecognition | Captures and processes speech recognition requests |
| 4 | Google Speech Recognition | Converts voice input into text |
| 5 | google-genai | Python SDK for communicating with Gemini |
| 6 | Gemini API | Generates AI responses |
| 7 | pyttsx3 | Converts text responses into speech |
| 8 | PyAudio | Provides microphone audio input support when used by SpeechRecognition |
| 9 | Internet Connection | Required for online speech recognition and Gemini API access |

**Note:** PyAudio must be installed and configured if it is used as the microphone audio backend. The `nsss` driver shown in the macOS version of the Python code is platform-specific and should not be used as the Raspberry Pi audio driver.

## 16.5 Functional Requirements

Functional requirements describe the operations that the existing system should perform.

| Requirement ID | Functional Requirement | Description |
|---|---|---|
| FR-01 | System Startup | The assistant should start when the Python program is executed. |
| FR-02 | Welcome Message | The assistant should provide an initial voice greeting. |
| FR-03 | Voice Input | The system should capture audio through the USB microphone. |
| FR-04 | Speech Recognition | The captured speech should be converted into text. |
| FR-05 | Wake Phrase | The system should activate when the recognized text contains "Hey Alexa". |
| FR-06 | Question Input | The assistant should accept a voice-based question after activation. |
| FR-07 | AI Processing | The question should be sent to the Gemini API. |
| FR-08 | Response Generation | The system should receive an AI-generated response. |
| FR-09 | Voice Output | The response should be converted into speech. |
| FR-10 | Audio Playback | The response should be played through the connected speaker. |
| FR-11 | Continuous Interaction | The assistant should return to wake phrase listening after responding. |
| FR-12 | Exit Command | The program should stop when the recognized question is "exit", "stop", or "quit". |
| FR-13 | Error Handling | The system should provide an error message when AI service communication fails. |

## 16.6 Non-Functional Requirements

Non-functional requirements describe the expected quality and operating characteristics of the system.

### 16.6.1 Performance

- The system should process voice input and generate responses within a reasonable time.
- Audio playback should be clear enough for the user to understand.
- The Raspberry Pi should be able to run the assistant software reliably.

### 16.6.2 Reliability

- The system should continue operating during normal voice interactions.
- The program should handle common microphone and AI service errors.
- The assistant should recover from unsuccessful voice recognition attempts and continue listening.

### 16.6.3 Usability

- Users should be able to interact with the assistant using voice commands.
- The system should provide spoken feedback.
- The wake phrase should be simple and easy to remember.

### 16.6.4 Connectivity

- An active internet connection is required for Google Speech Recognition and Gemini API communication.
- The assistant should provide an appropriate error response when the online AI service cannot be reached.

### 16.6.5 Security

- Gemini API credentials should be stored securely.
- API keys should not be hardcoded in publicly shared source code.
- The system should avoid exposing private credentials in logs or documentation.

## 16.7 System Operating Requirements

The following conditions are required for normal operation:

1. The Raspberry Pi should be powered using its appropriate power adapter.
2. The USB microphone should be connected and recognized by the operating system.
3. The PAM8406 amplifier should receive power from its separate regulated 5V supply.
4. The speaker should be connected to the amplifier output correctly.
5. The Raspberry Pi audio output should be connected to the amplifier input using the 3.5 mm stereo audio cable.
6. The required Python libraries should be installed.
7. The Gemini API key should be configured securely.
8. A working internet connection should be available.

## 16.8 Existing Features and Proposed Enhancements

The following table distinguishes the features currently implemented from possible future improvements.

| Feature | Implementation Status |
|---|---|
| Voice input | Implemented |
| Text-based wake phrase matching | Implemented |
| Google Speech Recognition | Implemented in the supplied code |
| Gemini AI response generation | Implemented in the supplied code |
| pyttsx3 speech output | Implemented |
| External speaker with amplifier | Existing hardware |
| Offline speech recognition | Proposed |
| Local AI model integration | Proposed |
| Advanced wake word detection | Proposed |
| Voice interruption | Proposed |
| Servo-based physical movement | Proposed |
| LED indicators | Proposed |
| OLED display | Proposed |
| Additional sensors | Proposed |

**Important:** The supplied Python code demonstrates the software workflow. Verify the Raspberry Pi version and its installed libraries before treating every software feature as successfully tested on the physical prototype.

## 16.9 Limitations of Current Requirements

The existing implementation has the following limitations:

- Internet access is necessary for online speech recognition and Gemini responses.
- Response time depends on network connectivity and external service availability.
- The wake phrase is identified through recognized text rather than a dedicated wake word detection engine.
- The current code sends the latest question to Gemini and does not implement explicit conversation-history management.
- Offline AI processing is not currently implemented.
- Advanced physical movement and sensor-based interaction are not included in the existing prototype.

## 16.10 Conclusion

This chapter defines the hardware, software, functional, and non-functional requirements of the Humanoid Voice Assistant.

These specifications provide a reference for understanding the existing prototype, verifying its functionality, and planning future improvements. They also help ensure that proposed features are clearly distinguished from the features already implemented.
