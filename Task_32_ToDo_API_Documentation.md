# Task 32 - Identifying APIs for To-Do List App with Express.js

## 1. Assignment Title

**Identifying APIs for To-Do List App with Express.js**

---

## 2. Introduction and Objective

In the previous classes, we built the frontend of a To-Do List application using React.js. While a React frontend can manage tasks temporarily in component state or browser `localStorage`, real-world web applications need a backend server so that data can be stored centrally, validated properly, and accessed across sessions.

The objective of this assignment is to identify, plan, and document the RESTful APIs required for the To-Do List application using Express.js. Instead of writing the server code right now, this document focuses on designing the endpoints, HTTP methods, request and response formats, status codes, CRUD mapping, and potential implementation challenges before moving to actual backend development.

---

## 3. Overview of the To-Do List API Structure

A To-Do List application revolves around one primary resource: **tasks**. Following REST (Representational State Transfer) conventions, the API uses noun-based, plural endpoint paths (`/api/tasks`) and standard HTTP methods (`POST`, `GET`, `PATCH`, `DELETE`) to indicate what action should be performed on that resource.

### Base Path and Data Format

- **Base Resource Path:** `/api/tasks`
- **Data Exchange Format:** JSON (`Content-Type: application/json`)

### Task Data Structure

Every task object handled by the API follows a consistent JSON structure:

```json
{
  "id": "b7e2c1a4-9f3d-4c8a-8e12-4a5b6c7d8e9f",
  "title": "Complete assignment",
  "description": "Finish the API planning task",
  "completed": false,
  "createdAt": "2026-12-11T10:00:00.000Z",
  "updatedAt": "2026-12-11T10:00:00.000Z"
}
```

### Client-Supplied vs. Server-Generated Fields

To keep the data reliable and prevent clients from tampering with system metadata, fields are divided between the client and the server:

| Field | Type | Supplied By | Description |
| :--- | :--- | :--- | :--- |
| `id` | String | Server | Unique identifier generated when the task is created. |
| `title` | String | Client | Short name of the task (required when creating a task). |
| `description` | String | Client | Extra details about the task (optional; defaults to `""` if omitted). |
| `completed` | Boolean | Client / Server | Completion status of the task (`false` by default on creation; updated by the client). |
| `createdAt` | String (ISO 8601) | Server | Timestamp recording when the task was created. |
| `updatedAt` | String (ISO 8601) | Server | Timestamp recording when the task was last modified. |

---

## 4. Identified API Endpoints

The table below summarizes all five REST APIs identified for the To-Do List application:

| Operation | HTTP Method | Endpoint URL | Purpose | Success Status |
| :--- | :--- | :--- | :--- | :--- |
| Create Task | `POST` | `/api/tasks` | Add a new task to the list | `201 Created` |
| Get All Tasks | `GET` | `/api/tasks` | Retrieve all saved tasks | `200 OK` |
| Get Specific Task | `GET` | `/api/tasks/:id` | Retrieve a single task by its ID | `200 OK` |
| Update Task | `PATCH` | `/api/tasks/:id` | Partially update an existing task | `200 OK` |
| Delete Task | `DELETE` | `/api/tasks/:id` | Remove a task by its ID | `200 OK` |

---

## 5. Detailed API Explanations

### A. Create a New Task

- **API Purpose:** Creates a new task in the To-Do List and returns the newly created task object with its server-generated ID and timestamps.
- **Endpoint URL:** `/api/tasks`
- **HTTP Method:** `POST`
- **Expected Request Body:**
  A JSON object containing `title` (required, non-empty string), `description` (optional string), and `completed` (optional boolean, defaults to `false`).

#### How a New Task Is Created and Unique ID Generation

When the client sends a `POST` request to `/api/tasks`, the Express.js route handler validates that `title` is present and not just whitespace. It then builds the complete task object on the server, setting `completed` to `false` (unless explicitly provided) and generating `createdAt` and `updatedAt` timestamps.

