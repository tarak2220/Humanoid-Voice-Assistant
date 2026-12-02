# Chapter 19: Troubleshooting Guide

## 19.1 Introduction

Troubleshooting is an important part of developing and maintaining the Humanoid Voice Assistant. During hardware setup, software installation, and system operation, different problems may occur.

This chapter identifies common issues that may affect the existing prototype and provides possible causes and troubleshooting procedures.

The guide focuses on the Raspberry Pi 4, USB microphone, PAM8406 amplifier, DFRobot speaker, Python libraries, Google Speech Recognition, and Gemini API.

## 19.2 Hardware Troubleshooting

### 19.2.1 Raspberry Pi Does Not Start

**Problem:** The Raspberry Pi does not boot or start properly.

**Possible Causes:**
- Insufficient power supply.
- Incorrectly prepared microSD card.
- Corrupted operating system.
- Loose power connection.

**Solutions:**
1. Verify that the Raspberry Pi power adapter is connected properly.
2. Check the microSD card installation.
3. Reinstall Raspberry Pi OS if the operating system is corrupted.
4. Check the power indicator LEDs on the Raspberry Pi.
5. Use an appropriate power adapter for the Raspberry Pi model.

### 19.2.2 USB Microphone Not Detected

**Problem:** The assistant cannot capture voice input.

**Possible Causes:**
- USB microphone is not connected properly.
- Microphone is not detected by Raspberry Pi OS.
- Incorrect recording device selected.
- Audio permissions or configuration problems.

**Solutions:**
1. Reconnect the USB microphone.
2. Check whether the microphone is detected:

```bash
arecord -l
```

3. Check the available audio devices:

```bash
arecord -L
```

4. Verify the selected recording device.
5. Test microphone recording separately before running the complete assistant.

### 19.2.3 No Sound from the Speaker

**Problem:** The assistant generates a response but no sound is heard.

**Possible Causes:**
- Incorrect audio connection.
- Amplifier power supply is disconnected.
- Incorrect Raspberry Pi audio output configuration.
- Loose speaker connection.
- Incorrect amplifier input connection.

**Solutions:**
1. Verify that the Raspberry Pi audio output is connected to the PAM8406 audio input using the 3.5 mm stereo audio cable.
2. Check the separate regulated 5V amplifier power supply.
3. Verify the speaker connections at the amplifier output.
4. Check the Raspberry Pi audio output configuration.
5. Test audio playback independently using:

```bash
aplay test.wav
```

6. Check the amplifier and speaker using an appropriate known-good audio source.

**Safety Note:** Never connect either PAM8406 speaker output terminal to Raspberry Pi ground. Check the amplifier board pin labels before making connections.

### 19.2.4 Amplifier Does Not Work

**Problem:** The PAM8406 amplifier does not produce the expected audio output.

**Possible Causes:**
- Missing or incorrect amplifier power supply.
- Incorrect audio input connection.
- Loose connecting wires.
- Damaged amplifier board.
- Incorrect speaker connection.

**Solutions:**
1. Verify the regulated 5V supply and its polarity.
2. Check the amplifier audio input connection.
3. Inspect the connecting wires.
4. Verify that the speaker is connected to the correct output terminals.
5. Test the amplifier with a known-good compatible audio source.

### 19.2.5 Audio Distortion or Low Volume

**Problem:** The speaker produces distorted or very low-volume audio.

**Possible Causes:**
- Excessive audio input level.
- Incorrect amplifier supply.
- Loose audio cable.
- Speaker or amplifier limitations.
- Poor electrical connections.

**Solutions:**
1. Reduce the software or audio output volume.
2. Verify the amplifier supply voltage.
3. Check the 3.5 mm stereo cable.
4. Inspect the speaker connections.
5. Avoid exceeding the speaker's rated power and operating limits.

## 19.3 Software Troubleshooting

### 19.3.1 Python Command Not Found

