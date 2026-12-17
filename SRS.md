# SPENTACH
## Software Requirements Specification (SRS)

**Project Title:** SpenTach: API Monitoring and Observability Platform  
**Project ID:** WT-141  
**Document Type:** Software Requirements Specification  
**Document Version:** 1.0  
**Document Status:** Final Baseline / Scope Locked  
**Project Domain:** Web Technologies  
**Deployment Target:** Cloudflare Free Tier  
**Primary Architecture:** Serverless, Event-Driven Architecture  
**Primary Monitoring Model:** External API Monitoring

---

# DOCUMENT CONTROL

| Attribute | Details |
|---|---|
| Product Name | SpenTach |
| Project Category | Web Application |
| Project Type | API Monitoring Platform |
| Intended Users | Developers and Development Teams |
| Frontend | React + TypeScript |
| Backend | Cloudflare Workers |
| Database | Cloudflare D1 |
| Scheduling | Cloudflare Cron Triggers |
| Deployment | Cloudflare |
| Initial Monitoring Target | 25 active monitors |
| Default Check Interval | 5 minutes |
| Scope Status | Locked |

## Product Tagline

**Monitor. Measure. Understand.**

## Product Definition

SpenTach is a web-based API monitoring and observability platform that enables developers to continuously monitor external API endpoints, measure their performance, analyse availability, detect service incidents and receive notifications about failures and recoveries.

The platform provides a centralised dashboard for managing API monitors, viewing historical performance, analysing service reliability and maintaining incident records.

---

# 1. INTRODUCTION

## 1.1 Purpose

This document defines the complete software requirements for SpenTach.

It specifies the functional requirements, non-functional requirements, system architecture, database structure, external interfaces, security requirements, deployment constraints, testing strategy and acceptance criteria.

The document serves as the authoritative reference for designing, implementing, testing and deploying the application.

## 1.2 Background

Modern applications depend on APIs for communication between frontend applications, backend services, databases, authentication systems and external providers.

An API may become unavailable, return unexpected responses or experience performance degradation without the developer immediately noticing.

Common monitoring problems include:

- Unexpected API downtime.
- Slow response times.
- HTTP errors.
- Intermittent connectivity failures.
- Invalid API responses.
- SSL certificate expiry.
- Lack of historical performance information.
- Delayed incident detection.
- Absence of reliable notification mechanisms.

SpenTach addresses these problems by periodically checking registered API endpoints and maintaining their availability and performance information.

## 1.3 Problem Statement

Developers require a reliable and accessible platform to determine whether their APIs are operational, how quickly they respond and when service interruptions occur.

Without a monitoring solution, developers may depend on manual testing or user complaints to discover failures.

SpenTach aims to automate API health monitoring and provide meaningful performance information through a centralised web application.

## 1.4 Objectives

The primary objectives are:

1. Provide continuous monitoring of registered external APIs.
2. Measure API response times and availability.
3. Detect unexpected HTTP responses and connection failures.
4. Maintain historical monitoring records.
5. Calculate uptime and performance metrics.
6. Detect service degradation and outages.
7. Generate and maintain incident records.
8. Notify users about failures and recoveries.
9. Validate API responses against configurable expectations.
10. Monitor SSL certificate validity and expiry.
11. Generate public service status pages.
12. Support geographically distributed monitoring.
13. Provide a secure, scalable and resource-conscious architecture.
14. Deploy the initial application using Cloudflare's free infrastructure.

## 1.5 Intended Audience

- Software developers.
- Backend developers.
- API administrators.
- Small development teams.
- Web application developers.
- Students and academic evaluators.
- System administrators.

## 1.6 Definitions and Terminology

| Term | Definition |
|---|---|
| API | Application Programming Interface |
| Endpoint | A specific URL through which an API operation is accessed |
| Monitor | A configured API endpoint being monitored |
| Uptime | Percentage of successful monitoring checks |
| Latency | Time taken for an API request to complete |
| P50 | Median response time |
| P95 | Response time within which 95% of observations fall |
| P99 | Response time within which 99% of observations fall |
| Incident | A detected service failure or degradation event |
| Recovery | Transition of an affected service back to its expected operating condition |
| Cron Trigger | A scheduled event that activates a serverless function |
| Worker | Cloudflare's serverless execution environment |
| D1 | Cloudflare's serverless SQL database |
| SSRF | Server-Side Request Forgery |
| TLS | Transport Layer Security |
| Probe | An execution environment that performs a monitoring check |
| Status Page | A public page showing selected service-health information |

---

# 2. PROJECT SCOPE

## 2.1 Core Scope

SpenTach shall provide the following capabilities:

1. User registration and authentication.
2. API endpoint registration and configuration.
3. Automated periodic API monitoring.
4. HTTP response and latency measurement.
5. API availability classification.
6. Historical performance analytics.
7. Uptime and error-rate calculations.
8. Incident detection and management.
9. Email and Telegram notifications.
10. Configurable response validation.
11. SSL certificate monitoring.
12. Public service status pages.
13. Multi-region monitoring.
14. User-specific monitoring management.
15. Administrative and operational monitoring.
16. Resource and usage management.

## 2.2 Included Product Capabilities

| Module | Description |
|---|---|
| Authentication | Registration, login, logout and user management |
| Dashboard | Central overview of API health |
| Monitor Management | Add, configure, edit, pause and delete monitors |
| Monitoring Engine | Scheduled HTTP checks |
| Scheduler | Determines when monitors are due |
| Analytics | Uptime, latency, error rate and historical charts |
| Incident Management | Failure detection and recovery tracking |
| Notification Management | Email and Telegram alerts |
| Response Validation | HTTP and JSON response verification |
| SSL Monitoring | Certificate validity and expiry checks |
| Status Pages | Public service-health information |
| Multi-Region Monitoring | Independent regional monitoring probes |
| Administration | Usage, configuration and system health |

