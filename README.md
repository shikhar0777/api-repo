# HOPEO AI — Intelligent Recovery Support Platform

**Glow With Hope. Every Step Forward Matters.**

HOPEO AI is an AI-powered recovery support platform designed to make personalized, accessible, and empathetic recovery guidance available through intelligent conversational technology.

The platform combines conversational artificial intelligence, real-time voice interaction, and recovery-focused response mechanisms to create an accessible digital support experience for individuals navigating substance use recovery.

Developed as a **BeSmart Hackathon project**, HOPEO AI explores how emerging AI technologies can contribute to substance abuse prevention, recovery awareness, and accessible digital support.

The project aligns with **United Nations Sustainable Development Goal 3.5**, which focuses on strengthening the prevention and treatment of substance abuse.

---

## Project Overview

| Category | Details |
|---|---|
| Project | HOPEO AI |
| Domain | Artificial Intelligence / Healthcare Technology |
| Project Type | Hackathon Project |
| Event | BeSmart Hackathon |
| Frontend | React, Vite |
| Backend | Python, FastAPI |
| AI Integration | OpenAI API |
| Voice Technology | OpenAI Realtime API |
| Communication | WebRTC |
| Styling | Tailwind CSS |
| License | MIT |

---

## The Problem

Recovery from substance use challenges can involve emotional, psychological, and social difficulties. Access to consistent support, particularly between professional appointments or rehabilitation sessions, can be challenging.

Traditional digital resources often lack the conversational flexibility and accessibility needed to provide an interactive support experience.

HOPEO AI addresses this challenge by exploring an AI-driven approach to recovery support that makes conversational assistance accessible through both text and voice interfaces.

## The Solution

HOPEO AI provides a specialized conversational AI experience designed around recovery-oriented interactions.

Rather than functioning as a general-purpose chatbot, the platform uses domain-specific AI instructions and safety constraints to prioritize conversations related to recovery, emotional encouragement, and substance abuse prevention.

Users can interact with the platform through:

- **AI Text Conversations:** Interactive, recovery-focused conversations.
- **Real-Time Voice Assistance:** Natural voice interactions powered by the OpenAI Realtime API.
- **Context-Aware Responses:** AI-generated responses tailored to user input.
- **Safety-Oriented Interaction:** Domain-specific behavioral constraints designed to keep conversations within the platform's intended scope.

HOPEO AI is intended as a supplemental digital support resource, not a replacement for professional healthcare or rehabilitation services.

---

## Core Features

### 1. Specialized Conversational AI

A domain-specific AI assistant designed for recovery-oriented conversations.

- Recovery-focused conversational responses.
- Personalized interaction based on user input.
- Specialized system instructions and response constraints.
- Reduced off-topic responses through domain-specific guardrails.
- Supportive and empathetic conversational experiences.

### 2. Real-Time Voice AI

Voice interaction is implemented using the OpenAI Realtime API and WebRTC.

- Browser-based microphone interaction.
- Real-time audio streaming.
- Low-latency conversational communication.
- Voice Activity Detection (VAD).
- Natural conversational interruptions.
- Direct browser-to-AI audio communication.

### 3. Intelligent Text Communication

The platform supports conventional text-based interaction through a REST API.

- Asynchronous HTTP requests.
- Structured JSON communication.
- AI-generated responses.
- React-based conversational interface.
- FastAPI-powered backend processing.

### 4. Responsible AI and Safety

HOPEO AI incorporates domain-specific behavioral constraints to support responsible AI interaction.

- Recovery-oriented conversational boundaries.
- Restrictions against medical prescriptions.
- Separation of digital support from professional medical treatment.
- Safety-conscious response behavior.

---

## System Architecture

HOPEO AI follows a decoupled full-stack architecture that separates the user interface, application backend, and AI communication infrastructure.

```text
                 USER
                   |
                   v
          +-------------------+
          |   React Frontend  |
          |                   |
          | Chat Interface    |
          | Voice Interface   |
          +-------------------+
                   |
          +--------+---------+
          |                  |
          v                  v
     TEXT CHAT           VOICE CHAT
          |                  |
       REST API             WebRTC
          |                  |
          v                  v
     +----------------------------+
     |       FastAPI Backend      |
     |                            |
     | API Routing                |
     | AI Integration             |
     | Configuration              |
     | Secure Session Credentials |
     +----------------------------+
                   |
                   v
          +-------------------+
          |    OpenAI API     |
          |                   |
          | Conversational AI |
          | Realtime Voice    |
          +-------------------+
                   |
                   v
             AI RESPONSE
                   |
                   v
             USER INTERFACE
```

