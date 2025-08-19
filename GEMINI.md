# File Browser

## Project Overview

File Browser is a web-based file manager that provides a file managing interface within a specified directory. It can be used to upload, delete, preview, and edit files. The project is written in Go with a Vue.js frontend.

The backend is a Go application, with the main package being `github.com/filebrowser/filebrowser/v2`. The entry point is `main.go`, which executes the `cmd.Execute()` function. The backend dependencies are listed in the `go.mod` file.

The frontend is a Vue.js application located in the `frontend` directory. The `package.json` file lists the frontend dependencies and scripts.

## Building and Running

The project uses a `Makefile` to automate common tasks.

### Build

To build the project, run:

```bash
make build
```

This command will build both the frontend and the backend.

### Test

To run the tests, use:

```bash
make test
```

This command will run tests for both the frontend and the backend.

### Lint

To lint the project, run:

```bash
make lint
```

This command will lint both the frontend and the backend.

### Development Server

To run the development server for the documentation website, use:

```bash
make site-serve
```

This will serve the website at `http://localhost:8000`.

## Development Conventions

The project uses `golangci-lint` for backend linting and `eslint` for frontend linting.

To format the Go code, run:

```bash
make fmt
```

To lint commit messages, run:

```bash
make lint-commits
```
