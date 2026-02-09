# Architecture Overview

ExpenseTracker follows a client–server architecture.

## High-Level Flow
Frontend (React) communicates with Backend (Node + Express) using REST APIs.  
Backend interacts with MongoDB for data storage.

## Frontend
- Built using React
- Context API for global state
- Modular components
- Tailwind CSS for UI styling

## Backend
- Express-based REST APIs
- JWT authentication
- Centralized error handling
