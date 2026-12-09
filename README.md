# My First NestJS App

A small NestJS REST API used to demonstrate the basic structure of a NestJS application.

## Features

- NestJS 12 application running on the Express adapter
- TypeScript with strict type checking
- Native ECMAScript modules (ESM)
- `GET /` health-style greeting endpoint
- `GET /hi` JSON greeting endpoint
- Vitest unit and end-to-end tests
- Oxlint and Prettier development tooling

## Requirements

- Node.js 20 or newer
- npm

## Installation

From this directory, install the dependencies:

```bash
npm install
```

## Running the application

```bash
# Start once
npm run start

# Start in watch mode for development
npm run start:dev

# Start with the Node.js debugger enabled
npm run start:debug

# Run the compiled application
npm run start:prod
```

The server listens on port `3000` by default. Set the `PORT` environment variable to use another port:

```bash
# macOS/Linux
PORT=4000 npm run start:dev

# PowerShell
$env:PORT=4000; npm run start:dev
```

## API endpoints

Once the server is running, the base URL is `http://localhost:3000`.

| Method | Path | Response |
| --- | --- | --- |
| `GET` | `/` | `Hello World!` as a plain-text response |
| `GET` | `/hi` | `{ "message": "Hi, I am Joy" }` as JSON |

Examples:

```bash
curl http://localhost:3000/
curl http://localhost:3000/hi
```
### Request flow

1. `src/main.ts` creates a Nest application from `AppModule`.
2. `AppModule` registers `AppController` and `AppService`.
3. `AppController` maps incoming HTTP requests to route handlers.
4. The root route delegates its greeting to `AppService`.
5. Nest serializes each handler's return value into the HTTP response.

The project uses ESM, so local TypeScript imports include the `.js` extension. Keep that convention when adding files or imports.

## Code quality and build commands

```bash
# Format source and test files
npm run format

# Run Oxlint with TypeScript type information
npm run lint

# Compile the application to dist/
npm run build
```