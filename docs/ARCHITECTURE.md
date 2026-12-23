# Technical Design Document — Placement Job Portal

**Task ID:** PK-FS-W1-02  
**Project:** Placement Job & Application Tracker Portal  
**Technology Stack:** Laravel, Vue 3, Inertia.js, Tailwind CSS, MySQL

## 1. Project Overview

The Placement Job Portal connects candidates with employers through a centralized recruitment platform. Candidates can manage profiles, search for opportunities, apply for jobs, and track application status. Employers can manage companies, publish opportunities, and review applications. Administrators manage users, moderate listings, and monitor activity.

The project will use a Laravel modular monolith with Vue 3 and Inertia.js. MySQL will provide relational data integrity.

## 2. Functional Requirements

The system includes 12 business modules.

| No. | Module | User Story | Priority |
|---|---|---|---|
| 1 | Authentication and RBAC | Users can securely register, log in, and access permitted features. | Mandatory |
| 2 | Candidate Profiles | Candidates can maintain education, experience, skills, and resume information. | Mandatory |
| 3 | Company Management | Employers can maintain company details. | Mandatory |
| 4 | Opportunity Management | Employers can create, update, publish, and close jobs. | Mandatory |
| 5 | Skills Management | Candidates maintain skills and employers specify required skills. | Mandatory |
| 6 | Job Search | Candidates filter opportunities by title, location, type, and skills. | Mandatory |
| 7 | Applications | Candidates apply for jobs and review their applications. | Mandatory |
| 8 | Status Tracking | Candidates track progress and employers update application status. | Mandatory |
| 9 | Notifications | Users receive notifications about relevant application events. | Mandatory |
| 10 | Dashboards and Analytics | Employers view application counts and recruitment progress. | Basic dashboard mandatory; advanced analytics stretch |
| 11 | Administration | Administrators manage accounts and moderate job listings. | Mandatory |
| 12 | Activity Logs | Administrators audit important platform actions. | Basic audit logging mandatory; advanced reporting stretch |

Stretch features include personalized job recommendations, saved searches, advanced analytics, downloadable reports, and scheduled email reminders.

## 3. Database Design

The database follows Third Normal Form (3NF). Skills are stored separately from candidates and opportunities, and many-to-many relationships use junction tables.

### 3.1 Table Definitions

**users**
- `id`: BIGINT primary key.
- `name`, `email`, `password`, `role`, `email_verified_at`, `timestamps`.
- Unique constraint on `email`.
- `role` is restricted to candidate, employer, or admin.

**candidate_profiles**
- `id`: BIGINT primary key.
- `user_id`: foreign key to `users.id`, unique.
- `phone`, `location`, `education`, `experience_years`, `resume_path`.
- One candidate profile per user.

**companies**
- `id`: BIGINT primary key.
- `owner_user_id`: foreign key to `users.id`.
- `name`, `description`, `website`, `location`, `verification_status`, `timestamps`.

**opportunities**
- `id`: BIGINT primary key.
- `company_id`: foreign key to `companies.id`.
- `created_by`: foreign key to `users.id`.
- `title`, `description`, `location`, `employment_type`, `salary_min`, `salary_max`, `status`, `application_deadline`, `published_at`, `timestamps`.

**skills**
- `id`: BIGINT primary key.
- `name`: unique skill name.

**opportunity_skill**
- `opportunity_id`: foreign key to `opportunities.id`.
- `skill_id`: foreign key to `skills.id`.
- Composite primary key `(opportunity_id, skill_id)`.

**candidate_skill**
- `candidate_id`: foreign key to `candidate_profiles.id`.
- `skill_id`: foreign key to `skills.id`.
- `proficiency_level`, `timestamps`.
- Composite primary key `(candidate_id, skill_id)`.

**applications**
- `id`: BIGINT primary key.
- `opportunity_id`: foreign key to `opportunities.id`.
- `candidate_id`: foreign key to `candidate_profiles.id`.
- `resume_path`, `cover_letter`, `status`, `applied_at`, `timestamps`.
- Composite unique constraint `(opportunity_id, candidate_id)` prevents duplicate applications.

