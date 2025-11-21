# Todo List with MongoDB and spring!

A simple RESTful API for managing a todo list using Spring Boot and MongoDB.
The application will start on `http://localhost:8080`

##Front Preview

<img width="663" height="685" alt="Capture d’écran 2025-11-21 165544" src="https://github.com/user-attachments/assets/fd9a997c-5d50-48ea-8eb4-aca4b1eb5292" />

## API Endpoints

### Get all todos
```
GET /api/todos
```

### Get todo by ID
```
GET /api/todos/{id}
```

### Get todos by status
```
GET /api/todos/status/{completed}
```

### Search todos by title
```
GET /api/todos/search?title={title}
```

### Create a new todo
```
POST /api/todos
Content-Type: application/json

{
  "title": "Sample Todo",
  "description": "Description here",
  "completed": false
}
```

### Update a todo
```
PUT /api/todos/{id}
Content-Type: application/json

{
  "title": "Updated Todo",
  "description": "Updated description",
  "completed": true
}
```

### Delete a todo
```
DELETE /api/todos/{id}
```
