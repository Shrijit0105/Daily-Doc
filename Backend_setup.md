# Backend Setup in Full-Stack Development: Building, Running and Testing a Server

## 1. Introduction

Full-stack development involves building both the frontend and backend of a web application.

The frontend handles the user interface, while the backend handles the application's internal logic, data processing, authentication, database operations and communication with external services.

For example, consider an e-commerce application:

- Frontend: Displays products and shopping cart.
- Backend: Processes product requests and manages orders.
- Database: Stores users, products, orders and payments.
- API: Enables communication between frontend and backend.

A website with only a frontend can display information, but a fully functional application generally needs a backend to process and manage dynamic data.

## 2. Understanding the Backend Architecture

A typical full-stack application follows this structure:

```text
             USER
               |
               v
        WEB BROWSER
               |
               v
       REACT FRONTEND
               |
               | HTTP Request
               v
        BACKEND SERVER
        Node.js + Express
               |
        +------+------+
        |             |
        v             v
     DATABASE      BUSINESS
    PostgreSQL      LOGIC
        |             |
        +------+------+
               |
               v
        HTTP RESPONSE
               |
               v
        REACT FRONTEND
               |
               v
       DISPLAY RESULT
```

### Responsibilities of each layer

| Layer | Responsibility |
|---|---|
| Frontend | User interface and interaction |
| Backend | Business logic and request processing |
| API | Communication between frontend and backend |
| Database | Persistent data storage |
| Server | Runs the backend application |

## 3. Understanding the Technologies

For this practical setup, we will use:

| Technology | Purpose |
|---|---|
| Node.js | JavaScript runtime |
| Express.js | Backend web framework |
| npm | Dependency management |
| Nodemon | Automatically restarts server during development |
| Postman | API testing |
| Thunder Client | API testing inside VS Code |
| React | Frontend framework |
| PostgreSQL | Relational database (introduced in a later stage) |

### What is Node.js?

Node.js allows JavaScript to execute outside the browser.

It is commonly used to build backend applications, APIs and server-side services.

### What is Express.js?

Express.js is a web framework for Node.js.

It simplifies:

- Creating HTTP servers.
- Defining API routes.
- Processing requests.
- Sending responses.
- Adding middleware.
- Handling errors.

### What is an API?

An API (Application Programming Interface) allows different software components to communicate.

For example, React can request product information from an Express backend using an HTTP request.

## 4. Prerequisites

Before setting up the backend, make sure you have:

1. Node.js installed.
2. npm available.
3. VS Code or another code editor.
4. A terminal such as PowerShell.
5. An existing project folder.

Check Node.js:

```powershell
node -v
```

Check npm:

```powershell
npm -v
```

If both commands return version numbers, you can continue.

## 5. Step 1: Understand the Full-Stack Project Structure

Suppose we are building an e-commerce application.

A common directory structure is:

```text
E-Commerce/
│
├── frontend/
│   ├── public/
│   ├── src/
│   ├── package.json
│   └── index.html
│
├── backend/
│   ├── src/
│   │   ├── controllers/
│   │   ├── routes/
│   │   ├── middleware/
│   │   ├── models/
│   │   ├── config/
│   │   └── server.js
│   │
│   ├── .env
│   ├── .gitignore
│   └── package.json
│
└── README.md
```

### Understanding the backend folders

| Folder/File | Purpose |
|---|---|
| `controllers/` | Contains request-handling logic |
| `routes/` | Defines API endpoints |
| `middleware/` | Processes requests before route handlers |
| `models/` | Represents application data and database models |
| `config/` | Stores application configuration |
| `server.js` | Starts the backend server |
| `.env` | Stores environment-specific configuration |
| `package.json` | Manages dependencies and scripts |

This structure is suitable for a growing project. A small learning project can start with fewer files and be reorganized as it grows.

## 6. Step 2: Create and Initialize the Backend

Open your existing full-stack project folder in VS Code.

Open the integrated terminal and navigate to the project root.

Create the backend directory:

```powershell
mkdir backend
```

Navigate into it:

```powershell
cd backend
```

Initialize npm:

```powershell
npm init -y
```

This creates:

```text
backend/
└── package.json
```

The `package.json` file contains project metadata, dependencies and scripts.