### Architecture Components

| Component | Responsibility |
|---|---|
| React Frontend | User interface and interaction management |
| FastAPI Backend | API routing and application logic |
| OpenAI API | AI-powered conversational processing |
| OpenAI Realtime API | Real-time voice interaction |
| WebRTC | Browser-based real-time audio communication |
| SDP | WebRTC session negotiation |
| Vite | Frontend development and build tooling |

---

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React, JavaScript, Vite |
| Styling | Tailwind CSS |
| Backend | Python, FastAPI |
| AI Integration | OpenAI API |
| Voice AI | OpenAI Realtime API |
| Communication | WebRTC, SDP |
| API Architecture | REST, JSON, HTTP |
| Dependency Management | Poetry, NPM |

---

## Real-Time Voice Architecture

One of the central technical components of HOPEO AI is its WebRTC-based voice integration.

Instead of routing continuous audio through the application backend, the system uses a session-based connection between the browser and OpenAI's Realtime infrastructure.

### Communication Workflow

1. The browser captures microphone input.
2. The frontend generates a WebRTC session offer.
3. The backend securely facilitates access to short-lived session credentials.
4. An SDP offer/answer exchange establishes the connection.
5. Audio is streamed directly between the browser and the AI service.
6. The AI generates conversational audio responses in real time.

This architecture reduces backend audio-processing overhead and supports more responsive voice interactions.

---

## API Reference

### Text Chat Endpoint

| Property | Description |
|---|---|
| Method | `POST` |
| Endpoint | `/chat` |
| Content Type | `application/json` |

**Request:**

```json
{
  "message": "I need some encouragement today."
}
```

**Response:**

```json
{
  "reply": "Every step forward matters. Reaching out is a positive step."
}
```

*Example response for documentation purposes.*

### Voice Communication

The voice module uses WebRTC and SDP-based session negotiation to establish real-time audio communication with the OpenAI Realtime API.

The backend facilitates secure session initialization, while the browser handles the real-time audio connection.

---

## Project Structure

```text
HopeoAI/
│
├── backend/
│   └── FastAPI application
│
├── chatbot/
│   └── Conversational AI components
│
├── frontend/
│   └── React application
│
├── .gitignore
├── LICENSE
├── HOPEO MARK.webp
├── HOPEO.png
└── README.md
```

*Directory descriptions are conceptual; refer to the source files for implementation details.*

---

## Getting Started

### Prerequisites

- Python 3.11+
- Poetry
- Node.js and NPM
- Git
- OpenAI API key

### 1. Clone the Repository

```bash
git clone https://github.com/Shikhar-ii/HopeoAI.git

cd HopeoAI
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Create the environment configuration:

```bash
cp .env.example .env
```

Configure your OpenAI API key in the `.env` file.

Install dependencies:

```bash
poetry install
```

Start the backend server:

```bash
poetry run uvicorn app.main:app --reload --port 8000
```

### 3. Frontend Setup

Open a separate terminal:

```bash
cd HopeoAI/frontend
```

Create the frontend environment configuration:

```bash
cp .env.example .env.development
```

Configure the backend URL:

```env
VITE_API_URL=http://localhost:8000
```

Install dependencies:

```bash
npm install
```

Start the frontend:

```bash
npm run dev
```

The frontend and backend should now be running locally.

---

## Social Impact

### United Nations Sustainable Development Goal 3.5

HOPEO AI aligns with **SDG 3.5: Strengthen the prevention and treatment of substance abuse**, including narcotic drug abuse and harmful use of alcohol.

The project explores the potential of artificial intelligence to:

- Improve accessibility to digital recovery support.
- Encourage recovery-oriented conversations.
- Expand access to interactive support technologies.
- Promote responsible applications of AI in behavioral health.
- Explore the role of conversational AI in substance abuse prevention and recovery awareness.

### Responsible Use

HOPEO AI is a supplemental digital support platform. It does not provide clinical diagnoses, prescribe medication, or replace licensed healthcare professionals, therapists, rehabilitation programs, or emergency services.

---

## Project Development

Developed as part of the **BeSmart Hackathon**, HOPEO AI explores the intersection of artificial intelligence, healthcare technology, and social impact.

The project demonstrates an application of:

- Conversational artificial intelligence.
- Full-stack software engineering.
- Real-time voice communication.
- API integration.
- Human-computer interaction.
- Responsible AI development.

---

## License

This project is distributed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

<p align="center">

### HOPEO AI

**Glow With Hope. Every Step Forward Matters.**

*Technology with purpose. Intelligence with empathy.*

</p>