## 2.3 Explicitly Excluded Capabilities

The following are not part of the product scope:

- Hosting users' backend applications.
- Deploying users' APIs.
- Executing arbitrary user-submitted code.
- Full application performance monitoring through an SDK.
- Distributed tracing of internal application requests.
- Load testing and stress testing.
- Vulnerability scanning.
- Automatic repair of monitored services.
- Managing private infrastructure through an installed agent.
- Replacing a complete enterprise observability platform.

SpenTach focuses on external API monitoring, not general-purpose infrastructure management.

## 2.4 Release Classification

The entire product scope is locked. Implementation shall occur in controlled releases.

| Release | Included capabilities |
|---|---|
| V1.0 | Authentication, monitor management, scheduled checks, analytics, incidents and notifications |
| V1.1 | Advanced response validation and SSL monitoring |
| V1.2 | Public status pages and reporting |
| V2.0 | Multi-region monitoring and expanded operational capabilities |

A feature being assigned to a later release does not remove it from the approved product scope.

---

# 3. USER ROLES AND ACCESS CONTROL

## 3.1 Registered User

A registered user shall be able to:

- Access the dashboard.
- Create and manage API monitors.
- View monitoring results.
- Configure monitoring conditions.
- View incidents.
- Configure notification preferences.
- Create public status pages.
- Access account settings.

## 3.2 Administrator

An administrator shall be able to:

- Inspect platform usage.
- Monitor system health.
- Review execution failures.
- Inspect operational logs.
- Manage platform-level quotas.
- Review abuse and security events.
- Disable abusive or prohibited monitoring configurations.

## 3.3 Public Visitor

An unauthenticated visitor shall only be able to:

- Access public status pages.
- View explicitly published service information.

A public visitor shall not be able to access private monitors, user profiles or internal monitoring records.

---

# 4. FUNCTIONAL REQUIREMENTS

## 4.1 Authentication and User Management

**FR-001:** The system shall allow users to register using valid account information.

**FR-002:** The system shall authenticate registered users.

**FR-003:** The system shall support secure logout.

**FR-004:** The system shall maintain authenticated user sessions.

**FR-005:** Users shall be able to update their profile information.

**FR-006:** Users shall be able to configure notification preferences.

**FR-007:** Users shall only access resources belonging to their accounts unless explicitly made public.

**FR-008:** The system shall provide secure password-reset functionality where supported by the configured email provider.

**FR-009:** The system shall protect authentication endpoints against brute-force attempts.

## 4.2 Dashboard

**FR-010:** The application shall provide a central monitoring dashboard.

**FR-011:** The dashboard shall display the total number of registered monitors.

**FR-012:** The dashboard shall display the number of operational endpoints.

**FR-013:** The dashboard shall display degraded endpoints.

**FR-014:** The dashboard shall display unavailable endpoints.

**FR-015:** The dashboard shall display paused and unknown endpoints.

**FR-016:** The dashboard shall display overall uptime information.

**FR-017:** The dashboard shall display average response time.

**FR-018:** The dashboard shall display recent incidents.

**FR-019:** The dashboard shall display recent monitoring activity.

**FR-020:** The dashboard shall allow users to navigate to individual monitor details.

## 4.3 API Monitor Management

**FR-021:** Users shall be able to create a new monitor.

**FR-022:** Each monitor shall contain the following configuration:

- Monitor name.
- Endpoint URL.
- HTTP method.
- Monitoring interval.
- Request timeout.
- Expected HTTP status.
- Response-time threshold.
- Optional request headers.
- Optional request body.
- Optional authentication settings.
- Optional tags.

**FR-023:** The system shall support GET, POST, PUT, PATCH, DELETE and HEAD requests, subject to safety and execution restrictions.

**FR-024:** Users shall be able to edit monitor configurations.

**FR-025:** Users shall be able to delete monitors.

**FR-026:** Users shall be able to pause monitoring.

**FR-027:** Users shall be able to resume monitoring.

**FR-028:** Users shall be able to manually trigger a monitoring check.

**FR-029:** Users shall be able to organise monitors using tags or categories.

**FR-030:** Users shall be able to search and filter monitors.

**FR-031:** Users shall be able to configure supported monitoring intervals.

**FR-032:** The system shall validate monitor configurations before saving them.

## 4.4 Monitoring Engine

**FR-033:** The monitoring engine shall periodically execute configured monitoring checks.

**FR-034:** The engine shall send HTTP requests to registered endpoints.

**FR-035:** The engine shall measure request duration.

**FR-036:** The engine shall capture HTTP status codes.

**FR-037:** The engine shall identify connection errors.

**FR-038:** The engine shall identify request timeouts.

**FR-039:** The engine shall identify unexpected response codes.

**FR-040:** The engine shall record failed monitoring attempts.

**FR-041:** The engine shall operate independently of browser sessions.

**FR-042:** A failure in one monitoring check shall not terminate the entire monitoring process.

**FR-043:** The engine shall support bounded request concurrency.

**FR-044:** The engine shall support controlled retries where configured.

**FR-045:** The engine shall update the next scheduled execution time after processing a check.

**FR-046:** The engine shall avoid executing paused monitors.

**FR-047:** The engine shall prevent overlapping executions of the same monitor where possible.

**FR-048:** The engine shall record the execution timestamp and monitoring result.

