Secure Real-Time Chat Application
A full-stack chat application with end-to-end message encryption, real-time communication, and JWT-based authentication.


Project Overview
This is a secure chat platform that allows users to communicate in real-time through direct messages. All messages are encrypted using AES-256 encryption before being stored in the database, ensuring data privacy and security.

Key Features:

User authentication with JWT tokens
Real-time messaging via WebSockets
1-to-1 chat support
AES-256 message encryption
Online/offline status tracking
Typing indicators
Message history
Read receipts



Tech Stack
Backend

Framework: Django 4.2.7
API: Django REST Framework
Authentication: SimpleJWT (JSON Web Tokens)
Real-time: Django Channels + WebSockets
Database: MySQL 8.0
Cache/Broker: Redis 7.0
Encryption: Cryptography library (Fernet/AES-256)
Server: Daphne (ASGI)

Frontend

Framework: React 18
Routing: React Router DOM
HTTP Client: Axios
WebSocket: Native WebSocket API
State Management: Context API + Hooks
Build Tool: Vite

 System Architecture
┌─────────────────┐
│  React Client   │
│  - Auth UI      │
│  - Chat UI      │
│  - WebSocket    │
└────────┬────────┘
         │ HTTPS/WSS
┌────────┴────────┐
│ Django Backend  │
│  - REST API     │
│  - JWT Auth     │
│  - Channels     │
│  - Encryption   │
└────────┬────────┘
         │
┌────────┴────────┐
│  MySQL + Redis  │
│  (Encrypted)    │
└─────────────────┘

Data Flow:

User logs in → Receives JWT tokens
Connects to WebSocket with token
Sends message → Encrypted with AES-256
Stored in database (encrypted)
Broadcast to room members (decrypted)
Recipients receive in real-time

 Security Features
Authentication

JWT Tokens: Stateless authentication with access (60 min) and refresh tokens (7 days)
Password Hashing: PBKDF2 algorithm via Django
Token Rotation: New tokens generated on refresh
Token Blacklisting: Logout invalidates refresh tokens
CORS Protection: Configured for secure cross-origin requests

Encryption

Algorithm: AES-256 (Fernet symmetric encryption)
Scope: All messages encrypted before database storage
Key Management: Encryption key stored in environment variables
Transport Security: WebSocket Secure (WSS) in production

How it works:

Plain text message: "Hello World"
Encrypted in database: "gAAAAABh5K3L9x..."
Decrypted when retrieved for display

WebSocket Security

JWT token validation on connection
Room membership verification
User isolation (only see authorized rooms)

 Setup Instructions
Prerequisites

Python 3.10+
Django
MySQL 8.0
Redis 7.0



 How Encryption Works

1. Message Sent: User types "Hello World"
2. Encryption: Backend encrypts with AES-256 using Fernet
   - Plain: `"Hello World"`
   - Encrypted: `"gAAAAABh5K3L9x..."`
3. Storage:   Encrypted text saved to database
4. Retrieval: Message decrypted when fetched
5. Display: Plain text shown to authorized users

Encryption Key Management:
- Generated once using cryptography library
- Stored in environment variables (never in code)
- Same key used for all messages (symmetric encryption)
- Server-side encryption (not client-side E2E)

 How Authentication Works

1. Registration/Login: User provides credentials
2. Token Generation: Backend creates two JWT tokens:
   -Access Token: Short-lived (60 min) - for API requests
   - Refresh Token:* Long-lived (7 days) - to get new access tokens
3. Token Storage: Frontend stores in localStorage
4. API Requests: Access token sent in Authorization header
5. Token Refresh: When access expires, refresh token gets new access token
6. Logout: Refresh token blacklisted, localStorage cleared

    Project Structure
```
project-root/
├── backend/
│   ├── accounts/          # User authentication
│   ├── chat/              # Chat rooms & messages
│   ├── backend/           # Settings & routing
│   ├── manage.py
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── components/    # React components
│   │   ├── context/       # State management
│   │   ├── pages/         # Route pages
│   │   └── utils/         # Helper functions
│   ├── package.json
│   └── vite.config.js
└── 



Hosted live ulr : https://frontend-company-task-i3ch.vercel.app/
GitHub repository link : https://github.com/Kalyanialla/BACKEND_COMPANY_TASK3

video link : https://screenapp.io/app/v/u_H5apCNsA