# Chapter 10: Circuit Diagram and Power Supply Design

## 10.1 Introduction

This chapter explains the circuit connections and power supply arrangement used in the existing Humanoid Voice Assistant prototype.

The system uses a Raspberry Pi 4, USB microphone, PAM8406 audio amplifier, and DFRobot FIT0502 speaker to support voice input and audio output.

## 10.2 Complete Circuit Diagram

The following diagram illustrates the hardware connections used in the existing prototype.

![Humanoid Voice Assistant Circuit Diagram](Humanoid_Assistant_Circuit_Diagram.png)

## 10.3 Raspberry Pi 4 Connections

The Raspberry Pi 4 acts as the main controller of the Humanoid Voice Assistant.

- It runs the Python application.
- It receives voice input through the USB microphone.
- It processes the user's request and communicates with the Gemini API.
- It sends audio output to the PAM8406 amplifier through the 3.5 mm audio connection.

The Raspberry Pi is powered using its dedicated 5V power adapter.

## 10.4 USB Microphone Connection

The USB microphone is connected directly to a USB port on the Raspberry Pi 4.

**Connection:**

USB Microphone → Raspberry Pi 4 USB Port

**Function:**

- Captures the user's voice.
- Provides audio input to the Python application.
- Supports voice-based interaction with the assistant.

## 10.5 3.5 mm Audio Cable Connection

A 3.5 mm stereo audio cable connects the Raspberry Pi 4 audio output to the PAM8406 amplifier input.

**Connection:**

Raspberry Pi 4 (3.5 mm Audio Output) → PAM8406 Amplifier (Audio Input)

**Function:**

The cable transfers the audio signal from the Raspberry Pi to the amplifier for speaker output.

## 10.6 PAM8406 Amplifier Connection

The PAM8406 is a Class-D audio amplifier used to amplify the audio signal received from the Raspberry Pi.

**Connections:**

- Audio input: Connected to the Raspberry Pi through the 3.5 mm audio cable.
- Power input: Connected to a separate regulated 5V DC supply.
- Speaker output: Connected to the DFRobot FIT0502 speaker.

**Function:**

The amplifier increases the audio signal power so that the speaker can reproduce the assistant's spoken responses.

## 10.7 Speaker Connection

The DFRobot FIT0502 speaker is connected to the output terminals of the PAM8406 amplifier.

**Speaker Specifications:**

- Rated power: 3W
- Impedance: 8Ω

**Function:**

The speaker produces the assistant's voice responses.

## 10.8 Power Supply Design

The prototype uses two separate power supplies.

### Raspberry Pi Power Supply

- A dedicated 5V power adapter supplies the Raspberry Pi 4.
- It provides power to the main controller and its connected USB microphone.

### Amplifier Power Supply

- A separate regulated 5V DC supply powers the PAM8406 amplifier.
- It supplies the power required for audio amplification.

**Important:** The amplifier power supply and Raspberry Pi power supply are separate. Follow the amplifier board's power input markings and verify polarity before connecting the supply.

## 10.9 Overall Working Flow

The hardware connections support the following operation:

1. The USB microphone captures the user's voice.
2. The Raspberry Pi receives the audio input.
3. The Python application processes the voice input.
4. The application communicates with the Gemini API to obtain an AI response.
5. The Raspberry Pi sends the audio output through the 3.5 mm audio cable.
6. The PAM8406 amplifier amplifies the audio signal.
7. The speaker produces the assistant's spoken response.

## 10.10 Circuit Safety Considerations

1. Use suitable regulated 5V power supplies.
2. Verify the positive and negative power connections before switching on the system.
3. Do not exceed the speaker's rated power limits.
4. The PAM8406 uses bridge-tied speaker outputs. Never connect either speaker output terminal to Raspberry Pi ground or power-supply ground.
5. Do not short-circuit the amplifier output terminals.
6. Check all audio and power connections before operating the prototype.
7. Keep exposed electrical connections insulated and secure.

## 10.11 Conclusion

The circuit design connects the Raspberry Pi 4, USB microphone, PAM8406 amplifier, and DFRobot FIT0502 speaker to provide voice-based AI interaction.

Separate power supplies are used for the Raspberry Pi and the audio amplifier. The 3.5 mm stereo audio cable transfers the audio signal from the Raspberry Pi to the amplifier.

This hardware arrangement supports the current voice assistant prototype.

---

**Chapter Status:** Circuit connections, audio signal path, power supply arrangement, and safety considerations documented.
