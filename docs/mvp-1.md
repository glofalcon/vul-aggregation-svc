# MVP-1: GitHub Repository Catalog

## 1. Objective

Build a Spring Boot service named `vul-aggregation-svc` that discovers and catalogs application repositories from either:

- a GitHub organization; or
- a GitHub user account.

The service stores only repositories whose root contains `pom.xml` or `package.json`.

After ingestion, users manually assign `repository_group` values to support efficient filtering and retrieval.

---

## 2. Core Workflow

```text
Ingest organization-wide or user-account-wide repositories
        |
        v
Inspect each repository root
        |
        v
pom.xml or package.json present?
        |
   +----+----+
   |         |
  Yes        No
   |         |
   v         v
Store        Skip
repository
and application metadata
        |
        v
Manually update repository_group
        |
        v
Retrieve repositories by repository_group
```

---

## 3. MVP Scope

### In Scope

- Synchronize all repositories for a GitHub organization.
- Synchronize all repositories for a GitHub user account.
- Handle GitHub pagination.
- Prevent overlapping synchronization for the same GitHub organization or user.
- Skip repeat synchronization when the same scope completed successfully on the current calendar day, unless forced.
- Inspect each repository root for:
  - `pom.xml`
  - `package.json`
- Store only qualifying code repositories.
- Skip repositories without either root-level file.
- Store repository metadata.
- Parse and store application metadata.
- Download and parse the qualifying manifest to extract application metadata.
- Discard the raw manifest after parsing; do not persist it in MVP-1.
- Manually assign or clear `repository_group`.
- Retrieve repositories by `repository_group`.
- Maintain audit fields.

### Out of Scope

- Single-repository ingestion as the primary workflow.
- Branch discovery or branch storage.
- Nested application or monorepo detection.
- Gradle, Python, Go, .NET, or other build systems.
- Vulnerability ingestion.
- SBOM ingestion.
- Dependabot or GitHub Code Scanning ingestion.
- Kafka, Spring Batch, staging tables, or raw ingestion tables.
- Group hierarchy, permissions, or many-to-many grouping.

---

## 4. Functional Requirements

### Repository Discovery

The service must:

- list all repositories for a GitHub organization or user account;
- follow GitHub pagination until all repositories are retrieved;
- process each repository independently;
- continue processing when one repository fails;
- return aggregate synchronization counts.

### Synchronization Idempotency and Concurrency

Synchronization is controlled per GitHub scope:

```text
scope_type = ORGANIZATION or USER
scope_name = GitHub organization or username
```

For a request without `force=true`:

- If the scope completed successfully on the current calendar day, do not call GitHub again.
- Return the most recent completed synchronization result.
- If the same scope is currently synchronizing, do not start another synchronization.
- Return the active synchronization status.

For a request with `force=true`:

- Ignore the current-day completion check.
- Start a new synchronization only when no synchronization for the same scope is already running.
- A forced request must not bypass the overlap protection.

Synchronization for different scopes may run concurrently.

Examples:

```text
example-org + example-org   must not overlap
alice + alice               must not overlap
example-org + alice         may run concurrently
```

The service must acquire the synchronization lock atomically before making GitHub API calls.

A stale lock must be recoverable through a lock expiration or lease timestamp.

### Repository Qualification

A repository qualifies only when the root contains:

```text
pom.xml
OR
package.json
```

Examples:

```text
/pom.xml              qualifies
/package.json         qualifies
/backend/pom.xml      does not qualify
/ui/package.json      does not qualify
```

If neither file exists, the repository is skipped and no database record is created.

If both files exist, `pom.xml` is the primary metadata source for MVP-1.

### Repository Metadata

Store:

- Repository ID
- GitHub repository ID
- GitHub owner
- Repository name
- Repository URL
- Repository size in KB
- Repository description
- Repository group
- Application metadata foreign key
- Audit columns

### Manifest Discovery and Metadata Extraction

MVP-1 supports Maven and npm repositories only.

| Manifest | Parser |
|---|---|
| `pom.xml` | `MavenPomParser` |
| `package.json` | `PackageJsonParser` |

For each repository, the service checks the default branch root for a supported manifest. When found, it downloads the file, parses normalized application metadata, and discards the raw content. The manifest is not persisted.

Manifest parsing must use an extensible contract:

```java
public interface ApplicationManifestParser {
    boolean supports(String fileName);
    ApplicationMetadata parse(String content);
}
```

Additional ecosystems can be added later by registering another parser without changing the synchronization workflow.

### Application Metadata

Store:

- Application name
- Application version
- Build tool
- Package manager
- Primary language
- Runtime type
- Runtime version
- Framework name
- Framework version
- Audit columns

### Repository Group

`repository_group` is:

- nullable;
- manually managed;
- not sourced from GitHub;
- used for filtering and retrieval.

Examples:

```text
TEAM_1
TEAM_2
PAYMENTS
PRODUCT_A
PD
```

GitHub synchronization must never overwrite `repository_group`.

---

## 5. Application Structure

