# Chapter 18: Installation and Setup Guide

## 18.1 Introduction

This chapter explains the installation and configuration procedure for the Humanoid Voice Assistant.

The project uses Raspberry Pi 4 as its main processing unit. Python is used to implement voice recognition, AI response generation, and text-to-speech functionality.

The guide covers hardware preparation, operating system setup, Python environment configuration, required library installation, Gemini API configuration, and program execution.

## 18.2 Hardware Requirements

Before starting the installation, prepare the following components:

| S.No. | Component | Purpose |
|---|---|---|
| 1 | Raspberry Pi 4 Model B | Main processing unit |
| 2 | microSD Card | Operating system and project storage |
| 3 | Raspberry Pi Power Adapter | Power supply for Raspberry Pi |
| 4 | USB Microphone | Voice input |
| 5 | PAM8406 Audio Amplifier | Audio amplification |
| 6 | DFRobot FIT0502 Speaker | Voice output |
| 7 | Separate Regulated 5V Supply | Amplifier power |
| 8 | 3.5 mm Stereo Audio Cable | Audio signal connection |
| 9 | Connecting Wires | Electrical connections |
| 10 | Internet Connection | Online speech recognition and Gemini API access |

## 18.3 Software Requirements

The following software is required:

- Raspberry Pi OS
- Python 3
- pip package manager
- SpeechRecognition
- PyAudio or another supported microphone audio backend
- google-genai
- pyttsx3
- Working Gemini API credentials

## 18.4 Raspberry Pi OS Installation

### Step 1: Download Raspberry Pi Imager

Download Raspberry Pi Imager from the official website:

https://www.raspberrypi.com/software/

### Step 2: Prepare the microSD Card

1. Insert the microSD card into your computer.
2. Open Raspberry Pi Imager.
3. Select the appropriate Raspberry Pi device.
4. Select a compatible Raspberry Pi OS image.
5. Select the microSD card.
6. Configure the required settings, such as username, password, Wi-Fi, and SSH if needed.
7. Write the operating system to the microSD card.

### Step 3: Boot Raspberry Pi

1. Insert the prepared microSD card into the Raspberry Pi.
2. Connect the required peripherals.
3. Connect the Raspberry Pi power adapter.
4. Complete the initial operating system setup.

## 18.5 Update the Raspberry Pi

Open the Raspberry Pi terminal and execute:

```bash
sudo apt update
sudo apt upgrade -y
```

These commands update the package information and install available system updates.

## 18.6 Verify Python Installation

Check the installed Python version:

```bash
python3 --version
```

Check pip:

```bash
python3 -m pip --version
```

If pip is unavailable, install it using:

```bash
sudo apt install python3-pip -y
```

## 18.7 Create the Project Directory

Create a directory for the Humanoid Voice Assistant:

```bash
mkdir -p ~/humanoid_voice_assistant
cd ~/humanoid_voice_assistant
```

The project Python file can be stored inside this directory.

## 18.8 Create a Python Virtual Environment

Create a virtual environment:

```bash
python3 -m venv --system-site-packages venv
```

Activate it:

```bash
source venv/bin/activate
```

The virtual environment helps organize the Python packages required by the project.

**Note:** The `--system-site-packages` option can help access system-installed audio dependencies. If a different Python environment setup is used, configure the microphone backend accordingly.

## 18.9 Install Required Python Libraries

Install the Google Gen AI SDK:

```bash
python3 -m pip install google-genai
```

Install the speech recognition library:

```bash
python3 -m pip install SpeechRecognition
```

Install the text-to-speech library:

```bash
python3 -m pip install pyttsx3
```

Install PyAudio if it is required by the selected microphone backend:

```bash
sudo apt install portaudio19-dev python3-pyaudio -y
```

If the system package is not visible inside the virtual environment, use a compatible Python environment or install a compatible PyAudio package after installing its required system dependencies.

**Important:** Verify microphone capture and text-to-speech playback independently before running the complete assistant program.

## 18.10 Configure Gemini API Credentials

The assistant uses the Gemini API to generate AI responses.

### Step 1: Obtain an API Key

Visit Google AI Studio:

https://aistudio.google.com/

Sign in and create an API key according to the available service options.