To ensure every task can be uniquely referenced later, the server generates a unique `id`. In Node.js/Express.js, a clean way to do this is using the built-in `crypto.randomUUID()` function (or the `uuid` package), which produces a universally unique string such as `"b7e2c1a4-9f3d-4c8a-8e12-4a5b6c7d8e9f"`. Using a UUID avoids ID collisions and prevents exposing predictable sequential numbers like `1, 2, 3`. (If a database like MongoDB is added later, the database can generate `_id` automatically.)

#### Example JSON Request

```json
{
  "title": "Complete assignment",
  "description": "Finish the API planning task"
}
```

#### Expected Successful HTTP Status Code

`201 Created`

#### Example Successful JSON Response

```json
{
  "message": "Task created successfully",
  "task": {
    "id": "b7e2c1a4-9f3d-4c8a-8e12-4a5b6c7d8e9f",
    "title": "Complete assignment",
    "description": "Finish the API planning task",
    "completed": false,
    "createdAt": "2026-12-11T10:00:00.000Z",
    "updatedAt": "2026-12-11T10:00:00.000Z"
  }
}
```

#### Possible Error Status Codes and Example Error Responses

- **`400 Bad Request`:** Returned when `title` is missing, empty, or not a string, or when `completed` is not a boolean.

```json
{
  "error": "Validation Error",
  "message": "Task title is required and must be a non-empty string."
}
```

- **`500 Internal Server Error`:** Returned if an unexpected failure occurs while saving the task.

```json
{
  "error": "Internal Server Error",
  "message": "Unable to create task. Please try again later."
}
```

#### Reasoning Behind Choosing the Endpoint and Method

In REST design, `POST` is the standard HTTP method for creating a new resource on the server, and it is not idempotent (sending the same request twice creates two separate tasks). The endpoint `/api/tasks` represents the collection of tasks, so posting to the collection naturally means adding a new item to it. Returning `201 Created` accurately informs the client that a new resource was created.

---

### B. Retrieve All Tasks

- **API Purpose:** Fetches the complete list of all tasks currently stored on the server so the frontend can display them.
- **Endpoint URL:** `/api/tasks`
- **HTTP Method:** `GET`
- **Expected Request Body:** None (`GET` requests do not carry a request body).

#### How All Saved Tasks Are Retrieved and Empty List Behaviour

When the client sends a `GET` request to `/api/tasks`, the server reads all stored tasks from its data store (for example, an in-memory array, a JSON file, or a database) and returns them as a JSON array along with a count.

If no tasks have been created yet (or all tasks have been deleted), the server still responds with **`200 OK`** and an empty array (`"tasks": []`, `"count": 0`). It should **not** return `404 Not Found` because the `/api/tasks` collection itself exists—it simply contains zero items at the moment.

#### Example Request

```text
GET /api/tasks
```

#### Expected Successful HTTP Status Code

`200 OK`

#### Example Successful JSON Response (Multiple Tasks)

```json
{
  "count": 2,
  "tasks": [
    {
      "id": "b7e2c1a4-9f3d-4c8a-8e12-4a5b6c7d8e9f",
      "title": "Complete assignment",
      "description": "Finish the API planning task",
      "completed": false,
      "createdAt": "2026-12-11T10:00:00.000Z",
      "updatedAt": "2026-12-11T10:00:00.000Z"
    },
    {
      "id": "c9a1d2e3-4b5c-4d6e-9f01-2a3b4c5d6e7f",
      "title": "Revise Express.js routing",
      "description": "Review route parameters and middleware",
      "completed": true,
      "createdAt": "2026-12-11T10:15:00.000Z",
      "updatedAt": "2026-12-11T11:00:00.000Z"
    }
  ]
}
```

#### Example Successful JSON Response (No Tasks)

```json
{
  "count": 0,
  "tasks": []
}
```

#### Possible Error Status Codes and Example Error Response

- **`500 Internal Server Error`:** Returned if the server fails to read from the data store.

```json
{
  "error": "Internal Server Error",
  "message": "Failed to retrieve tasks."
}
```

#### Reasoning Behind Choosing the Endpoint and Method

`GET` is the standard, safe, and read-only HTTP method used to retrieve data without modifying server state. Targeting `/api/tasks` indicates that the client wants the entire collection of tasks rather than a single item.