```text
vul-aggregation-svc/
├── pom.xml
└── src/
    ├── main/
    │   ├── java/com/example/vulaggregation/
    │   │   ├── VulAggregationApplication.java
    │   │   │
    │   │   ├── api/
    │   │   │   ├── GitHubSyncController.java
    │   │   │   ├── RepositoryController.java
    │   │   │   └── dto/
    │   │   │       ├── GitHubSyncResponse.java
    │   │   │       ├── RepositoryResponse.java
    │   │   │       └── UpdateRepositoryGroupRequest.java
    │   │   │
    │   │   ├── github/
    │   │   │   ├── GitHubClient.java
    │   │   │   ├── GitHubRestClient.java
    │   │   │   ├── GitHubProperties.java
    │   │   │   ├── GitHubRepositoryResponse.java
    │   │   │   └── GitHubContentItem.java
    │   │   │
    │   │   ├── sync/
    │   │   │   ├── GitHubScopeSyncService.java
│   │   │   ├── GitHubSyncCoordinator.java
    │   │   │   ├── RepositorySyncService.java
    │   │   │   ├── RepositoryDetectionService.java
    │   │   │   └── GitHubSyncResult.java
    │   │   │
    │   │   ├── parser/
    │   │   │   ├── ApplicationManifestParser.java
    │   │   │   ├── MavenPomParser.java
    │   │   │   ├── PackageJsonParser.java
    │   │   │   └── ManifestParserRegistry.java
    │   │   │
    │   │   ├── syncstate/
│   │   │   ├── GitHubSyncEntity.java
│   │   │   ├── GitHubSyncJpaRepository.java
│   │   │   └── GitHubSyncLockService.java
│   │   │
│   │   ├── repository/
    │   │   │   ├── RepositoryEntity.java
    │   │   │   ├── RepositoryJpaRepository.java
    │   │   │   └── RepositoryService.java
    │   │   │
    │   │   ├── application/
    │   │   │   ├── ApplicationMetadataEntity.java
    │   │   │   ├── ApplicationMetadataJpaRepository.java
    │   │   │   └── ApplicationMetadataService.java
    │   │   │
    │   │   └── config/
    │   │       ├── GitHubClientConfig.java
    │   │       └── JpaAuditingConfig.java
    │   │
    │   └── resources/
    │       ├── application.yml
    │       └── db/migration/
    │           └── V1__create_repository_catalog.sql
    │
    └── test/
```

---

## 6. API Endpoints

### Synchronize Organization Repositories

```http
POST /api/v1/github/organizations/{organization}/repositories/sync
```

Optional forced synchronization:

```http
POST /api/v1/github/organizations/{organization}/repositories/sync?force=true
```

Lists all repositories for the organization, evaluates each repository, and stores only qualifying code repositories.

When the organization already completed successfully on the current day and `force` is not set, the endpoint returns the prior completed result without calling GitHub again.

When the organization is already synchronizing, the endpoint returns the active synchronization status and does not start another run.

Example completed response:

```json
{
  "syncId": 1001,
  "scopeType": "ORGANIZATION",
  "scopeName": "example-org",
  "status": "COMPLETED",
  "reused": false,
  "repositoriesDiscovered": 125,
  "repositoriesCreated": 18,
  "repositoriesUpdated": 42,
  "repositoriesSkipped": 64,
  "repositoriesFailed": 1,
  "startedAt": "2026-07-25T14:00:00Z",
  "completedAt": "2026-07-25T14:03:20Z"
}
```

Example same-day reused response:

```json
{
  "syncId": 1001,
  "scopeType": "ORGANIZATION",
  "scopeName": "example-org",
  "status": "COMPLETED",
  "reused": true,
  "repositoriesDiscovered": 125,
  "repositoriesCreated": 18,
  "repositoriesUpdated": 42,
  "repositoriesSkipped": 64,
  "repositoriesFailed": 1,
  "startedAt": "2026-07-25T14:00:00Z",
  "completedAt": "2026-07-25T14:03:20Z"
}
```

Example already-running response:

```json
{
  "syncId": 1002,
  "scopeType": "ORGANIZATION",
  "scopeName": "example-org",
  "status": "RUNNING",
  "reused": true,
  "startedAt": "2026-07-25T16:10:00Z"
}
```

### Synchronize User Repositories

```http
POST /api/v1/github/users/{username}/repositories/sync
```

Optional forced synchronization:

```http
POST /api/v1/github/users/{username}/repositories/sync?force=true
```

Uses the same same-day reuse and overlap-prevention behavior as organization synchronization.

### Retrieve Repositories

```http
GET /api/v1/repositories
```

Returns all stored application repositories.

Optional group filter:

```http
GET /api/v1/repositories?repositoryGroup=TEAM_1
```

### Retrieve Repository and Application Information

```http
GET /api/v1/github/{owner}/{repositoryName}
```

Returns the stored repository record together with its associated application metadata.

The GitHub owner is required because the same repository name can exist under different organizations or user accounts.

Example:

```http
GET /api/v1/github/example-org/orders-service
```

