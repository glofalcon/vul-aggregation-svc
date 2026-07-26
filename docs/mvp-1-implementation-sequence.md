Implement it inside-out, starting with the domain and ports, then adding adapters around them.

Recommended order

1. Create the package structure
   api
   application
   domain
   port
   infrastructure

This prevents the project from drifting into a conventional controller-service-repository layout.

2. Implement the domain model

Start with the plain Java classes:

Repository
ApplicationMetadata
GitHubSyncJob
SyncScope
SyncStatus
RepositoryGroupAssignment

Focus on business rules first, especially:

sync job status transitions;
repository update behavior;
separation of manual repository grouping from GitHub synchronization.

Do not add Spring or JPA annotations here.

3. Define the ports

Create the interfaces the application needs.

Inbound:

SyncRepositoriesUseCase
GetRepositoryUseCase
AssignRepositoryGroupUseCase

Outbound:

GitHubGateway
RepositoryStore
ApplicationMetadataStore
SyncJobStore
RepositoryGroupAssignmentStore
ApplicationManifestParser

At this point, you have defined the application's boundaries without implementing external technologies.

4. Implement manifest parsing

Build the simplest isolated feature first:

ApplicationManifestParser
ApplicationManifestParserRegistry
MavenPomParser
PackageJsonParser

Add unit tests using sample pom.xml and package.json content.

This gives you a working domain-to-adapter pattern before handling GitHub or persistence.

5. Implement persistence adapters

Create:

RepositoryEntity
ApplicationMetadataEntity
GitHubSyncJobEntity
RepositoryGroupAssignmentEntity

Then:

RepositoryJpaRepository
ApplicationMetadataJpaRepository
GitHubSyncJobJpaRepository
RepositoryGroupAssignmentJpaRepository

Finally add the adapters:

JpaRepositoryStore
JpaApplicationMetadataStore
JpaSyncJobStore
JpaRepositoryGroupAssignmentStore

Test mapping between domain objects and JPA entities.

6. Implement the GitHub adapter

Create:

GitHubApiClient
GitHubRestGateway
GitHubMapper

Implement:

organization repository pagination;
user repository pagination;
default branch retrieval;
root manifest retrieval;
GitHub error mapping.

Test this separately from the synchronization workflow.

7. Implement SyncRepositoriesService

Now connect the ports:

SyncRepositoriesService
implements SyncRepositoriesUseCase

Recommended internal flow:

Find reusable sync job
↓
Create and start job
↓
List GitHub repositories
↓
Upsert each repository
↓
Find supported manifest
↓
Parse application metadata
↓
Persist metadata
↓
Complete or fail job

Initially process repositories sequentially.

8. Implement the simpler use cases

Add:

GetRepositoryService
AssignRepositoryGroupService

These are easier once persistence ports are working.

9. Add REST controllers

Implement controllers last:

GitHubSyncController
RepositoryController

Controllers should only:

validate request input;
construct commands;
invoke inbound ports;
map results to responses.

Do not place synchronization logic in controllers.

10. Add integration tests

Test the complete path:

Controller
→ Use case
→ Adapter
→ Database

For GitHub integration tests, use a stub HTTP server rather than the live GitHub API.

Practical build sequence

I would implement the files in this exact order:

1. SyncStatus
2. SyncScope
3. GitHubSyncJob
4. Repository
5. ApplicationMetadata
6. RepositoryGroupAssignment

7. ApplicationManifestParser
8. MavenPomParser
9. PackageJsonParser
10. ApplicationManifestParserRegistry

11. RepositoryStore
12. ApplicationMetadataStore
13. SyncJobStore
14. RepositoryGroupAssignmentStore
15. GitHubGateway

16. JPA entities
17. Spring Data repositories
18. Persistence mappers
19. JPA store adapters

20. GitHub DTOs
21. GitHubApiClient
22. GitHubMapper
23. GitHubRestGateway

24. SyncRepositoriesUseCase
25. SyncRepositoriesService
26. GetRepositoryUseCase and service
27. AssignRepositoryGroupUseCase and service

28. REST DTOs
29. GitHubSyncController
30. RepositoryController

The most important principle is: do not start with the controller. Start with the business model and interfaces, then make GitHub, JPA, and REST plug into them.
