# Chapter 13: Safety and Security

## 13.1 Introduction

Safety and security are important aspects of the Humanoid Voice Assistant. The system uses a Raspberry Pi 4, USB microphone, PAM8406 audio amplifier, speaker, power supplies, and cloud-based AI services.

Proper precautions are necessary to prevent electrical damage, hardware failures, unauthorized API access, and accidental exposure of user information.

This chapter describes the safety measures and security practices applicable to the existing prototype.

## 13.2 Electrical Safety

The system uses separate power supplies for the Raspberry Pi and audio amplifier.

The following precautions should be followed:

- Use a suitable regulated 5V power supply for the Raspberry Pi 4.
- Use a separate regulated 5V supply for the PAM8406 amplifier.
- Check the power supply polarity before connecting it.
- Avoid short circuits between power and ground connections.
- Switch off the power before changing circuit connections.
- Use properly insulated connecting wires.
- Do not operate the circuit with damaged cables or loose connections.

## 13.3 Audio Amplifier and Speaker Safety

The PAM8406 is a Class-D audio amplifier connected to the speaker.

The following precautions should be followed:

- Use a speaker compatible with the amplifier.
- The existing DFRobot FIT0502 speaker is rated at 3W and 8Ω.
- Avoid setting the audio volume too high for extended periods.
- Check the amplifier's supply voltage and wiring before powering it.
- Do not short the speaker output terminals.
- Do not connect either speaker output terminal directly to Raspberry Pi ground or power-supply ground because the amplifier uses bridge-tied outputs.

## 13.4 Hardware Protection

The Raspberry Pi and other electronic components should be protected from physical damage.

Recommended precautions include:

- Keep the Raspberry Pi inside the humanoid body with sufficient ventilation.
- Avoid exposing electronic components to water or moisture.
- Prevent dust from entering the electronic enclosure.
- Secure loose wires to avoid accidental disconnection.
- Avoid excessive force on the USB microphone and audio cable.
- Handle the 3D-printed PLA body carefully to prevent physical damage.

## 13.5 Software Security

The assistant uses Python libraries and external services for speech recognition and AI-generated responses.

The following software security practices are recommended:

- Install Python packages from trusted sources.
- Keep the operating system and required libraries updated.
- Avoid running unknown Python scripts.
- Use appropriate file permissions.
- Handle software exceptions safely.
- Avoid storing confidential information unnecessarily.

## 13.6 Gemini API Key Security

The existing assistant uses the Google Gen AI SDK to communicate with the Gemini API.

An API key is required to access the service. If the key is exposed publicly, another person may misuse it and cause unexpected API usage or charges.

Security precautions:

- Never publish the API key in a public GitHub repository.
- Do not write the API key directly inside source code.
- Store the key in an environment variable.
- Add `.env` files to `.gitignore` if they contain secrets.
- Restrict and monitor API-key usage through the provider's available controls.
- Replace the key if it is accidentally exposed.

Example of reading an API key from an environment variable:

```python
import os
from google import genai

api_key = os.getenv("GEMINI_API_KEY")

if not api_key:
    raise ValueError("Gemini API key is not configured.")

client = genai.Client(api_key=api_key)
```

The example demonstrates a recommended security improvement. It does not mean that the existing prototype already uses this configuration.

## 13.7 Internet and Cloud Service Security

The current assistant uses online Google Speech Recognition and the Gemini API.

Important considerations:

- A stable internet connection is required for cloud-based processing.
- Avoid using untrusted public networks for sensitive interactions.
- Understand that voice recordings or recognized text may be processed by external services.
- Do not speak passwords, banking details, or other confidential information to the assistant.
- Review the relevant service privacy policies and usage terms.

## 13.8 User Privacy

The USB microphone captures the user's voice for speech recognition.

To protect user privacy:

- Inform users when the microphone is active.
- Avoid recording conversations without permission.
- Do not intentionally collect personal or confidential information.
- Avoid saving voice recordings or transcripts unless required and authorized.
- Protect any stored user information from unauthorized access.

## 13.9 Emergency Shutdown

If an electrical or hardware problem occurs:

1. Stop using the assistant.
2. Disconnect the Raspberry Pi and amplifier power supplies.
3. Check for loose wires, overheating, or damaged components.
4. Allow components to cool if they are hot.
5. Correct the problem before reconnecting the power supplies.

Do not touch exposed conductors or damaged electrical connections while the system is powered.

## 13.10 Future Safety and Security Improvements

The following improvements may be considered in future versions:

- Add a dedicated physical power switch.
- Introduce better cable management and an enclosed electronics compartment.
- Add secure API-key management.
- Implement microphone mute functionality.
- Add authentication for access to configuration settings.
- Introduce offline speech recognition to reduce dependence on cloud services.
- Implement controlled data storage and deletion.

These are proposed improvements and are not confirmed features of the existing prototype.

## 13.11 Conclusion

Safety and security are essential for reliable operation of the Humanoid Voice Assistant. Proper power management, correct amplifier connections, hardware protection, API-key security, and user privacy precautions help reduce risks and improve system reliability.

The proposed improvements can make future versions safer and more secure.
