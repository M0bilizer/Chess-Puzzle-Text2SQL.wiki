# Introduction

This page is about running the application without Docker. Please do not try to run without Docker, it is quite tedious and you will need to install a lot of system dependencies. This page will be rather brief and incomplete as it is not the recommended method to run the application.

## What you need to know

You need to know how to install system requirements, dependencies, and how application runs in the desktop.

## Prerequisite

You will need these:
- Python 3.9
  - You will also need the `uv` package manager.
- Node.js 22
  - You will also need the `bun` package manager.
- Java 17
  - You will also need the `gradle` build system.

# Running the Application

Okay, now you'll need to run each application (frontend, backend, microservice, ngnix) one-by-one.

## Start frontend

1. Set up the environment variables
- In the root folder of the frontend (../frontend/), there is a `.env-sample`, create a copy called `.env` in the same location
- Put missing values with variables of your own.

2. Install packages
- In the root folder of the frontend (../frontend/), run
[source,bash]
```
bun install
```

3. Run the application
- If you want to run the application in dev mode, do
[source, bash]
```
bun dev
```
- If you want to preview the application in production mode, do
[source, bash]
```
bun run build
bun run preview
```

## Start backend

1. Set up the environment variables
- In the root folder of the backend (../backend/), there is a `.env-sample`, create a copy called `.env` in the same location
- Put missing values with variables of your own.

2. Install libraries
- In the root folder of the frontend (../backend/), run
[source,bash]
```
./gradlew wrapper
./gradlew clean build
```

3. Run the application
- If you want to run the application in dev mode, do
[source, bash]
```
./gradlew run
```
- If you want to preview the application in production mode, do
[source, bash]
```
./gradlew build
```

## Start microservice

1. Continue
- There is not environment variables to set up.

2. Install packages
- In the root folder of the microservice (../microservice/), run
[source,bash]
```
uv venv venv
```

- Afterward, Windows user should run this:
[source, bash]
```
.\venv\Scripts\activate
```

- Mac or Linux should run this instead:
[source, bash]
```
source venv/bin/activate
```
3. Run the application
- If you want to run the application in dev mode, do
[source, bash]
```
uvicorn main:app --reload
```
- If you want to preview the application in production mode, do
[source, bash]
```
uvicorn main:app --host 0.0.0.0 --port 8000
```