Example response:

```json
{
  "repository": {
    "repoId": 101,
    "githubRepositoryId": 987654321,
    "githubOwner": "example-org",
    "repoName": "orders-service",
    "repoUrl": "https://github.com/example-org/orders-service",
    "repoSizeKb": 2450,
    "repoDescription": "Order processing service",
    "repositoryGroup": "TEAM_1"
  },
  "application": {
    "codeMetaId": 501,
    "applicationName": "orders-service",
    "applicationVersion": "1.4.0",
    "buildTool": "MAVEN",
    "packageManager": "MAVEN",
    "primaryLanguage": "JAVA",
    "runtimeType": "JVM",
    "runtimeVersion": "21",
    "frameworkName": "SPRING_BOOT",
    "frameworkVersion": "3.5.14"
  }
}
```

Returns `404 Not Found` when the repository has not been ingested or did not qualify as an application repository.

### Update Repository Group

```http
PATCH /api/v1/repositories/{repoId}/repository-group
```

Manually assigns or clears `repository_group`.

Request:

```json
{
  "repositoryGroup": "TEAM_1"
}
```

Clear the group:

```json
{
  "repositoryGroup": null
}
```

### Retrieve Repository Groups

```http
GET /api/v1/repositories/groups
```

Returns distinct repository group values.

Example:

```json
[
  "PAYMENTS",
  "PD",
  "TEAM_1",
  "TEAM_2"
]
```

---

## 7. Data Model


### `repository_group_assignment`

Stores manual repository classification separately from GitHub-sourced repository metadata.

| Column | Type | Description |
|---|---|---|
| `repository_group_assignment_id` | BIGINT | Auto-generated primary key |
| `repo_id` | BIGINT | FK to `repository.repo_id` |
| `repository_group` | VARCHAR(255) | Manually assigned grouping value |
| `created_at` | TIMESTAMP(6) | Record creation time |
| `created_by` | VARCHAR(255) | Record creator |
| `updated_at` | TIMESTAMP(6) | Last update time |
| `updated_by` | VARCHAR(255) | Last updater |

Recommended constraints:

```text
UNIQUE (repo_id)
INDEX (repository_group)
```

GitHub synchronization updates only the `repository` and `application_metadata` records. It must not delete or overwrite `repository_group_assignment`.

If a repository is temporarily absent from a later GitHub response, retain the group assignment unless the repository itself is explicitly deleted through a separate lifecycle process.

### `github_sync`

| Column | Type | Description |
|---|---|---|
| `sync_id` | BIGINT | Auto-generated primary key |
| `scope_type` | VARCHAR(20) | `ORGANIZATION` or `USER` |
| `scope_name` | VARCHAR(255) | GitHub organization or username |
| `status` | VARCHAR(20) | `RUNNING`, `COMPLETED`, or `FAILED` |
| `repositories_discovered` | INTEGER | Number of repositories returned by GitHub |
| `repositories_created` | INTEGER | Number of new repositories stored |
| `repositories_updated` | INTEGER | Number of existing repositories updated |
| `repositories_skipped` | INTEGER | Number of nonqualifying repositories skipped |
| `repositories_failed` | INTEGER | Number of repositories that failed processing |
| `started_at` | TIMESTAMP(6) | Synchronization start time |
| `completed_at` | TIMESTAMP(6) | Synchronization completion time |
| `lock_expires_at` | TIMESTAMP(6) | Lease expiration for stale-lock recovery |
| `created_at` | TIMESTAMP(6) | Record creation time |
| `created_by` | VARCHAR(255) | Record creator |
| `updated_at` | TIMESTAMP(6) | Last update time |
| `updated_by` | VARCHAR(255) | Last updater |

Recommended constraints and indexes:

```text
INDEX (scope_type, scope_name, completed_at)
UNIQUE active synchronization per (scope_type, scope_name)
```

The active synchronization constraint must be enforced atomically. Depending on the database, this can be implemented using:

- a dedicated lock row keyed by `(scope_type, scope_name)`;
- a partial unique index for `status = 'RUNNING'`; or
- a database advisory lock.

For the MVP, a dedicated lock/state row is the most portable approach.

### `application_metadata`

| Column | Type | Description |
|---|---|---|
| `code_meta_id` | BIGINT | Primary key |
| `application_name` | VARCHAR(255) | Application name |
| `application_version` | VARCHAR(100) | Application version |
| `build_tool` | VARCHAR(50) | Maven or Node |
| `package_manager` | VARCHAR(50) | Maven, NPM, Yarn, or PNPM |
| `primary_language` | VARCHAR(50) | Java, JavaScript, or TypeScript |
| `runtime_type` | VARCHAR(50) | JVM or Node |
| `runtime_version` | VARCHAR(100) | Runtime version when detected |
| `framework_name` | VARCHAR(100) | Detected framework |
| `framework_version` | VARCHAR(100) | Detected framework version |
| `created_at` | TIMESTAMP(6) | Record creation time |
| `created_by` | VARCHAR(255) | Record creator |
| `updated_at` | TIMESTAMP(6) | Last update time |
| `updated_by` | VARCHAR(255) | Last updater |

