
# Campus Notice Board

A simple Node.js HTTP API that provides a central place for students to read campus club notices.

## Features

- GET /notices - Returns all available campus club notices.
- GET /health - Checks whether the server is running.
- Returns JSON responses.
- Uses Node.js built-in HTTP module.

## Tech Stack

- Node.js
- JavaScript
- Node.js HTTP module
- Node.js built-in test runner

## Project Structure

```text
repo-rescue-keerthana9944/
├── docs/
│   ├── PRD.md
│   └── PROBLEM_STATEMENT.md
├── src/
│   └── server.js
├── tests/
│   └── notices.test.js
├── .env.example
├── .gitignore
├── package.json
├── package-lock.json
└── README.md
```

## Prerequisites

- Node.js 18 or later
- npm
- Git

## Installation

1. Clone the repository:

   git clone https://github.com/keerthana9944/repo-rescue-keerthana9944.git

2. Navigate to the project directory:

   cd repo-rescue-keerthana9944

3. Install dependencies:

   npm install

## Environment Configuration

The application uses the PORT environment variable.

By default, the server runs on port 3000.

You can optionally configure PORT in your local environment.

The `.env.example` file is provided as a reference for environment variable names. The application currently reads PORT directly from the process environment.

Never commit your actual `.env` file or secret values.

## Running the Application

Start the server using:

npm start

The server will run at:

http://localhost:3000

## API Endpoints

### 1. Get All Notices

GET /notices

Returns all available campus club notices in JSON format.

### 2. Health Check

GET /health

Returns:

{
  "status": "ok"
}

### 3. Invalid Routes

Requests to unsupported routes return a 404 Not Found response.

## Running Tests

Run the automated tests using:

npm test

The project uses Node.js's built-in test runner.

## Documentation

- [Problem Statement](docs/PROBLEM_STATEMENT.md)
- [Product Requirements Document](docs/PRD.md)

## License

MIT
