# Chapter 06: Working Methodology

## 6.1 Introduction

The working methodology explains the sequence of operations performed by the Humanoid Voice Assistant, from capturing the user's voice to generating and speaking an AI-based response.

The system uses a USB microphone for voice input, Python-based speech recognition for converting speech into text, Google Gemini AI for generating responses, and a Text-to-Speech engine for voice output.

The Raspberry Pi 4 acts as the main computing unit and coordinates the entire process.

## 6.2 Overall Working Principle

The Humanoid Voice Assistant works through a voice-based interaction process.

Initially, the assistant gives a greeting and continuously listens for the configured wake phrase, "Hey Alexa".

When the wake phrase is detected, the assistant asks the user to provide a question. The question is captured through the microphone and converted into text.

The recognized text is sent to the Gemini AI model. The generated response is converted into speech and played through the speaker.

After completing the response, the assistant returns to listening for the wake phrase.

## 6.3 Step-by-Step Working Process

### Step 1: System Initialization

When the program starts, the required Python libraries and software components are initialized.

The speech recognizer, microphone, and Gemini AI client are configured.

The wake phrase is defined as:

```python
WAKE_WORD = "hey alexa"
```

The assistant then gives an initial greeting:

```python
speak("Hello, I am your AI assistant. Say hey alexa to wake me up.")
```

### Step 2: Listening for the Wake Phrase

The assistant continuously listens through the USB microphone.

The `listen()` function captures audio and uses Google's speech recognition service to convert the captured audio into text.

The program checks whether the recognized text contains the configured wake phrase.

```python
if text and WAKE_WORD in text:
    speak("Yes, I am listening.")
    return
```

When the wake phrase is detected, the assistant responds:

**"Yes, I am listening."**

### Step 3: Asking for the User's Question

After detecting the wake phrase, the assistant asks the user to provide a question.

```python
speak("Please ask your question.")
user_input = listen()
```

The microphone captures the user's question, and the speech recognition module converts it into text.

### Step 4: Processing the User's Input

The program checks whether the speech recognition module successfully captured the question.

If no valid input is received, the assistant responds:

```python
speak("I did not hear any question.")
```

The program then returns to the wake phrase detection process.

The system also checks for exit commands such as:

- exit
- stop
- quit

If one of these commands is received, the assistant responds with "Goodbye" and terminates the main program loop.

### Step 5: Sending the Question to Gemini AI

If a valid question is received, the text is sent to the Gemini AI model through the Google Gen AI SDK.

```python
response = client.models.generate_content(
    model="gemini-3-flash-preview",
    contents=user_input
)
```

The Gemini model processes the question and generates a text-based response.

### Step 6: Receiving the AI Response

The generated response is extracted from the API response.

```python
ai_text = response.text
```

The response is displayed in the terminal.

```python
print("AI:", ai_text)
```

The extracted text is then passed to the Text-to-Speech module.

### Step 7: Converting Text into Speech

The `pyttsx3` library converts the generated AI response into spoken audio.

The speech rate is configured to 170.

```python
engine.setProperty('rate', 170)
engine.say(text)
engine.runAndWait()
```

This allows the user to hear the response instead of only reading the text.

### Step 8: Audio Output Through the Speaker

The generated speech is played through the configured audio output.

The hardware audio path consists of:

1. Raspberry Pi 4 audio output.
2. PAM8406 audio amplifier module.
3. DFRobot FIT0502 speaker.

The amplifier drives the connected speaker, allowing the assistant to communicate with the user through audio.

### Step 9: Returning to Wake Phrase Detection

After speaking the response, the program waits briefly.

```python
time.sleep(0.3)
```

The assistant then says:

```python
speak("Say hey alexa to ask another question.")
```

It returns to the wake phrase detection loop and waits for the next interaction.

## 6.4 Working Flowchart

The following flowchart represents the execution sequence of the existing Humanoid Voice Assistant.

