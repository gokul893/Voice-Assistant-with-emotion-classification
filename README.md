# Voice Assistant with Face Recognition and Emotion Classification

This is an intelligent, multi-modal voice assistant built in Python. [cite_start]It enhances the standard user interface by first authenticating the user with **facial recognition** and then personalizing the interaction by detecting their **real-time emotion**[cite: 10, 20, 24]. [cite_start]The assistant's responses and initial greeting are tailored to the user's detected emotional state, such as "happy," "sad," or "neutral" [cite: 26, 73, 411-420].

[cite_start]The primary motivation for the project is to create a more natural and secure human-computer interface, which can be especially useful for assisting physically challenged individuals in accessing computer systems[cite: 3].

## 🚀 Core Features

* [cite_start]**Secure Authentication:** Before the main assistant launches, the system uses a webcam to recognize the user and validate them against a local database of authorized faces [cite: 70, 238, 1113-1117].
* [cite_start]**Real-time Emotion Classification:** Using the `DeepFace` library, the system analyzes the authorized user's facial expression to determine their current emotion (e.g., happy, sad, neutral, fear, surprise)[cite: 72, 239, 260, 406].
* **Personalized Responses:** The assistant's initial greeting is dynamic and adapts to the user's detected emotion. [cite_start]For example, it may say "Looks like you are happy today sir" or "Why you are sad sir" to create a more empathetic interaction [cite: 26, 73, 411-420].
* [cite_start]**Full-Fledged Voice Commands:** The assistant can perform a wide range of tasks[cite: 241], including:
    * [cite_start]Searching Google, Wikipedia, and YouTube[cite: 247, 475, 491, 495].
    * [cite_start]Sending emails and WhatsApp messages[cite: 249, 250, 499].
    * [cite_start]Reading the latest news by category (business, health, sports, etc.)[cite: 245, 519].
    * [cite_start]Controlling the system (e.g., adjusting volume, opening/closing apps, taking screenshots, locking the window)[cite: 253, 255, 643, 679, 693, 698].
    * [cite_start]Telling jokes, checking weather, performing calculations, and playing a "Rock, Paper, Scissors" game[cite: 251, 523, 539, 582, 590].

## ⚙️ How It Works (Workflow)

The system's logic prioritizes authentication and emotional context before launching the main assistant functions.

1.  **Startup & Face Detection:** The user starts the program. [cite_start]The webcam is activated, and OpenCV's **Haar Cascade Classifier** scans the video feed to detect the presence of a face[cite: 167, 170, 283, 394].
2.  [cite_start]**User Authentication:** The detected face is processed by the `face_recognition` library and compared against the pre-encoded images stored in the local `authorized_persons/` directory [cite: 238, 1113-1117].
3.  [cite_start]**Emotion Classification:** If the user is successfully authorized, their face is immediately analyzed by the **DeepFace** library to classify their dominant emotion[cite: 231, 239, 406].
4.  **Voice Assistant Launch:** The main voice assistant module is triggered. [cite_start]Its first spoken output is the personalized greeting based on the emotion detected in the previous step [cite: 231, 411-420].
5.  [cite_start]**Command Loop:** The assistant then enters its standard listening loop, waiting for the user to give it a voice command[cite: 236, 472].

## 🛠️ Technology Stack

This project integrates computer vision, deep learning, and speech processing using the following key technologies:

| Category | Technology | Purpose |
| :--- | :--- | :--- |
| **Core** | [cite_start]Python [cite: 10, 209] | Main programming language. |
| **Computer Vision** | [cite_start]OpenCV [cite: 14, 210] | Capturing and processing the webcam feed. |
| **Face/Emotion ML** | [cite_start]DeepFace [cite: 14, 211, 260] | Core library for emotion classification and face analysis. |
| **Face Recognition** | [cite_start]`face_recognition` [cite: 257] | Authenticating users against the authorized database. |
| **Face Detection** | [cite_start]Haar Cascades [cite: 282] | Initial, fast detection of faces in the frame. |
| **Speech-to-Text** | [cite_start]`speech_recognition` [cite: 242, 365] | Converting the user's voice commands into text. |
| **Text-to-Speech** | [cite_start]`pyttsx3` [cite: 242, 363] | Converting the assistant's text responses to voice. |
| **GUI** | [cite_start]Tkinter [cite: 243, 707] | Displaying the introductory splash screen/GIF. |
| **Automation** | [cite_start]`pyautogui`, `pynput` [cite: 253, 256, 381] | Controlling the keyboard/mouse to open apps, control volume, etc. |
| **Web Services** | [cite_start]`pywhatkit`, `yagmail`, News API [cite: 245, 248, 249, 377] | Sending WhatsApp messages, emails, and fetching news. |

## 🔮 Future Enhancements

As outlined in the project report, future improvements could include:

* [cite_start]**Improved Accuracy:** Enhancing the accuracy of the facial recognition and emotion classification models[cite: 3415].
* [cite_start]**Executable File:** Converting the project into a standalone executable file (`.exe`) for use on other machines without a Python environment[cite: 3417].
* [cite_start]**Vocal Emotion Recognition:** Adding NLP capabilities to detect emotion from the *user's voice* in addition to their facial expression[cite: 3418].
* [cite_start]**AR/VR Integration:** Integrating the system with augmented or virtual reality environments[cite: 3419, 3420].