### `repository`

| Column | Type | Description |
|---|---|---|
| `repo_id` | BIGINT | Primary key |
| `github_repository_id` | BIGINT | Stable GitHub repository identity |
| `github_owner` | VARCHAR(255) | GitHub organization or user account |
| `repo_name` | VARCHAR(255) | Repository name |
| `repo_url` | VARCHAR(1000) | GitHub repository URL |
| `repo_size_kb` | BIGINT | Repository size reported by GitHub |
| `repo_description` | TEXT | Repository description |
| `repository_group` | VARCHAR(100) | Manually assigned grouping value |
| `code_meta_id` | BIGINT | Foreign key to `application_metadata` |
| `created_at` | TIMESTAMP(6) | Record creation time |
| `created_by` | VARCHAR(255) | Record creator |
| `updated_at` | TIMESTAMP(6) | Last update time |
| `updated_by` | VARCHAR(255) | Last updater |

Recommended constraints and indexes:

```text
UNIQUE github_repository_id
UNIQUE repo_url
UNIQUE (github_owner, repo_name)
UNIQUE code_meta_id
FOREIGN KEY code_meta_id -> application_metadata.code_meta_id
```

---

## 8. GitHub API Usage

```text
GET /orgs/{organization}/repos
GET /users/{username}/repos
GET /repos/{owner}/{repo}
GET /repos/{owner}/{repo}/contents?ref={defaultBranch}
GET /repos/{owner}/{repo}/contents/pom.xml?ref={defaultBranch}
GET /repos/{owner}/{repo}/contents/package.json?ref={defaultBranch}
```

The organization and user repository-listing endpoints must be paginated.

The root directory listing is used to determine whether a repository qualifies.

When a supported manifest is present, the service downloads it, selects the matching parser, extracts application metadata, and discards the raw content.

---

## 9. MVP Completion Criteria

MVP-1 is complete when:

- All repositories for a GitHub organization can be synchronized.
- All repositories for a GitHub user account can be synchronized.
- GitHub pagination is handled.
- Repeat non-forced requests reuse the current-day completed result.
- Forced requests bypass same-day reuse but never bypass overlap prevention.
- Two synchronization runs for the same organization or user cannot overlap.
- Each repository is evaluated independently.
- Root-level `pom.xml` and `package.json` are detected.
- Nonqualifying repositories are skipped.
- Qualifying repositories are inserted or updated.
- Maven and npm manifests are parsed through the extensible parser contract.
- Application metadata is parsed and stored.
- Raw manifest content is not persisted.
- `repository_group` can be assigned manually with `PATCH`.
- Repositories can be filtered by `repository_group`.
- Repository and application information can be retrieved by GitHub owner and repository name.
- Synchronization preserves manually assigned `repository_group` values.
- Database records include audit fields.



### Repository Group Persistence

`repository_group` is user-managed classification data, not GitHub source data. It is stored in `repository_group_assignment` rather than directly on `repository`.

This separation allows repository metadata to be refreshed or upserted from GitHub without risking loss of manually assigned grouping information.

Repository retrieval joins:

```text
repository
    LEFT JOIN repository_group_assignment
        ON repository.repo_id = repository_group_assignment.repo_id
```

Filtering by group uses `repository_group_assignment.repository_group`.


## Multiple Sync Request Handling

### Why

Organization or user synchronization may take long enough that multiple callers can submit requests before an earlier sync finishes. The service must prevent overlapping work, avoid unnecessary repeat GitHub calls, and provide a durable status that survives application restarts.

### What

Use `github_sync_job` as the application-level queue and source of truth for sync requests.

Each request has a scope:

```text
(scope_type, scope_name)
```

Examples:

```text
(ORGANIZATION, example-org)
(USER, example-user)
```

Supported statuses:

```text
QUEUED
RUNNING
COMPLETED
FAILED
CANCELLED
```

Only one active job may exist for the same scope at a time, where active means `QUEUED` or `RUNNING`.

### Request Handling

When a sync request is received:

1. If a `QUEUED` or `RUNNING` job already exists for the same scope, return that existing job.
2. If a successful `COMPLETED` job exists for the current calendar day and `force=false`, return that completed job without calling GitHub.
3. Otherwise, insert a new `QUEUED` job.
4. When `force=true`, bypass only the same-day completion check. A forced request must still reuse an existing `QUEUED` or `RUNNING` job.

The database must enforce the one-active-job-per-scope rule atomically. The service-level lookup improves the response, but the database constraint protects against simultaneous requests reaching different application instances.

### Queue Processing

A scheduled worker claims the oldest eligible `QUEUED` job and changes it to `RUNNING` in the same database transaction.

For databases that support it, use:

```sql
SELECT sync_job_id
FROM github_sync_job
WHERE status = 'QUEUED'
ORDER BY requested_at
FOR UPDATE SKIP LOCKED
LIMIT 1;
```