### Step 2: Set the API Key as an Environment Variable

For the current terminal session:

```bash
export GEMINI_API_KEY="YOUR_API_KEY"
```

Replace `YOUR_API_KEY` with your actual API key.

### Step 3: Verify the Environment Variable

```bash
echo "$GEMINI_API_KEY"
```

Avoid displaying or sharing the actual key in screenshots, public repositories, or logs.

**Security:** Never commit API keys to GitHub. Use environment variables or another secure secrets-management method.

## 18.11 Prepare the Python Program

Create a Python file:

```bash
nano humanoid_assistant.py
```

The program should contain the required imports and initialize the Gemini client using the environment variable.

Example initialization:

```python
import os
from google import genai

api_key = os.getenv("GEMINI_API_KEY")

if not api_key:
    raise RuntimeError("GEMINI_API_KEY is not configured")

client = genai.Client(api_key=api_key)
```

Use the Raspberry Pi-compatible audio configuration for microphone input and text-to-speech. The macOS-specific `nsss` driver from the Mac version should not be copied into the Raspberry Pi version.

Save the file and exit the editor.

## 18.12 Verify Hardware Connections

Before executing the complete program, verify the following connections:

| Component | Connection / Requirement |
|---|---|
| USB Microphone | Connected to Raspberry Pi USB port |
| Raspberry Pi Audio Output | Connected to PAM8406 audio input using 3.5 mm stereo audio cable |
| PAM8406 Amplifier | Powered using separate regulated 5V supply |
| Speaker | Connected to the amplifier speaker output |
| Raspberry Pi | Powered using its own appropriate power adapter |

**Electrical safety:** Check the PAM8406 board's power and audio input pin labels before connecting wires. Its speaker outputs are bridge-tied; do not connect either speaker output terminal to Raspberry Pi ground.

## 18.13 Test the Microphone

Run the following command to list available recording devices:

```bash
arecord -l
```

If the microphone is detected, verify that it can record audio using the appropriate ALSA device configuration.

For example:

```bash
arecord -d 5 -f cd test.wav
```

This records approximately five seconds of audio using the default recording device.

If the recording device is not available, check the USB connection, operating system detection, and audio configuration.

## 18.14 Test Audio Output

List available playback devices:

```bash
aplay -l
```

Test audio playback using an available WAV file:

```bash
aplay test.wav
```

Verify that the Raspberry Pi audio output reaches the PAM8406 amplifier and that the connected speaker produces sound.

## 18.15 Execute the Humanoid Voice Assistant

Activate the virtual environment:

```bash
cd ~/humanoid_voice_assistant
source venv/bin/activate
```

Configure the API key if it is not already configured in the current session:

```bash
export GEMINI_API_KEY="YOUR_API_KEY"
```

Run the Python program:

```bash
python3 humanoid_assistant.py
```

The assistant should provide a welcome message and begin listening for the configured wake phrase.

After detecting "Hey Alexa", it should ask the user to provide a question, process the question through the configured services, and speak the generated response.

## 18.16 Expected System Operation

After successful setup, the expected sequence is:

1. The assistant starts.
2. It speaks the welcome message.
3. It listens through the USB microphone.
4. It detects the configured wake phrase through recognized-text matching.
5. It asks the user to provide a question.
6. It converts the question into text.
7. It sends the question to the Gemini API.
8. It receives an AI-generated response.
9. It converts the response into speech.
10. It plays the response through the connected speaker.
11. It returns to listening for the wake phrase.

## 18.17 Common Installation Issues

Some common setup problems include:

- Python package installation failures.
- Microphone not detected.
- PyAudio or PortAudio configuration problems.
- No audio output from the speaker.
- Missing Gemini API credentials.
- Internet connectivity problems.
- Gemini API request errors.

Refer to **Chapter 19: Troubleshooting Guide** for troubleshooting steps.

## 18.18 Conclusion

This chapter provides the installation and setup procedure for the Humanoid Voice Assistant using Raspberry Pi 4.

It explains how to prepare the operating system, configure Python, install the required libraries, securely configure Gemini API credentials, verify hardware connections, and execute the assistant program.

Following these steps helps prepare the software and hardware environment required to operate the existing prototype.