### 4.4.1 Monitoring Result Fields

Each monitoring result shall include:

- Result identifier.
- Monitor identifier.
- Execution timestamp.
- HTTP status code, if received.
- Response duration.
- Success or failure classification.
- Failure reason.
- Timeout information.
- Response validation result, when applicable.
- Probe region, when applicable.

## 4.5 API Health Classification

**FR-049:** The system shall classify monitor health using configurable conditions.

The initial health states shall be:

| State | Meaning |
|---|---|
| Operational | Expected response conditions satisfied |
| Degraded | API responds but violates a performance or validation condition |
| Down | API fails configured availability conditions |
| Paused | Monitoring intentionally disabled |
| Unknown | Insufficient or unavailable monitoring information |

**FR-050:** The system shall distinguish transport failures from response-validation failures.

**FR-051:** The system shall distinguish an unavailable endpoint from a slow but responding endpoint.

**FR-052:** Health classification shall be based on the monitor's configured expectations.

## 4.6 Scheduling Engine

**FR-053:** The application shall use scheduled background execution to initiate monitoring checks.

**FR-054:** The scheduler shall identify monitors whose next execution time is due.

**FR-055:** The scheduler shall support multiple monitors in a single execution.

**FR-056:** The scheduler shall use batching and pagination to control execution size.

**FR-057:** The scheduler shall respect configured monitoring intervals.

**FR-058:** The scheduler shall prevent unbounded monitoring workloads.

**FR-059:** The scheduler shall handle missed or delayed executions safely.

**FR-060:** The scheduler shall maintain execution state independently of the frontend.

### Monitoring Interval Policy

The initial application policy shall be:

| Interval | Availability |
|---|---|
| 5 minutes | Default |
| 10 minutes | Supported |
| 15 minutes | Supported |
| 30 minutes | Supported |
| 60 minutes | Supported |

Actual execution shall remain subject to platform quotas and account configuration.

## 4.7 Performance Analytics

**FR-061:** The system shall calculate uptime percentages.

**FR-062:** The system shall calculate average response time.

**FR-063:** The system shall calculate minimum response time.

**FR-064:** The system shall calculate maximum response time.

**FR-065:** The system shall calculate P50 latency.

**FR-066:** The system shall calculate P95 latency.

**FR-067:** The system shall calculate P99 latency.

**FR-068:** The system shall calculate error rates.

**FR-069:** The system shall display response-time charts.

**FR-070:** The system shall display historical availability information.

**FR-071:** Users shall be able to select different reporting periods.

**FR-072:** The system shall support 24-hour, 7-day and 30-day views.

**FR-073:** The system shall support historical monitoring-result retrieval.

**FR-074:** The system shall distinguish missing data from successful monitoring.

**FR-075:** The system shall support hourly and daily aggregated metrics.

### 4.7.1 Uptime Calculation

Uptime shall be calculated as:

Uptime Percentage = (Successful Checks / Total Valid Checks) × 100

Checks that were not executed or were invalid shall not silently be counted as successful.

The dashboard shall identify the time range and measurement basis of displayed uptime.

## 4.8 Incident Management

**FR-076:** The system shall detect potential service outages.

**FR-077:** The system shall detect performance degradation.

**FR-078:** The system shall create incident records when configured failure conditions are met.

**FR-079:** The system shall record incident start timestamps.

**FR-080:** The system shall record incident recovery timestamps.

**FR-081:** The system shall calculate incident duration.

**FR-082:** The system shall maintain incident history.

**FR-083:** The system shall distinguish active incidents from resolved incidents.

**FR-084:** The system shall suppress duplicate incidents for an existing outage.

**FR-085:** The system shall record incident state transitions.

**FR-086:** The system shall support configurable consecutive-failure and recovery conditions.

## 4.9 Alert and Notification Management

**FR-087:** The system shall support email notifications.

**FR-088:** The system shall support Telegram notifications.

**FR-089:** Users shall be able to enable or disable notification channels.

**FR-090:** The system shall notify users when an API becomes unavailable.

**FR-091:** The system shall notify users when an API recovers.

**FR-092:** The system shall notify users when configured performance thresholds are exceeded.

**FR-093:** The system shall support notification cooldown policies.

**FR-094:** The system shall prevent duplicate alerts for the same unresolved incident.

**FR-095:** The system shall maintain notification delivery records.

**FR-096:** Notification failures shall not interrupt monitoring execution.

## 4.10 Response Validation

**FR-097:** Users shall be able to configure expected response conditions.

**FR-098:** The system shall validate expected HTTP status codes.

**FR-099:** The system shall support basic response-body validation.

**FR-100:** The system shall support JSON response parsing.

**FR-101:** Users shall be able to configure expected JSON fields.

**FR-102:** Users shall be able to configure expected field values or simple conditions.

**FR-103:** The system shall report validation failures separately from HTTP transport failures.

**FR-104:** The system shall support configurable validation rules without executing arbitrary user code.

## 4.11 SSL Certificate Monitoring

**FR-105:** The system shall inspect TLS certificates of supported HTTPS endpoints.

**FR-106:** The system shall record certificate issuer information where available.

**FR-107:** The system shall record certificate validity start and end dates.

**FR-108:** The system shall identify certificates approaching expiry.

**FR-109:** The system shall notify users when configured expiry thresholds are reached.

**FR-110:** Certificate inspection failures shall be recorded separately from ordinary HTTP failures.

## 4.12 Public Status Pages

**FR-111:** Users shall be able to create public status pages.

**FR-112:** Users shall be able to configure status-page titles and identifiers.

**FR-113:** Users shall be able to select which monitors appear publicly.

