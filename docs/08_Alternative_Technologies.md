# Chapter 08: Alternative Technologies for the Humanoid Voice Assistant

## 8.1 Introduction

The existing Humanoid Voice Assistant uses Google Speech Recognition for speech-to-text conversion, Gemini AI for response generation, and pyttsx3 for text-to-speech conversion. Its wake phrase detection is implemented using speech recognition followed by text matching.

Although the existing technologies provide basic voice interaction, there are alternative technologies that can improve offline operation, recognition accuracy, response generation, voice quality, and system reliability.

This chapter explores alternative technologies that can be considered for improving the existing Raspberry Pi-based Humanoid Voice Assistant.

The alternatives are divided into four major categories:

1. Wake-word detection.
2. Speech recognition.
3. AI response generation.
4. Text-to-Speech.

The technologies discussed in this chapter are research and evaluation candidates. They are not currently installed in the existing prototype unless explicitly mentioned.

---

## 8.2 Alternative Wake-Word Detection Technologies

### 8.2.1 Introduction

Wake-word detection is the process of identifying a predefined phrase spoken by a user to activate a voice assistant.

In the existing prototype, the phrase "Hey Alexa" is detected by converting the user's speech into text and checking whether the recognized text contains the configured phrase.

A dedicated wake-word detection engine can perform this task separately from the main speech recognition system.

### 1. OpenWakeWord

**Introduction:**

OpenWakeWord is an open-source wake-word detection framework that can identify predefined voice activation phrases.

**Features:**
- Supports local wake-word detection.
- Provides Python integration.
- Supports configurable wake-word models.
- Can be used without sending every wake-word recording to an online speech recognition service.

**Advantages:**
- Supports offline wake-word detection.
- Reduces dependence on online speech recognition for activation.
- Suitable for voice assistant development.
- Can be integrated into Python applications.

**Disadvantages:**
- Requires model installation and configuration.
- Custom wake-word development may require additional training or model preparation.
- Performance depends on microphone quality, background noise, and hardware.

**Raspberry Pi 4 suitability:** A possible candidate for testing on Raspberry Pi 4. Actual performance should be measured with the selected model and microphone.

Official resource: https://github.com/dscripka/openWakeWord

### 2. Porcupine

**Introduction:**

Porcupine is an on-device wake-word detection engine developed by Picovoice. It is designed to detect predefined voice activation phrases.

**Features:**
- On-device wake-word detection.
- Supports Raspberry Pi platforms.
- Supports multiple wake words.
- Provides custom wake-word model creation through Picovoice Console.

**Advantages:**
- Designed for low-resource voice activation applications.
- Does not require cloud speech recognition for local wake-word detection.
- Supports custom wake phrases.
- Suitable for embedded and IoT applications.

**Disadvantages:**
- Requires Picovoice account and access credentials.
- Licensing and usage conditions must be reviewed.
- Custom model creation and deployment require additional configuration.

**Raspberry Pi 4 suitability:** A strong candidate for testing because Raspberry Pi 4 is among its supported platforms.

Official resource: https://github.com/Picovoice/porcupine

### 3. Mycroft Precise

**Introduction:**

Mycroft Precise is a wake-word listener developed for voice assistant applications.

**Features:**
- Uses machine-learning-based wake-word detection.
- Supports training wake-word models.
- Designed for always-listening voice assistant applications.

**Advantages:**
- Provides an approach for custom wake-word training.
- Can be studied for understanding wake-word detection.
- Can operate locally when appropriately configured.

**Disadvantages:**
- Older technology with maintenance and compatibility concerns.
- Installation may require additional work on modern operating systems.
- It is less suitable as a first choice for a new project without verifying current support.

**Raspberry Pi 4 suitability:** Consider mainly as a research reference or legacy alternative, not the first choice for new development.

Official resource: https://github.com/MycroftAI/mycroft-precise

### Wake-Word Detection Comparison

| Technology | Offline Detection | Custom Wake Word | Raspberry Pi 4 Consideration |
|---|---|---|---|
| Existing text matching | No, uses online recognition in current code | Phrase can be changed in code | Already implemented |
| OpenWakeWord | Yes | Supported with model preparation | Worth testing |
| Porcupine | Yes | Supported | Supported platform |
| Mycroft Precise | Yes, when configured locally | Training supported | Legacy compatibility concerns |

---

## 8.3 Alternative Speech Recognition Technologies

### 8.3.1 Introduction

Speech recognition, also called Speech-to-Text (STT), converts spoken language into text.

The existing prototype uses Google's speech recognition service through the Python SpeechRecognition library.