The worker processes repositories sequentially using a normal loop. After the job finishes, the worker marks it `COMPLETED` or `FAILED` and immediately attempts to claim the next queued job.

No application event or message broker is required for the MVP. The job table is the durable queue, and the scheduled worker restarts processing when the queue was previously empty.

### Failure and Recovery

A running job should record:

```text
claimed_by
started_at
lease_expires_at
```

The worker periodically renews the lease. If the application stops unexpectedly and the lease expires, a recovery process may return the job to `QUEUED` or mark it `FAILED` according to the retry policy.

Each repository should be processed in its own transaction so one repository failure does not roll back the entire organization or user sync.

### Future Spring Batch Integration

When Spring Batch is introduced, keep `github_sync_job` as the public, business-level request record and queue.

Add references such as:

```text
batch_job_instance_id
batch_job_execution_id
```

Spring Batch owns its standard `BATCH_*` tables and execution details. The existing API, duplicate-request rules, force behavior, and job-status endpoint remain unchanged. The worker implementation changes from directly processing the sync to launching a Spring Batch job for the claimed `github_sync_job`.


## Completion Criteria

- Manual repository grouping survives subsequent GitHub synchronization.


---

## Architecture

The MVP uses a **modular monolith** with a **ports-and-adapters (hexagonal)** structure. It is deployed as one Spring Boot application.

```text
api/
application/
domain/
infrastructure/
```

### api

- REST controllers
- Request/response DTOs
- Validation
- API-to-domain mapping

### application

Contains use cases and transaction boundaries.

```text
SyncRepositoriesUseCase
AssignRepositoryGroupUseCase
GetRepositoryUseCase
```

Application services depend only on domain models and ports.

### domain

Contains technology-independent business concepts and rules.

```text
Repository
Application
ApplicationMetadata
GitHubSyncJob
SyncScope
SyncStatus
RepositoryGroup
```

### ports

Interfaces used by the application layer:

```text
GitHubGateway
RepositoryStore
ApplicationMetadataStore
SyncJobStore
ApplicationManifestParser
```

### infrastructure

Implements the ports using external technologies.

```text
github/
  GitHubRestGateway

persistence/
  JpaRepositoryStore
  JpaApplicationMetadataStore
  JpaSyncJobStore
  Spring Data repositories and JPA entities

parser/
  MavenPomParser
  PackageJsonParser
  ApplicationManifestParserRegistry

configuration/
  Spring configuration
```

### Dependency Flow

```text
REST Controller
      ↓
Application Use Case
      ↓
Domain Model + Ports
      ↓
Infrastructure Adapters
      ↓
GitHub / Database
```

The domain and application layers do not depend on GitHub, JPA, Spring Data, or HTTP implementations.

### Package Structure

```text
src/main/java
├── api
│   ├── controller
│   └── dto
├── application
│   └── usecase
├── domain
│   ├── repository
│   ├── application
│   └── sync
├── port
│   ├── inbound
│   └── outbound
└── infrastructure
    ├── github
    ├── persistence
    ├── parser
    └── configuration
```

### Key Naming

| Responsibility | Name |
|---|---|
| Repository synchronization use case | `SyncRepositoriesUseCase` |
| GitHub access port | `GitHubGateway` |
| GitHub REST implementation | `GitHubRestGateway` |
| Repository persistence port | `RepositoryStore` |
| JPA persistence adapter | `JpaRepositoryStore` |
| Manifest parser port | `ApplicationManifestParser` |
| Parser registry | `ApplicationManifestParserRegistry` |

Spring Data interfaces remain infrastructure details and are not exposed to the application or domain layers.
---

## Implementation Details

### Inbound API

```text
GitHubSyncController
RepositoryController
```

**`GitHubSyncController`**
- Accepts organization and user synchronization requests.
- Calls `SyncRepositoriesUseCase`.
- Returns the synchronization job identifier and current status.

**`RepositoryController`**
- Retrieves repository details.
- Updates repository group assignments.
- Calls `GetRepositoryUseCase` and `AssignRepositoryGroupUseCase`.

### Application Use Cases

```text
SyncRepositoriesUseCase
GetRepositoryUseCase
AssignRepositoryGroupUseCase
```

**`SyncRepositoriesUseCase`**
- Validates whether a synchronization job already exists.
- Creates or reuses a `GitHubSyncJob`.
- Retrieves repositories through `GitHubGateway`.
- Detects and parses supported manifests.
- Saves repository and application metadata through persistence ports.

**`GetRepositoryUseCase`**
- Retrieves repository and application metadata.
- Includes the optional manual repository-group assignment.

**`AssignRepositoryGroupUseCase`**
- Creates or updates the repository-group assignment.
- Keeps manual grouping separate from GitHub synchronization.

### Domain Model

```text
Repository
Application
ApplicationMetadata
GitHubSyncJob
RepositoryGroupAssignment
SyncScope
SyncStatus
```

**`Repository`**
- Represents a GitHub repository.
- Contains owner, name, URL, default branch, visibility, archived status, and GitHub identifiers.

