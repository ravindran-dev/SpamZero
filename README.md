# SpamZero - Spam Detection Web Application

A full-stack Machine Learning web application that detects spam messages and emails using Natural Language Processing (NLP) and a Supervised ML pipeline, deployed professionally with React.js + Flask.

## Project Overview

Spam emails and malicious messages pose serious security risks. This project addresses that problem by building an end-to-end AI-powered spam detection system that works on both manual text input and real Gmail inbox messages.

## The system integrates:

- A trained ML model for spam classification

- A RESTful Flask backend for inference

- A modern React.js frontend for user interaction

## Objectives

- Detect spam messages accurately using Machine Learning

- Provide a clean and professional web interface

- Enable real-world email inbox scanning

- Demonstrate practical ML deployment skills

## Machine Learning Approach

- Text Preprocessing: TF-IDF Vectorization

- Model Used: Linear Support Vector Machine (Linear SVC)

- Pipeline:
```bash
Text → TF-IDF → Linear SVM → Prediction
```

- Output Classes:
```bash
SPAM

NOT SPAM
```
The model is trained offline and serialized using pickle, then loaded dynamically by the Flask backend.

## System Architecture
```yaml
React.js (Frontend)
        ↓
REST API (JSON)
        ↓
Flask Backend
        ↓
ML Pipeline (TF-IDF + SVM)
        ↓
Prediction Results
```

# Key Features
🔹 Message Spam Detection

- Paste any message and instantly check if it is spam

🔹 Gmail Inbox Scanning

- Scans recent inbox messages using Gmail API

- Displays only spam messages (noise-free results)

🔹 Professional UI

- Left panel: Detection input

- Right panel: Results display

- Loader-enabled buttons

- Responsive layout

🔹 Real Deployment Workflow

- Backend API integration

- Model inference via HTTP requests

- Proper error handling and logging

## Tech Stack
### Frontend

- React.js

- CSS (Custom styling)

- Fetch / Axios for API calls

### Backend

- Flask

- Flask-CORS

- Gmail API

### Machine Learning

- Python

- Scikit-learn

- TF-IDF Vectorizer

- Linear SVM

### Tools

- Jupyter Notebook (Model Training)

- Pickle (Model Serialization)

- Git & GitHub

## project structure
```yaml
Project1/
│
├── backend/
│   ├── app.py
│   ├── spam_model.pkl
│   ├── credentials.json
│   ├── token.json
│
├── my-app/
│   ├── public/
│   │   └── logo.png
│   ├── src/
│   │   ├── App.js
│   │   ├── App.css
│   │   └── index.js
│
├── model_training.ipynb
└── README.md
```

## Installation & Setup
🔹 Backend Setup

```bash
cd backend
pip install flask flask-cors scikit-learn google-api-python-client
python app.py
```
Backend runs on:
```bash
http://localhost:5000
```
🔹 Frontend Setup
```bash
cd my-app
npm install
npm start
```

Frontend runs on:
```bash
http://localhost:3000
```
## Sample Output

### Manual Message Scan:
```bash
Prediction: SPAM
```

### Inbox Scan Output:
```bash
From: LinkedIn Job Alerts
Message: Apply now for high-paying jobs...
```
## Model Performance

- High accuracy on benchmark spam datasets

- Robust against common spam patterns

- Fast inference suitable for real-time usage

## Challenges Addressed

- ML model serialization compatibility

- Gmail API OAuth handling

- CORS and frontend-backend communication

- UI responsiveness and UX refinement

## Future Enhancements

- Spam probability score

- PDF/CSV export of scan results

- Dark mode UI

- Cloud deployment (AWS / Render)

- Deep learning models (LSTM / Transformers)
## Screenshot
<img width="1864" height="969" alt="image" src="https://github.com/user-attachments/assets/78e010d0-5727-4d59-97fc-67004272097f" />

<!-- about-the-author:start -->

<br />

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=120&section=header&text=About%20the%20Author&fontSize=30&fontColor=ffffff&fontAlignY=65&animation=fadeIn" width="100%" alt="About the Author" />