**Problem:** The terminal reports that Python is not installed or the command is unavailable.

**Possible Causes:**
- Python is not installed.
- Incorrect Python command is used.
- System PATH configuration problem.

**Solutions:**

Check the Python version:

```bash
python3 --version
```

If Python is unavailable, install it:

```bash
sudo apt install python3 python3-pip python3-venv -y
```

### 19.3.2 SpeechRecognition Module Not Found

**Problem:** Python displays an error such as:

```text
ModuleNotFoundError: No module named 'speech_recognition'
```

**Possible Causes:**
- SpeechRecognition is not installed.
- Incorrect virtual environment is active.
- Package installed in a different Python environment.

**Solution:**

```bash
python3 -m pip install SpeechRecognition
```

Verify the installation:

```bash
python3 -c "import speech_recognition; print('SpeechRecognition installed')"
```

### 19.3.3 PyAudio Installation or Microphone Error

**Problem:** The microphone initialization fails or Python reports an error related to PyAudio.

**Possible Causes:**
- PyAudio is not installed.
- PortAudio dependencies are missing.
- Incorrect Python environment.
- Microphone audio backend configuration problem.

**Solutions:**

Install the required system dependencies:

```bash
sudo apt update
sudo apt install portaudio19-dev python3-pyaudio -y
```

If required, install PyAudio in a compatible Python environment:

```bash
python3 -m pip install PyAudio
```

Verify the installation:

```bash
python3 -c "import pyaudio; print('PyAudio installed')"
```

### 19.3.4 pyttsx3 Does Not Produce Speech

**Problem:** The assistant receives an AI response but cannot speak it.

**Possible Causes:**
- Text-to-speech engine is unavailable.
- Incorrect audio output configuration.
- Missing system speech engine.
- Platform-specific driver configuration.

**Solutions:**
1. Verify that pyttsx3 is installed:

```bash
python3 -m pip install pyttsx3
```

2. Check that a compatible speech engine is available on Raspberry Pi OS.
3. Verify the Raspberry Pi audio output.
4. Test text-to-speech separately before executing the complete program.
5. Do not use the macOS-specific `nsss` driver on Raspberry Pi.

### 19.3.5 Gemini API Key Error

**Problem:** The assistant cannot communicate with the Gemini API because the API key is missing or invalid.

**Possible Causes:**
- API key is not configured.
- Incorrect API key.
- API key has been revoked.
- API access or project configuration problem.

**Solutions:**

Check whether the environment variable is configured:

```bash
echo "${GEMINI_API_KEY:+API key configured}"
```

Configure the key if necessary:

```bash
export GEMINI_API_KEY="YOUR_API_KEY"
```

Initialize the Gemini client using the environment variable:

```python
import os
from google import genai

client = genai.Client(
    api_key=os.getenv("GEMINI_API_KEY")
)
```

Never publish the actual API key in GitHub repositories or screenshots.

### 19.3.6 Gemini API Request Failure

**Problem:** The assistant cannot generate an AI response.

**Possible Causes:**
- Internet connection is unavailable.
- API key is invalid.
- API quota or usage limit is reached.
- Requested model is unavailable.
- API service is temporarily unavailable.

**Solutions:**
1. Check the internet connection.
2. Verify the API key configuration.
3. Check the Gemini API usage and quota information.
4. Verify that the configured model is available to the API project.
5. Check the API error message before retrying.
6. Avoid sending repeated requests too quickly.

The existing code uses the model identifier `gemini-3-flash-preview`. Model availability may change, so verify the current model identifier in the official Gemini API documentation.

Reference: https://ai.google.dev/gemini-api/docs

## 19.4 Internet Connectivity Problems

**Problem:** Speech recognition or Gemini response generation fails.

**Possible Causes:**
- Wi-Fi is disconnected.
- Internet connection is unstable.
- DNS resolution problem.
- External service is unavailable.

**Solutions:**

Check network connectivity:

```bash
ping -c 4 google.com
```

