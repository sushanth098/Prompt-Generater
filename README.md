# PromptForge — Desktop Prompt Engineering Lab

A private, offline, ChatGPT/Gemini-style desktop application that runs 100% locally on your machine. No hosting, no accounts, and no internet connection required — it talks directly to your local Ollama instance and is optimized for reasoning models like DeepSeek-R1.

This repository hosts the **compiled desktop launcher (`PromptForge.exe`)** and assets. The underlying application server scripts are distributed separately to keep the source files private.

---

## 🚀 Key Features

* **100% Local & Private**: All your prompt data, workspaces, and chats stay on your own machine.
* **Optimized for DeepSeek R1**: Automatically handles local reasoning tokens and parses thinking blocks.
* **Bento System Diagnostics**: Real-time monitoring of your CPU, RAM, and GPU utilization directly inside the sidebar.
* **Sleek Glassmorphic UI**: High-fidelity dark theme designed for premium desktop user experience.
* **Feedback Integration**: Simple one-click sidebar card to send feedback directly to developers.

---

## 🛠️ System Requirements

Before running the desktop application, you must install the runtime requirements:

1. **Python 3.10+**: Ensure Python is installed and added to your system `PATH`.
2. **Ollama**: Download and run Ollama locally from [ollama.com](https://ollama.com).
3. **Local LLM Model**: Pull the default DeepSeek R1 model:
   ```bash
   ollama pull deepseek-r1:14b
   ```

---

## 📦 Requirements & Dependency Installation

Open your terminal or command prompt and install the required Python packages:

```bash
pip install -r requirements.txt
```

*(This will install the necessary dependencies: `flask`, `requests`, `psutil`, and `pywebview`.)*

---

## ⚙️ Application Setup & Folder Structure

To run the application successfully, make sure your local directory structure is organized as follows:

```
C:\Users\susha\Desktop\
├── PromptForge.exe               # Compiled C# launcher (from this repo)
├── promptforge-web/              # Private application source folder
│   ├── server.py                 # Backend Flask server script
│   ├── run_desktop.py            # Desktop coordinator script
│   ├── logo.ico                  # Application icon asset
│   ├── static/                   # CSS and JavaScript frontend files
│   └── templates/                # HTML template files
```

1. Clone this repository or download `PromptForge.exe` and place it on your Desktop.
2. Ensure your private `promptforge-web` folder is placed next to the executable.
3. Verify that Ollama is active on port `11434`.

---

## 🚀 Launching the App

* Simply double-click the **`PromptForge.exe`** icon on your Desktop.
* The launcher will silently spin up the backend local server on port `5891` and open the custom application window.
* A custom yellow brain-lightbulb icon will represent the running app in your Windows Taskbar and Titlebar!
