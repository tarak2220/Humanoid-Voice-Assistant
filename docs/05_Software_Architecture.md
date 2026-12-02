# Chapter 05: Software Architecture

## 5.1 Introduction

The software architecture describes how the different software components of the Humanoid Voice Assistant work together to provide voice-based interaction.

The system is developed using Python. It uses a USB microphone to capture the user's voice, speech recognition to convert speech into text, Google Gemini AI to generate intelligent responses, and a Text-to-Speech (TTS) engine to convert the generated responses into audio.

The Raspberry Pi 4 acts as the main computing platform for executing the assistant program.

## 5.2 Software Technologies Used

The following software technologies and libraries are used in the existing prototype.

| Technology / Library | Purpose |
|---|---|
| Python | Main programming language |
| SpeechRecognition | Captures and processes speech input |
| PyAudio | Provides microphone audio input support when installed as the audio backend |
| Google Speech Recognition | Converts spoken audio into text |
| Google Gen AI SDK | Connects the Python application to Google's Gemini AI service |
| Gemini 3 Flash Preview | Generates AI-based responses |
| pyttsx3 | Converts text responses into speech |
| time | Provides time delays in the program |

**Note:** PyAudio is commonly used by `SpeechRecognition` for microphone access. Confirm the installed audio backend on the Raspberry Pi before finalizing the dependency list.

## 5.3 Software Architecture Overview

The software follows a sequential voice-processing architecture.

The system consists of the following major modules:

1. Voice Input Module
2. Speech Recognition Module
3. Wake Phrase Detection Module
4. User Query Processing Module
5. AI Response Generation Module
6. Text-to-Speech Module
7. Error Handling Module

### Architecture Flow

```text
          User
           |
           v
     USB Microphone
           |
           v
     Voice Input Module
           |
           v
   Speech Recognition
           |
           v
   Wake Phrase Detection
      ("Hey Alexa")
           |
           v
   Listen for User Query
           |
           v
    Convert Speech to Text
           |
           v
     Google Gemini API
           |
           v
    AI Response Generation
           |
           v
       pyttsx3 TTS
           |
           v
     PAM8406 Amplifier
           |
           v
         Speaker
           |
           v
      Voice Response
```

## 5.4 Voice Input Module

The voice input module captures the user's voice through the USB microphone.

The Python application uses the `SpeechRecognition` library to access the microphone.

The following code initializes the recognizer and microphone:

```python
import speech_recognition as sr

recognizer = sr.Recognizer()
mic = sr.Microphone()
```

The microphone captures the user's speech, and the audio is passed to the speech recognition process.

The system also adjusts for surrounding noise before recording.

```python
recognizer.adjust_for_ambient_noise(source, duration=0.5)
audio = recognizer.listen(source)
```

**Purpose:**
- Capture voice input from the user.
- Reduce the effect of background noise through ambient-noise adjustment.
- Provide recorded audio for speech recognition.

## 5.5 Speech Recognition Module

The speech recognition module converts the captured voice into text.

The existing implementation uses Google's speech recognition service through the `SpeechRecognition` library.

```python
text = recognizer.recognize_google(audio)
```

After recognition, the program converts the recognized text into lowercase.

```python
return text.lower()
```

This makes it easier to compare the recognized words with the configured wake phrase and exit commands.

**Purpose:**
- Convert spoken words into text.
- Identify the user's wake phrase and question.
- Provide text input to the AI model.

**Limitation:** The `recognize_google()` method uses an online speech recognition service and requires an internet connection.

## 5.6 Wake Phrase Detection Module

The existing assistant uses a simple phrase-based wake-word detection method.

The wake phrase is defined in the Python program:

```python
WAKE_WORD = "hey alexa"
```

The program continuously listens for speech and checks whether the recognized text contains the configured phrase.

```python
if text and WAKE_WORD in text:
    speak("Yes, I am listening.")
    return
```

When the user says "Hey Alexa", the assistant responds:

