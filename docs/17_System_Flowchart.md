# Chapter 17: System Flowchart

## 17.1 Introduction

A system flowchart represents the sequence of operations performed by the Humanoid Voice Assistant. It explains how the system captures voice input, recognizes the wake phrase, processes user questions, generates AI responses, and produces speech output.

The flowchart is based on the existing Python implementation of the project.

## 17.2 Overall System Workflow

The Humanoid Voice Assistant follows these main stages:

1. System initialization.
2. Welcome message generation.
3. Listening for the wake phrase.
4. Converting captured speech into text.
5. Checking for the wake phrase "Hey Alexa".
6. Capturing the user's question.
7. Sending the question to the Gemini API.
8. Receiving the AI-generated response.
9. Converting the response into speech.
10. Playing the response through the speaker.
11. Returning to wake phrase listening.

## 17.3 System Flowchart

The following flowchart illustrates the working process of the existing Humanoid Voice Assistant.

```mermaid
flowchart TD
    A([Start]) --> B[Initialize Python Program]
    B --> C[Initialize Microphone and Gemini Client]
    C --> D[Speak Welcome Message]
    D --> E[Listen Through USB Microphone]
    E --> F[Convert Speech into Text]
    F --> G{Speech Recognized?}

    G -- No --> E
    G -- Yes --> H{Contains Hey Alexa?}

    H -- No --> E
    H -- Yes --> I[Speak: Yes, I am Listening]
    I --> J[Ask User to Speak Question]
    J --> K[Capture User Question]
    K --> L[Convert Question into Text]
    L --> M{Question Recognized?}

    M -- No --> N[Speak: I Did Not Hear Any Question]
    N --> E

    M -- Yes --> O{Exit Command?}
    O -- Yes --> P[Speak Goodbye]
    P --> Q([Stop])

    O -- No --> R[Send Question to Gemini API]
    R --> S{AI Response Received?}

    S -- No --> T[Speak Error Message]
    T --> E

    S -- Yes --> U[Extract AI Response]
    U --> V[Convert Text into Speech Using pyttsx3]
    V --> W[Play Audio Through Amplifier and Speaker]
    W --> X[Ask User to Say Hey Alexa Again]
    X --> E
```

## 17.4 Explanation of Flowchart

### 17.4.1 System Initialization

When the Python program starts, it initializes the required software components, including the microphone recognizer and Gemini API client.

### 17.4.2 Welcome Message

The assistant produces an initial greeting using the text-to-speech engine.

### 17.4.3 Wake Phrase Listening

The system continuously listens through the USB microphone. The captured audio is sent to Google Speech Recognition for conversion into text.

The recognized text is converted into lowercase and checked for the configured wake phrase:

`hey alexa`

If the phrase is not detected, the assistant continues listening.

**Note:** The current implementation uses text matching after speech recognition. It does not use a dedicated wake word detection engine.

### 17.4.4 User Question Processing

After detecting the wake phrase, the assistant speaks a confirmation message and asks the user to provide a question.

The microphone captures the question, and the speech recognition service converts it into text.

### 17.4.5 Exit Command Verification

The system checks whether the recognized question is one of the supported exit commands:

- exit
- stop
- quit

If an exit command is detected, the assistant speaks a goodbye message and terminates the program.

### 17.4.6 AI Response Generation

If the input is not an exit command, the question is sent to the Gemini API using the configured Gemini model.

The API processes the question and returns an AI-generated response.

### 17.4.7 Text-to-Speech Conversion

The received response is passed to the pyttsx3 library, which converts the text into spoken audio.

### 17.4.8 Audio Output

The Raspberry Pi audio output sends the audio signal through the 3.5 mm stereo audio cable to the PAM8406 amplifier.

The amplifier drives the connected speaker, allowing the user to hear the response.

### 17.4.9 Continuous Interaction

After completing the response, the assistant asks the user to say the wake phrase again. The program returns to the listening stage and continues operating until an exit command is recognized after wake phrase activation.

## 17.5 System Input and Output

| Category | Description |
|---|---|
| Input | User voice captured through USB microphone |
| Speech Processing | Google Speech Recognition |
| Wake Phrase | "Hey Alexa" |
| AI Processing | Gemini API |
| Output Processing | pyttsx3 |
| Audio Amplification | PAM8406 amplifier |
| Final Output | Voice response through speaker |

## 17.6 Conclusion

The flowchart describes the complete operating sequence of the existing Humanoid Voice Assistant. It provides a clear understanding of how voice input is captured, processed, converted into an AI response, and delivered through the speaker.

This flowchart can also be used as a reference when developing future enhancements such as offline speech recognition, local AI processing, and advanced wake word detection.
