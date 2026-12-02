# Chapter 09: Proposed System Design and Improvements

## 9.1 Introduction

The existing Humanoid Voice Assistant demonstrates basic voice-based interaction using a Raspberry Pi 4, USB microphone, Gemini AI API, PAM8406 audio amplifier, and speaker.

However, the existing system has certain limitations related to internet dependency, wake phrase detection, speech recognition, response time, conversation memory, and physical interaction.

To overcome these limitations, an improved system is proposed with enhanced voice processing, flexible AI integration, better error handling, and improved human-robot interaction.

The proposed system aims to make the assistant more reliable, intelligent, flexible, and user-friendly.

## 9.2 Objectives of the Proposed System

The main objectives are:

1. Improve wake phrase detection using a dedicated wake-word engine.
2. Introduce offline speech recognition as an alternative to online recognition.
3. Support local AI response generation where hardware resources permit.
4. Maintain conversation history for contextual interactions.
5. Improve Text-to-Speech quality.
6. Reduce response delays through optimized processing.
7. Implement better error handling and recovery.
8. Add visual feedback through LEDs.
9. Explore physical gestures and interaction through suitable actuators.
10. Maintain compatibility with the existing Raspberry Pi-based hardware wherever possible.

## 9.3 Proposed System Architecture

The improved assistant is proposed to use separate modules for voice activation, speech recognition, AI processing, and speech output.

The system will support both online and local processing options.

### Proposed Architecture Flow

```text
                 USER
                   |
                   v
             USB MICROPHONE
                   |
                   v
          WAKE WORD DETECTION
          (OpenWakeWord / Porcupine)
                   |
                   v
           SPEECH RECOGNITION
             (Vosk / Whisper)
                   |
                   v
           USER QUERY PROCESSING
                   |
                   v
             AI PROCESSING
             /           \
            /             \
           v               v
      GEMINI API       LOCAL AI MODEL
                     (Ollama / llama.cpp)
            \             /
             \           /
              v         v
           RESPONSE MANAGEMENT
                   |
                   v
             TEXT-TO-SPEECH
              (Piper / pyttsx3)
                   |
                   v
           AUDIO AMPLIFIER
                   |
                   v
                SPEAKER
                   |
                   v
             USER RESPONSE
```

**Note:** This architecture represents a proposed design. The final selection of technologies will depend on testing and hardware compatibility.

## 9.4 Proposed Improvements

### 1. Dedicated Wake-Word Detection

**Existing System:**

The current assistant detects "Hey Alexa" using online speech recognition followed by text matching.

**Proposed Improvement:**

Integrate OpenWakeWord or Porcupine for dedicated local wake-word detection.

**Expected Benefits:**
- Reduced dependence on online recognition for activation.
- Improved separation between wake phrase detection and question recognition.
- Potentially lower activation delay.
- Better control over wake-word processing.

### 2. Offline Speech Recognition

**Existing System:**

Google Speech Recognition is used to convert the user's speech into text.

**Proposed Improvement:**

Evaluate Vosk or a small Whisper-based implementation for local speech recognition.

**Expected Benefits:**
- Basic speech recognition without internet connectivity.
- Reduced dependence on external speech recognition services.
- Greater control over audio processing.
- Improved privacy by processing audio locally.

### 3. Hybrid AI Response Generation

**Existing System:**

Gemini API is used for AI response generation.

**Proposed Improvement:**

Introduce a hybrid AI architecture using Gemini API and an optional local AI model.

Possible local AI technologies:
- Ollama.
- llama.cpp.

**Expected Benefits:**
- Online AI processing through Gemini.
- Local AI processing when internet connectivity is unavailable, provided a suitable model is installed.
- More flexibility in selecting AI models.
- Reduced dependence on a single external AI service.

**Important:** Local model performance on Raspberry Pi 4 must be tested. A separate computer may be required for larger models.

### 4. Conversation Memory

**Existing System:**

The current program sends only the latest user question to Gemini.

**Proposed Improvement:**

Implement conversation history management to retain relevant previous user questions and assistant responses.

**Expected Benefits:**
- Better understanding of follow-up questions.
- More natural conversations.
- Improved contextual responses.
- Ability to maintain a conversation session.

### 5. Improved Text-to-Speech

**Existing System:**

The current prototype uses pyttsx3.

**Proposed Improvement:**

Evaluate Piper as an alternative offline neural Text-to-Speech engine.

**Expected Benefits:**
- More natural-sounding voice options.
- Local speech generation.
- Greater flexibility in voice selection.

The existing pyttsx3 implementation can also be retained if it meets the required voice quality and performance.

### 6. Improved Error Handling

**Existing System:**

The existing program has basic exception handling for AI and Text-to-Speech operations.

**Proposed Improvement:**

Introduce structured error handling for:
- Microphone initialization failures.
- Speech recognition failures.
- Internet connectivity problems.
- Gemini API errors.
- Local AI model failures.
- Audio playback errors.

**Expected Benefits:**
- Better system reliability.
- Easier troubleshooting.
- More informative error messages.
- Improved recovery from temporary failures.

