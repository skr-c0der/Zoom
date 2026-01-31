# Zoom Clone

A high-quality video calling application designed to connect people seamlessly. This project features a robust backend and a responsive frontend, implementing real-time communication features like video calls, chat, and more.

## Features

-   **Landing Page**: A visually appealing landing page to welcome users.
-   **Authentication**: Secure Sign Up and Login functionality.
-   **Video Calls**: Real-time video meetings using WebRTC.
-   **Chat**: Integrated chat functionality during video calls.
-   **Dashboard**: A user-friendly dashboard to join or start meetings.
-   **Permissions**: Handles Microphone and Audio permissions gracefully.

## Tech Stack

-   **Frontend**: React, Socket.io-client
-   **Backend**: Node.js, Express, Socket.io, MongoDB
-   **Real-time Communication**: WebRTC, Socket.io

## Screenshots

### Landing Page
*"Connect with your loved Ones" - A modern and sleek landing page.*
![Landing Page](assets/landing_page.png)

### Sign Up / Authentication
*Secure user registration page.*
![Sign Up](assets/signup_page.png)

### Home Dashboard
*Join meetings easily with a meeting code.*
![Home Dashboard](assets/home_dashboard.png)

### Video Meeting & Chat
*Real-time video conferencing with integrated chat.*
![Video Chat](assets/video_chat_1.png)

*Seamless communication experience.*
![Video Interface](assets/video_chat_2.png)

## Getting Started

### Prerequisites

-   Node.js installed
-   MongoDB installed (or a MongoDB Atlas URI)

### Installation

1.  Clone the repository:
    ```bash
    git clone https://github.com/skr-c0der/Zoom.git
    ```

2.  **Backend Setup**:
    ```bash
    cd backend
    npm install
    # Create a .env file if necessary or configure environment variables
    npm run dev
    ```

3.  **Frontend Setup**:
    ```bash
    cd frontend
    npm install
    npm start
    ```

## Socket.io & Audio Permissions

This application utilizes **Socket.io** for signaling to establish Peer-to-Peer connections for video calls.
-   **WebSocket**: Ensures low-latency communication for chat and signaling.
-   **Audio/Video Permissions**: The application explicitly requests user permission to access the Microphone and Camera to ensure a secure and private meeting environment. Users must allow these permissions for the video call features to function correctly.
