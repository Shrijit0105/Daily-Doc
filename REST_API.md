# REST APIs and HTTP Methods

## 1. What is an API?

API stands for **Application Programming Interface**.

An API allows two software systems to communicate with each other through a defined set of rules.

For example, consider a weather application:

1. The user opens the application.
2. The application sends a request to a weather API.
3. The API retrieves the required weather information.
4. The server sends a response.
5. The application displays the weather data.

An API acts as an interface between the client and the server.

## 2. What is a REST API?

REST stands for **Representational State Transfer**.

It is an architectural style used to design network-based applications, particularly web APIs.

REST APIs commonly use HTTP to allow clients and servers to exchange data.

For example, a student management application might expose these endpoints:

| Endpoint | Purpose |
|---|---|
| `/students` | Access the student collection |
| `/students/101` | Access a particular student |
| `/courses` | Access available courses |
| `/courses/5` | Access a particular course |

An endpoint is a specific URL through which a client can interact with a resource.

## 3. Understanding HTTP Methods

HTTP methods describe the action a client wants to perform on a resource.

The most commonly used methods are:

### GET

Used to retrieve information from a server.

Example:

```http
GET /students
```

This requests the list of students.

### POST

Used to submit data, commonly to create a new resource.

Example:

```http
POST /students
```

Request body:

```json
{
    "name": "Rahul",
    "course": "BCA",
    "semester": 6
}
```

### PUT

Used to replace an existing resource with the supplied representation.

Example:

```http
PUT /students/101
```

Request body:

```json
{
    "name": "Rahul Sharma",
    "course": "BCA",
    "semester": 7
}
```

### PATCH

Used to partially update an existing resource.

Example:

```http
PATCH /students/101
```

Request body:

```json
{
    "semester": 7
}
```

### DELETE

Used to request the removal of a resource.

Example:

```http
DELETE /students/101
```

## 4. GET vs POST vs PUT vs PATCH

| Method | Common purpose | Request body |
|---|---|---|
| GET | Retrieve data | Usually not used |
| POST | Create or submit data | Usually used |
| PUT | Replace a resource | Usually used |
| PATCH | Partially update a resource | Usually used |
| DELETE | Remove a resource | Usually not required |

An important distinction:

- GET and PUT are defined as idempotent methods.
- DELETE is also defined as idempotent.
- POST is generally not idempotent.
- PATCH is not guaranteed to be idempotent.

**Idempotency** means that repeating the same request has the same intended effect on the server as performing it once.

For example, sending the same PUT request repeatedly with identical data should leave the resource in the same state.

## 5. Understanding HTTP Request and Response

A typical HTTP communication involves two sides:

**Client:** Sends a request.

**Server:** Processes the request and returns a response.

Example request:

```http
GET /students/101 HTTP/1.1
Host: example.com
Accept: application/json
```

Example response:

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

Response body:

```json
{
    "id": 101,
    "name": "Rahul",
    "course": "BCA"
}
```

The response generally contains:

- Status code
- Headers
- Response body, when applicable

## 6. Important HTTP Status Codes

Status codes communicate the result of an HTTP request.

| Code | Meaning | Explanation |
|---|---|---|
| 200 | OK | Request completed successfully |
| 201 | Created | A resource was created |
| 204 | No Content | Request succeeded without a response body |
| 301 | Moved Permanently | Resource has a permanent new location |
| 400 | Bad Request | Request contains invalid data |
| 401 | Unauthorized | Authentication is required or has failed |
| 403 | Forbidden | Server refuses access |
| 404 | Not Found | Requested resource does not exist |
| 405 | Method Not Allowed | HTTP method is not supported for this resource |
| 500 | Internal Server Error | Unexpected server-side failure |
| 502 | Bad Gateway | Gateway received an invalid upstream response |
| 503 | Service Unavailable | Server is temporarily unable to handle the request |

Remember:

- 2xx: Success
- 3xx: Redirection
- 4xx: Client errors
- 5xx: Server errors

## 7. What is JSON?

JSON stands for **JavaScript Object Notation**.

It is a lightweight data-interchange format commonly used by REST APIs.

Example:

```json
{
    "student_id": 101,
    "name": "Rahul",
    "active": true,
    "subjects": ["Python", "DBMS", "Cloud Computing"]
}
```