If the connection fails:

1. Verify Wi-Fi configuration.
2. Restart the network connection if necessary.
3. Check internet availability using another device.
4. Retry the request after connectivity is restored.

**Note:** Both Google Speech Recognition and Gemini API communication require internet access in the current implementation.

## 19.5 Wake Phrase Not Detected

**Problem:** The assistant does not activate when the user says "Hey Alexa".

**Possible Causes:**
- Microphone is not capturing audio properly.
- Background noise affects recognition.
- Speech recognition returns different words.
- The recognized text does not contain the configured phrase.

**Solutions:**
1. Check microphone functionality.
2. Speak the wake phrase clearly.
3. Reduce surrounding background noise.
4. Verify that the recognized text is printed correctly.
5. Confirm that the configured wake phrase matches the phrase used in the program.

The current implementation checks the recognized text using:

```python
if text and WAKE_WORD in text:
```

This is text-based matching, not dedicated wake word detection.

## 19.6 Assistant Does Not Hear the Complete Question

**Problem:** The assistant captures incomplete or incorrect voice input.

**Possible Causes:**
- Background noise.
- Microphone placement.
- Incorrect ambient noise adjustment.
- User speaks too quickly or too quietly.
- Speech recognition limitations.

**Solutions:**
1. Place the microphone closer to the user.
2. Speak clearly at a normal volume.
3. Reduce background noise.
4. Verify the microphone input level.
5. Adjust the speech recognition configuration if necessary.

## 19.7 Assistant Stops Unexpectedly

**Problem:** The Python program terminates unexpectedly.

**Possible Causes:**
- Unhandled Python exception.
- Microphone initialization failure.
- API communication error.
- Audio device problem.
- Operating system or power issue.

**Solutions:**
1. Run the program from the terminal to inspect error messages.
2. Verify that all required Python libraries are installed.
3. Check the microphone and speaker connections.
4. Verify Gemini API configuration.
5. Check the Raspberry Pi power supply.
6. Add appropriate exception handling where required.

## 19.8 General Troubleshooting Table

| S.No. | Problem | Recommended Action |
|---|---|---|
| 1 | Raspberry Pi does not start | Check power adapter and microSD card |
| 2 | Microphone not detected | Check USB connection and `arecord -l` |
| 3 | No speaker output | Check audio cable, amplifier power, and speaker |
| 4 | Amplifier does not work | Verify 5V supply and connections |
| 5 | Distorted audio | Reduce volume and inspect connections |
| 6 | Python module missing | Install the required library |
| 7 | PyAudio error | Check PortAudio dependencies and Python environment |
| 8 | Text-to-speech failure | Verify pyttsx3 and the Linux speech engine |
| 9 | Gemini API key error | Configure and verify the API key |
| 10 | Gemini request failure | Check internet, API quota, and model availability |
| 11 | Wake phrase not detected | Check microphone and recognized text |
| 12 | Incorrect voice recognition | Reduce background noise and speak clearly |
| 13 | Program stops unexpectedly | Inspect terminal error messages |

## 19.9 Preventive Maintenance

The following practices can help maintain reliable operation:

1. Keep Raspberry Pi OS and required software packages updated.
2. Check the USB microphone and audio cable connections regularly.
3. Inspect the amplifier power supply and connecting wires.
4. Keep the Raspberry Pi ventilation openings unobstructed.
5. Store API credentials securely.
6. Monitor Gemini API usage and service availability.
7. Maintain a backup of the project source code.
8. Test microphone input and speaker output periodically.

## 19.10 Conclusion

This chapter describes common hardware, software, audio, network, and API-related problems that may occur while operating the Humanoid Voice Assistant.

The troubleshooting procedures provide practical steps for identifying possible causes and resolving common issues. Following these guidelines can improve system reliability and make maintenance easier.

The troubleshooting guide can also be extended as additional features and hardware components are introduced in future versions of the project.
