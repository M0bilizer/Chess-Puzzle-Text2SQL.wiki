# Introduction

In this page, you're going to find the various frameworks and libraries used in this project. 

# Architecture

# Frontend

The frontend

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

| Module               | Description / Purpose                              |
|----------------------|----------------------------------------------------|
| Sentence Transformer | Find similar demonstration, perform schema masking |
| fastapi              | Backend                                            |
| uvicorn              | Server for Fastapi                                 |
| commentjson          | Remove comments from JSON files                    |