**FR-114:** The status page shall display current service health.

**FR-115:** The status page shall display relevant incident information.

**FR-116:** Users shall be able to enable or disable public access.

**FR-117:** Public pages shall not expose private endpoint credentials.

**FR-118:** Public pages shall not expose private request headers or request bodies.

**FR-119:** Public pages shall display only explicitly approved information.

## 4.13 Multi-Region Monitoring

**FR-120:** The system shall support geographically distributed monitoring probes.

**FR-121:** The system shall identify the geographical region associated with each check.

**FR-122:** The system shall maintain regional monitoring results.

**FR-123:** The system shall support regional response-time comparisons.

**FR-124:** The system shall identify differences in regional availability.

**FR-125:** The system shall display regional monitoring information.

**FR-126:** The system shall distinguish actual regional probe results from centrally executed checks.

Multi-region monitoring shall require independently deployed probes or an equivalent external monitoring infrastructure. A single Worker execution shall not be presented as multiple independent geographical observations.

## 4.14 Administrative Management

**FR-127:** Administrators shall be able to inspect platform usage.

**FR-128:** Administrators shall be able to inspect monitoring execution failures.

**FR-129:** Administrators shall be able to inspect operational logs.

**FR-130:** Administrators shall be able to enforce monitoring quotas.

**FR-131:** Administrators shall be able to review prohibited or abusive monitor configurations.

**FR-132:** The platform shall maintain relevant administrative audit records.

---

# 5. NON-FUNCTIONAL REQUIREMENTS

## 5.1 Performance

**NFR-001:** Dashboard pages should load within three seconds under normal deployment conditions.

**NFR-002:** Monitoring checks should execute close to their scheduled time, subject to platform scheduling constraints.

**NFR-003:** The system shall use efficient database queries.

**NFR-004:** The system shall use bounded concurrent HTTP requests.

**NFR-005:** Dashboard requests shall not depend on the completion of monitoring jobs.

**NFR-006:** Historical analytics shall use aggregation where appropriate.

## 5.2 Reliability

**NFR-007:** The monitoring engine shall operate independently of user browser sessions.

**NFR-008:** Temporary failures shall not permanently terminate scheduled monitoring.

**NFR-009:** Failed checks shall be recorded when possible.

**NFR-010:** Database operations shall use appropriate error handling.

**NFR-011:** Incident transitions shall be processed consistently.

**NFR-012:** Duplicate scheduling and result processing shall be controlled through idempotent operations where appropriate.

## 5.3 Security

**NFR-013:** Passwords shall be stored using secure password hashing.

**NFR-014:** Application traffic shall use HTTPS.

**NFR-015:** The application shall enforce user-level access control.

**NFR-016:** Sensitive API credentials shall be protected using appropriate encryption.

**NFR-017:** Credentials shall not be returned in ordinary API responses.

**NFR-018:** The monitoring engine shall prevent Server-Side Request Forgery.

**NFR-019:** The system shall block prohibited private, loopback and link-local destinations.

**NFR-020:** The system shall block access to cloud metadata endpoints.

**NFR-021:** The system shall validate DNS resolution and redirects to prevent access to prohibited destinations.

**NFR-022:** The system shall enforce request-size limits.

**NFR-023:** The system shall enforce execution timeouts.

**NFR-024:** The system shall enforce concurrency limits.

**NFR-025:** The system shall apply authentication rate limits.

**NFR-026:** Public status pages shall expose only approved information.

**NFR-027:** Monitoring request headers and bodies shall be protected from accidental disclosure.

## 5.4 Usability

**NFR-028:** The interface shall be responsive.

**NFR-029:** The dashboard shall use consistent status indicators.

**NFR-030:** The application shall provide understandable error messages.

**NFR-031:** Users shall be able to configure a basic monitor without extensive technical knowledge.

**NFR-032:** Historical charts shall include clear labels and time ranges.

## 5.5 Maintainability

**NFR-033:** The system shall follow modular architecture.

**NFR-034:** Scheduling, monitoring, analytics, incidents and notifications shall have separate logical responsibilities.

**NFR-035:** Environment-specific configuration shall be separated from application source code.

**NFR-036:** The codebase shall use version control.

**NFR-037:** The application shall provide appropriate logging and debugging information.

## 5.6 Scalability

**NFR-038:** The application shall support multiple users.

**NFR-039:** The scheduler shall support batched monitor execution.

**NFR-040:** The system shall enforce account-level usage quotas.

**NFR-041:** The architecture shall permit additional monitoring probes.

**NFR-042:** Data retention and aggregation shall control database growth.

---

# 6. SYSTEM ARCHITECTURE

## 6.1 Architecture Model

SpenTach shall follow a serverless, event-driven architecture.

The frontend, application API and monitoring engine shall operate independently.

The monitoring engine shall not require a continuously running application server.

## 6.2 Technology Stack

### Frontend

- React
- TypeScript
- Vite
- Tailwind CSS
- Recharts
- React Router

### Backend

- Cloudflare Workers
- TypeScript
- Cloudflare Workers Runtime
- REST API architecture

### Database

- Cloudflare D1
- SQLite-compatible relational database

### Scheduling

- Cloudflare Cron Triggers
- Scheduled Worker execution
- Database-driven monitor scheduling

### Monitoring

- Fetch API
- HTTP request and response processing
- TLS certificate inspection
- Configurable validation logic

### Notifications

- Email delivery provider
- Telegram Bot API

### Deployment

- Cloudflare Workers
- Cloudflare static assets
- Cloudflare D1

## 6.3 High-Level Architecture

