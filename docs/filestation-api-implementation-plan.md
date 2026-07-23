# File Station API Implementation Plan

## Goal

Enable complete, reproducible management of the public Synology File Station API from Terraform/OpenTofu, with typed Go models, Terraform Plugin Framework resources/data sources/actions where each abstraction fits, generated documentation, and tests that can run against a real DSM when acceptance credentials are available.

The target is **100% coverage of the supported public API contract**, not an assumption of 100% parity with every control visible in the DSM web interface. A control can be marked complete only when its documented API operation, inputs, outputs, errors, permissions, compatibility range, Terraform/OpenTofu surface, tests, and documentation are all covered. UI-only behavior and undocumented/private endpoints must be reported as unsupported rather than guessed.

The authoritative reference is the [Synology File Station API Guide](https://global.download.synology.com/download/Document/Software/DeveloperGuide/Package/FileStation/All/enu/Synology_File_Station_API_Guide.pdf). The guide documents these API families:

- `SYNO.FileStation.Info`
- `SYNO.FileStation.List`
- `SYNO.FileStation.Search`
- `SYNO.FileStation.VirtualFolder`
- `SYNO.FileStation.Favorite`
- `SYNO.FileStation.Thumb`
- `SYNO.FileStation.DirSize`
- `SYNO.FileStation.MD5`
- `SYNO.FileStation.CheckPermission`
- `SYNO.FileStation.Upload`
- `SYNO.FileStation.Download`
- `SYNO.FileStation.Sharing`
- `SYNO.FileStation.CreateFolder`
- `SYNO.FileStation.Rename`
- `SYNO.FileStation.CopyMove`
- `SYNO.FileStation.Delete`
- `SYNO.FileStation.Extract`
- `SYNO.FileStation.Compress`
- `SYNO.FileStation.BackgroundTask`

The guide is endpoint-oriented, while Terraform is state-oriented. “All functions” therefore means complete typed coverage of every documented operation, not one unstructured Terraform resource per HTTP method. “Configure File Station” also includes durable settings and objects exposed by File Station or related DSM APIs, not only file CRUD.

### Scope of the 100% target

Track the target in four separate groups:

1. **File operations**: list, search, upload, download, create, rename, copy/move, delete, compress, extract, checksums, directory size, thumbnails, and background tasks.
2. **File Station objects and settings**: favorites, sharing links, virtual folders, mount/VFS connections, search history, File Station settings, notifications, and other documented durable objects.
3. **DSM dependencies**: shared folders, users/groups, permissions, storage/mount capabilities, package availability, and application permissions when they are managed by another Synology API family.
4. **Non-public behavior**: UI-only, undocumented, private, session-local, or read-only capabilities that cannot safely be managed by a provider.

The first two groups belong in this plan where the official File Station API exposes them. The third group requires linked plans for the relevant DSM API families; it must not be silently counted as File Station coverage. The fourth group must have an explicit unsupported reason and a documented alternative, if one exists.

## Current baseline

The provider currently registers four File Station resources: file, folder, ISO, and cloud-init. They use `github.com/synology-community/go-synology/pkg/api/filestation.Api`.

The pinned client currently exposes typed methods for folder creation, share listing, list/get, upload, rename, download, delete and delete-task polling, plus MD5 and MD5-task polling. It does not yet expose most of the documented families. The first implementation phase must therefore extend `go-synology` or consume a version that provides those methods before adding provider surfaces.

## Relevant API dependencies

File Station does not own every object required to configure its operating environment. The following dependencies should be added to the roadmap, with clear ownership boundaries:

| Dependency | Why it matters to File Station | Current repository/client status | Priority |
|---|---|---|---|
| `SYNO.Core.Share` | Creates, reads, and deletes shared folders that are the roots of File Station paths | `go-synology` exposes share methods; provider has no dedicated shared-folder resource yet; Container Manager currently consumes some share methods internally | **Mandatory** |
| `SYNO.Core.User` / `SYNO.Core.Group` | File Station access, ownership, and permission subjects depend on DSM users and groups | `go-synology` exposes user/group CRUD and list methods; provider does not expose the complete identity lifecycle | **Mandatory for full permission management** |
| `SYNO.Core.Share`, permission/ACL APIs where applicable | Controls read/write access and the security boundary for File Station content | Share support exists partially; exact ACL API coverage must be verified against the DSM guides and client | **Mandatory for full security configuration** |
| `SYNO.Core.Volume` | Resolves available storage volumes and validates shared-folder placement/capacity | `go-synology` exposes `VolumeList`; currently used by Container Manager, not exposed as a general File Station data source | **Required read-only dependency** |
| `SYNO.Core.Package` and package settings | Verifies File Station/package availability, version, state, and package-level settings | Provider already has package resources; package settings and capability checks need coverage review | **Required for lifecycle checks** |
| `SYNO.Core.Task` | Supports durable DSM task inspection and coordination around package/system operations | Provider already exposes core task resources; File Station task behavior still needs its own typed coverage | **Required where operations are asynchronous** |
| `SYNO.Docker` / Container Manager | Relevant only when File Station paths are used by container projects, bind mounts, or shared volumes | Provider already has Container Manager resources; not a File Station prerequisite | **Optional integration** |
| `SYNO.Virtualization` | Relevant only when File Station content is used by VMM images, guests, or storage repositories | Provider already has VMM resources/data sources; not required for normal File Station configuration | **Optional integration** |
| `SYNO.WebStation` | Relevant only for web-serving content stored in File Station | Client package exists but is not a File Station dependency | **Optional integration** |
| `SYNO.DownloadStation` and media packages | Relevant to workflows that transfer or consume File Station content, not to File Station configuration itself | Must not be added as a prerequisite without a concrete cross-resource contract | **Out of core scope** |

### Dependency rules

- Implement the mandatory `Core` resources/data sources before claiming complete File Station configuration.
- Give shared folders, users, groups, ACLs, volumes, and package state one authoritative owner in the provider; File Station resources may reference them but must not duplicate their state.
- Add explicit cross-resource references such as shared-folder names/IDs rather than accepting ambiguous filesystem paths where a DSM object identity is available.
- Treat permissions as a separate security surface. A successful File Station file operation does not prove that the provider can configure or audit access correctly.
- Keep optional integrations in separate plans or phases so they do not inflate the File Station coverage claim.
- Verify every `go-synology` method against the official DSM guide before exposing it; a client method constant alone is not proof that the operation is supported or safe to manage declaratively.

## Design rules

1. Keep transport, request encoding, response models, API versions, and DSM error mappings in `go-synology`.
2. Keep Terraform schema, lifecycle behavior, diagnostics, import behavior, and documentation in this provider.
3. Use data sources for observations and lookups: info, list, search, virtual folders, favorites, thumbnails, directory size, permission checks, shares, and background-task status.
4. Use resources for durable desired state: favorites, shared links, and other API objects only where DSM exposes stable identity and an idempotent read/update/delete lifecycle.
5. Use actions for imperative operations: upload, download, rename, copy/move, delete, extract, compress, and task cancellation or polling where the Terraform framework supports the required behavior.
6. Preserve existing resource behavior and public names. New surfaces should use explicit names such as `synology_filestation_search` and `synology_filestation_copy_move`.
7. Model asynchronous operations explicitly. Return task IDs, expose status, poll with context-aware retry/backoff, and never use unbounded fixed sleeps.
8. Treat path handling, URL encoding, Unicode names, shared-folder boundaries, overwrite behavior, permissions, and large file streaming as first-class concerns.

## Phased work

### Phase 0: Contract, scope, and compatibility inventory

- Extract every operation, method, version, required parameter, optional parameter, response field, error code, permission, and asynchronous task behavior from every applicable official File Station guide revision.
- Compare that inventory with the pinned `go-synology` package, its File Station method constants, and the existing provider; record both missing implementations and client methods that are not yet exposed by the provider.
- Inventory related official DSM APIs needed for shared folders, users/groups, permissions, mounts, package/application settings, and other configuration dependencies. Link each dependency to its own provider plan or mark it outside the provider's current scope.
- Confirm the supported DSM/File Station version range and whether operations vary by DSM release or package version.
- Decide which API operations are intentionally unsupported by Terraform because they are UI/internal, session-local, or unsafe to represent as state.
- Produce a machine-readable endpoint and configuration matrix checked into the repository so future additions can be reviewed against the guide.
- Add a traceability row for every documented operation: official guide section, client method, provider surface, tests, docs, compatibility, and status.

Exit criteria: every operation and configuration dependency has a status of implemented, planned, unsupported-with-reason, outside-scope-with-link, or blocked-by-client. No “100%” claim is made until every row in the declared public scope is complete.

### Phase 1: Complete the typed client

In `go-synology` (preferably first, then update this provider dependency):

- Add request/response models for each missing API family.
- Add method constants with the exact API name, method name, version, and documented errors.
- Add typed client methods to the File Station interface and implementation, including documented settings, object, mount/VFS, and background-task operations where applicable.
- Add streaming support for upload/download and thumbnail responses where buffering is unsafe.
- Add shared task helpers for `BackgroundTask`, `DirSize`, `MD5`, `Compress`, `Extract`, `CopyMove`, and delete operations.
- Add unit tests for form encoding, JSON decoding, API version selection, error mapping, and task state transitions.
- Preserve the existing `Api` interface compatibility where practical; if a breaking interface change is required, update all test doubles and provider clients in one change.

Exit criteria: the client can invoke every supported documented operation through typed methods without provider code constructing raw API requests.

### Phase 2: Read-only and configuration-observation surfaces

Add data sources first because they establish response models and are low-risk:

- `synology_filestation_info`: File Station capabilities and service information.
- `synology_filestation_list`: files and folders under a path, with pagination and additional attributes.
- `synology_filestation_search`: search criteria, scope, pagination, and result metadata.
- `synology_filestation_virtual_folder`: virtual-folder listings and metadata.
- `synology_filestation_favorite`: favorite list/details if the API supports stable lookup.
- `synology_filestation_thumbnail`: thumbnail metadata or binary output with an explicit size/encoding contract.
- `synology_filestation_directory_size`: asynchronous directory-size result and task status.
- `synology_filestation_permission`: permission checks for one or more paths.
- `synology_filestation_task`: background-task status and result details.
- File Station settings, search history, mount/VFS state, notification state, and other documented read-only configuration surfaces identified by Phase 0.

For each data source:

- Define typed nested Terraform attributes rather than opaque JSON where practical.
- Add pagination/max-results controls and deterministic result ordering.
- Mark volatile timestamps and task progress appropriately.
- Document DSM permissions, path format, and known version limitations.

Exit criteria: each data source has schema tests, documentation, an example where useful, and at least one mocked API test.

### Phase 3: Imperative actions and file operations

Add Plugin Framework actions for operations that change files or start work but do not represent durable Terraform state:

- upload
- download
- rename
- copy/move
- delete
- extract
- compress
- thumbnail retrieval when the result is an output rather than state
- background-task polling/cancellation where exposed by the client
- other documented one-shot File Station operations identified by the coverage matrix.

Each action should:

- Validate mutually exclusive and dependent arguments before invocation.
- Return useful result attributes such as task ID, destination paths, file metadata, checksum, and error details.
- Support dry-run only if the underlying API can provide a reliable check.
- Use context cancellation and bounded polling for asynchronous operations.
- Avoid logging credentials, session identifiers, file contents, or signed sharing URLs.

Exit criteria: actions have unit tests for validation and invocation, acceptance tests for one success and one representative DSM error, and generated docs/examples.

### Phase 4: Durable File Station configuration resources

Add resources only for API objects with a stable lifecycle and an observable read operation:

- favorite entries, if they have stable identity and delete semantics;
- sharing links, including expiration/password/access settings, if the API can read them back;
- any other File Station object that has create/read/update/delete semantics.
- File Station settings, favorites, mounts/VFS connections, search history, notification settings, and other durable objects only where the API provides stable identity and read-back semantics.

For shared folders, users/groups, ACLs, application permissions, and package settings, either implement the corresponding related DSM API family or link to its dedicated provider plan. Do not model a partial File Station resource that pretends to own state controlled by another API.

Do not model one-shot operations as resources. Reuse the existing file/folder resources where their lifecycle already covers the desired state; add missing arguments only with a state migration and compatibility review.

Exit criteria: resources support import where DSM exposes an identifier, converge after refresh, handle not-found removal, and have drift tests.

### Phase 5: Cross-family dependencies and 100% coverage gate

- Implement or link the DSM API families required by the dependency inventory.
- Verify ownership boundaries so a shared folder, permission, mount, or package setting has one authoritative Terraform resource.
- Generate a coverage report from the machine-readable matrix.
- Fail the release checklist if a documented public operation has no status, owner, client method, provider surface, test, or documentation link.
- Publish the unsupported/out-of-scope list with reasons and alternatives.

The 100% gate is reached only when every operation in the declared public scope is implemented or has an approved, documented unsupported/out-of-scope decision, and all implemented rows pass tests and documentation checks.

### Phase 6: Documentation, examples, and release readiness

- Generate provider docs with the repository’s existing documentation tooling.
- Add examples under `examples/data-sources`, `examples/resources`, or `examples/actions` using the established naming convention.
- Update the provider README API reference and permissions/troubleshooting sections.
- Add an API coverage table linking each guide operation to its client method and Terraform surface.
- Add acceptance-test setup instructions, including a disposable shared folder and required DSM permissions.
- Verify backward compatibility for existing File Station resources and state.
- Review security: path traversal, URL exposure, password handling, upload limits, response-size limits, and sensitive Terraform attributes.
- Publish the supported scope explicitly: File Station API coverage, related DSM API dependencies, minimum DSM/package versions, and known UI-only limitations.

## Proposed coverage matrix

| API family | Terraform surface | Main concerns |
|---|---|---|
| Info | data source | capabilities and version differences |
| List | data source; existing file/folder reads | pagination, attributes, stable ordering |
| Search | data source | pagination and query escaping |
| VirtualFolder | data source | provider-specific virtual paths |
| Favorite | resource and/or data source | stable identity and lifecycle |
| Thumb | action and/or data source | binary output and size limits |
| DirSize | data source | asynchronous polling |
| MD5 | data source or action output | large-file task polling |
| CheckPermission | data source | path list and permission shape |
| Upload | action; existing file resource uses it | streaming, overwrite, parent creation |
| Download | action | streaming output and sensitive paths |
| Sharing | resource and data source | secret URLs, expiry, drift |
| CreateFolder | existing folder resource; client method | idempotency and parent creation |
| Rename | action; possible resource update | destination identity and collisions |
| CopyMove | action | recursive behavior and async progress |
| Delete | action; existing resource deletes | accurate progress and partial failures |
| Extract | action | archive safety and destination collisions |
| Compress | action | archive format and async progress |
| BackgroundTask | data source/action support | task lifecycle and cancellation |

The matrix must also contain every documented settings, favorite, sharing, mount/VFS, search-history, notification, and related-DSM dependency operation discovered during Phase 0. The table above is a starting classification, not proof of complete coverage.

## Validation strategy

Run focused checks after each phase:

- `gofmt` on changed Go files.
- `go test ./synology/provider/filestation/...` for provider File Station tests.
- `go test ./synology/provider/...` for registration and action/data-source integration.
- `go test ./...` before merging a phase.
- `go vet ./...` and the repository Makefile checks when available.
- Acceptance tests only when a DSM endpoint and credentials are configured; mark them with the repository’s existing acceptance-test conventions.

A phase is complete only when the endpoint/configuration matrix, typed client, Terraform surface, tests, examples, compatibility matrix, and generated documentation agree. The overall plan is complete only after the 100% coverage gate passes; a green test suite alone is insufficient.