**"Yes, I am listening."**

It then waits for the user's question.

**Important:** The existing prototype uses speech recognition followed by text matching for wake phrase detection. It does not currently use a dedicated offline wake-word detection engine such as OpenWakeWord.

## 5.7 User Query Processing Module

After detecting the wake phrase, the assistant asks the user to provide a question.

```python
speak("Please ask your question.")
user_input = listen()
```

The microphone captures the question, and the speech recognition module converts it into text.

The program checks whether a valid question was received.

```python
if not user_input:
    speak("I did not hear any question.")
    continue
```

The system also supports basic exit commands.

```python
if user_input in ["exit", "stop", "quit"]:
    speak("Goodbye.")
    break
```

If the user says one of these commands, the assistant stops its main interaction loop.

## 5.8 AI Response Generation Module

The AI response generation module is responsible for understanding the user's text query and generating a response.

The existing prototype uses Google's Gemini API through the Google Gen AI Python SDK.

```python
from google import genai

client = genai.Client(api_key="")
```

The user query is sent to the Gemini model using:

```python
response = client.models.generate_content(
    model="gemini-3-flash-preview",
    contents=user_input
)
```

The generated response is extracted using:

```python
ai_text = response.text
```

The response is then displayed in the terminal and passed to the Text-to-Speech module.

**Purpose:**
- Process user questions using an AI model.
- Generate relevant text-based responses.
- Provide conversational interaction.

**Important implementation note:** The API key shown as an empty string in the example must be securely configured before deployment. A real API key must never be uploaded to a public GitHub repository.

## 5.9 Text-to-Speech Module

The Text-to-Speech module converts the AI-generated text into spoken audio.

The existing implementation uses the `pyttsx3` Python library.

```python
import pyttsx3

engine = pyttsx3.init(driverName='nsss')
engine.setProperty('rate', 170)
engine.say(text)
engine.runAndWait()
engine.stop()
```

The speech rate is configured to 170.

The generated audio is played through the configured audio output device.

**Purpose:**
- Convert AI-generated text into speech.
- Allow users to hear the assistant's response.
- Provide voice-based interaction instead of displaying only text.

**Platform note:** The `nsss` driver is used for macOS in the supplied code. Raspberry Pi runs Linux, so its TTS driver and audio output configuration must be configured appropriately. Do not assume the macOS driver is used on the Raspberry Pi.

## 5.10 Audio Output Module

The audio output module plays the generated speech through the speaker.

The existing hardware audio path consists of:

1. Raspberry Pi 4
2. PAM8406 audio amplifier module
3. DFRobot FIT0502 speaker (3W, 8Ω)

The amplifier increases the audio signal power to drive the connected speaker.

The speaker produces the assistant's spoken response.

**Note:** The actual audio output depends on the configured Raspberry Pi audio device, amplifier wiring, power supply, and speaker specifications.

## 5.11 Main Program Execution

The main program coordinates the different software modules.

The execution sequence is:

1. Initialize the speech recognizer and microphone.
2. Initialize the Gemini AI client.
3. Configure the wake phrase as "hey alexa".
4. Give an initial greeting.
5. Continuously listen for the wake phrase.
6. Respond when the wake phrase is detected.
7. Ask the user to provide a question.
8. Capture the user's question through the microphone.
9. Convert the question into text.
10. Check whether the user entered an exit command.
11. Send the question to the Gemini AI model.
12. Receive the generated AI response.
13. Convert the response into speech using pyttsx3.
14. Play the speech through the speaker.
15. Wait briefly and return to wake phrase detection.

## 5.12 Error Handling

The existing program includes basic exception handling to manage errors during speech generation and AI communication.

For Text-to-Speech errors:

```python
except Exception as e:
    print("TTS Error:", e)
```

For AI service errors:

```python
except Exception as e:
    print("AI Error:", e)
    speak("Sorry, I am having trouble connecting to the AI service.")
```

