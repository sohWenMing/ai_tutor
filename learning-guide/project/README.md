# Capstone Project: Build a Full-Stack Task Manager

> *"The only way to learn to code is to code. The only way to learn agentic coding is to build with an agent."*

**Duration:** 8-12 hours  
**Type:** Hands-on Project  
**Prerequisites:** Modules 00-14 (core curriculum)

---

## Overview

This capstone project ties together everything you've learned in the Agentic Coding Mastery curriculum. You'll build a complete full-stack task manager application using agentic coding techniques, demonstrating effective human-AI collaboration throughout the development process.

The project is structured in phases, each focusing on different aspects of agentic coding. You'll practice effective prompting, context management, iterative development, and CI/CD integration.

**What you will build:**
- REST API backend with database persistence
- Command-line interface (CLI) client
- Web frontend (optional stretch goal)
- CI/CD pipeline for automated testing
- Comprehensive documentation

**Skills you will demonstrate:**
- Effective agentic prompting techniques
- Context and memory management
- Multi-file code generation and refactoring
- Testing and debugging with AI assistance
- CI/CD pipeline creation

---

## Table of Contents

- [Project Requirements](#project-requirements)
- [Phase 1: Project Setup](#phase-1-project-setup)
- [Phase 2: Backend API](#phase-2-backend-api)
- [Phase 3: CLI Client](#phase-3-cli-client)
- [Phase 4: Testing Suite](#phase-4-testing-suite)
- [Phase 5: CI/CD Pipeline](#phase-5-cicd-pipeline)
- [Phase 6: Documentation](#phase-6-documentation)
- [Stretch Goals](#stretch-goals)
- [Evaluation Criteria](#evaluation-criteria)
- [Submission](#submission)

---

## Project Requirements

### Core Features

Your task manager must include:

1. **Task CRUD Operations**
   - Create tasks with title, description, due date, priority
   - Read/list tasks with filtering options
   - Update task details and status
   - Delete tasks

2. **Task Organization**
   - Mark tasks as pending, in-progress, or completed
   - Set priority levels (low, medium, high, urgent)
   - Assign categories/tags
   - Set due dates

3. **Data Persistence**
   - Store tasks in a database (SQLite for simplicity)
   - Maintain data between sessions

4. **User Interface**
   - CLI client for task management
   - Clear, helpful output formatting

### Technical Requirements

- Language: Your choice (Python, JavaScript/TypeScript, Go recommended)
- Database: SQLite (or PostgreSQL if you prefer)
- Testing: Minimum 70% code coverage
- CI/CD: Automated tests on push
- Documentation: README, API docs, inline comments

---

## Phase 1: Project Setup

**Duration:** 1-2 hours  
**Focus:** Project initialization, AGENTS.md, structure

### Goals
- Initialize project with proper structure
- Create AGENTS.md for AI context
- Set up development environment
- Establish coding standards

### Step 1.1: Initialize the Project

Start a conversation with your agentic coding tool:

```
Prompt Example:

Help me initialize a new task manager project called "taskflow". 
I want to use Python with FastAPI for the backend and SQLite for storage.

Create:
1. Project directory structure
2. pyproject.toml with dependencies
3. Basic README.md
4. .gitignore for Python projects

Follow these coding standards:
- Use type hints throughout
- Follow PEP 8 style
- Use descriptive function and variable names
```

### Step 1.2: Create AGENTS.md

Create a project memory file:

```markdown
# TaskFlow Project Context

## Project Overview
TaskFlow is a CLI task management application with a REST API backend.

## Technology Stack
- Language: Python 3.11+
- Framework: FastAPI
- Database: SQLite with SQLAlchemy ORM
- Testing: pytest
- CLI: Click or Typer

## Coding Standards
- All functions must have type hints
- Docstrings required for public functions
- Maximum function length: 50 lines
- Test coverage target: 70%+

## Architecture
- `src/taskflow/api/` - FastAPI routes
- `src/taskflow/models/` - SQLAlchemy models
- `src/taskflow/cli/` - Command-line interface
- `src/taskflow/services/` - Business logic
- `tests/` - Test files mirroring src structure

## Current Sprint Goals
- [ ] Backend API (Phase 2)
- [ ] CLI client (Phase 3)
- [ ] Test suite (Phase 4)
- [ ] CI/CD (Phase 5)

## Important Notes
- Use ISO 8601 for date formats
- All API responses use JSON
- Error messages should be user-friendly
```

### Step 1.3: Project Structure

Your directory structure should look like:

```
taskflow/
├── AGENTS.md                 # Project memory
├── README.md                 # Project documentation
├── pyproject.toml            # Dependencies and metadata
├── .gitignore
├── src/
│   └── taskflow/
│       ├── __init__.py
│       ├── main.py           # Application entry point
│       ├── config.py         # Configuration management
│       ├── database.py       # Database connection
│       ├── models/
│       │   ├── __init__.py
│       │   └── task.py       # Task model
│       ├── api/
│       │   ├── __init__.py
│       │   └── routes.py     # API endpoints
│       ├── services/
│       │   ├── __init__.py
│       │   └── task_service.py
│       └── cli/
│           ├── __init__.py
│           └── commands.py    # CLI commands
└── tests/
    ├── __init__.py
    ├── conftest.py            # pytest fixtures
    ├── test_api.py
    ├── test_models.py
    └── test_services.py
```

### Phase 1 Checklist

- [ ] Project directory created with proper structure
- [ ] AGENTS.md created and populated
- [ ] Dependencies defined in pyproject.toml
- [ ] Git repository initialized
- [ ] Development environment working

---

## Phase 2: Backend API

**Duration:** 2-3 hours  
**Focus:** REST API, database models, business logic

### Goals
- Design and implement Task data model
- Create CRUD API endpoints
- Implement business logic layer
- Add input validation

### Step 2.1: Database Model

Prompt the agent to create your Task model:

```
Prompt Example:

Create a SQLAlchemy model for tasks with these fields:
- id: UUID primary key
- title: required string, max 200 chars
- description: optional text
- status: enum (pending, in_progress, completed)
- priority: enum (low, medium, high, urgent)
- due_date: optional datetime
- tags: list of strings (stored as JSON)
- created_at: auto-set timestamp
- updated_at: auto-updated timestamp

Include a Pydantic schema for API validation.
```

### Step 2.2: API Endpoints

Design your REST API:

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/tasks` | List all tasks (with filters) |
| POST | `/tasks` | Create a new task |
| GET | `/tasks/{id}` | Get task by ID |
| PUT | `/tasks/{id}` | Update a task |
| DELETE | `/tasks/{id}` | Delete a task |
| PATCH | `/tasks/{id}/status` | Update task status |

```
Prompt Example:

Implement FastAPI routes for task management:
1. GET /tasks - list tasks with optional filters:
   - status filter (pending, in_progress, completed)
   - priority filter
   - due_before and due_after date filters
   - search by title
   - pagination (limit, offset)

2. POST /tasks - create task from JSON body
3. GET /tasks/{task_id} - get single task
4. PUT /tasks/{task_id} - full update
5. DELETE /tasks/{task_id} - delete task

Include proper error handling with descriptive messages.
Use the service layer for business logic, not directly in routes.
```

### Step 2.3: Service Layer

Separate business logic from API routes:

```python
# src/taskflow/services/task_service.py
class TaskService:
    def create_task(self, data: TaskCreate) -> Task
    def get_task(self, task_id: UUID) -> Task | None
    def list_tasks(self, filters: TaskFilter) -> list[Task]
    def update_task(self, task_id: UUID, data: TaskUpdate) -> Task
    def delete_task(self, task_id: UUID) -> bool
    def update_status(self, task_id: UUID, status: TaskStatus) -> Task
```

### Phase 2 Checklist

- [ ] Task model created with all fields
- [ ] Database migrations working
- [ ] All CRUD endpoints implemented
- [ ] Input validation with clear error messages
- [ ] Service layer separates business logic
- [ ] API responds with proper HTTP status codes

---

## Phase 3: CLI Client

**Duration:** 2-3 hours  
**Focus:** Command-line interface, user experience

### Goals
- Create intuitive CLI commands
- Format output for readability
- Handle errors gracefully
- Provide helpful command documentation

### Step 3.1: CLI Design

```
taskflow commands:

taskflow add "Task title" [options]
  --description, -d    Task description
  --priority, -p       low|medium|high|urgent
  --due, -D           Due date (YYYY-MM-DD)
  --tags, -t          Comma-separated tags

taskflow list [options]
  --status, -s        Filter by status
  --priority, -p      Filter by priority
  --due-before        Tasks due before date
  --format, -f        Output format (table|json)

taskflow show <task_id>
taskflow complete <task_id>
taskflow delete <task_id>
taskflow edit <task_id> [options]
```

### Step 3.2: Implementation

```
Prompt Example:

Create a CLI for TaskFlow using Typer. Commands needed:

1. `add` - Create new task
   - Required: title (positional argument)
   - Optional: --description, --priority, --due, --tags
   - Output: Show created task with ID

2. `list` - List tasks
   - Filters: --status, --priority, --due-before, --due-after
   - Output: Formatted table with columns: ID (short), Title, Status, Priority, Due
   - Support --format json for machine-readable output

3. `show <id>` - Show task details
   - Accept full UUID or first 8 characters
   - Pretty-print all task fields

4. `complete <id>` - Mark task as completed
5. `delete <id>` - Delete with confirmation prompt
6. `edit <id>` - Update task fields

Use Rich for beautiful terminal output with colors and tables.
```

### Step 3.3: Output Formatting

Example of well-formatted output:

```
$ taskflow list

┌──────────┬────────────────────────┬────────────┬──────────┬────────────┐
│ ID       │ Title                  │ Status     │ Priority │ Due        │
├──────────┼────────────────────────┼────────────┼──────────┼────────────┤
│ a1b2c3d4 │ Write documentation    │ in_progress│ high     │ 2026-01-25 │
│ e5f6g7h8 │ Fix login bug          │ pending    │ urgent   │ 2026-01-20 │
│ i9j0k1l2 │ Review PR #42          │ completed  │ medium   │ -          │
└──────────┴────────────────────────┴────────────┴──────────┴────────────┘

Showing 3 tasks (1 pending, 1 in progress, 1 completed)
```

### Phase 3 Checklist

- [ ] All commands implemented
- [ ] Help text for every command and option
- [ ] Formatted output with colors/tables
- [ ] Error messages are helpful
- [ ] Short ID matching works
- [ ] JSON output option for scripting

---

## Phase 4: Testing Suite

**Duration:** 2-3 hours  
**Focus:** Unit tests, integration tests, coverage

### Goals
- Achieve 70%+ code coverage
- Test all API endpoints
- Test CLI commands
- Test edge cases and error handling

### Step 4.1: Test Structure

```
tests/
├── conftest.py           # Shared fixtures
├── test_models.py        # Model unit tests
├── test_services.py      # Service layer tests
├── test_api.py           # API integration tests
└── test_cli.py           # CLI command tests
```

### Step 4.2: Writing Tests with AI Assistance

```
Prompt Example:

Write pytest tests for the TaskService class:

1. test_create_task_success - valid task creation
2. test_create_task_missing_title - should raise validation error
3. test_get_task_found - retrieve existing task
4. test_get_task_not_found - returns None for missing task
5. test_list_tasks_no_filter - returns all tasks
6. test_list_tasks_status_filter - filters by status correctly
7. test_update_task_success - updates fields correctly
8. test_update_task_not_found - raises error for missing task
9. test_delete_task_success - removes task from database
10. test_delete_task_not_found - raises error for missing task

Use fixtures for database setup/teardown.
Use factories or fixtures for creating test tasks.
```

### Step 4.3: API Integration Tests

```python
# Example test structure
class TestTaskAPI:
    def test_create_task(self, client: TestClient):
        response = client.post("/tasks", json={
            "title": "Test task",
            "priority": "high"
        })
        assert response.status_code == 201
        data = response.json()
        assert data["title"] == "Test task"
        assert "id" in data
    
    def test_create_task_invalid_priority(self, client: TestClient):
        response = client.post("/tasks", json={
            "title": "Test",
            "priority": "invalid"
        })
        assert response.status_code == 422
```

### Step 4.4: Debugging with AI

When tests fail:

```
Prompt Example:

This test is failing:

```python
def test_list_tasks_date_filter(self, client, test_tasks):
    response = client.get("/tasks?due_before=2026-01-15")
    assert response.status_code == 200
    data = response.json()
    assert len(data) == 2  # Fails: actual length is 3
```

The test_tasks fixture creates 5 tasks with these due dates:
- Task 1: 2026-01-10
- Task 2: 2026-01-12
- Task 3: 2026-01-15
- Task 4: 2026-01-20
- Task 5: None

Help me debug why 3 tasks are returned instead of 2.
```

### Phase 4 Checklist

- [ ] Unit tests for models
- [ ] Unit tests for services
- [ ] Integration tests for API
- [ ] CLI command tests
- [ ] Edge cases covered
- [ ] Code coverage >= 70%
- [ ] All tests passing

---

## Phase 5: CI/CD Pipeline

**Duration:** 1-2 hours  
**Focus:** GitHub Actions, automated testing

### Goals
- Automated tests on every push
- Code quality checks
- Coverage reporting
- PR review workflow

### Step 5.1: GitHub Actions Workflow

```
Prompt Example:

Create a GitHub Actions workflow for TaskFlow that:

1. Triggers on push to main and pull requests
2. Runs on Python 3.11
3. Steps:
   - Checkout code
   - Set up Python
   - Install dependencies
   - Run linting (ruff)
   - Run type checking (mypy)
   - Run tests with coverage
   - Fail if coverage < 70%
   - Upload coverage report as artifact

Use caching for pip dependencies to speed up builds.
```

### Step 5.2: Expected Workflow File

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'
          cache: 'pip'
      
      - name: Install dependencies
        run: pip install -e ".[dev]"
      
      - name: Lint with ruff
        run: ruff check .
      
      - name: Type check with mypy
        run: mypy src/
      
      - name: Run tests
        run: pytest --cov=src --cov-report=xml --cov-fail-under=70
      
      - name: Upload coverage
        uses: actions/upload-artifact@v4
        with:
          name: coverage-report
          path: coverage.xml
```

### Step 5.3: PR Review Integration (Stretch)

Add AI-powered PR review:

```yaml
# .github/workflows/pr-review.yml
name: PR Review

on:
  pull_request:
    types: [opened, synchronize]

jobs:
  review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      
      # Add agentic review step here
      # (See Module 14 for detailed implementation)
```

### Phase 5 Checklist

- [ ] CI workflow runs on push/PR
- [ ] Tests run automatically
- [ ] Linting enforced
- [ ] Coverage threshold enforced
- [ ] Workflow passes on clean code
- [ ] PR review workflow (optional)

---

## Phase 6: Documentation

**Duration:** 1 hour  
**Focus:** README, API docs, code comments

### Goals
- Complete README with usage instructions
- API documentation
- Inline code documentation
- Architecture overview

### Step 6.1: README Content

```
Prompt Example:

Write a comprehensive README.md for TaskFlow including:

1. Project description and features
2. Installation instructions (pip, from source)
3. Quick start guide with examples
4. CLI command reference
5. API endpoint reference
6. Configuration options
7. Contributing guidelines
8. License
```

### Step 6.2: API Documentation

Auto-generate with FastAPI's OpenAPI:

```python
# Add to main.py
app = FastAPI(
    title="TaskFlow API",
    description="A task management REST API",
    version="1.0.0",
    docs_url="/docs",      # Swagger UI
    redoc_url="/redoc",    # ReDoc
)
```

### Phase 6 Checklist

- [ ] README complete with all sections
- [ ] API docs accessible at /docs
- [ ] Code has docstrings
- [ ] AGENTS.md updated with final architecture

---

## Stretch Goals

If you complete the core project, try these extensions:

### 1. Web Frontend
- Build a simple web UI with HTML/CSS/JS or React
- Connect to the REST API
- Implement all CRUD operations

### 2. User Authentication
- Add user accounts
- JWT authentication
- Per-user task isolation

### 3. Task Dependencies
- Tasks can depend on other tasks
- Blocked status for tasks with incomplete dependencies
- Dependency visualization

### 4. Notifications
- Due date reminders
- Email or webhook notifications
- Integration with Slack/Discord

### 5. Import/Export
- Export tasks to JSON/CSV
- Import from other task managers
- Backup and restore functionality

---

## Evaluation Criteria

Your project will be evaluated on:

### Code Quality (30%)
- Clean, readable code
- Proper separation of concerns
- Type hints and documentation
- Following language idioms

### Functionality (25%)
- All core features working
- Proper error handling
- Edge cases handled

### Testing (20%)
- Comprehensive test coverage
- Meaningful test cases
- Tests are maintainable

### CI/CD (15%)
- Working pipeline
- Automated quality checks
- Proper workflow structure

### Documentation (10%)
- Clear README
- API documentation
- Code comments where needed

---

## Submission

When complete, your project should include:

```
taskflow/
├── AGENTS.md              ✓ Project context file
├── README.md              ✓ Comprehensive documentation
├── pyproject.toml         ✓ Dependencies
├── .github/
│   └── workflows/
│       └── ci.yml         ✓ CI/CD pipeline
├── src/taskflow/          ✓ Application code
└── tests/                 ✓ Test suite
```

### Reflection Questions

After completing the project, answer these questions:

1. **What prompting patterns worked best?** Which types of prompts produced the best results?

2. **How did you manage context?** What strategies helped keep the AI on track?

3. **What did you do when the AI was wrong?** How did you course-correct?

4. **What would you do differently?** Lessons learned for next time?

5. **Where did AI help most?** Which tasks benefited most from AI assistance?

6. **Where did you need to intervene?** What required human judgment?

---

## Resources

- [Module 04: Effective Prompting](../04-effective-prompting/README.md)
- [Module 05: Memory and Context](../05-memory-and-context/README.md)
- [Module 14: CI/CD Integration](../14-cicd-integration/README.md)
- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [pytest Documentation](https://docs.pytest.org/)
- [Typer Documentation](https://typer.tiangolo.com/)

---

Good luck! Remember: the goal isn't just to build a task manager—it's to practice and demonstrate effective human-AI collaboration in software development.