```text
             START
               |
               v
      Initialize Python Program
               |
               v
      Initialize Microphone
      and Gemini AI Client
               |
               v
        Give Initial Greeting
               |
               v
        Listen to User Voice
               |
               v
      Convert Speech into Text
               |
               v
       Is Wake Phrase Found?
          /          \
        No            Yes
        |              |
        |              v
        |       Speak Confirmation
        |              |
        |              v
        |       Ask User's Question
        |              |
        |              v
        |       Capture User Query
        |              |
        |              v
        |       Convert Query to Text
        |              |
        |              v
        |       Is Input Available?
        |          /       \
        |        No         Yes
        |        |           |
        |        v           v
        |   Give Error    Check Exit
        |   Message       Command
        |        |        /      \
        |        |      Yes       No
        |        |       |         |
        |        |       v         v
        |        |     STOP    Send Query
        |        |             to Gemini
        |        |                 |
        |        |                 v
        |        |          Generate AI Response
        |        |                 |
        |        |                 v
        |        |          Convert Text to Speech
        |        |                 |
        |        |                 v
        |        |          Play Through Speaker
        |        |                 |
        |        |                 v
        |        |          Return to Listening
        |        |                 |
        +--------+-----------------+
                    |
                    v
              Listen Again
```

**Note:** This is a conceptual representation of the program. API and audio errors are also handled by the exception-handling sections of the implementation.

## 6.5 Hardware and Software Interaction

The hardware and software components work together to provide voice-based interaction.

| Component | Function |
|---|---|
| Raspberry Pi 4 | Executes the Python assistant program |
| USB Microphone | Captures the user's voice |
| SpeechRecognition | Processes captured audio |
| Google Speech Recognition | Converts speech into text |
| Gemini AI API | Generates responses to user questions |
| pyttsx3 | Converts generated text into speech |
| PAM8406 Amplifier | Drives the connected speaker |
| DFRobot FIT0502 Speaker | Produces the voice response |

## 6.6 Example of User Interaction

The following example demonstrates a typical interaction with the assistant.

| Stage | User / Assistant Interaction |
|---|---|
| Initial greeting | Assistant: Hello, I am your AI assistant. Say hey alexa to wake me up. |
| Wake phrase | User: Hey Alexa |
| Wake confirmation | Assistant: Yes, I am listening. |
| Query prompt | Assistant: Please ask your question. |
| User question | User: What is Artificial Intelligence? |
| AI processing | Gemini generates a response |
| Voice response | Assistant speaks the generated answer |
| Next interaction | Assistant: Say hey alexa to ask another question. |

## 6.7 Error Handling During Operation

The system includes basic error handling to manage failures during operation.

Some possible situations are:

1. If the microphone does not capture speech, the assistant may return no recognized input.
2. If speech recognition fails, the program returns to the listening process.
3. If the Gemini API request fails, the assistant speaks an error message.
4. If Text-to-Speech fails, the error is printed in the terminal.

The existing implementation provides basic recovery, but more advanced error handling can be introduced in future versions.

## 6.8 Current Working Capabilities

The existing prototype supports the following functions:

- Voice-based activation using the phrase "Hey Alexa".
- Capturing user questions through a USB microphone.
- Converting speech into text.
- Generating AI-based responses using Gemini.
- Converting AI-generated text into speech.
- Playing responses through the connected speaker.
- Supporting basic exit commands.
- Repeating the interaction process.

## 6.9 Current Working Limitations

The current working process has some limitations:

1. Internet connectivity is required for Google Speech Recognition and Gemini AI.
2. Wake phrase detection is based on recognized text matching.
3. The assistant processes voice input and output sequentially.
4. The current implementation does not maintain explicit conversation history.
5. Advanced voice interruption is not implemented.
6. The program does not include a dedicated offline wake-word engine.

These limitations can be addressed through future software and hardware improvements.

## 6.10 Conclusion

The Humanoid Voice Assistant follows a sequential voice interaction methodology. It captures user speech, detects the wake phrase, processes questions using Google Gemini AI, and responds through a speaker using Text-to-Speech technology.

The existing prototype demonstrates the integration of speech recognition, generative AI, and audio output on a Raspberry Pi-based humanoid platform.

This working methodology provides the foundation for future improvements such as offline voice processing, local AI integration, conversation memory, and advanced human-robot interaction.

**Chapter Status:** Working methodology, execution sequence, hardware-software interaction, flowchart, and current capabilities documented.