**application_status_histories**
- `id`: BIGINT primary key.
- `application_id`: foreign key to `applications.id`.
- `from_status`, `to_status`.
- `changed_by`: foreign key to `users.id`.
- `note`, `created_at`.
- Records each transition as an append-only history entry.

**notifications**
- `id`: BIGINT primary key.
- `user_id`: foreign key to `users.id`.
- `type`, `title`, `message`, `read_at`, `timestamps`.

**activity_logs**
- `id`: BIGINT primary key.
- `actor_user_id`: nullable foreign key to `users.id`.
- `action`, `entity_type`, `entity_id`, `metadata`, `created_at`.
- Must not store passwords, tokens, or other secrets.

### 3.2 Entity Relationship Diagram

```mermaid
erDiagram
    USERS ||--o| CANDIDATE_PROFILES : owns
    USERS ||--o{ COMPANIES : manages
    COMPANIES ||--o{ OPPORTUNITIES : publishes
    USERS ||--o{ OPPORTUNITIES : creates
    CANDIDATE_PROFILES ||--o{ CANDIDATE_SKILL : has
    SKILLS ||--o{ CANDIDATE_SKILL : assigned
    OPPORTUNITIES ||--o{ OPPORTUNITY_SKILL : requires
    SKILLS ||--o{ OPPORTUNITY_SKILL : assigned
    CANDIDATE_PROFILES ||--o{ APPLICATIONS : submits
    OPPORTUNITIES ||--o{ APPLICATIONS : receives
    APPLICATIONS ||--o{ APPLICATION_STATUS_HISTORIES : tracks
    USERS ||--o{ APPLICATION_STATUS_HISTORIES : changes
    USERS ||--o{ NOTIFICATIONS : receives
    USERS ||--o{ ACTIVITY_LOGS : performs
```

### 3.3 Indexing Strategy

- Unique index on `users.email`.
- Unique composite index on `applications(opportunity_id, candidate_id)`.
- Composite index on `opportunities(status, published_at)` for published-job listings.
- Index on `opportunities(status, location, employment_type)` for common filters.
- Index on `opportunities(company_id, status)` for employer dashboards.
- Index on `applications(candidate_id, applied_at)` for candidate history.
- Index on `applications(opportunity_id, status)` for recruitment metrics.
- Index on `application_status_histories(application_id, created_at)` for status timelines.
- Index on `candidate_skill(skill_id, candidate_id)` for skill matching.
- Index on `notifications(user_id, read_at)` for unread notifications.

Indexes will be validated against real query patterns using realistic synthetic data. Foreign keys will have explicit deletion behavior chosen according to data-retention requirements.

## 4. Application Architecture

The application uses Laravel for backend routing and business logic, Inertia.js for server-driven page navigation, Vue 3 for frontend components, and MySQL for persistence.

### Request Flow

1. A user visits a Vue page or submits a form.
2. Laravel routes the request to a controller.
3. Form Request classes validate input.
4. Policies, Gates, or middleware enforce authorization.
5. Service classes execute business rules.
6. Eloquent models persist data in MySQL.
7. Queued Jobs process asynchronous tasks such as email notifications.
8. Inertia returns the relevant Vue page and props, while REST endpoints return JSON.

The API will use the `/api/v1` prefix. Web routes and API endpoints will share business services and authorization rules.

### Proposed Code Organization

- `app/Http/Controllers`: request handling.
- `app/Http/Requests`: validation.
- `app/Models`: entities and relationships.
- `app/Policies`: access control.
- `app/Services`: business logic.
- `app/Jobs`: asynchronous work.
- `resources/js/Pages`: Vue pages.
- `database/migrations`: schema definitions.
- `database/seeders`: synthetic test data.
- `tests/Feature`: application tests.
- `docs/ARCHITECTURE.md`: design documentation.

Application statuses should be centralized in a PHP backed enum, such as `ApplicationStatus`, to avoid inconsistent status strings.

## 5. Role-Based Access Control

| Action | Candidate | Employer | Admin |
|---|---|---|---|
| Manage own profile | Yes | Yes | Yes |
| Browse published jobs | Yes | Yes | Yes |
| Apply for opportunities | Yes | No | No |
| View own applications | Yes | No | Authorized oversight |
| Manage company jobs | No | Own company only | Moderation |
| Review applications | No | Own opportunities only | Authorized oversight |
| Change application status | No | Own opportunities only | Authorized intervention |
| Manage users and listings | No | No | Yes |
| View audit logs | No | No | Yes |

