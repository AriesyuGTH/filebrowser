# File Browser - Gemini Development Guide

This document provides a guide for developers working on File Browser, with instructions on how to build, run, and contribute to the project.

## Project Overview

File Browser is a web-based file manager that allows users to manage files and folders on a server. It provides a web interface to upload, download, delete, preview, and edit files.

The project consists of two main components:

*   **Backend:** A Go application that serves the web interface and handles all file operations. It uses the Cobra library for the command-line interface and the Storm toolkit (which uses BoltDB) for database storage.
*   **Frontend:** A Vue.js application that provides the user interface. It is built using `pnpm` and Vite.

## Building and Running

The project uses a `Makefile` to automate common development tasks.

### Building the Project

To build the entire project (both frontend and backend), run the following command:

```bash
make build
```

This will first build the frontend application and then the backend Go binary.

### Running the Project

To run the File Browser server, you can execute the compiled binary:

```bash
./filebrowser
```

By default, the server will be available at `http://localhost:8080`.

### Running in Development Mode

For frontend development, you can run the Vite development server:

```bash
cd frontend
pnpm dev
```

This will start a hot-reloading development server for the Vue.js application.

## Testing

To run all tests (both frontend and backend), use the following command:

```bash
make test
```

### Backend Tests

To run only the backend tests, use:

```bash
make test-backend
```

### Frontend Tests

To run only the frontend tests, use:

```bash
make test-frontend
```

## Linting

To lint the entire project (both frontend and backend), run:

```bash
make lint
```

### Backend Linting

To lint only the backend Go code, use:

```bash
make lint-backend
```

### Frontend Linting

To lint only the frontend TypeScript/Vue code, use:

```bash
make lint-frontend
```

## Development Conventions

*   **Commits:** Commit messages should follow the Conventional Commits specification. A script is provided to help with this: `./scripts/commitlint.sh`
*   **Code Formatting:**
    *   Go code is formatted using `goimports`. You can format the code by running: `make fmt`
    *   Frontend code is formatted using Prettier.
*   **Dependencies:**
    *   Backend dependencies are managed with Go modules.
    *   Frontend dependencies are managed with `pnpm`.
*   **Contributing:** Before contributing, please read the `CONTRIBUTING.md` file for guidelines.