## 7. Step 3: Install Backend Dependencies

Install Express:

```powershell
npm install express
```

Install Nodemon as a development dependency:

```powershell
npm install -D nodemon
```

### Why do we need Nodemon?

Normally, when you modify backend code, you need to stop and restart the server manually.

Nodemon watches your files and restarts the server when changes are detected.

It is primarily a development tool, not something you need to run in production.

## 8. Step 4: Configure package.json

Open `package.json` and add the following configuration.

Preserve your existing dependencies and metadata.

```json
{
  "name": "backend",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "start": "node src/server.js",
    "dev": "nodemon src/server.js"
  }
}
```

Explanation:

- `type: module` enables ES module syntax.
- `start` runs the server normally.
- `dev` runs the server using Nodemon.

The project can now use:

```javascript
import express from "express";
```

instead of the older CommonJS syntax:

```javascript
const express = require("express");
```

## 9. Step 5: Create the Backend Directory Structure

Inside the backend folder, create the following:

```text
backend/
│
├── src/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   └── server.js
│
├── package.json
├── package-lock.json
└── .gitignore
```

In PowerShell, you can create the folders using:

```powershell
mkdir src, src/config, src/controllers, src/middleware, src/models, src/routes
```

Create `server.js`:

```powershell
New-Item src/server.js -ItemType File
```

## 10. Step 6: Create Your First Backend Server

Open `src/server.js`.

Add the following code:

```javascript
import express from "express";

const app = express();

const PORT = 5000;

// Middleware to parse JSON request bodies
app.use(express.json());

// Basic route
app.get("/", (req, res) => {
    res.send("Backend server is running!");
});

// Health-check endpoint
app.get("/api/health", (req, res) => {
    res.status(200).json({
        success: true,
        message: "Backend is healthy",
        timestamp: new Date().toISOString()
    });
});

// Start server
app.listen(PORT, () => {
    console.log(`Server running on http://localhost:${PORT}`);
});
```

### Understanding the code

**Import Express**

```javascript
import express from "express";
```

Imports the Express framework.

**Create an Express application**

```javascript
const app = express();
```

Creates the application instance.

**Configure the port**

```javascript
const PORT = 5000;
```

The backend will listen on port 5000.

**Add middleware**

```javascript
app.use(express.json());
```

This allows Express to parse incoming JSON request bodies.

**Create an API endpoint**

```javascript
app.get("/api/health", (req, res) => {
    res.status(200).json({
        success: true,
        message: "Backend is healthy"
    });
});
```

This endpoint responds to HTTP GET requests.

**Start the server**

```javascript
app.listen(PORT, () => {
    console.log(`Server running on http://localhost:${PORT}`);
});
```

This starts the HTTP server.

## 11. Step 7: Run the Backend Server

Inside the backend directory, execute:

```powershell
npm run dev
```

Expected terminal output:

```text
Server running on http://localhost:5000
```

Your backend is now listening for incoming HTTP requests.

Keep this terminal running while testing.

To stop the server, press:

```text
Ctrl + C
```

## 12. Step 8: Test Whether the Backend Is Running

There are multiple ways to test a backend.

### Method 1: Browser Testing

Open your browser and enter:

```text
http://localhost:5000/
```

Expected response:

```text
Backend server is running!
```

Now open:

```text
http://localhost:5000/api/health
```

Expected JSON response:

```json
{
    "success": true,
    "message": "Backend is healthy",
    "timestamp": "2026-12-13T12:00:00.000Z"
}
```

The timestamp will depend on when the request is made.

If you receive the expected response, your GET endpoint is working.

### Method 2: PowerShell Testing

Open another PowerShell terminal while the backend server is running.

Execute:

```powershell
Invoke-RestMethod http://localhost:5000/api/health
```

Expected output:

```text
success message
------- -------
   True Backend is healthy
```

For a more detailed HTTP response:

```powershell
Invoke-WebRequest http://localhost:5000/api/health
```

Check the HTTP status code.

A successful request should return:

```text
200 OK
```

### Method 3: Using Postman

Postman is a tool for testing APIs.

Steps:

1. Open Postman.
2. Create a new HTTP request.
3. Select the GET method.
4. Enter `http://localhost:5000/api/health`.
5. Click Send.
6. Inspect the response.

