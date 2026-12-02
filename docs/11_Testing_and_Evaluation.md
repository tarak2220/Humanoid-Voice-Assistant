# Chapter 11: Testing and Evaluation

## 11.1 Introduction

Testing and evaluation are important stages in the development of the Humanoid Voice Assistant. Testing helps verify whether the hardware components, software modules, voice interaction, AI response generation, and audio output work correctly.

The existing prototype is evaluated based on its current functionality, which includes wake-word detection through speech recognition, voice input, AI-based response generation, and voice output.

## 11.2 Testing Objectives

The main objectives are:

- Verify Raspberry Pi 4 operation.
- Check USB microphone functionality.
- Test voice input and speech recognition.
- Verify wake phrase detection using "Hey Alexa".
- Test Gemini API communication.
- Check text-to-speech output.
- Verify PAM8406 amplifier and speaker operation.
- Identify limitations and possible improvements.

## 11.3 Hardware Testing

| Component | Testing procedure | Expected result |
|---|---|---|
| Raspberry Pi 4 | Power on the Raspberry Pi | System boots successfully |
| USB Microphone | Speak near the microphone | Audio is captured |
| PAM8406 Amplifier | Provide audio input and power | Audio is amplified |
| Speaker | Play assistant responses | Voice is audible |
| Power Supplies | Check power connections | Stable and appropriate power delivery |
| 3.5 mm Audio Cable | Connect Pi audio output to amplifier input | Audio signal reaches amplifier |

## 11.4 Software Testing

The software is tested to verify the operation of the Python libraries and services.

| Software module | Testing procedure | Expected result |
|---|---|---|
| Python | Run the assistant program | Program starts |
| SpeechRecognition | Speak a sentence | Recognized text is returned |
| Google Speech Recognition | Provide microphone audio | Speech is converted into text |
| Wake Phrase Detection | Say "Hey Alexa" | Assistant responds |
| Gemini API | Ask a question | AI-generated response is received |
| pyttsx3 | Convert text into speech | Spoken response is produced |

## 11.5 Functional Testing

The following functional test cases are used to evaluate the existing assistant.

| Test ID | Test case | Expected result |
|---|---|---|
| TC01 | Start the assistant | Greeting message is spoken |
| TC02 | Say "Hey Alexa" | Assistant enters listening mode |
| TC03 | Ask a simple question | Question is recognized |
| TC04 | Send a question to Gemini | AI response is generated |
| TC05 | Receive AI response | Assistant speaks the response |
| TC06 | Speak without a recognizable question | Assistant gives a fallback message |
| TC07 | Say "exit", "stop", or "quit" after wake phrase | Assistant terminates |
| TC08 | Disconnect internet | Online services may fail and an error message is handled |

## 11.6 Performance Evaluation

The following parameters can be observed during testing:

- Speech recognition accuracy.
- Wake phrase detection reliability.
- AI response time.
- Text-to-speech response time.
- Audio output clarity.
- Internet connectivity reliability.
- Overall system stability.

Actual measurements should be recorded during physical testing rather than assumed.

## 11.7 Observed Limitations During Testing

The existing prototype has some limitations:

1. Internet connectivity is required for Google Speech Recognition and Gemini API.
2. AI response generation depends on the availability of the Gemini service.
3. The current program processes interactions sequentially.
4. The current implementation does not maintain explicit conversation history.
5. Background noise may affect speech recognition.
6. The current system does not support advanced voice interruption.
7. The wake phrase is detected through recognized text matching rather than a dedicated offline wake-word engine.

## 11.8 Testing Results

Record the actual results after testing the physical prototype.

| Test | Status | Remarks |
|---|---|---|
| Raspberry Pi startup | To be recorded | |
| Microphone input | To be recorded | |
| Wake phrase detection | To be recorded | |
| Speech recognition | To be recorded | |
| Gemini API response | To be recorded | |
| Speaker output | To be recorded | |
| Complete voice interaction | To be recorded | |

## 11.9 Conclusion

Testing and evaluation help identify the working capabilities and limitations of the existing Humanoid Voice Assistant. The results provide a foundation for improving reliability, reducing internet dependency, enhancing voice interaction, and introducing additional intelligent features in future development.