The program provides a spoken error message when the AI service cannot be accessed.

Possible errors include:

- Internet connectivity problems.
- Gemini API connection failures.
- API key configuration errors.
- Speech recognition failures.
- Microphone access problems.
- Audio output configuration problems.

**Current limitation:** The speech recognition function returns `None` when recognition fails. The current implementation does not provide detailed error messages for every speech recognition failure.

## 5.13 Internet and API Dependency

The existing assistant depends on external online services for important operations.

| Component | Internet Requirement |
|---|---|
| Microphone audio capture | No |
| Ambient noise adjustment | No |
| Google Speech Recognition | Yes |
| Gemini AI response generation | Yes |
| pyttsx3 speech generation | Generally no, when its local speech engine is installed and configured |
| Speaker audio playback | No |

The assistant requires an internet connection for speech recognition and Gemini-based response generation.

If internet connectivity is unavailable, these online features may not work.

## 5.14 Current Software Limitations

The existing software implementation has the following limitations:

1. **Internet Dependency:** Speech recognition and Gemini AI require internet connectivity.
2. **API Dependency:** Gemini response generation depends on API access, quotas, usage limits, and service availability.
3. **Basic Wake Phrase Detection:** The assistant uses text matching rather than a dedicated wake-word detection engine.
4. **No Offline AI Processing:** The current implementation does not include a locally running AI model.
5. **Limited Error Handling:** Some microphone and speech recognition errors are not handled in detail.
6. **Platform-Specific TTS Configuration:** The supplied macOS code uses the `nsss` driver, which is not the Raspberry Pi Linux audio driver.
7. **Sequential Interaction:** The assistant processes the wake phrase, question, AI response, and speech output one after another.
8. **No Conversation Memory:** The current Gemini request sends only the latest user input; previous conversation history is not maintained explicitly.
9. **No Advanced Voice Interruption:** The current program does not implement a separate mechanism for interrupting the assistant while it is speaking.

## 5.15 Possible Software Improvements

The following improvements can be considered in future development.

| Existing Limitation | Proposed Improvement |
|---|---|
| Internet-dependent wake phrase detection | Implement an offline wake-word engine such as OpenWakeWord |
| Internet-dependent speech recognition | Explore an offline speech recognition engine such as Vosk or Whisper |
| Gemini API dependency | Add a local AI model using Ollama, where hardware resources permit |
| Limited error handling | Add structured error handling and reconnection logic |
| No conversation memory | Implement conversation history and context management |
| Sequential voice interaction | Explore asynchronous audio processing |
| No voice interruption | Add speech playback interruption and microphone monitoring |
| Platform-specific TTS configuration | Configure a suitable Linux-compatible TTS engine on Raspberry Pi |

These are proposed improvements and are not features of the current prototype.

## 5.16 Software Security

The Gemini API key must be protected.

The current example initializes the client with an empty API key:

```python
client = genai.Client(api_key="")
```

For actual deployment, the API key should be stored in an environment variable instead of directly writing it in the Python source code.

The `.env` file and other files containing secrets must be excluded from GitHub using `.gitignore`.

The API key should never be committed to a public repository.

## 5.17 Conclusion

The existing Humanoid Voice Assistant uses a Python-based software architecture that combines voice input, speech recognition, phrase-based wake-word detection, Gemini AI response generation, and Text-to-Speech output.

The Raspberry Pi 4 acts as the main computing platform, while the USB microphone captures user speech and the amplifier-speaker arrangement provides audio output.

The current implementation demonstrates basic voice-based human-computer interaction. However, it depends on online speech recognition and Gemini API services and has limitations in wake phrase detection, conversation memory, error handling, and voice interruption.

These limitations provide opportunities for future improvements, including offline speech recognition, local AI integration, advanced wake-word detection, and improved conversational interaction.

**Chapter Status:** Software architecture, technologies, execution flow, current limitations, and proposed improvements documented.
