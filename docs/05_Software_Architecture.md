# Chapter 05: Software Architecture and Technologies

## 5.1 Introduction

The Humanoid Voice Assistant uses a Python-based software architecture running on Raspberry Pi 4.

The software integrates wake-word detection, audio input, AI-based response generation, and audio output to enable voice communication between the user and the assistant.

## 5.2 Software Technologies Used

| Technology | Purpose | Status |
|---|---|---|
| Raspberry Pi OS | Operating system | Existing |
| Python | Application development | Existing |
| OpenWakeWord | Wake-word detection | Existing |
| Google Gemini API | AI response generation | Existing |
| Audio input library | Microphone audio capture | Existing |
| Speech-to-Text (STT) | Converts speech into text | Verify exact library |
| Text-to-Speech (TTS) | Converts text into speech | Verify exact library |
| Audio playback library | Plays generated audio | Verify exact library |

**Note:** The exact STT, TTS, and audio playback libraries must be confirmed from the current Python source code.

## 5.3 Software Architecture

The existing assistant follows a sequence of software processing stages.

### Main Processing Modules

1. **System Initialization:** Starts the Python application and initializes required software components.
2. **Wake-Word Detection:** OpenWakeWord monitors microphone audio for the configured activation word.
3. **Audio Capture:** The USB microphone captures the user's spoken query.
4. **Speech Recognition:** The audio is processed to obtain text, using the speech-recognition implementation in the project.
5. **AI Processing:** The recognized text is sent to the Google Gemini API.
6. **Response Generation:** Gemini generates a response to the user's query.
7. **Speech Generation:** The response is converted into audio using the project's TTS implementation.
8. **Audio Playback:** The audio is played through the PAM8406 amplifier and connected speaker.

## 5.4 System Architecture Diagram

The following diagram represents the logical processing flow.

```text
              USER
                |
                v
         USB MICROPHONE
                |
                v
       WAKE-WORD DETECTION
          (OpenWakeWord)
                |
                v
          AUDIO CAPTURE
                |
                v
        SPEECH RECOGNITION
                |
                v
          TEXT QUERY
                |
                v
         GOOGLE GEMINI API
                |
                v
        AI-GENERATED RESPONSE
                |
                v
        TEXT-TO-SPEECH (TTS)
                |
                v
          AUDIO PLAYBACK
                |
                v
        PAM8406 AMPLIFIER
                |
                v
             SPEAKER
                |
                v
        SPOKEN RESPONSE
```

**Note:** This is a logical architecture. Confirm the exact audio-processing sequence and libraries from the implemented code before treating every stage as verified.

## 5.5 Role of Google Gemini API

Google Gemini API provides the artificial intelligence capability of the assistant.

Its main responsibilities include:

- Receiving the user's text query.
- Understanding the natural-language question.
- Generating a relevant response.
- Returning the generated response to the Python application.

The application then processes the returned response for spoken output.

## 5.6 Role of OpenWakeWord

OpenWakeWord is used to detect the configured activation word.

It helps the assistant identify when the user wants to begin an interaction rather than continuously processing every sound as a command.

## 5.7 Internet Communication

The current implementation uses the cloud-based Gemini API.

Therefore, an active internet connection is required for AI response generation. Network quality and API availability can affect response time and reliability.

## 5.8 Software Architecture Advantages

- Modular voice-processing workflow.
- Integration of cloud-based AI.
- Python-based development.
- Support for natural-language interaction.
- Possibility of integrating alternative AI and audio technologies.

## 5.9 Conclusion

The software architecture connects wake-word detection, voice processing, Gemini-based response generation, and audio playback.

This architecture provides the foundation for future improvements such as faster response generation, alternative AI providers, and additional hardware integration.

---

**Chapter Status:** Software architecture and technologies documented.
```