Alternative speech recognition technologies can be used to reduce online dependency and improve flexibility.

### 1. Vosk

**Introduction:**

Vosk is an offline speech recognition toolkit that supports multiple languages and provides interfaces for Python applications.

**Features:**
- Offline speech recognition.
- Real-time recognition support.
- Multiple language models.
- Python integration.
- Support for embedded and desktop platforms.

**Advantages:**
- Works without an internet connection after the required model is installed.
- Can be integrated into Python applications.
- Suitable for continuous speech recognition applications.
- Supports different language models.

**Disadvantages:**
- Recognition accuracy depends on the selected model and audio quality.
- Language model size affects storage requirements.
- Performance varies with the Raspberry Pi hardware and model.

**Raspberry Pi 4 suitability:** A practical candidate for offline speech recognition testing.

Official resource: https://alphacephei.com/vosk/

### 2. Whisper

**Introduction:**

Whisper is an automatic speech recognition model developed by OpenAI.

It is designed to recognize and transcribe speech in multiple languages.

**Features:**
- Multilingual speech recognition.
- Speech transcription.
- Language identification.
- Different model sizes.
- Local inference when the model is downloaded and installed.

**Advantages:**
- Supports multiple languages.
- Can handle different speech patterns and accents.
- Provides transcription without depending on an online recognition API when run locally.
- Useful for research and speech-processing applications.

**Disadvantages:**
- Larger models require more processing power and memory.
- Processing speed depends on model size and hardware.
- Real-time transcription may be difficult on resource-limited systems.

**Raspberry Pi 4 suitability:** Smaller models can be evaluated, but processing speed must be tested. Larger models are not recommended as an initial Raspberry Pi 4 deployment choice.

Official resource: https://github.com/openai/whisper

### 3. Faster-Whisper

**Introduction:**

Faster-Whisper is an optimized implementation of Whisper that uses CTranslate2 for inference.

It aims to improve transcription efficiency compared with the original Whisper implementation.

**Features:**
- Supports Whisper model architectures.
- Uses optimized inference.
- Supports CPU and compatible GPU execution.
- Supports transcription and language detection.

**Advantages:**
- Can reduce inference time and memory use in suitable environments.
- Supports different model sizes.
- Provides an alternative implementation for local speech recognition.

**Disadvantages:**
- Still requires substantial processing for larger models.
- Performance depends on CPU, memory, quantization, and model size.
- Installation and dependency compatibility need to be checked on Raspberry Pi.

**Raspberry Pi 4 suitability:** A possible experimental option using a small or quantized model. Benchmark it before selecting it for real-time use.

Official resource: https://github.com/SYSTRAN/faster-whisper

### 4. NVIDIA Riva

**Introduction:**

NVIDIA Riva is a GPU-accelerated speech AI platform that provides speech recognition and speech synthesis capabilities.

**Features:**
- Automatic speech recognition.
- Streaming speech recognition.
- Offline or batch transcription.
- Speech synthesis.
- Optimized deployment on supported NVIDIA hardware.

**Advantages:**
- Supports real-time streaming speech recognition.
- Provides advanced speech-processing features.
- Suitable for larger AI and speech-processing systems.
- Can be integrated into applications through APIs.

**Disadvantages:**
- Requires supported NVIDIA hardware and software configurations for its optimized deployments.
- Installation and deployment are more complex than lightweight Python libraries.
- It is not a straightforward solution for a standard Raspberry Pi 4 CPU-only setup.

**Raspberry Pi 4 suitability:** Not recommended as a direct replacement on the existing Raspberry Pi 4. It is more suitable for a separate supported NVIDIA platform, such as an appropriate Jetson system.

Official resource: https://docs.nvidia.com/deeplearning/riva/user-guide/docs/public/asr/asr-overview.html

### Speech Recognition Comparison

| Technology | Offline Support | Main Advantage | Raspberry Pi 4 Consideration |
|---|---|---|---|
| Google Speech Recognition | No | Simple online recognition | Already used |
| Vosk | Yes | Lightweight offline option | Good candidate |
| Whisper | Yes | Multilingual transcription | Test smaller models |
| Faster-Whisper | Yes | Optimized Whisper inference | Experimental |
| NVIDIA Riva | Deployment-dependent | GPU-accelerated speech processing | Requires a different supported platform |

---

## 8.4 Alternative AI Response Generation Technologies

### 8.4.1 Introduction

The AI response generation module processes the user's question and generates an appropriate answer.

The existing prototype uses Google's Gemini API through the Google Gen AI SDK.