<a href="https://github.com/ravindran-dev">
  <img src="https://avatars.githubusercontent.com/ravindran-dev?size=220" width="110" alt="Ravindran S" />
</a>

<h3>Ravindran S</h3>

<a href="https://github.com/ravindran-dev">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=16&duration=2800&pause=900&color=7F3FF2&center=true&vCenter=true&width=520&height=32&lines=AI+%26+ML+Engineer;Linux+%26+Systems+Builder;Full-Stack+Developer;Edge+AI+%C2%B7+Wayland+%C2%B7+Rust" alt="AI & ML Engineer · Linux & Systems Builder · Full-Stack Developer" />
</a>

<p>
  <img src="https://img.shields.io/badge/B.E.%20CSE%20(AI%20%26%20ML)-Chennai%20Institute%20of%20Technology-7F3FF2?style=flat-square" alt="B.E. CSE (AI & ML), Chennai Institute of Technology" />
  <img src="https://img.shields.io/badge/Based%20in-Chennai%2C%20India-1f2937?style=flat-square" alt="Chennai, India" />
</p>

<sub>I build keyboard-first Linux desktops, small and fast edge-AI models, and full-stack products that run where people need them.</sub>

<br /><br />

<table>
  <tr>
    <td align="center" width="25%"><img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Animals/Penguin.png" width="36" alt="" /><br /><b>Linux &amp; Systems</b><br /><sub>Wayland desktops, Arch tooling, kernel-level security</sub></td>
    <td align="center" width="25%"><img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Hand%20gestures/Brain.png" width="36" alt="" /><br /><b>Edge AI &amp; ML</b><br /><sub>Sub-1 GFLOP vision models, local LLM agents</sub></td>
    <td align="center" width="25%"><img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Laptop.png" width="36" alt="" /><br /><b>Full-Stack</b><br /><sub>FastAPI, TypeScript and Next.js, native Kotlin</sub></td>
    <td align="center" width="25%"><img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Keyboard.png" width="36" alt="" /><br /><b>R NVIM</b><br /><sub>A fast, keyboard-first Neovim setup</sub></td>
  </tr>
</table>

<br />

<img src="https://skillicons.dev/icons?i=py,cpp,rust,go,ts,react,fastapi,pytorch,linux,arch,docker,aws&theme=dark" alt="Python, C++, Rust, Go, TypeScript, React, FastAPI, PyTorch, Linux, Arch, Docker, AWS" />

<br /><br />

<a href="https://ravindran-dev.github.io"><img src="https://img.shields.io/badge/Portfolio-ravindran--dev.github.io-7F3FF2?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>
<a href="https://github.com/ravindran-dev"><img src="https://img.shields.io/badge/GitHub-ravindran--dev-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
<a href="https://www.linkedin.com/in/ravindran-s-982702327"><img src="https://img.shields.io/badge/LinkedIn-Ravindran%20S-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<br />
<a href="https://leetcode.com/u/ravindrans_dev/"><img src="https://img.shields.io/badge/LeetCode-ravindrans__dev-FFA116?style=for-the-badge&logo=leetcode&logoColor=111111" alt="LeetCode" /></a>
<a href="https://stackoverflow.com/users/32134462/ravindran-s"><img src="https://img.shields.io/badge/Stack%20Overflow-Ravindran%20S-F58025?style=for-the-badge&logo=stackoverflow&logoColor=white" alt="Stack Overflow" /></a>
<a href="mailto:ravindrans.dev@gmail.com"><img src="https://img.shields.io/badge/Email-ravindrans.dev%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>

<br /><br />

<a href="https://github.com/ravindran-dev"><img src="https://img.shields.io/github/followers/ravindran-dev?label=Follow%20%40ravindran-dev&style=social" alt="Follow @ravindran-dev" /></a>

<sub>If this project helped you, a star on the repo means a lot.</sub>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=90&section=footer" width="100%" alt="" />

</div>

<!-- about-the-author:end -->