---

### C. Retrieve a Specific Task

- **API Purpose:** Fetches the details of a single task using its unique identifier (`id`).
- **Endpoint URL:** `/api/tasks/:id`
- **HTTP Method:** `GET`
- **Expected Request Body:** None (`:id` is passed as a URL route parameter).

#### How a Specific Task Is Retrieved

In Express.js, `:id` is a dynamic route parameter accessible via `req.params.id`. When a request arrives at `/api/tasks/b7e2c1a4-9f3d-4c8a-8e12-4a5b6c7d8e9f`, the server searches the stored tasks for a matching `id`. If a match is found, the server returns that task object; if no match exists, it returns a `404 Not Found` error.

#### Example Request

```text
GET /api/tasks/b7e2c1a4-9f3d-4c8a-8e12-4a5b6c7d8e9f
```

#### Expected Successful HTTP Status Code

`200 OK`

#### Example Successful JSON Response

```json
{
  "task": {
    "id": "b7e2c1a4-9f3d-4c8a-8e12-4a5b6c7d8e9f",
    "title": "Complete assignment",
    "description": "Finish the API planning task",
    "completed": false,
    "createdAt": "2026-12-11T10:00:00.000Z",
    "updatedAt": "2026-12-11T10:00:00.000Z"
  }
}
```

#### Possible Error Status Codes and Example Error Responses

- **`404 Not Found`:** Returned when no task matches the provided `:id`.

```json
{
  "error": "Not Found",
  "message": "Task with ID 'b7e2c1a4-9f3d-4c8a-8e12-4a5b6c7d8e9f' was not found."
}
```

- **`400 Bad Request`:** Returned if the `:id` format is invalid (for example, when using a database that requires a specific ID format).

```json
{
  "error": "Bad Request",
  "message": "Invalid task ID format."
}
```

#### Reasoning Behind Choosing the Endpoint and Method

Using `/api/tasks/:id` follows RESTful hierarchical naming: `/api/tasks` is the collection, and `/:id` identifies one specific resource inside that collection. `GET` is used because the operation only reads data and does not alter anything on the server.

---

### D. Update an Existing Task

- **API Purpose:** Updates one or more fields of an existing task (such as marking it completed or editing its title or description) and returns the updated task.
- **Endpoint URL:** `/api/tasks/:id`
- **HTTP Method:** `PATCH`
- **Expected Request Body:**
  A JSON object containing at least one updatable field (`title`, `description`, or `completed`). Server-managed fields (`id`, `createdAt`) cannot be modified by the client.

#### Why `PATCH` Instead of `PUT`?

Between `PUT` and `PATCH`, **`PATCH` is the better choice** for a To-Do List application:
- **`PUT`** is intended to replace an entire resource, meaning the client would have to send all fields (`title`, `description`, `completed`) every time, even if the user only clicked a checkbox to mark a task as done.
- **`PATCH`** is designed for partial updates. In a To-Do List app, users commonly toggle `completed` from `false` to `true` or edit just the `title`. `PATCH` lets the client send only the changed field(s), reducing payload size and preventing accidental overwriting of other fields.

#### How the Updated Task Is Returned

The server locates the task using `req.params.id`, validates the incoming fields, applies the changes to the existing task object, updates `updatedAt` to the current timestamp, and returns the full updated task object in the response so the frontend UI can stay in sync.

#### Example JSON Request

```json
{
  "completed": true
}
```

#### Expected Successful HTTP Status Code

`200 OK`

#### Example Successful JSON Response

```json
{
  "message": "Task updated successfully",
  "task": {
    "id": "b7e2c1a4-9f3d-4c8a-8e12-4a5b6c7d8e9f",
    "title": "Complete assignment",
    "description": "Finish the API planning task",
    "completed": true,
    "createdAt": "2026-12-11T10:00:00.000Z",
    "updatedAt": "2026-12-11T12:30:00.000Z"
  }
}
```

#### Possible Error Status Codes and Example Error Responses

- **`400 Bad Request`:** Returned if the request body is empty, contains no valid updatable fields, sets `title` to an empty string, or passes an invalid data type (such as a string for `completed`).

