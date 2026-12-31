# KirikNudi
# KirikNudi (ಕಿರಿಕ್ ನುಡಿ)

### Every voice. Every language. Understood.

**KirikNudi** is a real-time, AI-powered multilingual subtitle platform designed to help people understand video content spoken in languages they do not know.

It aims to generate translated subtitles directly from accessible video audio, allowing viewers to understand content even when subtitles in their preferred language are unavailable.

The initial version will focus on translating **Kannada and Hindi speech into English subtitles** through an independent Google Chrome extension.

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [The Problem](#2-the-problem)
3. [Our Solution](#3-our-solution)
4. [How KirikNudi Works](#4-how-kiriknudi-works)
5. [Key Features](#5-key-features)
6. [Technology Stack](#6-technology-stack)
7. [System Architecture](#7-system-architecture)
8. [Project Structure](#8-project-structure)
9. [Supported Languages](#9-supported-languages)
10. [Development Roadmap](#10-development-roadmap)
11. [Installation and Setup](#11-installation-and-setup)
12. [Environment Variables](#12-environment-variables)
13. [Testing and Evaluation](#13-testing-and-evaluation)
14. [Technical Challenges](#14-technical-challenges)
15. [Privacy and Security](#15-privacy-and-security)
16. [Limitations](#16-limitations)
17. [Future Enhancements](#17-future-enhancements)
18. [Contributing](#18-contributing)
19. [License](#19-license)

---

## 1. Introduction

Language should not be a barrier to accessing digital content.

Millions of videos are available online in different languages. However, viewers often struggle to understand content when subtitles in their preferred language are missing or unavailable.

For example:

Imagine someone wants to watch a Kannada movie but does not understand Kannada. The video has no English subtitles, and finding an alternative version with subtitles is difficult.

**KirikNudi aims to solve this problem.**

It will work as an independent browser extension that captures accessible audio from a video, processes the speech using AI, translates it and displays the translated subtitles over the video.

The goal is to make multilingual video consumption easier without requiring modifications to the video platform itself.

### Project Information

| Attribute | Details |
|---|---|
| Project Name | KirikNudi |
| Native Name | ಕಿರಿಕ್ ನುಡಿ |
| Product Type | Browser-based software product |
| Category | Full-Stack Development with AI Integration |
| Primary Platform | Google Chrome |
| Initial Input Languages | Kannada and Hindi |
| Initial Output Language | English |
| Frontend | React + TypeScript |
| Backend | Node.js |
| Communication | WebSockets |
| Speech Recognition | Whisper / IndicConformer (under evaluation) |
| Translation | IndicTrans2 / suitable translation service (under evaluation) |
| Database | PostgreSQL (if required for persistent settings) |
| Development Duration | 3–6 months |

---

## 2. The Problem

Existing video platforms do not always provide subtitles in every language.

Viewers may encounter several problems:

- Videos without subtitles.
- Subtitles available only in the original language.
- Missing English translations for regional-language content.
- Incorrect automatically generated captions.
- Poorly translated subtitles.
- Captions that appear late or become unsynchronised with the video.

These problems make it difficult for viewers to follow conversations and understand the content.

### An additional problem: Subtitle synchronisation

Generating translated text is only part of the challenge.

A subtitle system must also display the translated text at the appropriate moment.

Some external captioning solutions may introduce noticeable delays, display large chunks of text after a speaker finishes or gradually lose synchronisation.

KirikNudi will therefore focus on two important aspects:

1. **Language accessibility:** Generating translated subtitles when suitable subtitles are unavailable.
2. **Real-time synchronisation:** Displaying subtitles as close as possible to the corresponding spoken dialogue.

---

## 3. Our Solution

KirikNudi will provide an independent Chrome extension that generates translated subtitles using AI-powered speech recognition and machine translation.

The extension will operate separately from the video website.

It will not modify the streaming platform's backend, source code or official subtitle system.

### Example Scenario

**Input:**
- Video language: Kannada
- Viewer understands: English
- Available English subtitles: No

**KirikNudi output:**
- Captures accessible Kannada audio.
- Recognises Kannada speech.
- Converts the speech into text.
- Translates the text into English.
- Displays English subtitles over the playing video.

The same initial pipeline will support Hindi-to-English translation.

---

## 4. How KirikNudi Works

The proposed workflow:

1. The user opens a video on a supported website.
2. The user activates the KirikNudi extension.
3. The user selects the spoken language and preferred subtitle language.
4. The extension requests permission to capture accessible tab audio.
5. Captured audio is processed into manageable chunks.
6. Audio chunks are transmitted to the backend through WebSockets.
7. The speech recognition component converts speech into text.
8. The translation component translates the recognised dialogue.
9. The backend returns translated text and timing information.
10. The extension renders subtitles over the video.

### Processing Pipeline

```text
              VIDEO PLAYBACK
                    |
                    v
           CHROME EXTENSION
                    |
                    v
             AUDIO CAPTURE
                    |
                    v
            AUDIO PROCESSING
                    |
                    v
             WEBSOCKET API
                    |
                    v
          SPEECH RECOGNITION
                    |
                    v
           TEXT TRANSCRIPTION
                    |
                    v
              TRANSLATION
                    |
                    v
          SUBTITLE GENERATION
                    |
                    v
           SUBTITLE RENDERING
                    |
                    v
          TRANSLATED CAPTIONS
```

---

## 5. Key Features

The following features are planned for development.

### 5.1 Real-Time Audio Capture

Capture accessible audio from the active browser tab after explicit user interaction.

Responsibilities:

- Request necessary browser permissions.
- Capture tab audio.
- Process audio into suitable chunks.
- Preserve normal audio playback.
- Handle capture errors.

### 5.2 AI-Powered Speech Recognition

Convert spoken dialogue into text.

Initial language support:

- Kannada
- Hindi

Candidate technologies:

- OpenAI Whisper
- faster-whisper
- AI4Bharat IndicConformer

The final model will be selected after evaluating accuracy, processing speed and language performance.

### 5.3 Language Detection

Identify the language being spoken.

The first version may allow users to select Kannada or Hindi manually.

Automatic language detection is planned as a future enhancement.

### 5.4 Machine Translation

Translate recognised speech into the viewer's preferred language.

Initial translation direction:

- Kannada → English
- Hindi → English

Candidate technology:

- IndicTrans2
- Suitable hosted translation services

### 5.5 Live Subtitle Overlay

Display translated subtitles directly over the video.

Planned capabilities:

- Readable subtitle text.
- Short conversational phrases.
- Adjustable font size.
- Subtitle positioning.
- Background and text customisation.
- Fullscreen compatibility where technically supported.

### 5.6 Subtitle Synchronisation

Maintain an appropriate relationship between the video timeline and generated subtitles.

The system should handle:

- Subtitle timestamps.
- Delayed transcription results.
- Pause and resume.
- Video seeking.
- Buffering.
- Outdated subtitles.
- Accumulating timing drift.

### 5.7 Playback Controls

Users should be able to:

- Start subtitle generation.
- Stop subtitle generation.
- Pause processing.
- Resume processing.
- Change subtitle settings.

---

## 6. Technology Stack

The following technologies are proposed for the project.

### Frontend and Browser Extension

| Technology | Purpose |
|---|---|
| React.js | Extension interface |
| TypeScript | Type-safe development |
| Vite | Frontend development and bundling |
| Chrome Manifest V3 | Extension architecture |
| Chrome Tab Capture API | Capturing accessible tab audio |
| Web Audio API | Audio processing and playback routing |
| CSS | Subtitle and interface styling |

### Backend

| Technology | Purpose |
|---|---|
| Node.js | Backend runtime |
| Express.js | HTTP API |
| TypeScript | Backend development |
| WebSockets (`ws`) | Real-time communication |
| Zod | Input validation (planned) |

### AI and Language Processing

| Technology | Purpose |
|---|---|
| Whisper / faster-whisper | Speech recognition candidates |
| AI4Bharat IndicConformer | Indian-language ASR candidate |
| IndicTrans2 | Translation candidate |
| Python | Running or integrating selected AI models, if required |

### Database

| Technology | Purpose |
|---|---|
| PostgreSQL | Persistent application data |
| Prisma | Database ORM, if adopted |

A database is not essential for the first audio-processing prototype. It can be integrated when persistent user settings or other data need to be stored.

### Development and Testing

| Tool | Purpose |
|---|---|
| Git | Version control |
| GitHub | Repository hosting |
| VS Code | Code editor |
| Docker | Containerisation |
| Postman | API testing |
| Vitest | Unit testing |
| Playwright | Browser testing |
| Chrome DevTools | Debugging |

---

## 7. System Architecture

KirikNudi will initially use a modular architecture with separate browser-extension and backend applications.

### Layer 1: Browser Extension

Responsible for:

- User interface.
- Audio capture.
- Extension permissions.
- Subtitle overlay.
- Video playback event handling.

### Layer 2: Communication Layer

Responsible for:

- WebSocket connections.
- Audio transmission.
- Transcription responses.
- Translation responses.
- Connection recovery.

### Layer 3: Speech Recognition Layer

Responsible for:

- Audio processing.
- Speech recognition.
- Text generation.
- Timestamp generation.

### Layer 4: Translation Layer

Responsible for:

- Translating recognised text.
- Handling language pairs.
- Returning translated text.

### Layer 5: Subtitle Rendering Layer

Responsible for:

- Managing subtitle timing.
- Displaying translated text.
- Clearing expired subtitles.
- Synchronising captions with video playback.

---

## 8. Project Structure

```text
KirikNudi/
│
├── apps/
│   │
│   ├── extension/
│   │   ├── public/
│   │   │   └── icons/
│   │   │
│   │   └── src/
│   │       ├── background/
│   │       ├── content/
│   │       ├── popup/
│   │       │   └── components/
│   │       ├── audio/
│   │       ├── subtitle/
│   │       ├── services/
│   │       └── types/
│   │
│   └── backend/
│       └── src/
│           ├── config/
│           ├── modules/
│           │   ├── audio/
│           │   ├── transcription/
│           │   ├── translation/
│           │   └── subtitles/
│           │
│           ├── websocket/
│           ├── providers/
│           ├── middleware/
│           └── utils/
│
├── packages/
│   ├── shared-types/
│   │   └── src/
│   │
│   └── shared-utils/
│       └── src/
│
├── database/
│   └── migrations/
│
├── tests/
│   ├── extension/
│   ├── backend/
│   └── integration/
│
├── docs/
│
├── .env.example
├── .gitignore
└── README.md
```

### Directory Responsibilities

**apps/extension**

Contains the Chrome extension, popup interface, audio capture logic and subtitle rendering components.

**apps/backend**

Contains the Node.js backend, WebSocket server, audio-processing orchestration and AI integrations.

**packages/shared-types**

Contains TypeScript types shared between the extension and backend.

**packages/shared-utils**

Contains reusable utility functions.

**database**

Contains database schemas and migration files when database integration is introduced.

**tests**

Contains unit, integration and browser tests.

**docs**

Contains technical documentation, architecture decisions and development notes.

---

## 9. Supported Languages

### Initial MVP

| Input Language | Output Language | Status |
|---|---|---|
| Kannada | English | Planned |
| Hindi | English | Planned |

### Future Language Support

Potential additions:

- Tamil
- Telugu
- Malayalam
- Marathi
- Bengali
- Other Indian and international languages.

Language support will depend on the availability and performance of suitable speech recognition and translation models.

---

## 10. Development Roadmap

The proposed development period is 3–6 months.

| Phase | Development Task | Estimated Duration |
|---|---|---|
| 1 | Project setup and extension architecture | 1–2 weeks |
| 2 | Browser audio capture | 2–3 weeks |
| 3 | Backend and WebSocket integration | 2–3 weeks |
| 4 | Speech recognition | 2–3 weeks |
| 5 | Translation integration | 2–3 weeks |
| 6 | Subtitle overlay and timing | 3–5 weeks |
| 7 | Testing and optimisation | 2–4 weeks |
| 8 | Final documentation and deployment | 1–2 weeks |

The timeline is indicative and may change depending on model performance and integration challenges.

### Milestone 1: Extension Setup

- Create the Chrome extension.
- Configure Manifest V3.
- Build the initial popup.
- Load the extension in Chrome.

### Milestone 2: Audio Capture

- Implement user-initiated tab audio capture.
- Test audio continuity.
- Process audio chunks.
- Verify playback remains audible.

### Milestone 3: Backend Communication

- Create the Node.js backend.
- Establish WebSocket communication.
- Send test audio chunks.
- Receive test responses.

### Milestone 4: AI Integration

- Integrate speech recognition.
- Test Kannada and Hindi.
- Integrate translation.
- Evaluate transcription and translation quality.

### Milestone 5: Subtitle Rendering

- Build the independent subtitle overlay.
- Display translated phrases.
- Implement timestamp handling.
- Test pause, resume and seeking.

### Milestone 6: Optimisation

- Measure latency.
- Reduce unnecessary processing delays.
- Evaluate subtitle drift.
- Test different speech conditions.
- Prepare the final demonstration.

---

## 11. Installation and Setup

### Prerequisites

Install the following before development:

- Node.js (LTS version)
- npm
- Git
- Google Chrome
- Visual Studio Code

Verify installations:

```bash
node --version
npm --version
git --version
```

### Clone the Repository

```bash
git clone https://github.com/YOUR_GITHUB_USERNAME/KirikNudi.git

cd KirikNudi
```

### Open in VS Code

```bash
code .
```

### Development Status

The repository is currently being initialised.

The extension and backend package configurations, dependencies and development scripts will be added incrementally.

Once implemented, their individual setup instructions will be documented in:

- `apps/extension/README.md`
- `apps/backend/README.md`

Do not assume the project can be started with `npm run dev` until the corresponding package scripts have been created.

---

## 12. Environment Variables

API keys and sensitive configuration must be stored in environment variables.

An example configuration may eventually include:

```env
# Backend
PORT=5000
NODE_ENV=development

# WebSocket
WS_PORT=5001

# Database
DATABASE_URL=

# AI Provider
AI_PROVIDER=

# Speech Recognition
ASR_PROVIDER=

# Translation
TRANSLATION_PROVIDER=

# API Keys
OPENAI_API_KEY=
```

The actual variables will depend on the selected AI providers and deployment architecture.

**Security rules:**

- Never commit real API keys.
- Never expose backend API keys inside the Chrome extension.
- Keep `.env` files out of Git.
- Commit only `.env.example` with placeholder values.

---

## 13. Testing and Evaluation

KirikNudi will be evaluated using real video and audio samples that the developers are permitted to process.

### Test Scenarios

1. Clear Kannada speech.
2. Clear Hindi speech.
3. Fast conversations.
4. Multiple speakers.
5. Background music.
6. Regional accents.
7. Mixed-language dialogue.
8. Pause and resume.
9. Video seeking.
10. Buffering and connection interruptions.

### Evaluation Metrics

| Metric | Purpose |
|---|---|
| Word Error Rate (WER) | Measures speech recognition errors |
| Translation Quality | Evaluates meaning preservation |
| Audio-to-Subtitle Latency | Measures processing delay |
| Subtitle Timing Error | Measures caption timing accuracy |
| Timing Drift | Evaluates long-term synchronisation |
| Playback Continuity | Checks whether audio remains audible |

### Performance Goal

The initial engineering target is to investigate whether subtitles can appear within approximately one second of speech.

This is an ambitious target, not a guaranteed performance result.

Both latency and accuracy must be measured before claiming the system meets this objective.

---

## 14. Technical Challenges

Some of the major engineering challenges include:

- Capturing audio from browser tabs reliably.
- Maintaining normal video playback during audio capture.
- Processing continuous audio efficiently.
- Supporting Indian languages accurately.
- Translating incomplete conversational phrases.
- Minimising audio-to-subtitle latency.
- Maintaining subtitle synchronisation.
- Handling video seeking and buffering.
- Managing WebSocket disconnections.
- Avoiding unnecessary audio retention.

These challenges will be addressed incrementally through testing and performance evaluation.

---

## 15. Privacy and Security

KirikNudi is intended to process audio only after the user explicitly activates the extension and grants the necessary permissions.

Privacy considerations include:

- User-controlled audio capture.
- Clear start and stop controls.
- Secure communication between extension and backend.
- Secure API-key management.
- Minimal audio retention.
- No permanent audio storage by default.
- Transparent disclosure of any external AI processing.

The implementation will also follow applicable browser policies and the terms of supported video services.

---

## 16. Limitations

The initial version will have certain limitations:

- Not every video website permits accessible tab-audio capture.
- DRM-protected content may prevent audio access.
- Browser permissions and website restrictions may affect compatibility.
- Speech recognition may struggle with background music and unclear dialogue.
- Translation may not preserve every cultural expression.
- Network-based inference may introduce delays.
- Low latency and high contextual accuracy can sometimes conflict.

KirikNudi will initially focus on permitted testing environments, rather than promising compatibility with every streaming platform.

---

## 17. Future Enhancements

After completing the MVP, potential enhancements include:

- Automatic language detection.
- Additional Indian languages.
- Multiple output languages.
- Improved contextual translation.
- Better handling of multiple speakers.
- Subtitle history.
- Subtitle export.
- Personalised subtitle appearance.
- Improved timing and drift correction.
- More supported video platforms, subject to technical and legal feasibility.
- Improved accessibility features.

---

## 18. Contributing

KirikNudi is currently under development.

Contributions, suggestions and technical feedback are welcome.

For development contributions:

1. Fork the repository.
2. Create a feature branch.
3. Implement the proposed change.
4. Test the implementation.
5. Submit a pull request with a clear description.

Example:

```bash
git checkout -b feature/audio-capture

git add .

git commit -m "Implement browser audio capture"

git push origin feature/audio-capture
```

---

## 19. License

The project's licensing terms have not yet been finalised.

A suitable open-source or proprietary licence will be selected before public distribution.

---

## Project Vision

KirikNudi aims to make video content more accessible by reducing the language barrier between creators and viewers.

The project combines browser engineering, real-time communication, speech recognition, machine translation and subtitle synchronisation into a practical software product.

**The vision is simple:**

A viewer should not have to miss a story simply because they do not understand the language in which it is told.

### KirikNudi — Every voice. Every language. Understood.