# Alexa Voice Assistant

A Python voice assistant inspired by Alexa. It listens to your voice commands and responds by speaking back and performing tasks.

## Features

- Responds to voice commands
- Plays songs on YouTube
- Searches Wikipedia and answers questions
- Tells jokes
- [Add anything else your assistant can do]

## Requirements

- Gemini 
- A working microphone

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git
   cd YOUR-REPO-NAME
   ```

2. Install the required libraries:
   ```bash
   pip install -r requirements.txt
   ```

   Typical libraries for this kind of project:
   ```bash
   pip install SpeechRecognition pyttsx3 pywhatkit wikipedia pyjokes pyaudio
   ```

## Usage

Run the assistant:

```bash
python main.py
```

Then say a command like:

- "Alexa, play [song name]"
- "Alexa, what time is it?"
- "Alexa, tell me a joke"
- "Alexa, who is [person name]?"

## Project Structure

```
alexa-assistant/
├── main.py
├── requirements.txt
└── README.md
```

## Technologies Used

- Python
- SpeechRecognition
- pyttsx3 (text to speech)
- pywhatkit
- Wikipedia API

## Future Improvements

- Add weather updates
- Add reminders and alarms
- Add a graphical interface

## Author

Made by [Your Name](https://github.com/YOUR-USERNAME)