**`Application`**
- Represents an application discovered within a repository.
- References normalized manifest metadata.

**`ApplicationMetadata`**
- Contains application name, version, ecosystem, build tool, package manager, runtime, and framework.

**`GitHubSyncJob`**
- Represents one organization or user synchronization request.
- Controls valid status transitions: `QUEUED`, `RUNNING`, `COMPLETED`, `FAILED`, and `CANCELLED`.

**`RepositoryGroupAssignment`**
- Represents the manually assigned repository group.
- Is not modified by repository synchronization.

### Outbound Ports

```text
GitHubGateway
RepositoryStore
ApplicationMetadataStore
SyncJobStore
RepositoryGroupAssignmentStore
ApplicationManifestParser
```

**`GitHubGateway`**
- Lists repositories for an organization or user.
- Retrieves root-level manifest content from the default branch.

**`RepositoryStore`**
- Finds and saves domain `Repository` objects.

**`ApplicationMetadataStore`**
- Saves and retrieves parsed application metadata.

**`SyncJobStore`**
- Creates, updates, and claims synchronization jobs.
- Enforces one active job per synchronization scope.

**`RepositoryGroupAssignmentStore`**
- Retrieves and saves manual repository-group assignments.

**`ApplicationManifestParser`**
- Determines whether a parser supports a manifest.
- Converts manifest content into `ApplicationMetadata`.

```java
public interface ApplicationManifestParser {

    boolean supports(String fileName);

    ApplicationMetadata parse(String content);
}
```

### Infrastructure Adapters

```text
GitHubRestGateway
JpaRepositoryStore
JpaApplicationMetadataStore
JpaSyncJobStore
JpaRepositoryGroupAssignmentStore
MavenPomParser
PackageJsonParser
ApplicationManifestParserRegistry
```

**`GitHubRestGateway`**
- Implements `GitHubGateway`.
- Handles GitHub authentication, pagination, content retrieval, and response mapping.

**JPA store adapters**
- Map domain objects to JPA entities.
- Delegate database operations to Spring Data repositories.
- Keep JPA annotations and entities outside the domain layer.

**`MavenPomParser`**
- Parses `pom.xml`.
- Extracts artifact name, version, group, Java version, and Spring Boot usage.

**`PackageJsonParser`**
- Parses `package.json`.
- Extracts package name, version, Node engine, package manager, and framework indicators.

**`ApplicationManifestParserRegistry`**
- Selects the parser matching the discovered manifest filename.

### Persistence Classes

```text
RepositoryEntity
ApplicationMetadataEntity
GitHubSyncJobEntity
RepositoryGroupAssignmentEntity

RepositoryJpaRepository
ApplicationMetadataJpaRepository
GitHubSyncJobJpaRepository
RepositoryGroupAssignmentJpaRepository
```

JPA entities and Spring Data repositories are infrastructure-only classes.

### Primary Synchronization Flow

```text
GitHubSyncController
        ↓
SyncRepositoriesUseCase
        ↓
SyncJobStore
        ↓
GitHubGateway
        ↓
ApplicationManifestParserRegistry
        ↓
ApplicationManifestParser
        ↓
RepositoryStore
        ↓
ApplicationMetadataStore
```

The application layer coordinates the workflow. Domain objects contain business state and rules. Infrastructure adapters perform GitHub and database operations.

### Hexagonal Class Diagram

```mermaid
classDiagram
    class GitHubSyncController {
        +syncOrganization(String organization, boolean force)
        +syncUser(String username, boolean force)
    }

    class SyncRepositoriesUseCase {
        <<inbound port>>
        +sync(SyncRepositoriesCommand) GitHubSyncJob
    }

    class SyncRepositoriesService {
        +sync(SyncRepositoriesCommand) GitHubSyncJob
    }

    class GitHubGateway {
        <<outbound port>>
        +listRepositories(SyncScope) List~GitHubRepository~
        +getRootFile(owner, repository, branch, fileName) Optional~ManifestFile~
    }

    class RepositoryStore {
        <<outbound port>>
        +findByGitHubId(long githubId) Optional~Repository~
        +save(Repository repository) Repository
    }

    class SyncJobStore {
        <<outbound port>>
        +findReusable(SyncScope scope, boolean force) Optional~GitHubSyncJob~
        +save(GitHubSyncJob job) GitHubSyncJob
    }

    class ApplicationMetadataStore {
        <<outbound port>>
        +save(ApplicationMetadata metadata)
    }

    class ApplicationManifestParser {
        <<outbound port>>
        +supports(String fileName) boolean
        +parse(String content) ApplicationMetadata
    }

    class ApplicationManifestParserRegistry {
        +findParser(String fileName) ApplicationManifestParser
    }

    class GitHubRestGateway {
        +listRepositories(SyncScope) List~GitHubRepository~
        +getRootFile(owner, repository, branch, fileName) Optional~ManifestFile~
    }

    class JpaRepositoryStore
    class JpaSyncJobStore
    class MavenPomParser
    class PackageJsonParser

    class Repository {
        +upsertFrom(GitHubRepository source)
    }

    class ApplicationMetadata
    class GitHubSyncJob {
        +start()
        +complete()
        +fail(String reason)
    }

    GitHubSyncController --> SyncRepositoriesUseCase
    SyncRepositoriesService ..|> SyncRepositoriesUseCase
    SyncRepositoriesService --> GitHubGateway
    SyncRepositoriesService --> RepositoryStore
    SyncRepositoriesService --> SyncJobStore
    SyncRepositoriesService --> ApplicationMetadataStore
    SyncRepositoriesService --> ApplicationManifestParserRegistry

    ApplicationManifestParserRegistry --> ApplicationManifestParser
    GitHubRestGateway ..|> GitHubGateway
    JpaRepositoryStore ..|> RepositoryStore
    JpaSyncJobStore ..|> SyncJobStore
    MavenPomParser ..|> ApplicationManifestParser
    PackageJsonParser ..|> ApplicationManifestParser

    SyncRepositoriesService --> Repository
    SyncRepositoriesService --> GitHubSyncJob
    ApplicationManifestParser --> ApplicationMetadata
```

