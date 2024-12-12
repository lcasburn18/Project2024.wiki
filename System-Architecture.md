### System Architecture
The task manager follows a client-server architecture where the frontend communicates with the backend through an API. The application is divided into the following major components:
### 1. Frontend (Client-Side)
The frontend is built with React and is responsible for rendering the user interface and providing interactive elements for managing tasks.

React Components: Each page (e.g., Task List, Task Edit) is a React component that handles specific functionality. Components are modular and reusable, allowing for easy maintenance and scaling.
Routing with React Router: The app uses React Router for navigation, enabling users to navigate between different pages (such as the task list and task editing page) without reloading the entire application.
State Management with React Hooks: The application utilizes React's built-in useState and useEffect hooks to manage and update the application’s state efficiently.

### 2. Backend (Server-Side)
The backend is built using Node.js and Express.js.

Express.js Server: The Express server handles incoming HTTP requests (such as GET, POST, PUT, and DELETE), processes them, and interacts with the database to store, retrieve, and modify task data.
MongoDB: MongoDB is the database used to store task data. It provides flexibility in handling dynamic data such as task descriptions, titles, due dates, and completion statuses. The Mongoose ORM is used to define schemas and interact with MongoDB.

### 3. APIs

The core functionality of the application is exposed through RESTful API endpoints that the frontend interacts with. The API allows the frontend to perform CRUD operations on tasks.

GET /api/tasks: Retrieves a list of all tasks from the database.

GET /api/task/:id: Fetches a specific task by its ID.

POST /api/tasks: Creates a new task.

PUT /api/task/:id: Updates an existing task by its ID.

DELETE /api/task/:id: Deletes a task by its ID.

These API endpoints ensure that the application’s state remains consistent between the client and the server, with all data being persisted in MongoDB.

### 4. Security Considerations
While the application is focused on basic task management, a few security measures are considered:

CORS (Cross-Origin Resource Sharing): The backend uses CORS middleware to allow requests from different origins (such as from a frontend running on a different port). This is necessary when the frontend and backend are hosted separately during development.

Data Validation: The backend performs basic validation on incoming requests (e.g., ensuring that required fields such as title, description, and due date are present when creating or updating a task).