```text
                  USERS
                    |
                    v
          REACT + TYPESCRIPT
             FRONTEND
                    |
                    v
          CLOUDFLARE WORKERS
             REST API
                    |
          +---------+---------+
          |                   |
          v                   v
       AUTHENTICATION       D1 DATABASE
          |                   |
          +---------+---------+
                    |
                    v
              MONITOR CONFIG
                    |
                    v
             CRON SCHEDULER
                    |
                    v
             MONITOR WORKER
                    |
          +---------+---------+
          |         |         |
          v         v         v
        API 1     API 2     API N
          |         |         |
          +---------+---------+
                    |
                    v
           RESULT PROCESSING
                    |
          +---------+---------+
          |         |         |
          v         v         v
       ANALYTICS INCIDENTS  ALERTS
                    |
                    v
              D1 DATABASE
```

## 6.4 Frontend Architecture

The frontend shall be divided into logical modules:

- Authentication.
- Dashboard.
- Monitor management.
- Monitor details.
- Analytics.
- Incident management.
- Notification settings.
- Status-page management.
- User profile.
- Administration.

## 6.5 Backend Architecture

The backend shall contain logically separated services:

- Authentication service.
- User management service.
- Monitor configuration service.
- Scheduling service.
- Monitoring execution service.
- Analytics service.
- Incident management service.
- Notification service.
- SSL monitoring service.
- Status-page service.
- Administration service.

These responsibilities may be deployed as modules within a single Worker application or as separate Workers where justified.

## 6.6 Monitoring Execution Workflow

1. A Cron Trigger activates the scheduled Worker.
2. The scheduler retrieves monitors due for execution.
3. The scheduler selects a bounded batch.
4. The monitoring engine validates the target destination.
5. The engine sends the configured HTTP request.
6. The response duration and status are captured.
7. Response-validation rules are applied.
8. The result is classified.
9. The result is persisted.
10. Incident conditions are evaluated.
11. Notifications are generated where necessary.
12. The next execution time is updated.

## 6.7 Scheduling Design

The initial deployment shall use a five-minute Cron Trigger.

Individual monitors shall maintain their own next execution timestamps.

The scheduler shall query due monitors using the database rather than requiring an independent Cron Trigger for each endpoint.

The scheduler shall implement:

- Batch processing.
- Pagination.
- Bounded concurrency.
- Timeout handling.
- Duplicate-execution protection.
- Idempotent result handling.
- Retry controls.
- Resource-aware execution.

---

# 7. DATABASE REQUIREMENTS

## 7.1 Database Platform

The initial deployment shall use Cloudflare D1.

The database shall maintain relational data for users, monitors, monitoring results, incidents, notifications and status pages.

## 7.2 Database Entities

### 7.2.1 Users

| Field | Description |
|---|---|
| user_id | Primary identifier |
| name | User name |
| email | Unique email address |
| password_hash | Securely hashed password |
| role | User or administrator |
| created_at | Account creation time |
| updated_at | Last update time |

### 7.2.2 Monitors

| Field | Description |
|---|---|
| monitor_id | Primary identifier |
| user_id | Owner |
| monitor_name | Monitor title |
| endpoint_url | Target API URL |
| http_method | HTTP method |
| interval | Monitoring interval |
| timeout | Request timeout |
| expected_status | Expected response status |
| latency_threshold | Maximum acceptable latency |
| headers | Protected request headers |
| request_body | Optional request body |
| auth_configuration | Protected authentication data |
| current_status | Current health state |
| is_paused | Monitoring state |
| next_check_at | Next scheduled execution |
| created_at | Creation timestamp |
| updated_at | Last update timestamp |

### 7.2.3 Monitor Results

| Field | Description |
|---|---|
| result_id | Primary identifier |
| monitor_id | Associated monitor |
| checked_at | Execution timestamp |
| status_code | HTTP status |
| response_time | Measured duration |
| is_success | Success classification |
| failure_reason | Error information |
| validation_result | Validation outcome |
| probe_region | Execution region |

### 7.2.4 Incidents

| Field | Description |
|---|---|
| incident_id | Primary identifier |
| monitor_id | Associated monitor |
| incident_type | Outage or degradation |
| started_at | Incident start |
| resolved_at | Recovery timestamp |
| duration | Incident duration |
| incident_status | Active or resolved |

### 7.2.5 Notifications

| Field | Description |
|---|---|
| notification_id | Primary identifier |
| user_id | Recipient |
| incident_id | Associated incident |
| channel | Email or Telegram |
| delivery_status | Delivery state |
| sent_at | Attempt timestamp |

### 7.2.6 Status Pages

| Field | Description |
|---|---|
| status_page_id | Primary identifier |
| user_id | Owner |
| title | Page title |
| public_slug | Public identifier |
| is_public | Visibility state |
| created_at | Creation timestamp |

### 7.2.7 Status Page Monitors

| Field | Description |
|---|---|
| status_page_id | Associated status page |
| monitor_id | Published monitor |

### 7.2.8 Monitor Tags

| Field | Description |
|---|---|
| tag_id | Primary identifier |
| user_id | Tag owner |
| tag_name | Tag name |

### 7.2.9 Monitor Tag Mapping

| Field | Description |
|---|---|
| monitor_id | Associated monitor |
| tag_id | Associated tag |

### 7.2.10 SSL Records

| Field | Description |
|---|---|
| ssl_record_id | Primary identifier |
| monitor_id | Associated monitor |
| issuer | Certificate issuer |
| valid_from | Certificate start date |
| valid_until | Expiry date |
| checked_at | Inspection timestamp |

### 7.2.11 Regional Results