The arrows point inward: controllers and infrastructure adapters depend on application-defined interfaces. The application layer does not depend on REST, GitHub HTTP clients, JPA, or Spring Data.

### Code Samples

#### 1. Inbound Port

The controller calls an application-owned interface rather than a concrete service.

```java
package com.example.vulnerability.port.inbound;

public interface SyncRepositoriesUseCase {

    GitHubSyncJob sync(SyncRepositoriesCommand command);
}
```

```java
package com.example.vulnerability.port.inbound;

public record SyncRepositoriesCommand(
        SyncScope scope,
        boolean force
) {
}
```

#### 2. Domain Model

Domain objects contain business state and rules without Spring or JPA annotations.

```java
package com.example.vulnerability.domain.sync;

import java.time.Instant;
import java.util.UUID;

public class GitHubSyncJob {

    private final UUID id;
    private final SyncScope scope;
    private SyncStatus status;
    private Instant startedAt;
    private Instant completedAt;
    private String failureReason;

    public GitHubSyncJob(UUID id, SyncScope scope) {
        this.id = id;
        this.scope = scope;
        this.status = SyncStatus.QUEUED;
    }

    public void start() {
        if (status != SyncStatus.QUEUED) {
            throw new IllegalStateException("Only queued jobs can start");
        }
        status = SyncStatus.RUNNING;
        startedAt = Instant.now();
    }

    public void complete() {
        if (status != SyncStatus.RUNNING) {
            throw new IllegalStateException("Only running jobs can complete");
        }
        status = SyncStatus.COMPLETED;
        completedAt = Instant.now();
    }

    public void fail(String reason) {
        status = SyncStatus.FAILED;
        failureReason = reason;
        completedAt = Instant.now();
    }

    // Getters omitted.
}
```

#### 3. Outbound Port

The application defines what it needs from GitHub, not how GitHub HTTP calls are made.

```java
package com.example.vulnerability.port.outbound;

import java.util.List;
import java.util.Optional;

public interface GitHubGateway {

    List<GitHubRepository> listRepositories(SyncScope scope);

    Optional<ManifestFile> getRootFile(
            String owner,
            String repository,
            String branch,
            String fileName
    );
}
```

#### 4. Application Service

The application service implements the inbound port and coordinates outbound ports.

```java
package com.example.vulnerability.application.usecase;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class SyncRepositoriesService implements SyncRepositoriesUseCase {

    private static final List<String> SUPPORTED_MANIFESTS =
            List.of("pom.xml", "package.json");

    private final GitHubGateway gitHubGateway;
    private final RepositoryStore repositoryStore;
    private final ApplicationMetadataStore metadataStore;
    private final SyncJobStore syncJobStore;
    private final ApplicationManifestParserRegistry parserRegistry;

    public SyncRepositoriesService(
            GitHubGateway gitHubGateway,
            RepositoryStore repositoryStore,
            ApplicationMetadataStore metadataStore,
            SyncJobStore syncJobStore,
            ApplicationManifestParserRegistry parserRegistry
    ) {
        this.gitHubGateway = gitHubGateway;
        this.repositoryStore = repositoryStore;
        this.metadataStore = metadataStore;
        this.syncJobStore = syncJobStore;
        this.parserRegistry = parserRegistry;
    }

    @Override
    @Transactional
    public GitHubSyncJob sync(SyncRepositoriesCommand command) {
        var reusable = syncJobStore.findReusable(
                command.scope(),
                command.force()
        );

        if (reusable.isPresent()) {
            return reusable.get();
        }

        var job = syncJobStore.save(
                new GitHubSyncJob(UUID.randomUUID(), command.scope())
        );

        job.start();
        syncJobStore.save(job);

        try {
            for (var source : gitHubGateway.listRepositories(command.scope())) {
                syncRepository(source);
            }

            job.complete();
            return syncJobStore.save(job);
        } catch (RuntimeException exception) {
            job.fail(exception.getMessage());
            syncJobStore.save(job);
            throw exception;
        }
    }

    private void syncRepository(GitHubRepository source) {
        var repository = repositoryStore
                .findByGitHubId(source.githubId())
                .orElseGet(() -> Repository.from(source));

        repository.updateFrom(source);
        repository = repositoryStore.save(repository);

        findManifest(source).ifPresent(manifest -> {
            var parser = parserRegistry.findParser(manifest.fileName());
            var metadata = parser.parse(manifest.content())
                    .withRepositoryId(repository.id());

            metadataStore.save(metadata);
        });
    }

    private Optional<ManifestFile> findManifest(GitHubRepository repository) {
        return SUPPORTED_MANIFESTS.stream()
                .map(fileName -> gitHubGateway.getRootFile(
                        repository.owner(),
                        repository.name(),
                        repository.defaultBranch(),
                        fileName
                ))
                .flatMap(Optional::stream)
                .findFirst();
    }
}
```

