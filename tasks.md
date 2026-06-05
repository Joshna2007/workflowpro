# WorkFlow Pro — Implementation Plan

## Overview
Full-stack workplace productivity management web app with JWT auth, role-based access, task management, dashboard analytics, and automated notifications.

---

## Phase 1: Project Scaffolding
- [x] Create Maven `pom.xml` (Java 17, Spring Boot 3.x, Security, JPA, MySQL, Thymeleaf, JWT)
- [x] Create `application.properties` (MySQL connection, JWT secret, JPA settings)
- [x] Create `schema.sql` with users, projects, tasks, notifications tables
- [x] Create main application class `WorkFlowProApplication.java`

## Phase 2: Domain Layer
- [x] Entity: `User` (id, name, email, password, role, department)
- [x] Entity: `Project` (id, name, description, startDate, endDate, status)
- [x] Entity: `Task` (id, title, description, project, assignedTo, priority, status, dueDate)
- [x] Entity: `Notification` (id, user, message, isRead, createdAt)
- [x] Enums: Role, TaskPriority, TaskStatus, ProjectStatus
- [x] JPA Repositories for all entities with custom query methods

## Phase 3: Security & JWT
- [x] `JwtUtil` — token generation and validation
- [x] `JwtFilter` — extract JWT from cookie, validate, set SecurityContext
- [x] `SecurityConfig` — filter chain, password encoder, role-based URL access
- [x] `LoginRequest` DTO
- [x] `AuthService` — authenticate, issue JWT cookie, logout

## Phase 4: Business Logic (Services)
- [x] `TaskService` — CRUD, role-scoped queries, filters, create with notification
- [x] `UserService` — list employees, progress stats, status badges
- [x] `DashboardService` — metrics (total, completed, dueToday, overdue), Kanban data, employee progress
- [x] `NotificationService` — create notifications, mark read, trigger on assign/deadline/overdue
- [x] DTOs: `TaskDTO`, `DashboardSummaryDTO`, `EmployeeProgressDTO`

## Phase 5: Scheduled Jobs
- [x] `OverdueTaskScheduler` — hourly job to mark tasks OVERDUE when due_date < today and status != DONE
- [x] Deadline notification check (tasks due within 24h)

## Phase 6: Controllers
- [x] `AuthController` — GET/POST `/login`, POST `/logout`
- [x] `DashboardController` — GET `/dashboard`
- [x] `TaskController` — GET `/tasks`, GET/POST `/tasks/new`, POST `/tasks/{id}/status`
- [x] `UserController` — GET `/employees`

## Phase 7: Thymeleaf UI (Bootstrap 5)
- [x] `fragments/layout.html` — sidebar nav, purple theme (#534AB7), avatar footer
- [x] `login.html` — email, password, role selector
- [x] `dashboard.html` — 4 metric cards, Kanban board (In Progress / Overdue), employee progress table
- [x] `tasks.html` — filterable task list (status, priority, assignee)
- [x] `task-form.html` — create/assign task form
- [x] `employees.html` — avatar, task count, progress bar, status badge

## Phase 8: Data Seeding & Testing
- [x] `DataInitializer` — seed admin, manager, employees, sample projects and tasks
- [ ] Verify Maven build compiles successfully *(requires Maven on PATH)*
- [ ] Manual test: login as each role, verify scoped data access

---

## Role-Based Access Matrix

| Feature              | ADMIN | MANAGER      | EMPLOYEE   |
|----------------------|-------|--------------|------------|
| Dashboard (all data) | ✓     | Dept only    | Own only   |
| Task list            | All   | Dept team    | Assigned   |
| Create task          | ✓     | ✓            | ✗          |
| Employees page       | All   | Dept team    | ✗          |

## Notification Triggers
1. Task assigned → notify assignee
2. Deadline within 24h → notify assignee
3. Task marked OVERDUE → notify assignee + manager

## UI Design Tokens
- Primary: `#534AB7`
- Cards: white surface, `0.5px` border
- Badges: green (On Track), amber (At Risk), red (Overdue)
- Sidebar with icons + user avatar at bottom