| Field | Description |
|---|---|
| regional_result_id | Primary identifier |
| monitor_id | Associated monitor |
| region | Probe region |
| checked_at | Execution timestamp |
| response_time | Response duration |
| status_code | HTTP status |
| is_success | Result classification |

### 7.2.12 Audit Logs

| Field | Description |
|---|---|
| audit_id | Primary identifier |
| user_id | Associated user |
| action | Recorded action |
| resource_type | Affected resource |
| resource_id | Resource identifier |
| created_at | Event timestamp |

## 7.3 Database Constraints

- Primary keys shall uniquely identify records.
- Foreign keys shall maintain relationships.
- User-owned records shall reference valid users.
- Monitor results shall reference existing monitors.
- Duplicate monitor configurations shall be handled according to application rules.
- Frequently queried fields shall have appropriate indexes.
- Sensitive credentials shall not be stored in plaintext.
- Deleted monitor handling shall preserve referential integrity.

## 7.4 Data Retention

The initial retention policy shall be:

| Data | Retention |
|---|---|
| Detailed monitoring results | 7 days |
| Hourly aggregates | 30 days |
| Daily aggregates | 365 days |
| Incident history | Retained within configured quotas |
| Audit records | Retained according to operational policy |

Retention jobs shall remove expired detailed records without deleting required aggregates or active incident information.

---

# 8. EXTERNAL INTERFACE REQUIREMENTS

## 8.1 User Interface Pages

The application shall contain the following pages:

1. Landing Page.
2. Registration Page.
3. Login Page.
4. Main Dashboard.
5. Monitor Listing.
6. Add Monitor.
7. Edit Monitor.
8. Monitor Details.
9. Performance Analytics.
10. Incident History.
11. Incident Details.
12. Notification Settings.
13. SSL Certificate Details.
14. Status Page Management.
15. Public Status Page.
16. User Profile.
17. Administrative Dashboard.

## 8.2 Dashboard Interface

The main dashboard shall display:

- Total monitors.
- Operational monitors.
- Degraded monitors.
- Down monitors.
- Paused monitors.
- Overall uptime.
- Average response time.
- Recent incidents.
- Performance charts.
- Recent monitoring activity.

## 8.3 Monitor Details Interface

Each monitor details page shall display:

- Monitor configuration.
- Current health state.
- Latest HTTP response.
- Latest response duration.
- Uptime history.
- Latency history.
- Error rate.
- Incident history.
- SSL information, where applicable.
- Manual check action.
- Pause and resume controls.

## 8.4 Proposed REST API

All authenticated endpoints shall enforce user ownership and access permissions.

| Method | Endpoint | Purpose |
|---|---|---|
| POST | /api/auth/register | Register user |
| POST | /api/auth/login | Authenticate user |
| POST | /api/auth/logout | Logout |
| GET | /api/auth/me | Retrieve current user |
| GET | /api/dashboard/summary | Dashboard information |
| GET | /api/monitors | List monitors |
| POST | /api/monitors | Create monitor |
| GET | /api/monitors/{id} | Retrieve monitor |
| PUT | /api/monitors/{id} | Update monitor |
| DELETE | /api/monitors/{id} | Delete monitor |
| POST | /api/monitors/{id}/pause | Pause monitor |
| POST | /api/monitors/{id}/resume | Resume monitor |
| POST | /api/monitors/{id}/check | Manual check |
| GET | /api/monitors/{id}/results | Monitoring results |
| GET | /api/monitors/{id}/incidents | Incident history |
| GET | /api/analytics | Analytics information |
| GET | /api/notifications | Notification history |
| PUT | /api/notifications/settings | Update notification settings |
| POST | /api/status-pages | Create status page |
| GET | /api/status-pages | List owned status pages |
| GET | /api/status-pages/{slug} | Public status page |

Additional endpoints may be introduced for SSL, validation, administration and regional monitoring.

---

# 9. BUSINESS RULES

**BR-001:** Only authenticated users may create private monitors.

**BR-002:** Users shall only manage monitors belonging to their accounts.

**BR-003:** Paused monitors shall not receive scheduled monitoring checks.

**BR-004:** A monitoring check shall be successful only when its configured success conditions are satisfied.

**BR-005:** A response exceeding its configured latency threshold may be classified as degraded.

**BR-006:** Incident creation shall follow configured failure-detection conditions.

**BR-007:** Incident recovery shall be recorded separately from incident detection.

**BR-008:** Duplicate incidents shall be suppressed for an existing unresolved outage.

**BR-009:** Duplicate notifications shall be suppressed according to alert policies.

**BR-010:** Monitoring execution shall respect platform quotas.

**BR-011:** Users shall not be permitted to monitor prohibited internal network destinations.

**BR-012:** Public status pages shall expose only explicitly selected information.

**BR-013:** Missing monitoring data shall not be treated as successful monitoring.

**BR-014:** Multi-region results shall only be presented when actual independent regional checks have been performed.

**BR-015:** Historical metrics shall be calculated using valid monitoring records and clearly identified time periods.

**BR-016:** The system shall enforce resource limits on request size, timeout and concurrency.

---

# 10. SECURITY REQUIREMENTS

## 10.1 Authentication Security

- Secure password hashing.
- Session management.
- Authentication rate limiting.
- Secure logout.
- Protection against unauthorised access.
- Appropriate password-reset procedures.

## 10.2 API Security

- HTTPS communication.
- Input validation.
- Output validation.
- Access-control enforcement.
- Rate limiting.
- Secure error handling.
- Protection against injection attacks.

## 10.3 SSRF Prevention