The use case may use Spring annotations because it is the composition and transaction boundary. The domain objects and ports remain framework-independent.

#### 5. GitHub Adapter

The adapter translates GitHub HTTP responses into application/domain models.

```java
package com.example.vulnerability.infrastructure.github;

import org.springframework.stereotype.Component;

@Component
public class GitHubRestGateway implements GitHubGateway {

    private final GitHubApiClient client;
    private final GitHubMapper mapper;

    public GitHubRestGateway(
            GitHubApiClient client,
            GitHubMapper mapper
    ) {
        this.client = client;
        this.mapper = mapper;
    }

    @Override
    public List<GitHubRepository> listRepositories(SyncScope scope) {
        return client.listRepositories(scope)
                .stream()
                .map(mapper::toDomain)
                .toList();
    }

    @Override
    public Optional<ManifestFile> getRootFile(
            String owner,
            String repository,
            String branch,
            String fileName
    ) {
        return client.getContent(owner, repository, branch, fileName)
                .map(mapper::toManifestFile);
    }
}
```

#### 6. Persistence Port and JPA Adapter

```java
package com.example.vulnerability.port.outbound;

public interface RepositoryStore {

    Optional<Repository> findByGitHubId(long githubId);

    Repository save(Repository repository);
}
```

```java
package com.example.vulnerability.infrastructure.persistence;

import org.springframework.stereotype.Repository;

@Repository
public class JpaRepositoryStore implements RepositoryStore {

    private final RepositoryJpaRepository jpaRepository;
    private final RepositoryPersistenceMapper mapper;

    public JpaRepositoryStore(
            RepositoryJpaRepository jpaRepository,
            RepositoryPersistenceMapper mapper
    ) {
        this.jpaRepository = jpaRepository;
        this.mapper = mapper;
    }

    @Override
    public Optional<com.example.vulnerability.domain.repository.Repository>
            findByGitHubId(long githubId) {
        return jpaRepository.findByGithubId(githubId)
                .map(mapper::toDomain);
    }

    @Override
    public com.example.vulnerability.domain.repository.Repository save(
            com.example.vulnerability.domain.repository.Repository repository
    ) {
        var entity = mapper.toEntity(repository);
        return mapper.toDomain(jpaRepository.save(entity));
    }
}
```

```java
interface RepositoryJpaRepository
        extends JpaRepository<RepositoryEntity, UUID> {

    Optional<RepositoryEntity> findByGithubId(long githubId);
}
```

The application sees only `RepositoryStore`. `RepositoryEntity`, `JpaRepository`, and database mapping remain inside infrastructure.

#### 7. Parser Port and Implementations

```java
public interface ApplicationManifestParser {

    boolean supports(String fileName);

    ApplicationMetadata parse(String content);
}
```

```java
@Component
public class MavenPomParser implements ApplicationManifestParser {

    @Override
    public boolean supports(String fileName) {
        return "pom.xml".equals(fileName);
    }

    @Override
    public ApplicationMetadata parse(String content) {
        // Parse XML securely with external entities disabled.
        return new ApplicationMetadata(
                /* name, version, ecosystem, runtime, framework */
        );
    }
}
```

```java
@Component
public class ApplicationManifestParserRegistry {

    private final List<ApplicationManifestParser> parsers;

    public ApplicationManifestParserRegistry(
            List<ApplicationManifestParser> parsers
    ) {
        this.parsers = List.copyOf(parsers);
    }

    public ApplicationManifestParser findParser(String fileName) {
        return parsers.stream()
                .filter(parser -> parser.supports(fileName))
                .findFirst()
                .orElseThrow(() ->
                        new UnsupportedManifestException(fileName));
    }
}
```

### Implementation Rules

1. Domain classes must not import Spring, JPA, GitHub SDK, or HTTP classes.
2. Inbound ports describe operations exposed by the application.
3. Outbound ports describe external capabilities required by the application.
4. Controllers depend on inbound ports.
5. Infrastructure adapters implement outbound ports.
6. JPA entities are separate from domain models.
7. Mapping occurs at adapter boundaries.
8. Avoid creating a port for purely internal application logic.

