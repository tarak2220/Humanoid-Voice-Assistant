# Chapter 07: Limitations and Disadvantages of the Existing System

## 7.1 Introduction

The existing Humanoid Voice Assistant demonstrates basic voice-based human-computer interaction using a Raspberry Pi 4, USB microphone, Gemini AI API, audio amplifier, and speaker.

Although the prototype can recognize voice commands, process questions using an AI model, and provide spoken responses, it has several limitations related to internet connectivity, speech recognition, wake phrase detection, response time, hardware functionality, and system reliability.

Identifying these limitations is important for improving the assistant and developing a more reliable and intelligent humanoid system.

## 7.2 Limitations of the Existing System

### 1. Internet Dependency

**Description:**

The existing assistant depends on internet connectivity for Google Speech Recognition and Gemini AI response generation.

**Disadvantages:**
- The assistant cannot perform its complete voice interaction process without internet access.
- Network interruptions can prevent speech recognition or AI response generation.
- Poor connectivity may increase response time.

**Proposed Solution:**

Integrate offline speech recognition and a locally running AI model to provide basic functionality without internet access.

Possible technologies:
- Vosk
- Whisper
- Ollama with a suitable local language model

### 2. Gemini API Dependency

**Description:**

The existing assistant uses Google's Gemini API to generate intelligent responses.

**Disadvantages:**
- API availability depends on Google's services.
- Usage quotas and rate limits may restrict requests.
- API usage may involve costs depending on the selected model and applicable pricing.
- Internet connectivity is required to communicate with the service.

**Proposed Solution:**

Explore local AI models using Ollama or other suitable inference frameworks.

A hybrid architecture can also be implemented, using Gemini when internet connectivity is available and a local model when it is unavailable.

### 3. Basic Wake Phrase Detection

**Description:**

The current implementation detects the wake phrase "Hey Alexa" by converting speech into text and checking whether the recognized text contains the configured phrase.

It does not use a dedicated offline wake-word detection engine.

**Disadvantages:**
- Wake phrase detection depends on online speech recognition.
- Background noise can affect recognition accuracy.
- Similar-sounding words may cause incorrect detection.
- Continuous speech recognition may involve unnecessary network requests.

**Proposed Solution:**

Integrate a dedicated wake-word detection engine such as OpenWakeWord or another suitable offline solution.

This can help detect the wake phrase locally before activating the main speech recognition process.

### 4. Speech Recognition Accuracy

**Description:**

The existing system uses Google's speech recognition service through the Python SpeechRecognition library.

**Disadvantages:**
- Background noise can affect voice recognition.
- Different accents and pronunciation may affect recognition accuracy.
- Incorrect transcription can lead to incorrect AI responses.
- Online recognition requires internet access.

**Proposed Solution:**

Improve microphone placement and audio capture quality.

Explore noise reduction techniques and offline speech recognition engines such as Vosk or Whisper.

### 5. Response Delay

**Description:**

The assistant performs several operations sequentially: recording speech, converting it into text, sending the query to Gemini, receiving the response, and converting the response into speech.

**Disadvantages:**
- The user may experience delays before hearing an answer.
- Network latency can increase response time.
- Long AI-generated responses may take longer to speak.

**Proposed Solution:**

Explore asynchronous processing, efficient audio handling, and streaming response generation where supported.

### 6. No Explicit Conversation Memory

**Description:**

The current implementation sends only the latest user query to Gemini through the `contents=user_input` parameter.

It does not explicitly maintain previous conversation history.

**Disadvantages:**
- The assistant may not understand references to earlier questions.
- Follow-up questions may lack the necessary context.
- Continuous conversations may feel less natural.

**Proposed Solution:**

Implement conversation history or session-based context management so that relevant previous interactions can be included in subsequent requests.

### 7. No Advanced Voice Interruption

**Description:**

The existing implementation waits for the Text-to-Speech operation to finish before continuing its interaction sequence.

It does not include a dedicated mechanism for detecting a new user command while the assistant is speaking.

**Disadvantages:**
- The user cannot easily interrupt a long spoken response.
- Interaction is less flexible.
- The assistant cannot provide advanced real-time conversational behaviour.

**Proposed Solution:**

Implement asynchronous audio playback, microphone monitoring, and a controlled interruption mechanism.

### 8. Limited Error Handling

**Description:**

