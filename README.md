# CALL ME MANI

> A voice assistant with a friendly personality, made as a companion for mental-health support.

Mani listens through the microphone and answers with recorded voice clips or synthesised speech. The project was developed by a team during **ENVISION**, conducted by **IIC LICET**.

> Mani is a student project, not a substitute for professional mental-health care.

## Features

- Speech recognition through the microphone
- Recorded replies to phrases such as "who are you" and "are you feeling sad"
- Wikipedia summaries read aloud
- Voice commands to open YouTube or Google, play music and tell the time
- Phone-style start screen

## Files

- `main.py` - phone-style start screen that launches the assistant
- `mani.py` - the voice assistant and its commands
- `xr.py` - the screen shown by the "call friend" command
- `speech.py` - speech recognition test
- `Vijayai.ipynb` - experiments with voice and phone-lookup APIs
- `intro.mpeg`, `quit.mpeg` and the other `.mpeg` files - recorded replies
- `requirements.txt` - install command (not a standard requirements file)

## Getting started

```bash
git clone https://github.com/DURKESH-KUMAR/CALL-ME-MANI.git
cd CALL-ME-MANI
```

You need a microphone and an internet connection.
```bash
pip install pyttsx3 SpeechRecognition wikipedia pyaudio playsound
python main.py
```

## Author

**Durkesh Kumar S** - [GitHub](https://github.com/DURKESH-KUMAR) | [LinkedIn](https://www.linkedin.com/in/durkeshkumar)
