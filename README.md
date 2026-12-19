# Smart Desk Assistant 🚀

### An Intelligent Computer Vision-Based Study Companion

Smart Desk Assistant is a Raspberry Pi-oriented intelligent study companion designed to improve productivity and minimize distractions during study sessions. It integrates computer vision, facial recognition, real-time monitoring, automated hardware feedback, and a web-based dashboard into a unified application.

The system monitors user attention, posture, phone usage, and active applications to identify potential distractions and provide timely feedback.

**Project Status:** Developed and tested locally  
**Role:** Independent Contributor & Project Maintainer  
**Repository:** [Smart Desk Assistant](https://github.com/Asquareeee/Smart-Desk-Assistant)

---

## ✨ Key Features

- **Web-Based Dashboard:** Flask-powered interface for managing users and study sessions.
- **Facial Recognition:** DeepFace-based identity verification and registered-user workflow.
- **Real-Time Focus Monitoring:** Webcam-based monitoring using OpenCV and MediaPipe.
- **Distraction Detection:** Identifies phone usage, head direction, posture warnings, and distracting applications.
- **Automated Hardware Feedback:** LED indicators, buzzer alerts, and water pump control through GPIO.
- **Focus Session Management:** Supports structured focus and break sessions.
- **Event Logging:** Records system events using structured JSONL logs.
- **Session Reports:** Generates readable summaries of study sessions.

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Web Framework | Flask |
| Computer Vision | OpenCV, MediaPipe |
| Facial Recognition | DeepFace |
| Deep Learning | TensorFlow |
| Frontend | HTML, CSS, JavaScript |
| Hardware Integration | Raspberry Pi GPIO, gpiozero |
| Data Logging | JSONL |
| Development Tools | Git, GitHub, VS Code |

## 🏗️ System Architecture

The application follows a modular architecture connecting the web interface, user management, computer vision engine, and hardware feedback components.

```text
                 USER
                   |
                   v
             FLASK WEB UI
                UI.py
                   |
          +--------+--------+
          |                 |
          v                 v
     User Management   Focus Session
     & Face Recognition   Controller
          |                 |
          v                 v
      DeepFace       Computer Vision Engine
                     OpenCV / MediaPipe
                           |
                           v
                  Distraction Detection
                           |
                           v
                    Decision Engine
                           |
             +-------------+-------------+
             |             |             |
             v             v             v
          LED Alerts   Buzzer Alert   Pump Control
             |
             v
       Event Logging
             |
             v
       Session Reports
```

## 📂 Project Structure

```text
Smart-Desk-Assistant/
│
├── docs/
│   └── documents/
│
├── hardware/
│
├── logging/
│   ├── logger.py
│   ├── report_generator.py
│   └── sessionid_helper.py
│
├── models/
│
├── prototype/
│
├── src/
│   ├── environment/
│   ├── face_recognition/
│   │   ├── Identify.py
│   │   ├── User.py
│   │   └── testmain.py
│   │
│   └── main_controller/
│       ├── UI.py
│       └── ui_templates.py
│
├── tests/
│   └── Casey/
│       └── combined_focus_prototype_v5.py
│
├── requirements.txt
├── requirements-hardware.txt
├── .gitignore
└── README.md
```

## ⚙️ Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/Asquareeee/Smart-Desk-Assistant.git
cd Smart-Desk-Assistant
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it on Windows:

```powershell
.\venv\Scripts\Activate.ps1
```

On Linux:

```bash
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

For Raspberry Pi hardware-specific dependencies, refer to `requirements-hardware.txt` and the hardware documentation.

### 4. Run the application

```bash
python src/main_controller/UI.py
```

Open your browser:

```text
http://localhost:5000
```

**Note:** The application is designed primarily for Raspberry Pi hardware. Running it on Windows may require hardware-specific modifications or disabling GPIO-dependent functionality. Camera permissions, model downloads, and operating-system-specific dependencies may also be required.

## 👨‍💻 My Contributions

As an independent contributor and project maintainer, I continued working on the project beyond its initial implementation.

- Explored and understood the existing architecture and integrated software components.
- Worked on local environment configuration and dependency management.
- Independently continued project development, debugging, and testing.
- Worked with Python, Flask, OpenCV, DeepFace, and computer vision components.
- Tested the integration of the web interface, focus-monitoring workflow, logging, and reporting.
- Prepared the project for continued development and public GitHub collaboration.

My focus has been on understanding and extending an integrated computer-vision-based application while strengthening practical skills in Python development, debugging, and system integration.

## 🔮 Future Enhancements

- AI-based personalized productivity recommendations.
- More accurate attention and posture classification.
- Advanced analytics dashboard with visual reports.
- Cloud-based storage and synchronization.
- Improved cross-platform hardware compatibility.
- Enhanced session analytics and productivity tracking.

## 📚 Documentation

For additional technical information, explore:

- [System Architecture](docs/documents/01_architecture.md)
- [Project File Map](docs/documents/02_file_map.md)
- [Distraction Detection Engine](docs/documents/03_distraction_detection_v5.md)
- [Logging and Reports](docs/documents/04_logging_and_reports.md)
- [Tools and Dependencies](docs/documents/05_tools_and_dependencies.md)

## 🙏 Acknowledgements

This repository builds upon an existing Smart Desk Assistant project. Credit and acknowledgement are retained for the original developers and their contributions.