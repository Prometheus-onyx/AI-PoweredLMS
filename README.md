# AI-Powered Learning Management System

This project contains an AI-powered Learning Management System consisting of a Python FastAPI backend and a React frontend. It relies on Ollama to provide local language model capabilities for creating an adaptive learning experience.

## Prerequisites

Before running the application, make sure you have the following installed:
- [Python 3.8+](https://www.python.org/downloads/)
- [Node.js & npm](https://nodejs.org/)
- [Ollama](https://ollama.com/)

## 1. Start Ollama

The backend AI integrations require Ollama to be running locally with the `neural-chat` model.

1. Install Ollama if you haven't already.
2. Open a terminal and download the required model:
   ```bash
   ollama pull neural-chat
   ```
3. Ensure the Ollama background service is running on your system (typically runs automatically on startup if you've installed it via the desktop app, or start it manually using `ollama serve`).

## 2. Run the Backend

The backend runs on Python, leveraging FastAPI for the API endpoints and web-sockets.

1. Open a terminal and navigate to the project's `backend` directory:
   ```bash
   cd backend
   ```
2. *(Optional but recommended)* Create and activate a virtual environment:
   ```bash
   # On macOS/Linux
   python3 -m venv venv
   source venv/bin/activate
   
   # On Windows
   # python -m venv venv
   # venv\Scripts\activate
   ```
3. Install the required Python dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Start the backend server. It defaults to running on port 8000, which the frontend expects:
   ```bash
   uvicorn main:app --reload
   ```

## 3. Run the Frontend

The front end is built with React. 

1. Open a new terminal and navigate to the `frontend` directory:
   ```bash
   cd frontend
   ```
2. Install the Node.js dependencies:
   ```bash
   npm install
   ```
3. Start the React development server:
   ```bash
   npm start
   ```

Once the frontend compiles, it will automatically open your default browser to `http://localhost:3000`. The frontend requests will be proxied to your local backend at `http://localhost:8000`.

Enjoy your AI-powered learning environment!