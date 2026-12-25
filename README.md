
# SHakTi
### Women's Safety, Rights & Digital Awareness Platform

**Know Your Rights. Stay Aware. Stay Empowered.**

SHakTi is a web-based awareness platform designed to make women's safety information, legal-rights guidance, and digital safety resources more accessible.

The platform brings together educational resources on constitutional rights, emergency support, cyber safety, legal assistance, and workplace safety in one place.

## Overview

SHakTi focuses on improving awareness through accessible information and interactive learning.

The interface supports English and Tamil language switching.

## Key Features

| Module | Description |
|---|---|
| Know Your Rights | Learn about constitutional rights and protections. |
| Emergency Help | Explore emergency helplines and support resources. |
| Cyber Safety | Understand online threats and digital safety practices. |
| Legal Support | Access introductory legal information and official resources. |
| Workplace Safety | Learn about workplace rights and POSH-related awareness. |
| Quiz & Survey | Test awareness and submit survey responses. |
| Contact & Feedback | Send feedback through the platform. |

## Technology Stack

**Frontend**
- HTML5
- CSS3
- JavaScript

**Backend**
- Node.js
- Express.js

**Other tools and packages**
- CORS
- dotenv

## Project Structure

```text
SHakTi/
│
├── backend/
│   ├── server.js
│   ├── package.json
│   ├── package-lock.json
│   └── README.md
│
├── index.html
├── rights.html
├── emergency.html
├── cyber-safety.html
├── legal-support.html
├── workplace.html
├── quiz.html
│
├── style.css
├── app.js
└── quiz.js
```

## Getting Started

### Prerequisites

- Node.js
- npm
- A modern web browser

### Installation

1. Clone the repository:

```bash
git clone https://github.com/sammm777-web/SHakTi.git
```

2. Navigate to the backend directory:

```bash
cd SHakTi/backend
```

3. Install dependencies:

```bash
npm install
```

4. Start the server:

```bash
npm start
```

5. Open the application:

```text
http://localhost:5000
```

## Backend API

The Express backend currently provides the following endpoints:

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/health` | Check backend availability |
| POST | `/api/quiz` | Save quiz results |
| POST | `/api/survey` | Save survey responses |
| POST | `/api/feedback` | Save user feedback |

Submitted records are stored as JSON files in the backend's data directory.

## Project Goals

- Improve awareness of women's rights and protections.
- Encourage digital safety awareness.
- Make emergency and legal support information easier to discover.
- Provide an interactive learning experience.
- Support access to information in English and Tamil.

## Important Note

SHakTi is an educational awareness project. Its content is not a substitute for professional legal advice or emergency services.

Users should verify legal information and contact appropriate official authorities when necessary.

## Future Improvements

- Improved accessibility and multilingual coverage.
- Enhanced data protection and secure storage.
- Better validation and testing of backend services.
- Additional verified support resources.
- Deployment and broader usability testing.

## Author

**Samyuktha**

GitHub: [@sammm777-web](https://github.com/sammm777-web)

---

*Built to make safety awareness and essential information more accessible.*
