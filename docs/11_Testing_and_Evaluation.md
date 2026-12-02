# Chapter 11: Testing and Evaluation

## 11.1 Introduction

Testing and evaluation are important stages in the development of the Humanoid Voice Assistant. Testing helps verify whether the hardware components, software modules, voice interaction, AI response generation, and audio output work correctly.

The existing prototype is evaluated based on its current functionality, which includes voice input, wake phrase detection, speech recognition, AI-based response generation, and voice output.

The main purpose of this chapter is to evaluate the performance of the existing prototype, identify technical limitations, and understand the improvements required for future development.

## 11.2 Testing Objectives

The main objectives of testing are:

- Verify the operation of the Raspberry Pi 4.
- Check USB microphone functionality.
- Test voice input and speech recognition.
- Verify wake phrase detection using "Hey Alexa".
- Test communication with the Gemini API.
- Check text-to-speech output.
- Verify PAM8406 amplifier and speaker operation.
- Evaluate the complete voice interaction process.
- Identify hardware and software limitations.
- Determine possible improvements for future development.

## 11.3 Hardware Testing

Hardware testing is performed to verify the functionality and connections of the physical components used in the existing Humanoid Voice Assistant.

| Component | Testing Procedure | Expected Result |
|---|---|---|
| Raspberry Pi 4 | Connect the power adapter and switch on the Raspberry Pi. | Raspberry Pi boots successfully. |
| USB Microphone | Connect the USB microphone and speak near it. | Microphone captures voice input. |
| PAM8406 Amplifier | Connect the amplifier to its separate regulated 5V supply and provide audio input. | Amplifier processes and amplifies the audio signal. |
| DFRobot Speaker | Play an audio response through the amplifier. | Speaker produces audible sound. |
| Raspberry Pi Power Supply | Connect the dedicated 5V power adapter. | Raspberry Pi receives appropriate power. |
| Amplifier Power Supply | Connect the separate regulated 5V supply. | Amplifier receives appropriate power. |
| 3.5 mm Stereo Audio Cable | Connect the Raspberry Pi audio output to the PAM8406 audio input. | Audio signal is transmitted to the amplifier. |
| Connecting Wires | Inspect the power and audio connections. | Connections are secure and correctly wired. |

## 11.4 Software Testing

Software testing is performed to verify the operation of the Python program, required libraries, and online services.

| Software Module | Testing Procedure | Expected Result |
|---|---|---|
| Python | Execute the assistant program. | Program starts without critical errors. |
| SpeechRecognition | Speak a sentence through the microphone. | Recognized text is returned. |
| Google Speech Recognition | Provide recorded microphone audio for recognition. | Spoken audio is converted into text when the service is available. |
| Wake Phrase Detection | Say "Hey Alexa". | Assistant recognizes the phrase and responds. |
| Google Gen AI SDK | Initialize the Gemini client with a valid API key. | Client connects successfully when configuration and network access are valid. |
| Gemini API | Send a question to the Gemini model. | AI-generated response is received. |
| pyttsx3 | Pass text to the text-to-speech engine. | Text is converted into spoken audio. |
| Error Handling | Test unavailable internet or an API error. | Program handles the error and provides an appropriate message. |

## 11.5 Functional Testing

Functional testing checks whether the Humanoid Voice Assistant performs its intended operations correctly.

The following test cases are designed for the existing prototype.

| Test ID | Test Case | Testing Procedure | Expected Result |
|---|---|---|---|
| TC01 | System Startup | Start the Python assistant program. | Assistant speaks its initial greeting. |
| TC02 | Wake Phrase Detection | Say "Hey Alexa" near the microphone. | Assistant responds with "Yes, I am listening." |
| TC03 | Voice Input | Speak a question after the assistant asks for input. | Assistant captures the user's voice. |
| TC04 | Speech Recognition | Speak a clear sentence. | Speech is converted into text. |
| TC05 | Gemini API Communication | Ask a question that is sent to Gemini. | Gemini generates an AI response. |
| TC06 | Voice Output | Receive an AI-generated response. | Assistant speaks the response through the speaker. |
| TC07 | No Voice Input | Remain silent when asked to provide a question. | Assistant gives a message indicating that no question was heard, if the recognition function returns no result. |
| TC08 | Exit Command | Say "exit", "stop", or "quit" after the wake phrase. | Assistant speaks a goodbye message and terminates. |
| TC09 | Internet Disconnection | Disconnect the internet and attempt an online operation. | Online service requests may fail and the program handles the error. |
| TC10 | Complete Voice Interaction | Perform the complete wake phrase, question, AI response, and speech output sequence. | Assistant completes the voice interaction successfully when all required services are available. |

## 11.6 Performance Evaluation

Performance evaluation helps understand the overall quality and reliability of the existing prototype.

The following parameters are considered:

### 11.6.1 Speech Recognition Accuracy

Evaluates how accurately the system converts spoken words into text.

Factors affecting performance:

- Background noise.
- Microphone quality.
- Speaking speed.
- Pronunciation and clarity.
- Internet connectivity and recognition service availability.

### 11.6.2 Wake Phrase Detection Reliability

Evaluates whether the assistant recognizes the phrase "Hey Alexa".