Alternative technologies can provide local AI processing or different methods of connecting language models to the assistant.

### 1. Ollama

**Introduction:**

Ollama is a platform for downloading and running supported large language models locally.

It provides an interface that allows Python applications to communicate with local AI models.

**Features:**
- Runs supported models locally.
- Provides a local API.
- Supports multiple language models.
- Allows integration with Python applications.

**Advantages:**
- Reduces dependence on external AI APIs.
- Can support offline inference after downloading the model.
- Provides a convenient interface for experimenting with local models.
- Useful for developing local AI assistants.

**Disadvantages:**
- Requires sufficient RAM and processing power.
- Larger models may run slowly on Raspberry Pi 4.
- Model downloads require storage and initial internet access.
- Response quality and speed depend on the selected model.

**Raspberry Pi 4 suitability:** Worth testing with a small, quantized model. The Raspberry Pi Foundation also provides a learning project demonstrating Ollama on Raspberry Pi hardware.

Official resource: https://ollama.com/

### 2. llama.cpp

**Introduction:**

llama.cpp is an open-source inference engine designed to run supported large language models efficiently across different hardware platforms.

It supports quantized models that can reduce memory requirements.

**Features:**
- Local language model inference.
- Quantized model support.
- CPU-based execution.
- Command-line and server interfaces.
- Support for different hardware backends.

**Advantages:**
- Can run models locally without a cloud AI API.
- Provides control over model selection and quantization.
- Suitable for experimenting with small language models.
- Can expose a local server for application integration.

**Disadvantages:**
- Model selection and configuration require technical knowledge.
- Larger models can be slow on Raspberry Pi 4.
- Quantization can affect response quality.
- Requires careful memory and performance testing.

**Raspberry Pi 4 suitability:** A useful candidate for testing small quantized models, particularly when memory usage and CPU performance are measured.

Official resource: https://github.com/ggml-org/llama.cpp

### 3. LocalAI

**Introduction:**

LocalAI is a self-hosted AI inference platform that provides API-compatible access to supported local models and AI functions.

**Features:**
- Supports local AI model serving.
- Provides OpenAI-compatible API endpoints.
- Supports multiple AI model types.
- Can run using CPU or supported accelerators.

**Advantages:**
- Provides a common API interface for application integration.
- Can help replace external API dependencies.
- Supports different model backends.
- Useful for building self-hosted AI applications.

**Disadvantages:**
- Requires additional setup and configuration.
- Performance depends on the selected backend and model.
- Running multiple AI services can increase resource usage.
- Compatibility must be checked on the target architecture.

**Raspberry Pi 4 suitability:** An experimental option. Verify ARM compatibility, memory requirements, and model performance before deployment.

Official resource: https://localai.io/

### 4. Google Gemini API

**Introduction:**

Google Gemini is the AI service currently used in the existing Humanoid Voice Assistant.

It processes the user's text query and generates an AI-based response through an online API.

**Features:**
- Hosted AI response generation.
- Python SDK integration.
- Access to different Gemini models.
- Supports conversational and general-purpose queries.

**Advantages:**
- Does not require the Raspberry Pi to run a large language model locally.
- Provides access to hosted AI models.
- Can generate responses for a wide range of questions.
- Straightforward integration through the Google Gen AI SDK.

**Disadvantages:**
- Requires internet connectivity.
- Depends on API availability and usage quotas.
- API usage may involve costs depending on the model and applicable pricing.
- The application must securely manage its API key.

**Raspberry Pi 4 suitability:** Already used in the existing prototype and suitable when internet connectivity is available.

Official resource: https://ai.google.dev/gemini-api/docs

### AI Response Generation Comparison

| Technology | Local Processing | Internet Required During Inference | Raspberry Pi 4 Consideration |
|---|---|---|---|
| Gemini API | No | Yes | Already working in the existing design |
| Ollama | Yes | No, after setup | Test small models |
| llama.cpp | Yes | No, after model setup | Test quantized models |
| LocalAI | Yes, with supported local backends | No, for local inference | Experimental |

---

## 8.5 Alternative Text-to-Speech Technologies

### 8.5.1 Introduction

Text-to-Speech (TTS) converts text generated by the AI model into spoken audio.

The existing prototype uses pyttsx3 to generate speech.

Alternative TTS technologies can improve voice quality, provide additional voice choices, and support offline speech generation.

### 1. Piper

**Introduction:**

Piper is a local neural Text-to-Speech system designed for fast speech generation.

**Features:**
- Local speech generation.
- Multiple downloadable voice models.
- Different language and voice options.
- Command-line and application integration.