Because SpenTach sends HTTP requests to user-supplied URLs, it must prevent users from accessing internal infrastructure through the monitoring engine.

The application shall:

1. Validate submitted URLs.
2. Restrict supported protocols to HTTP and HTTPS.
3. Reject prohibited IP ranges.
4. Reject loopback and private network destinations.
5. Block cloud metadata endpoints.
6. Validate DNS resolution.
7. Revalidate redirect destinations.
8. Prevent DNS-rebinding and related resolution-based bypasses.
9. Apply request-size and timeout restrictions.
10. Limit redirects.
11. Avoid unrestricted access to internal services.

## 10.4 Credential Protection

- API credentials shall be encrypted at rest using an appropriate key-management approach.
- Secrets shall not be returned in normal API responses.
- Secrets shall not appear in logs.
- Secrets shall not appear on public status pages.
- Access to stored credentials shall be restricted.

## 10.5 Public Data Protection

Public status pages shall expose only approved information.

The following shall remain private:

- Authentication headers.
- API keys.
- Request bodies.
- Private monitor configurations.
- Internal failure diagnostics containing sensitive information.
- User account details.

---

# 11. DEPLOYMENT AND INFRASTRUCTURE

## 11.1 Deployment Platform

The initial application shall target Cloudflare's free offerings.

The deployment shall use:

- Cloudflare Workers for application APIs.
- Cloudflare static assets for frontend delivery.
- Cloudflare D1 for relational storage.
- Cloudflare Cron Triggers for scheduled monitoring.
- Cloudflare environment bindings for configuration and secrets.

## 11.2 Resource Constraints

The system shall account for the following Cloudflare Workers Free limits, subject to changes in provider policies:

| Resource | Published Free Limit |
|---|---:|
| Worker requests | 100,000 per day |
| CPU time per invocation | 10 ms |
| Memory | 128 MB |
| Subrequests per invocation | 50 |
| Simultaneous outgoing connections | 6 |
| Cron Triggers | 5 per account |

The application shall be designed around these constraints.

Network waiting time shall not be treated as CPU execution time, although HTTP calls and database operations still consume other platform resources.

## 11.3 D1 Resource Constraints

The initial design shall account for the published D1 Free limits:

| Resource | Published Free Limit |
|---|---:|
| Rows read | 5 million per day |
| Rows written | 100,000 per day |
| Maximum database size | 500 MB |
| Total account storage | 5 GB |

Provider quotas may change and shall be verified before deployment.

## 11.4 Initial Deployment Target

The initial deployment shall target:

- Approximately 25 active monitors.
- Five-minute default monitoring interval.
- One central scheduled monitoring process.
- Bounded concurrent execution.
- Seven-day detailed-result retention.
- Aggregated historical analytics.
- Email and Telegram notifications.

This is a design target, not a guarantee of unlimited monitoring capacity.

## 11.5 Deployment Architecture

```text
                  INTERNET
                     |
                     v
             CLOUDFLARE EDGE
                     |
             +-------+-------+
             |               |
             v               v
         FRONTEND        WORKER API
             |               |
             |               v
             |          CLOUDFLARE D1
             |               |
             |               v
             |          CRON TRIGGER
             |               |
             |               v
             |       MONITORING ENGINE
             |               |
             |       EXTERNAL APIS
             |               |
             |               v
             |       RESULT PROCESSING
             |               |
             +---------------+
```

## 11.6 Cost Policy

The initial implementation shall prioritise free hosting.

The application shall not depend on paid infrastructure for its basic demonstration.

Optional external notification providers or future multi-region probes may introduce separate costs or usage restrictions.

Any expansion beyond free quotas shall require an explicit infrastructure decision.

---

# 12. TESTING STRATEGY

## 12.1 Unit Testing

The following shall be tested independently:

- Uptime calculations.
- Response-time calculations.
- Percentile calculations.
- Error-rate calculations.
- Health classification.
- Response validation.
- Incident transitions.
- Alert deduplication.
- Scheduling logic.
- Retention calculations.

## 12.2 Integration Testing

The following integrations shall be tested:

- Authentication and database.
- Monitor configuration and persistence.
- Scheduler and monitoring engine.
- Monitoring results and database.
- Incident creation and recovery.
- Notification delivery.
- Status-page publishing.
- SSL inspection.

## 12.3 Functional Testing

The system shall be tested against:

1. Valid HTTP 200 response.
2. Unexpected HTTP response.
3. HTTP 404 response.
4. HTTP 500 response.
5. Connection refusal.
6. DNS resolution failure.
7. Request timeout.
8. Slow response.
9. Invalid JSON response.
10. Missing expected JSON field.
11. SSL certificate nearing expiry.
12. Paused monitor.
13. Resumed monitor.
14. API recovery after an incident.
15. Duplicate failure detection.

## 12.4 Security Testing

Testing shall cover:

- Authentication bypass.
- Cross-user data access.
- SSRF attempts.
- Redirect-based SSRF.
- DNS resolution changes.
- Private IP access.
- Cloud metadata access.
- Credential leakage.
- Rate-limit enforcement.
- Public status-page exposure.

## 12.5 Performance Testing

Testing shall cover:

- Multiple simultaneous monitors.
- Bounded concurrency.
- Database write throughput.
- Scheduler execution duration.
- Dashboard loading performance.
- Historical analytics queries.
- Behaviour under configured resource quotas.

## 12.6 Deployment Testing

The deployed application shall be tested for:

- Frontend availability.
- Backend availability.
- Database connectivity.
- Scheduled execution.
- Result persistence.
- Notification delivery.
- Error recovery.
- Resource-limit compliance.