### 7. Voice Interruption

**Existing System:**

The current assistant follows a sequential interaction process and does not support advanced interruption while speaking.

**Proposed Improvement:**

Implement asynchronous audio playback and a controlled interruption mechanism.

**Expected Benefits:**
- Users can interrupt long responses.
- More natural voice interaction.
- Improved conversational flexibility.

### 8. LED-Based Visual Feedback

**Existing System:**

The existing prototype does not contain LEDs or status indicators.

**Proposed Improvement:**

Add LEDs with suitable current-limiting resistors to indicate system status.

Possible status indications:

| LED State | Proposed Meaning |
|---|---|
| LED off | Assistant inactive |
| LED 1 | Listening for wake phrase |
| LED 2 | Processing user query |
| LED 3 | Speaking response |
| LED 4 | Error or connection problem |

**Expected Benefits:**
- Users can identify the current operating state.
- Improved user experience.
- Easier identification of system activity.

These LEDs and resistors are proposed additions and are not part of the existing prototype.

### 9. Physical Interaction and Gestures

**Existing System:**

The current prototype mainly provides voice-based interaction and does not have functional motorized arms or legs.

**Proposed Improvement:**

Explore the integration of servo motors and suitable mechanical components to support simple gestures.

Possible future gestures:
- Hand movement during greetings.
- Head movement during interaction.
- Simple gesture-based responses.

**Expected Benefits:**
- Improved human-robot interaction.
- More engaging communication.
- Additional physical interaction capabilities.

Servo motors, mechanical linkages, and their power systems will require separate design and testing.

## 9.5 Existing System vs Proposed System

| Feature | Existing System | Proposed System |
|---|---|---|
| Main controller | Raspberry Pi 4 | Raspberry Pi 4, subject to resource testing |
| Wake phrase detection | Speech recognition + text matching | Dedicated wake-word engine |
| Speech recognition | Google Speech Recognition | Offline recognition option |
| AI response generation | Gemini API | Hybrid Gemini + optional local AI |
| Conversation memory | No explicit history management | Session-based conversation history |
| Text-to-Speech | pyttsx3 | pyttsx3 or Piper |
| Error handling | Basic | Structured error handling |
| Voice interruption | Not implemented | Controlled interruption |
| Visual feedback | No LEDs | Proposed LED indicators |
| Physical gestures | Not implemented | Optional servo-based gestures |
| Offline capability | Limited | Improved offline capabilities |

## 9.6 Proposed Hardware Enhancements

The existing hardware can be retained as the foundation for future development.

The following hardware enhancements are proposed:

| Component | Purpose | Status |
|---|---|---|
| Existing Raspberry Pi 4 | Main controller | Existing |
| Existing USB microphone | Voice input | Existing |
| Existing PAM8406 amplifier | Audio amplification | Existing |
| Existing DFRobot speaker | Voice output | Existing |
| LEDs | Visual status indication | Proposed |
| Current-limiting resistors | LED protection | Proposed |
| Servo motors | Physical gestures | Proposed |
| Additional power regulation | Support additional hardware | To be designed if required |

Any additional components must be selected after checking GPIO compatibility, current requirements, and power supply capacity.

## 9.7 Proposed Software Development Plan

The improved assistant can be developed in stages.

### Phase 1: Software Improvements

- Improve error handling.
- Implement conversation history.
- Evaluate a dedicated wake-word engine.
- Test alternative speech recognition technologies.

### Phase 2: AI Improvements

- Evaluate local AI models.
- Develop hybrid online and offline AI processing.
- Compare response quality and response time.

### Phase 3: Audio Improvements

- Evaluate Piper.
- Improve audio playback.
- Investigate voice interruption.

### Phase 4: Hardware Improvements

- Add LED status indicators.
- Design suitable power connections.
- Explore servo-based gestures.

### Phase 5: Integration and Testing

- Integrate selected software modules.
- Test microphone and speaker operation.
- Measure response time.
- Test offline and online operation.
- Evaluate system reliability.

## 9.8 Expected Outcomes

After implementing and testing the proposed improvements, the system is expected to provide:

1. More reliable wake phrase detection.
2. An offline speech recognition option.
3. Flexible online and local AI processing.
4. Improved contextual conversations.
5. Better speech output options.
6. Improved error handling.
7. More natural user interaction.
8. Visual status indication.
9. Optional physical gestures.
10. Better overall system flexibility.

These are expected outcomes, not results already achieved.

## 9.9 Conclusion

The proposed system aims to improve the existing Humanoid Voice Assistant by addressing the limitations identified in the current prototype.

The introduction of dedicated wake-word detection, offline speech recognition, hybrid AI processing, conversation history, improved speech synthesis, and structured error handling can enhance the software architecture.

Additional hardware features such as LEDs and servo-based gestures can further improve human-robot interaction.

The proposed system will be developed and evaluated in stages to ensure compatibility, reliability, and efficient operation on the available hardware.

**Chapter Status:** Proposed system architecture, software improvements, hardware enhancements, development phases, and expected outcomes documented.