```json
{
  "error": "Validation Error",
  "message": "Invalid update data. Provide at least one valid field (title, description, or completed)."
}
```

- **`404 Not Found`:** Returned when no task exists with the given `:id`.

```json
{
  "error": "Not Found",
  "message": "Task with ID 'b7e2c1a4-9f3d-4c8a-8e12-4a5b6c7d8e9f' was not found."
}
```

#### Reasoning Behind Choosing the Endpoint and Method

The endpoint `/api/tasks/:id` targets the exact task being modified, while `PATCH` accurately communicates a partial update to that resource. Returning `200 OK` with the updated task object gives the frontend immediate confirmation of the new state and updated timestamp.

---

### E. Delete a Task

- **API Purpose:** Permanently removes an existing task from the To-Do List using its unique ID.
- **Endpoint URL:** `/api/tasks/:id`
- **HTTP Method:** `DELETE`
- **Expected Request Body:** None (`:id` is provided in the URL path).

#### How a Task Is Deleted

When the client sends a `DELETE` request to `/api/tasks/:id`, the server extracts `req.params.id`, checks whether a task with that ID exists, removes it from storage, and returns a confirmation response. (Alternatively, some APIs return `204 No Content` with an empty body, but returning `200 OK` with a short JSON confirmation is often clearer for beginner React frontends.)

#### Example Request

```text
DELETE /api/tasks/b7e2c1a4-9f3d-4c8a-8e12-4a5b6c7d8e9f
```

#### Expected Successful HTTP Status Code

`200 OK`

#### Example Successful JSON Response

```json
{
  "message": "Task deleted successfully",
  "deletedTaskId": "b7e2c1a4-9f3d-4c8a-8e12-4a5b6c7d8e9f"
}
```

#### Possible Error Status Codes and Example Error Responses

- **`404 Not Found`:** Returned if the task ID does not exist (including if it was already deleted).

```json
{
  "error": "Not Found",
  "message": "Task with ID 'b7e2c1a4-9f3d-4c8a-8e12-4a5b6c7d8e9f' was not found."
}
```

- **`500 Internal Server Error`:** Returned if an unexpected server or storage error occurs during deletion.

```json
{
  "error": "Internal Server Error",
  "message": "Unable to delete task. Please try again later."
}
```

#### Reasoning Behind Choosing the Endpoint and Method

`DELETE` is the dedicated HTTP method for removing a resource. Using `/api/tasks/:id` keeps the URL structure consistent with retrieving and updating a single task—only the HTTP method changes to reflect the action.

---

## 6. CRUD Operations Mapping

CRUD stands for **Create, Read, Update, and Delete**, which are the four basic operations needed to manage persistent data in any application. The five planned APIs map directly to these operations:

- **Create:** Adding a new task to the list using `POST /api/tasks`.
- **Read:** Retrieving all tasks with `GET /api/tasks` or retrieving a particular task by its ID with `GET /api/tasks/:id`.
- **Update:** Modifying an existing task's details or completion status using `PATCH /api/tasks/:id`.
- **Delete:** Removing a task from the list using `DELETE /api/tasks/:id`.

### CRUD Mapping Table

| CRUD Operation | HTTP Method | Endpoint | Purpose |
| :--- | :--- | :--- | :--- |
| **Create** | `POST` | `/api/tasks` | Create and store a new task |
| **Read** | `GET` | `/api/tasks` | Retrieve all stored tasks |
| **Read** | `GET` | `/api/tasks/:id` | Retrieve a single task by its unique ID |
| **Update** | `PATCH` | `/api/tasks/:id` | Update specific fields of an existing task |
| **Delete** | `DELETE` | `/api/tasks/:id` | Delete a specific task by its unique ID |

---

## 7. How the APIs Work Together

Together, these five endpoints support the complete user workflow of the React.js To-Do List application:

1. **Loading the App:** When the user opens the To-Do List app, the React frontend calls `GET /api/tasks` to fetch and display all existing tasks.
2. **Adding a Task:** When the user submits the "Add Task" form, the frontend sends a `POST /api/tasks` request with the title and optional description. The server assigns an `id` and timestamps, saves the task, and returns it so the UI can display it immediately.
3. **Viewing Task Details:** If the user clicks on a task to view its full details, the frontend can call `GET /api/tasks/:id` (or read from the loaded list).
4. **Checking Off or Editing a Task:** When the user clicks the checkbox to mark a task complete or edits its text, the frontend sends a `PATCH /api/tasks/:id` request with only the changed fields (e.g., `{"completed": true}`). The server updates the task and refreshes `updatedAt`.
5. **Removing a Task:** When the user clicks the delete button, the frontend sends a `DELETE /api/tasks/:id` request, removing the task from the backend and updating the UI list.

---

## 8. Potential Implementation Challenges

When moving from API planning to building the actual Express.js server, several practical challenges can arise:

### 1. Generating Unique Task IDs
- **Challenge:** If IDs are generated using simple array indices (`1, 2, 3`) or `Math.random()`, deleting items or restarting the server can cause duplicate or shifted IDs, leading to wrong tasks being updated or deleted.
- **Practical Solution:** Use Node.js's built-in `crypto.randomUUID()` (or the `uuid` library) to generate unique string IDs, or rely on database-generated IDs once a database is connected.

### 2. Validating Incoming Request Data
- **Challenge:** Clients might send requests with missing `title`, empty strings, whitespace-only titles, or wrong data types (such as `"completed": "yes"` instead of a boolean). Without validation, invalid data can break the app.
- **Practical Solution:** Add validation checks before saving or updating data (for example, checking `typeof title === "string" && title.trim().length > 0` and `typeof completed === "boolean"`), or use Express validation middleware like `express-validator` or `zod`.

### 3. Handling Requests for Tasks That Do Not Exist
- **Challenge:** A user might request, update, or delete a task ID that was already deleted or never existed. If unhandled, accessing properties on `undefined` will crash the server.
- **Practical Solution:** Always check whether the task exists before operating on it. If not found, return `404 Not Found` early with a clear JSON error message.

### 4. Managing Errors and Returning Appropriate HTTP Status Codes
- **Challenge:** Beginners often return `200 OK` for every response or let unhandled exceptions crash the Express server without sending a response.
- **Practical Solution:** Use `try/catch` blocks in route handlers, return accurate status codes (`201` for creation, `400` for bad input, `404` for missing tasks, `500` for server failures), and add a centralized Express error-handling middleware.

### 5. Storing and Retrieving Task Data
- **Challenge:** Starting with an in-memory JavaScript array (`const tasks = []`) is simple, but all tasks are lost whenever the Express server restarts.
- **Practical Solution:** Start with an in-memory array for initial testing, then move to reading/writing a local JSON file (`fs.promises`) or connecting a database like MongoDB or PostgreSQL for permanent persistence.

### 6. Preventing Incomplete or Invalid Updates
- **Challenge:** In a `PATCH` request, a client might send an empty JSON body `{}` or try to overwrite protected fields like `id` or `createdAt`.
- **Practical Solution:** Whitelist only the allowed updatable fields (`title`, `description`, `completed`), reject empty update payloads with `400 Bad Request`, and always let the server control `id`, `createdAt`, and `updatedAt`.

### 7. Maintaining Consistent API Responses
- **Challenge:** Different routes might return different structures (for example, one error returns plain text while another returns JSON with a different key name), making frontend error handling messy.
- **Practical Solution:** Define a consistent JSON format for both success responses (e.g., `message`, `task` / `tasks`) and error responses (e.g., `error`, `message`) across every endpoint.

---

## 9. Conclusion

Planning the REST APIs before writing Express.js code provides a clear blueprint for connecting the React.js frontend to a backend server. By defining consistent endpoints (`/api/tasks` and `/api/tasks/:id`), selecting appropriate HTTP methods (`POST`, `GET`, `PATCH`, `DELETE`), specifying request and response formats, mapping full CRUD functionality, and identifying common implementation challenges early, the actual backend implementation in upcoming classes becomes much smoother and less error-prone.