---

# 13. ACCEPTANCE CRITERIA

## 13.1 V1.0 Acceptance Criteria

The initial release shall be accepted when:

1. Users can register and authenticate.
2. Users can create and manage monitors.
3. Users can configure supported HTTP methods.
4. Users can configure monitoring intervals.
5. The scheduler automatically initiates monitoring checks.
6. The monitoring engine records response times.
7. HTTP status codes are recorded.
8. Failed checks are correctly identified.
9. Monitor health states are displayed.
10. Uptime is calculated correctly.
11. Error rates are calculated correctly.
12. Historical response-time charts are displayed.
13. Incidents are created when failure conditions are met.
14. Incident recovery is detected.
15. Email notifications are delivered through the configured provider.
16. Telegram notifications are delivered through the configured bot.
17. Duplicate alerts are controlled.
18. Paused monitors do not execute scheduled checks.
19. Monitoring continues independently of browser sessions.
20. User data is properly isolated.
21. Prohibited network destinations are blocked.
22. The application operates within its configured Cloudflare quotas.

## 13.2 Full Product Acceptance Criteria

The complete product shall additionally satisfy:

23. Response-body validation works.
24. JSON field validation works.
25. SSL certificate information is recorded.
26. Certificate expiry alerts work.
27. Public status pages can be created and managed.
28. Public status pages expose only approved information.
29. Regional probes produce independently identifiable results.
30. Regional performance comparisons are available.
31. Historical retention and aggregation work.
32. Administrative usage and operational information are available.

---

# 14. PROJECT DEVELOPMENT PLAN

## Phase 1: Foundation

- Repository setup.
- Frontend initialization.
- Worker backend initialization.
- Database configuration.
- Authentication.
- Basic dashboard layout.

**Deliverable:** Working application foundation.

## Phase 2: Monitor Management

- Create monitor.
- Edit monitor.
- Delete monitor.
- Pause and resume.
- Monitor listing.
- Configuration validation.

**Deliverable:** Complete monitor management module.

## Phase 3: Monitoring Engine

- Cron Trigger configuration.
- Monitor scheduling.
- HTTP request execution.
- Response measurement.
- Result persistence.
- Failure handling.

**Deliverable:** Automated API monitoring.

## Phase 4: Analytics

- Uptime calculations.
- Response-time calculations.
- Error-rate calculations.
- Historical charts.
- Dashboard summaries.

**Deliverable:** Performance analytics module.

## Phase 5: Incident and Alert Management

- Failure detection.
- Incident creation.
- Recovery detection.
- Email notifications.
- Telegram notifications.
- Alert deduplication.

**Deliverable:** Incident management system.

## Phase 6: Advanced Monitoring

- JSON response validation.
- SSL certificate monitoring.
- Advanced configuration.

**Deliverable:** Advanced monitoring capabilities.

## Phase 7: Status Pages and Reporting

- Public status pages.
- Service selection.
- Incident history publication.
- Reporting.

**Deliverable:** Public service-health interface.

## Phase 8: Multi-Region Monitoring

- Regional probe architecture.
- Regional execution.
- Regional result storage.
- Comparative analytics.

**Deliverable:** Geographically distributed monitoring.

## Phase 9: Finalisation

- Security testing.
- Performance testing.
- Deployment.
- Documentation.
- Demonstration preparation.

**Deliverable:** Complete SpenTach application.

---

# 15. FUTURE ENHANCEMENTS

The following are outside the locked baseline and may be considered in future product versions:

- AI-assisted incident summaries.
- Automated anomaly detection.
- Predictive latency analysis.
- Advanced service dependency visualisation.
- Team collaboration.
- Custom dashboards.
- Exportable PDF and CSV reports.
- Additional notification integrations.
- Custom monitoring scripts.
- Application-level SDK instrumentation.

These enhancements shall not interfere with the completion of the approved requirements.

---

# 16. FINAL PROJECT DEFINITION

SpenTach is a serverless, web-based API monitoring and observability platform designed to help developers monitor the availability, reliability and performance of external API services.

The platform enables users to configure API monitors, execute scheduled health checks, analyse response metrics, identify service failures, manage incidents and receive notifications.

It combines automated monitoring, historical analytics, incident management and public service-status reporting within a centralised application.

## Final Project Identity

**Product:** SpenTach

**Category:** Web-Based API Monitoring and Observability Platform

**Tagline:** Monitor. Measure. Understand.

**Primary Purpose:** External API health and performance monitoring.

**Frontend:** React + TypeScript.

**Backend:** Cloudflare Workers.

**Database:** Cloudflare D1.

**Scheduler:** Cloudflare Cron Triggers.

**Deployment:** Cloudflare Free Tier.

**Default Monitoring Interval:** 5 minutes.

**Initial Deployment Target:** Approximately 25 active monitors.

**Full Product Scope:** Authentication, monitoring, analytics, incidents, alerts, response validation, SSL monitoring, public status pages and multi-region monitoring.

**Scope Status:** LOCKED.

**Document Version:** 1.0.

---

# DOCUMENT APPROVAL

| Item | Status |
|---|---|
| Product identity | Approved |
| Problem statement | Approved |
| Functional scope | Approved |
| Non-functional scope | Approved |
| Architecture direction | Approved |
| Technology stack | Approved |
| Database requirements | Approved |
| Security requirements | Approved |
| Deployment strategy | Approved |
| Release classification | Approved |
| Acceptance criteria | Approved |

**END OF SOFTWARE REQUIREMENTS SPECIFICATION**

**SPENTACH | WT-141 | VERSION 1.0**