Expected result:

```text
Status: 200 OK
```

The response body should contain the JSON health-check information.

### Method 4: Using Thunder Client

Thunder Client is an API testing extension for VS Code.

Steps:

1. Open Extensions in VS Code.
2. Search for Thunder Client.
3. Install the extension.
4. Open Thunder Client.
5. Create a new request.
6. Select GET.
7. Enter the health-check URL.
8. Click Send.

This is convenient because you can test your backend without leaving VS Code.

## 13. Step 9: Create a POST API Endpoint

A backend should not only return information. It should also process incoming data.

Let's create a simple user-registration endpoint.

Add this code to `server.js`:

```javascript
app.post("/api/users", (req, res) => {

    const { name, email } = req.body;

    if (!name || !email) {
        return res.status(400).json({
            success: false,
            message: "Name and email are required"
        });
    }

    res.status(201).json({
        success: true,
        message: "User received successfully",
        user: {
            name,
            email
        }
    });
});
```

This is a demonstration endpoint. It does not save the user to a database.

### Understanding the POST request

- `app.post()` defines a POST endpoint.
- `req.body` contains the parsed request data.
- `res.status(201)` sends the HTTP 201 Created status.
- `res.json()` sends a JSON response.

### Test the POST endpoint

Using Postman or Thunder Client:

**Method:**

```text
POST
```

**URL:**

```text
http://localhost:5000/api/users
```

**Body → raw → JSON:**

```json
{
    "name": "Shrijit",
    "email": "developer@example.com"
}
```

Expected response:

```json
{
    "success": true,
    "message": "User received successfully",
    "user": {
        "name": "Shrijit",
        "email": "developer@example.com"
    }
}
```

Try sending an empty body.

You should receive:

```text
400 Bad Request
```

This tests whether the backend correctly validates incoming data.

## 14. Step 10: Connect React Frontend to the Backend

Now that the backend works independently, we can connect it to React.

Open your frontend project.

Inside a React component, use `fetch()` to communicate with the backend.

Example:

```jsx
import { useEffect, useState } from "react";

function App() {

    const [status, setStatus] = useState("Checking...");
    const [error, setError] = useState("");

    useEffect(() => {

        fetch("http://localhost:5000/api/health")
            .then(response => {
                if (!response.ok) {
                    throw new Error("Backend request failed");
                }

                return response.json();
            })
            .then(data => {
                setStatus(data.message);
            })
            .catch(error => {
                setError(error.message);
                setStatus("Backend unavailable");
            });

    }, []);

    return (
        <div>
            <h1>Frontend and Backend Connection</h1>

            <p>Status: {status}</p>

            {error && <p>Error: {error}</p>}
        </div>
    );
}

export default App;
```

When the React component loads:

1. `useEffect()` runs.
2. `fetch()` sends a GET request to the backend.
3. Express receives the request.
4. Express sends a JSON response.
5. React receives the response.
6. React updates its state.
7. The result appears on the webpage.

This is the basic communication process of a full-stack application.

## 15. Step 11: Configure CORS

When the frontend and backend run on different origins, browsers may block frontend requests unless the backend allows them.

For example:

- React frontend: `http://localhost:5173`
- Express backend: `http://localhost:5000`

These are different origins because their ports differ.

Install CORS:

```powershell
npm install cors
```

Update `server.js`:

```javascript
import express from "express";
import cors from "cors";

const app = express();

const PORT = 5000;

app.use(cors({
    origin: "http://localhost:5173"
}));

app.use(express.json());
```

Keep your existing route definitions and `app.listen()` code.

This configuration allows requests from the specified React development origin.

For production, configure CORS with the actual frontend origin rather than allowing every website by default.

**Important:** CORS is a browser security mechanism. It is not authentication and does not replace backend access control.

## 16. Step 12: Verify the Full-Stack Application

We should test the frontend and backend separately before testing them together.

| Component | Test | Expected Result |
|---|---|---|
| Node.js | `node -v` | Version displayed |
| npm | `npm -v` | Version displayed |
| Backend | `npm run dev` | Server starts |
| Root route | Open `/` | Text response |
| Health API | Open `/api/health` | JSON response |
| POST API | Send user data | 201 Created |
| Validation | Send empty data | 400 Bad Request |
| Frontend | `npm run dev` | React app starts |
| Integration | React calls backend | Backend response displayed |

