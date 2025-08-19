# System Patterns

This document describes the system architecture and key technical decisions for the File Browser project.

## Architecture

The system follows a client-server architecture. The backend is a monolithic Go application that serves a RESTful API. The frontend is a single-page application (SPA) built with Vue.js.

## Key Decisions

- **Backend:** Go was chosen for its performance and concurrency features.
- **Frontend:** Vue.js was chosen for its simplicity and ease of use.
- **Database:** A simple key-value store is used for storing user information and settings.