The existing program includes basic exception handling for Text-to-Speech and Gemini API operations.

However, detailed recovery mechanisms are not implemented for every possible failure.

**Disadvantages:**
- Microphone failures may not provide useful diagnostic information.
- Network failures may interrupt the interaction.
- API errors may prevent response generation.
- Audio device problems may affect speech output.

**Proposed Solution:**

Implement structured error handling, logging, microphone validation, API error classification, and retry mechanisms with appropriate limits.

### 9. Platform-Specific Audio Configuration

**Description:**

The supplied Mac version of the program uses the `nsss` Text-to-Speech driver.

Raspberry Pi uses Linux, so its audio and TTS configuration must be adapted to the Linux environment.

**Disadvantages:**
- The same audio configuration may not work on both platforms.
- Different operating systems may use different audio drivers and devices.
- Incorrect configuration can prevent speech output.

**Proposed Solution:**

Use platform-appropriate TTS configuration and test the microphone, audio output, and speaker separately on the Raspberry Pi.

### 10. Limited Physical Interaction

**Description:**

The current prototype mainly provides voice-based interaction. It does not currently include functional moving arms, moving legs, or other motorized physical interaction features.

**Disadvantages:**
- The assistant cannot perform physical actions.
- Interaction is mainly limited to listening and speaking.
- It does not provide physical gestures or movement-based communication.

**Proposed Solution:**

Consider adding servo-based gestures, LEDs, and suitable sensors in future development stages, with appropriate mechanical design and power management.

These components are proposed improvements and are not part of the existing prototype.

### 11. No Visual Feedback

**Description:**

The current prototype does not include an LED indicator or display for showing system status.

**Disadvantages:**
- Users cannot easily identify whether the assistant is listening, processing, or speaking.
- There is no dedicated visual indication of errors or network status.

**Proposed Solution:**

Add LEDs with suitable current-limiting resistors or a small display to indicate different operating states.

These are proposed future additions, not existing components.

## 7.3 Summary of Existing Limitations and Proposed Solutions

| No. | Existing Limitation | Main Disadvantage | Proposed Solution |
|---|---|---|---|
| 1 | Internet dependency | Limited operation without network | Offline speech recognition |
| 2 | Gemini API dependency | Service and quota dependency | Local AI model |
| 3 | Basic wake phrase detection | Recognition errors and network dependence | OpenWakeWord |
| 4 | Speech recognition accuracy | Incorrect transcription | Noise reduction and improved recognition |
| 5 | Response delay | Slow interaction | Asynchronous processing |
| 6 | No explicit conversation memory | Poor follow-up context | Conversation history |
| 7 | No advanced voice interruption | Cannot interrupt speech easily | Interruptible audio processing |
| 8 | Limited error handling | Difficult failure recovery | Structured error handling |
| 9 | Platform-specific audio configuration | Compatibility issues | Linux-compatible audio setup |
| 10 | Limited physical interaction | No physical actions or gestures | Servo and sensor integration |
| 11 | No visual feedback | No visible operating status | LEDs or display |

## 7.4 Major Areas Requiring Improvement

Based on the limitations identified above, the following areas should receive priority during future development:

1. **Offline Capability:** Enable basic voice interaction without depending entirely on online services.
2. **Reliable Wake Phrase Detection:** Introduce a dedicated offline wake-word detection mechanism.
3. **Improved Conversational Ability:** Add conversation history and follow-up question support.
4. **Faster Response:** Optimize audio processing and AI response handling.
5. **Better Error Recovery:** Improve reliability during microphone, network, and API failures.
6. **Enhanced Human-Robot Interaction:** Introduce visual feedback and physical gestures in future hardware development.

## 7.5 Conclusion

The existing Humanoid Voice Assistant successfully demonstrates basic voice interaction using speech recognition, Gemini AI, and Text-to-Speech technology.

However, the system has limitations related to internet dependency, API usage, wake phrase detection, speech recognition accuracy, response delay, conversation memory, and physical interaction.

The identified limitations provide a clear direction for the next development stage.

By introducing offline speech recognition, local AI processing, improved wake-word detection, conversation memory, better error handling, and optional hardware enhancements, the existing prototype can be developed into a more reliable and advanced humanoid assistant.

**Chapter Status:** Existing system limitations, disadvantages, causes, and proposed improvement areas documented.