A full-stack application is not verified merely because the frontend loads. The API requests and responses must also work correctly.

## 17. Common Backend Errors and Their Solutions

| Error | Possible Cause | Solution |
|---|---|---|
| `EADDRINUSE` | Port is already occupied | Stop the other process or use another port |
| `Cannot find package 'express'` | Express is not installed in the backend | Run `npm install express` |
| `Cannot use import statement outside a module` | ES module configuration missing | Add `"type": "module"` |
| `Cannot GET /api/health` | Incorrect route or URL | Check route definitions |
| `Failed to fetch` | Backend unavailable or browser blocked request | Check server and browser console |
| CORS error | Frontend origin not permitted | Configure CORS correctly |
| `req.body` is undefined | JSON middleware missing or incorrect request | Add `express.json()` and send JSON |
| `404 Not Found` | Requested endpoint does not exist | Verify HTTP method and route |

## 18. Important Backend Development Practices

- Separate routes, controllers and database operations as the application grows.
- Validate incoming data on the backend.
- Never trust frontend validation alone.
- Use environment variables for secrets and configuration.
- Avoid hardcoding database passwords and API keys.
- Handle errors centrally.
- Use HTTPS in production.
- Add authentication and authorization where required.
- Log important application events.
- Keep dependencies updated.
- Use automated tests for important functionality.
- Do not expose sensitive information in API responses.

## 19. Next Stage: Database Integration

Our current example receives and returns user data but does not permanently store it.

The next step is to connect a database such as PostgreSQL.

A future project structure might include:

```text
backend/
│
├── src/
│   ├── config/
│   │   └── database.js
│   │
│   ├── controllers/
│   │   └── userController.js
│   │
│   ├── routes/
│   │   └── userRoutes.js
│   │
│   ├── models/
│   │   └── User.js
│   │
│   ├── middleware/
│   │   └── errorHandler.js
│   │
│   └── server.js
│
├── .env
├── .gitignore
└── package.json
```

This will allow us to implement persistent user registration, login, product management and order processing.

## 20. Key Takeaways

1. Node.js provides the runtime for JavaScript backend applications.
2. Express simplifies HTTP server and API development.
3. npm manages backend dependencies.
4. Routes define the endpoints through which clients communicate.
5. Middleware processes incoming requests.
6. HTTP status codes indicate the result of requests.
7. Postman and Thunder Client help test APIs.
8. React communicates with the backend using HTTP requests.
9. CORS controls which browser origins can access backend resources.
10. A backend should be tested independently and as part of the complete application.

## 21. Knowledge Check

1. What is the difference between frontend and backend?
2. Why do we need Node.js?
3. What is Express.js?
4. What is the purpose of `package.json`?
5. What is the difference between GET and POST?
6. What is the purpose of `express.json()`?
7. What does HTTP status code 200 indicate?
8. What does HTTP status code 201 indicate?
9. Why do we need CORS when connecting React and Express?
10. How can we verify whether an API is working?
11. Why should backend validation exist even when frontend validation is implemented?

### Practical Challenge

Build a simple backend for an e-commerce application.

Requirements:

- Create a GET endpoint for retrieving products.
- Create a POST endpoint for adding products.
- Validate product names and prices.
- Return appropriate HTTP status codes.
- Test endpoints using Postman or Thunder Client.
- Connect the React frontend to the backend.
- Display the backend response on the webpage.

**Advanced challenge:** Add PostgreSQL and make the product API retrieve and store actual database records instead of using temporary JavaScript objects.

---

## Further Learning

- [Node.js Documentation](https://nodejs.org/docs/latest/api/)
- [Express.js Documentation](https://expressjs.com/)
- [MDN HTTP Documentation](https://developer.mozilla.org/en-US/docs/Web/HTTP)
- [Postman Learning Center](https://learning.postman.com/)
- [React Documentation](https://react.dev/learn)
- [npm Documentation](https://docs.npmjs.com/)
- [CORS Documentation on MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS)

> A working backend is not just a server that starts successfully. It is a system that receives requests, validates data, executes logic, handles failures and returns predictable responses.