JSON supports:

- Strings
- Numbers
- Booleans
- Arrays
- Objects
- Null values

It is language-independent, meaning Python, Java, JavaScript, C++, and other languages can process JSON data.

## 8. Building a Simple REST API with Python

We can use Flask to create a small API.

Install Flask:

```bash
pip install flask
```

Create a file named `app.py`:

```python
from flask import Flask, jsonify, request

app = Flask(__name__)

students = [
    {"id": 1, "name": "Rahul"},
    {"id": 2, "name": "Amit"}
]


@app.route("/students", methods=["GET"])
def get_students():
    return jsonify(students)


@app.route("/students", methods=["POST"])
def add_student():
    data = request.get_json()

    if not data or not data.get("name"):
        return jsonify({"error": "Name is required"}), 400

    new_student = {
        "id": max((s["id"] for s in students), default=0) + 1,
        "name": data["name"]
    }

    students.append(new_student)

    return jsonify(new_student), 201


if __name__ == "__main__":
    app.run(debug=True)
```

Run the application:

```bash
python app.py
```

The API will run locally at:

```text
http://127.0.0.1:5000
```

Try these endpoints:

- `GET /students` retrieves all students.
- `POST /students` creates a student.

For POST, send JSON such as:

```json
{
    "name": "Shrijit"
}
```

You can test these requests using Postman, Insomnia, or the `curl` command.

**Note:** This is a learning example. The data is stored in memory, so it resets when the server restarts. Also, Flask's development server and debug mode should not be exposed as a production deployment.

## 9. REST API Design Best Practices

1. Use meaningful resource names.
2. Prefer nouns in endpoint paths, such as `/students` rather than `/getStudents`.
3. Use appropriate HTTP methods.
4. Return meaningful HTTP status codes.
5. Validate incoming data.
6. Handle errors consistently.
7. Protect sensitive endpoints with authentication and authorization.
8. Use HTTPS for secure communication.
9. Keep API documentation updated.
10. Avoid exposing sensitive information in responses.

## 10. Active Recall Questions

Try answering these without looking at the notes.

**Q1.** What is an API, and why is it required?

**Q2.** Explain REST architecture in your own words.

**Q3.** Differentiate between PUT and PATCH.

**Q4.** What is idempotency? Give an example.

**Q5.** Differentiate between HTTP 401 and 403.

**Q6.** Why is JSON commonly used in REST APIs?

**Q7.** What happens when a client sends a POST request to create a student?

**Q8.** Why should an API validate incoming data?

### Answer Key

1. An API provides a defined interface that allows software systems to communicate and exchange information.
2. REST is an architectural style for designing network-based systems around resources and standardized interactions.
3. PUT replaces a resource representation, while PATCH applies a partial update.
4. Idempotency means repeating an operation has the same intended effect as performing it once. Repeating an identical PUT request is an example.
5. 401 indicates missing or invalid authentication; 403 indicates that access is refused, even when the request has been understood and authenticated where applicable.
6. JSON is lightweight, readable, language-independent, and easy to parse.
7. The server validates the submitted data, creates the resource if valid, and commonly returns HTTP 201.
8. Validation prevents malformed or incomplete data from entering the application and helps maintain data integrity.

## 11. Practical Challenge: Student Management API

Extend the Flask application to support:

- `GET /students`: Retrieve all students.
- `GET /students/<id>`: Retrieve one student.
- `POST /students`: Add a new student.
- `PUT /students/<id>`: Replace a student's information.
- `PATCH /students/<id>`: Update selected student fields.
- `DELETE /students/<id>`: Delete a student.

Additional requirements:

- Return 404 when a student does not exist.
- Return 400 when submitted data is invalid.
- Prevent duplicate student IDs.
- Test every endpoint using Postman or curl.

**Goal:** Understand how a backend exposes data and allows other applications to interact with it.

## Final Takeaway

REST APIs provide a standardized way for clients and servers to communicate over HTTP. Understanding endpoints, HTTP methods, status codes, request bodies, and JSON is essential for backend development.

The next step after understanding REST APIs is learning how to connect them to a database so that data persists beyond the application's runtime.