**Advantages:**
- Supports offline speech generation.
- Provides neural voice models.
- Can be used in local voice assistant applications.
- Has ARM-compatible releases for Raspberry Pi systems.

**Disadvantages:**
- Requires downloading and configuring voice models.
- Voice quality depends on the selected model.
- Different voices have different resource requirements.
- Voice model licensing must be checked individually.

**Raspberry Pi 4 suitability:** A strong candidate for testing as an offline TTS replacement.

Official resource: https://github.com/OHF-Voice/piper1-gpl

### 2. eSpeak NG

**Introduction:**

eSpeak NG is a compact, open-source speech synthesizer that supports many languages and accents.

**Features:**
- Local speech generation.
- Supports more than 100 languages and accents.
- Command-line interface.
- Compact software implementation.

**Advantages:**
- Lightweight.
- Supports offline operation.
- Suitable for systems with limited computing resources.
- Provides broad language support.

**Disadvantages:**
- Speech may sound robotic compared with neural TTS systems.
- Naturalness and voice quality are more limited.
- Voice selection and configuration may require additional work.

**Raspberry Pi 4 suitability:** A practical lightweight option for testing.

Official resource: https://github.com/espeak-ng/espeak-ng

### 3. Coqui TTS

**Introduction:**

Coqui TTS is a deep-learning-based Text-to-Speech toolkit that provides pretrained speech models and tools for training and fine-tuning models.

**Features:**
- Neural speech synthesis.
- Multiple pretrained models.
- Model training and fine-tuning support.
- Python integration.

**Advantages:**
- Provides advanced speech synthesis capabilities.
- Offers different voice models.
- Useful for speech research and customization.
- Can generate more natural speech with suitable models.

**Disadvantages:**
- Installation and model configuration can be complex.
- Some models require considerable processing power.
- Package and dependency compatibility must be checked.
- Model licensing and project maintenance should be reviewed before adoption.

**Raspberry Pi 4 suitability:** Better suited to experimentation on a more powerful computer initially. Direct Raspberry Pi 4 deployment should be evaluated model by model.

Official resource: https://github.com/coqui-ai/TTS

### 4. pyttsx3

**Introduction:**

pyttsx3 is the Text-to-Speech library currently used in the existing prototype.

It provides a Python interface to the speech engines available on the operating system.

**Features:**
- Python integration.
- Local speech generation using an installed platform speech engine.
- Configurable speech rate and voice properties.
- Support for different operating systems through their speech engines.

**Advantages:**
- Simple to use.
- Generally works without internet connectivity.
- Suitable for basic voice assistant applications.
- Does not require a separate hosted TTS API.

**Disadvantages:**
- Voice quality depends on the operating system's speech engine.
- Voice availability differs across platforms.
- Audio configuration can vary between macOS and Linux.
- The supplied macOS `nsss` driver cannot be assumed to work on Raspberry Pi Linux.

**Raspberry Pi 4 suitability:** Already used in the supplied application design, but the Linux TTS backend must be configured and tested.

Official resource: https://github.com/nateshmbhat/pyttsx3

### Text-to-Speech Comparison

| Technology | Offline Support | Main Advantage | Raspberry Pi 4 Consideration |
|---|---|---|---|
| pyttsx3 | Generally yes | Simple Python integration | Already used; verify Linux backend |
| Piper | Yes | Neural voice quality | Strong candidate |
| eSpeak NG | Yes | Lightweight and compact | Practical option |
| Coqui TTS | Yes, with local models | Advanced neural synthesis | Test resource requirements |

---

## 8.6 Overall Comparison of Alternative Technologies

The following table summarizes the technologies considered for each software module.

| Module | Existing Technology | Alternative 1 | Alternative 2 | Alternative 3 |
|---|---|---|---|---|
| Wake-word detection | SpeechRecognition + text matching | OpenWakeWord | Porcupine | Mycroft Precise |
| Speech recognition | Google Speech Recognition | Vosk | Whisper | Faster-Whisper |
| Speech recognition | Google Speech Recognition | NVIDIA Riva | - | - |
| AI response generation | Gemini API | Ollama | llama.cpp | LocalAI |
| Text-to-Speech | pyttsx3 | Piper | eSpeak NG | Coqui TTS |

## 8.7 Suggested Technology Combinations

Different combinations can be evaluated to improve the existing assistant.

### Option 1: Improved Online Assistant

**Technologies:**
- OpenWakeWord – Wake-word detection.
- Google Speech Recognition – Speech-to-text.
- Gemini API – AI response generation.
- pyttsx3 – Text-to-speech.

