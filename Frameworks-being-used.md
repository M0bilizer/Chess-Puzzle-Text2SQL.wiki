# Introduction

In this page, you're going to find the various frameworks and libraries used in this project. 

# Architecture

The architecture going to be important to know the various component and what role they play.

```
                                                           ┌──────────────┐    
                                                           │              │    
                                                          /│ Microservice │    
                                                        // │              │    
                                                       /   └──────────────┘    
                                                     //                        
                                                    /                          
               ┌────────────┐      ┌───────────────┐       ┌──────────────────┐
┌───────┐      │            │      │               │       │                  │
│ Users │──────│  Frontend  │──────│   Backend     │───────│ External LLM API │
└───────┘      │            │      │               │       │                  │
               └────────────┘      └───────────────┘       └──────────────────┘
                                                    \                          
                                                     \\                        
                                                       \   ┌──────────┐        
                                                        \\ │          │        
                                                          \│ Database │        
                                                           │          │        
                                                           └──────────┘        
```

- *Frontend*: The website interface where users can view and play chess puzzles.

- *Backend*: Manages Text2SQL process and executes SQL queries on the database. It also orchestrates the microservice and external LLM API.

- *Microservice*: Supports the Text2SQL functionality by finding similar demonstrations.

- *External LLM API*: Handles the inference tasks.

- *Database*: Stores all chess puzzle data. Many thanks to lichess.org for providing their open database.

# Frontend

The frontend is a **Sveltekit** project using *Typescript* as the programming language. It utilises `bun` as the package manager!

| Packages                    | Description / Purpose                              |
| --------------------------- | -------------------------------------------------- |
| Sveltekit                   | Framework                                          |
| bun                         | Package Manager                                    |
| @skeletonlabs/skeleton@next | UI Components                                      |
| @zerodevx/svelte-toast      | Custom Svelte Toast                                |
| svelte-chess                | Chess component                                    |
| svelte-chessground          | Static Chess component                             |
| unplugin-icons              | Icon components                                    |
| @iconify-json/fa6-solid     | FontAwesome 6 Solid Icons (through unplugin-icons) |
| Express                     | Node.js server                                     |
| tailwind                    | css classes                                        |
| prettier                    | Code formatter                                     |
| eslint                      | Linter                                             |

# Backend

The backend is a **Spring** project that uses *Kotlin*. It utilizes `Gradle` as the build tool!

| Gradle Dependency                                        | Description / Purpose             |
|----------------------------------------------------------|-----------------------------------|
| io.ktor:ktor-client-core                                 | Http Client                       |
| io.ktor:ktor-serialization-kotlinx-json                  | Preferred JSON Parsing            |
| com.google.code.gson:gson                                | Alternative JSON Parsing          |
| com.github.jsqlparser:jsqlparser                         | Checking SQL Statement            |
| io.github.oshai:kotlin-logging-jvm                       | Logging                           |
| io.strikt:strikt-core                                    | Assertion                         |
| io.mockk:mockk                                           | Mocking                           |
| com.h2database:h2                                        | In-memory database for test cases |

# Microservice

The microservice is a **FastAPI** project. It utilizes `uv` as package manager.

| Module               | Description / Purpose                              |
|----------------------|----------------------------------------------------|
| Sentence Transformer | Find similar demonstration, perform schema masking |
| fastapi              | Backend                                            |
| uvicorn              | Server for Fastapi                                 |
| commentjson          | Remove comments from JSON files                    |