The existing implementation uses Google Speech Recognition followed by a text-matching condition to identify the wake phrase.

### 11.6.3 AI Response Time

Measures the time required for Gemini to process a user question and return an answer.

Response time may depend on:

- Internet speed.
- API availability.
- Selected Gemini model.
- Question complexity.
- Service response time.

### 11.6.4 Text-to-Speech Performance

Evaluates how effectively pyttsx3 converts the AI-generated text into spoken output.

The evaluation considers:

- Voice clarity.
- Speech speed.
- Pronunciation.
- Audio playback stability.

### 11.6.5 Audio Output Quality

Evaluates the audio output produced by the PAM8406 amplifier and DFRobot speaker.

The evaluation considers:

- Sound clarity.
- Audible volume.
- Distortion.
- Loose audio connections.
- Appropriate amplifier and speaker operating conditions.

### 11.6.6 System Stability

Evaluates whether the assistant continues operating correctly during repeated voice interactions.

The following issues should be observed:

- Unexpected program termination.
- Microphone recognition failures.
- API communication errors.
- Audio playback problems.
- Power supply instability.

## 11.7 Observed Limitations During Testing

The existing Humanoid Voice Assistant has several limitations that can affect its overall performance.

### 1. Internet Dependency

The current implementation uses Google Speech Recognition and Gemini API, which require internet connectivity.

**Impact:** Voice recognition and AI response generation may not work when the internet is unavailable.

### 2. Gemini API Dependency

AI response generation depends on the availability of the Gemini service and valid API configuration.

**Impact:** API errors, service interruptions, or usage restrictions can affect assistant functionality.

### 3. Sequential Processing

The current program performs listening, speech recognition, AI processing, and speech output sequentially.

**Impact:** The assistant cannot perform all these operations simultaneously and may have delays between interactions.

### 4. No Explicit Conversation Memory

The current implementation sends only the latest user question to Gemini.

**Impact:** The assistant does not maintain explicit conversation history across questions.

### 5. Background Noise

Environmental noise may affect microphone input and speech recognition.

**Impact:** The assistant may misunderstand or fail to recognize spoken questions.

### 6. Limited Voice Interruption

The current implementation does not provide advanced voice interruption while the assistant is speaking.

**Impact:** Users cannot reliably interrupt an ongoing spoken response.

### 7. Basic Wake Phrase Detection

The current implementation detects "Hey Alexa" by matching recognized speech text instead of using a dedicated offline wake-word detection engine.

**Impact:** Wake phrase detection depends on speech recognition results and internet availability.

## 11.8 Testing Results

The following table is used to record the actual testing results of the physical prototype.

Update the status and remarks after performing each test.

| Test | Status | Remarks |
|---|---|---|
| Raspberry Pi startup | To be recorded | Record whether Raspberry Pi boots successfully. |
| Microphone input | To be recorded | Record whether the USB microphone captures voice clearly. |
| Wake phrase detection | To be recorded | Record whether the assistant recognizes "Hey Alexa". |
| Speech recognition | To be recorded | Record whether spoken words are converted into text correctly. |
| Gemini API response | To be recorded | Record whether Gemini generates a response successfully. |
| Speaker output | To be recorded | Record whether the speaker produces clear audio. |
| Complete voice interaction | To be recorded | Record whether the complete voice interaction works successfully. |

### 11.8.1 Test Status Guidelines

Use the following status values when recording results:

- **Pass:** The test was completed successfully.
- **Fail:** The test was performed but did not produce the expected result.
- **Partial:** The test worked with some limitations.
- **Not Tested:** The test has not yet been performed.

### 11.8.2 Performance Measurement Record

The following measurements can be recorded during practical testing.

| Parameter | Measurement |
|---|---|
| Speech recognition accuracy | To be measured |
| Wake phrase detection success rate | To be measured |
| Average Gemini response time | To be measured |
| Average text-to-speech response time | To be measured |
| Audio output quality | To be evaluated |
| Continuous operating stability | To be evaluated |

Actual measurements should be collected during physical testing. No performance values should be assumed without testing.

## 11.9 Improvements Identified Through Testing

Based on the identified limitations, the following improvements can be considered for future development:

1. Integrate an offline speech recognition system to reduce internet dependency.
2. Implement a dedicated wake-word detection engine such as OpenWakeWord or Porcupine.
3. Integrate a local language model using Ollama or llama.cpp, subject to Raspberry Pi hardware limitations.
4. Implement conversation history to support contextual interactions.
5. Introduce asynchronous processing for improved interaction responsiveness.
6. Add voice activity detection and interruption support.
7. Improve microphone noise handling and audio processing.
8. Implement better API error handling and secure API key management.

These are proposed improvements and are not features of the current prototype.

## 11.10 Conclusion

Testing and evaluation help verify the working capabilities of the existing Humanoid Voice Assistant and identify areas that require improvement.

The prototype combines Raspberry Pi 4, USB microphone input, Google Speech Recognition, Gemini API-based response generation, pyttsx3 text-to-speech, and a PAM8406 amplifier with a speaker.

The testing process provides a foundation for improving system reliability, reducing internet dependency, enhancing voice interaction, and introducing additional intelligent features in future development.
