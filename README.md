# Collaborative Code Editor

A real-time collaborative code editor built for learning and experimentation with modern distributed systems and collaborative technologies.

## Project Purpose

This project was created to understand how real-time collaborative applications like Google Docs work internally.

The main goal was to explore and learn:

- Real-time multi-user collaboration
- CRDT-based synchronization using Yjs
- WebSocket communication
- Shared editor state management
- Monaco Editor integration
- User awareness and presence system
- Distributed state synchronization

## Features

- Multiple users can edit code simultaneously
- Real-time synchronization between connected users
- Live user awareness/presence tracking
- Monaco Editor integration
- Shared collaborative editing using Yjs
- Socket-based communication architecture

## Tech Stack

### Frontend
- React.js
- Monaco Editor
- Yjs
- y-monaco
- Tailwind CSS

### Backend
- Node.js
- Socket.IO
- y-socket.io

## Learning Objectives

This project helped in understanding:

- How collaborative editors work internally
- Conflict-free replicated data types (CRDTs)
- Real-time event synchronization
- Shared document models
- WebSocket-based communication
- Multi-user state consistency

## Project Structure

```bash
DOCKERAWS/
│
├── frontend/
│
└── backend/
```

## Future Improvements

- Dockerization
- Deployment on cloud infrastructure
- Authentication system
- Room-based collaboration
- Persistent document storage
- Syntax-aware collaboration features
- Code execution support
- File management system
