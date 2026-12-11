# Task 32: Identifying APIs for To-Do List App with Express.js

## Assignment Objective

Identify, plan, and document the RESTful backend APIs required for a To-Do List application using Express.js, building on the React.js To-Do List frontend covered in previous classes.

> **Note:** This assignment focuses solely on API planning and documentation. It does **not** include an actual Express.js server implementation or frontend code.

## Overview of API Planning

The planned backend exposes a RESTful interface centered around the `/api/tasks` resource using JSON for requests and responses. Each task object includes server-managed metadata (`id`, `createdAt`, `updatedAt`) alongside client-supplied fields (`title`, `description`, `completed`).

### Identified API Operations

| Operation | HTTP Method | Endpoint | Purpose |
| :--- | :--- | :--- | :--- |
| Create Task | `POST` | `/api/tasks` | Create a new task with a unique server-generated ID |
| Retrieve All Tasks | `GET` | `/api/tasks` | Fetch all stored tasks (returns `[]` if empty) |
| Retrieve Specific Task | `GET` | `/api/tasks/:id` | Fetch a single task by its unique ID |
| Update Task | `PATCH` | `/api/tasks/:id` | Partially update a task (e.g., toggle `completed` or edit text) |
| Delete Task | `DELETE` | `/api/tasks/:id` | Remove a task by its unique ID |

### CRUD Operations Overview

- **Create (`POST /api/tasks`)**: Adds a new task and returns `201 Created`.
- **Read (`GET /api/tasks`, `GET /api/tasks/:id`)**: Retrieves all tasks or a specific task by ID and returns `200 OK`.
- **Update (`PATCH /api/tasks/:id`)**: Updates one or more fields of an existing task and returns `200 OK`.
- **Delete (`DELETE /api/tasks/:id`)**: Deletes a task by ID and returns `200 OK`.

## Project Deliverables

- `Task_32_ToDo_API_Documentation.md` — Complete API planning and design documentation in Markdown format.
- `Task_32_ToDo_API_Documentation.docx` — Formatted Word document ready for submission or import into Google Docs.
- `README.md` — Project overview and summary of deliverables.

## How to View the Documentation

- Open `Task_32_ToDo_API_Documentation.md` in VS Code, GitHub, or any Markdown viewer.
- Open `Task_32_ToDo_API_Documentation.docx` in Microsoft Word, LibreOffice Writer, or upload it to Google Drive / Google Docs.