All permissions must be enforced server-side. Frontend conditionals improve usability but are not security controls. Every employer mutation must verify company ownership, and candidates must only access their own private application data.

## 6. Reliability, Security, and Performance

### Data Integrity
- Enforce duplicate-application prevention at the database level.
- Use transactions when updating application status and recording history.
- Keep status history append-only during ordinary application operations.
- Handle foreign-key restrictions and deletion behavior explicitly.

### File Security
- Store resumes on a private filesystem disk.
- Authorize each resume download through a Laravel Policy.
- Never expose predictable public URLs for private resumes.

### Performance
- Eager-load company and skill relationships to prevent N+1 queries.
- Paginate job listings and candidate applications.
- Use composite indexes aligned with filtering and sorting queries.
- Benchmark common search queries with representative synthetic data.

### Queues
Email notifications should run through Laravel Queues so slow network operations do not delay HTTP responses. Configure retry and backoff policies, and monitor failed jobs.

### Measurable Targets
- Initial job-search target: p95 response time below 300 ms under a documented test workload.
- Initial application submission target: p95 response time below 500 ms, excluding asynchronous email delivery.
- Zero duplicate applications for the same candidate and opportunity.
- All protected employer and candidate operations must pass automated authorization tests.

These are proposed targets to be measured during testing, not claims of existing performance.

## 7. Six-Week Implementation Plan

**Week 1: Setup and Design**
- Bootstrap Laravel, Vue 3, Inertia, Tailwind, and MySQL.
- Configure Git branches, README, environment template, and pull request template.
- Finalize schema, ERD, permissions, and technical design.

**Week 2: Database and Backend**
- Implement migrations, models, relationships, and seeders.
- Build profile management and core authorization.
- Test foreign keys and duplicate-application constraints.

**Week 3: Frontend and Job Workflows**
- Build candidate and employer dashboards.
- Implement job listing, searching, filtering, and application submission.
- Connect Vue pages to validated Laravel routes.

**Week 4: Permissions and Notifications**
- Complete resource ownership policies.
- Add application status history and queued notifications.
- Test role restrictions and query performance.

**Week 5: Testing and Security**
- Add feature tests for authentication, validation, and authorization.
- Test concurrent duplicate applications, expired deadlines, and invalid IDs.
- Review private resume access, environment isolation, and error handling.

**Week 6: Release and Demonstration**
- Run automated tests and the production frontend build.
- Verify clean installation using README instructions.
- Document APIs, known limitations, and deployment steps.
- Demonstrate the candidate-to-employer recruitment lifecycle.

## 8. Synthetic Data Policy

Use fictional users, companies, opportunities, skills, and applications for development and testing. Do not use real candidate records or production credentials.

The `.env` file, `vendor/`, and `node_modules/` must not be committed. Keep `.env.example` sanitized with placeholder values. Production configuration must disable debug output and protect application secrets.

## 9. Risks and Mitigations

| Risk | Mitigation |
|---|---|
| Concurrent duplicate applications | Composite unique constraint and graceful duplicate-key handling. |
| Unauthorized employer changes | Laravel Policies with ownership checks and feature tests. |
| Inconsistent application history | Transactional status updates and append-only history records. |
| Slow opportunity searches | Query-specific indexes, eager loading, pagination, and benchmarks. |
| Failed notifications | Queue retries, backoff, and failed-job monitoring. |
| Sensitive resume exposure | Private storage and authorized download endpoints. |
| Environment differences | Documented prerequisites and clean-install verification. |

## 10. Acceptance Criteria

The design is ready for implementation when:

1. All 12 business modules have defined user stories and priorities.
2. All required tables have documented keys and relationships.
3. Duplicate applications are prevented by a composite unique constraint.
4. Candidate, employer, and admin permissions are explicit.
5. Application history records status transitions, actor, note, and timestamp.
6. Search and dashboard indexes match expected query patterns.
7. The six-week plan includes testing, security, and release milestones.
8. Development uses synthetic data and excludes secrets from Git.

**Implementation status:** This document describes the intended design. Actual features, performance targets, and test results must be verified during development.

**End of Technical Design Document**