**Advantages:**
- Keeps the existing Gemini response system.
- Adds a dedicated wake-word detection module.
- Requires fewer changes to the existing AI response code.

**Disadvantages:**
- Still depends on internet connectivity for speech recognition and Gemini.
- Does not provide complete offline operation.

### Option 2: Mostly Offline Assistant

**Technologies:**
- OpenWakeWord – Wake-word detection.
- Vosk – Speech-to-text.
- Ollama or llama.cpp – Local AI response generation.
- Piper – Text-to-speech.

**Advantages:**
- Can support local wake-word detection, speech recognition, AI processing, and speech generation.
- Reduces dependence on online services.
- Provides greater control over locally processed voice data.

**Disadvantages:**
- Requires additional installation and configuration.
- Local AI response quality and speed depend on model size and hardware.
- Raspberry Pi 4 resource limitations may affect performance.

### Option 3: Hybrid AI Assistant

**Technologies:**
- Porcupine or OpenWakeWord – Wake-word detection.
- Vosk or Faster-Whisper – Speech-to-text.
- Gemini API – Primary AI response generation.
- Ollama – Optional local AI response generation.
- Piper – Text-to-speech.

**Advantages:**
- Allows online and local AI processing options.
- Provides flexibility when internet connectivity is unavailable.
- Supports independent selection of speech and AI technologies.

**Disadvantages:**
- Requires additional application logic to switch between online and local services.
- Local model performance must be evaluated.
- Maintaining multiple software components increases complexity.

## 8.8 Recommended Technologies for Further Testing

Considering the existing Raspberry Pi 4 platform, the following technologies are recommended for initial evaluation.

| Priority | Function | Technology to Test | Reason |
|---|---|---|---|
| 1 | Wake-word detection | OpenWakeWord | Offline activation option |
| 2 | Speech recognition | Vosk | Practical offline speech recognition candidate |
| 3 | AI response generation | Ollama with a small model | Local AI experimentation |
| 4 | Text-to-Speech | Piper | Offline neural speech generation |

**Important:** These are recommendations for testing, not confirmed final selections. The actual performance must be measured on the Raspberry Pi 4 with the installed operating system, RAM capacity, microphone, and speaker configuration.

## 8.9 Evaluation Criteria

Before integrating any alternative technology, evaluate it using the following criteria:

1. **Hardware Compatibility:** Whether the technology supports the Raspberry Pi 4 architecture and operating system.
2. **Memory Consumption:** How much RAM is required during execution.
3. **CPU Utilization:** How much processing power is required.
4. **Response Time:** How quickly the technology processes input and produces output.
5. **Accuracy:** How reliably speech and wake phrases are recognized.
6. **Offline Capability:** Whether the technology works without an internet connection.
7. **Voice Quality:** Whether the generated speech is understandable and natural.
8. **Installation Complexity:** Whether the software can be installed and maintained easily.
9. **Licensing:** Whether the software and selected models can be used under their applicable licenses.
10. **Reliability:** Whether the technology works consistently during repeated tests.

## 8.10 Final Technology Selection Strategy

The final technology selection should be performed through practical testing.

The following process is proposed:

1. Test each alternative separately.
2. Measure its RAM and CPU usage.
3. Measure response time and accuracy.
4. Test operation with the existing USB microphone.
5. Test speech output through the existing PAM8406 amplifier and speaker.
6. Check whether it operates without internet connectivity.
7. Compare the results with the existing implementation.
8. Select the most suitable combination based on measured performance.

No technology should be selected only because it offers more features. It must also work reliably with the available hardware.

## 8.11 Conclusion

Several alternative technologies are available to improve the existing Humanoid Voice Assistant.

OpenWakeWord and Porcupine can be evaluated for wake-word detection. Vosk, Whisper, Faster-Whisper, and NVIDIA Riva provide different approaches to speech recognition. Ollama, llama.cpp, and LocalAI provide options for local AI response generation. Piper, eSpeak NG, and Coqui TTS provide alternative speech synthesis capabilities.

Each technology has its own advantages, limitations, hardware requirements, and licensing conditions.

For the existing Raspberry Pi 4 prototype, OpenWakeWord, Vosk, a small local model through Ollama or llama.cpp, and Piper are reasonable initial candidates for evaluation.

The final selection will depend on practical testing, processing requirements, accuracy, response time, and reliability.

**Chapter Status:** Alternative wake-word detection, speech recognition, AI response generation, and Text-to-Speech technologies researched and compared. Possible technology combinations and evaluation criteria documented.
