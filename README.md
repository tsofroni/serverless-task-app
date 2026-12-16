# Serverless Task App (AWS)

A secure serverless task management application built on AWS using API Gateway, Lambda, DynamoDB and Cognito, with a Jira-style React task board.

**Live demo:** https://d2itdwdva21zqi.cloudfront.net (sign up through the Cognito Hosted UI)

---

## 📌 Overview

This project demonstrates how to build a fully serverless application with authentication and per-user data isolation.

Users can:
- register and log in
- create tasks
- view their own tasks
- update tasks (including drag & drop between board columns)
- delete tasks

All API operations are protected using token-based authentication.

---

## 🏗️ Architecture

```text
Browser (React + Vite)
   │  static files                        │  sign-in
   ▼                                      ▼
CloudFront ──► S3 (build output)      Cognito Hosted UI (OAuth 2.0 code flow)
                                          │  JWT access token
                                          ▼
                     API Gateway (REST, Cognito authorizer)
                                          │
                                          ▼
                              Lambda (Python) ──► DynamoDB (Tasks)
                                          │
                                          ▼
                                   CloudWatch Logs
```

| Layer | Services |
|-------|----------|
| Frontend | React + Vite, hosted on Amazon S3, distributed via CloudFront |
| Authentication | Amazon Cognito User Pool, Hosted UI, OAuth 2.0 Authorization Code Flow |
| Backend | Amazon API Gateway (REST API) with Cognito authorizer, AWS Lambda (Python) |
| Database | Amazon DynamoDB |
| CI/CD | GitHub Actions with AWS OIDC (no long-lived credentials) |
| Observability | Amazon CloudWatch Logs |

More detail: [Architecture Overview](docs/architecture/architecture-overview.md), [Auth Flow](docs/architecture/auth-flow.md), [Backend Architecture](docs/architecture/backend-architecture.md)

---

## 🔐 Authentication Flow

1. User clicks "Login with Cognito"
2. Redirect to the Cognito Hosted UI
3. User signs up or authenticates
4. Cognito redirects back with an authorization code
5. Frontend exchanges the code for tokens (protected with PKCE, so no client secret lives in the browser)
6. The access token is sent with every API request:

```http
Authorization: Bearer <token>
```

The Lambda function reads the user's `sub` claim from the Cognito authorizer context, so every query is scoped to the signed-in user.

![Request with Authorization Header](docs/screenshots/postman/postman-create-task-success.png)

---

## 🚀 Features

### Task board
- Drag & drop Kanban board (Open / In Progress / Done)
- Task detail modal
- Search & filtering
- Priority labels and due dates
- Assignee & reporter fields
- Label/tag support
- Toast notifications inspired by AWS Console UX
- Responsive UI with hover animations & micro-interactions

### Security
- OAuth 2.0 Authorization Code Flow via the Cognito Hosted UI
- JWT validation by the API Gateway Cognito authorizer
- Self-service user registration
- Per-user task isolation (DynamoDB partition key = Cognito user ID)
- Server-side input validation for every field
- HTTPS delivery via CloudFront
- CORS configured for the methods and headers the API uses

### DevOps
- Frontend CI/CD: build, sync to S3 and automatic CloudFront invalidation
- Backend CI/CD: package and deploy the Lambda function on every change
- Both pipelines authenticate to AWS through GitHub OIDC

---

## 📡 API Endpoints

| Method | Endpoint | Description |
|--------|----------|------------|
| POST | /tasks | Create a task |
| GET | /tasks | List the user's tasks |
| GET | /tasks/{taskId} | Get a single task |
| PUT | /tasks/{taskId} | Update a task |
| DELETE | /tasks/{taskId} | Delete a task |

Example payloads: [backend/examples](backend/examples)

---

## 🗄️ Data Model (DynamoDB)

Table: `Tasks`

- Partition key: `userId` (Cognito `sub`)
- Sort key: `taskId`

| Attribute | Notes |
|-----------|-------|
| `title` | required |
| `description` | optional |
| `status` | `OPEN`, `IN_PROGRESS` or `DONE` |
| `priority` | `LOW`, `MEDIUM` or `HIGH` |
| `assignee`, `reporter` | optional |
| `dueDate` | optional |
| `labels` | list of strings |
| `createdAt`, `updatedAt` | set by the backend |

---

## 🧪 Testing

The API was tested with Postman, covering both success and error paths:

| Scenario | Expected result |
|----------|-----------------|
| Create, read, update, delete a task | 200 / 201 with the task payload |
| Expired or missing token | 401 Unauthorized |
| Task that doesn't exist (or was deleted) | 404 Not Found |
| Invalid JSON or invalid field values | 400 Bad Request |

| Successful PUT request | 401 – expired token | 404 – task not found |
|---|---|---|
| ![Successful PUT Request](docs/screenshots/postman/postman-update-task-success.png) | ![401 Unauthorized - expired token](docs/screenshots/postman/postman-expired-token-error.png) | ![404 Not Found - Task not found](docs/screenshots/postman/postman-task-not-found-error.png) |

All test cases with screenshots: [API Testing](docs/testing/api-testing.md), [Auth Testing](docs/testing/auth-testing.md), [Frontend Testing](docs/testing/frontend-testing.md)

---

## 📂 Project Structure

```text
serverless-task-app/
├── backend/
│   ├── lambda/lambda_function.py   # Task API handler (CRUD + validation)
│   ├── iam/                        # Lambda trust and DynamoDB access policies
│   └── examples/                   # Sample request bodies and responses
├── frontend/
│   └── app/                        # React + Vite task board
├── docs/
│   ├── architecture/               # Architecture, auth flow, backend design
│   ├── implementation/             # Console setup, backend/frontend, deployment
│   ├── operations/                 # Cost, monitoring, security notes
│   ├── testing/                    # API, auth and frontend test cases
│   ├── troubleshooting/            # Issues encountered and their fixes
│   ├── project-management/         # Changelog, lessons learned, roadmap
│   └── screenshots/
└── .github/workflows/              # Frontend and backend deployment pipelines
```

---

## 📈 Current Status

✅ Backend implemented and tested
✅ React frontend with Jira-style task board
✅ Deployed on S3 + CloudFront with CI/CD
⏳ WAF integration planned

---

## 🧠 Lessons Learned

Several real-world cloud engineering issues came up during development and were resolved:

- OAuth redirect URI mismatches
- HTTPS vs HTTP callback conflicts
- API Gateway CORS configuration issues
- CloudFront cache invalidation behavior
- Lambda deployment/import issues
- React production build debugging
- CI/CD pipeline troubleshooting

General takeaways:
- DynamoDB is schema-less beyond key design, so validation belongs in the backend
- Authentication flows must be handled carefully end to end
- Debugging API issues requires CloudWatch logs
- Testing error scenarios is as important as testing the happy path

Full write-up: [Lessons Learned](docs/project-management/lessons-learned.md) and [Troubleshooting](docs/troubleshooting/frontend-auth-issues.md)

---

## 🔮 Planned Features

- Real multi-user collaboration
- User directory service
- Mentions (@username)
- Notifications system
- Activity history
- Comments on tasks
- File attachments
- Terraform/IaC migration
- Monitoring dashboards
- Custom domain with ACM

---

## 📄 License

[MIT](LICENSE)
