---
name: synology-api-actions
description: "Use when adding, reviewing, testing, or documenting a list of Synology DSM APIs in this Terraform/OpenTofu provider, including File Station, Virtual Machine Manager, Container Manager, Core, Download Station, and future API families."
---

# Synology API Implementation Workflow

Use this skill when adding one or more Synology DSM APIs to this provider. It applies to a whole API family, a single endpoint, or a batch of related operations. The official Synology Developer Guide for the target package is authoritative for API names, versions, methods, parameters, responses, errors, permissions, and compatibility.

The implementation must fit all three boundaries:

- Synology DSM API behavior and version differences;
- the typed Go client boundary in `github.com/synology-community/go-synology`;
- Terraform Plugin Framework and OpenTofu-compatible provider behavior.

Do not implement a raw generic HTTP escape hatch as a substitute for typed coverage.

## Repository context

Inspect these surfaces before editing:

- provider registration: `synology/provider/provider.go`;
- API family packages: `synology/provider/<family>/`;
- shared client and session code: `synology/provider/`;
- existing action pattern: `synology/provider/container/operation_action.go`;
- tests beside the implementation: `*_test.go`;
- generated documentation: `docs/`, `templates/`, and `examples/`;
- pinned client version and package layout: `go.mod` and the module cache.

Load the applicable repository instructions before changing Go or test files. Preserve existing public names, state fields, and registration patterns.

## 1. Build an API contract matrix

Before writing provider code, create or update a machine-readable coverage matrix. Use one row per documented operation, not one row per broad feature. Include:

| Field | Required information |
|---|---|
| Package | Synology package and official guide URL |
| API | Exact API name, such as `SYNO.FileStation.List` |
| Method | Exact method/action name and Synology API version |
| Surface | Client method, data source, resource, action, or unsupported |
| Inputs | Required/optional arguments, defaults, conflicts, limits |
| Output | Typed response fields, stream/file output, task ID |
| Errors | Documented codes, partial failures, not-found behavior |
| Compatibility | Provider, client, DSM/package, API-version range, and known differences |
| Permissions | Required DSM/application/share permissions |
| Tests | Unit, mocked API, acceptance, and documentation status |

Mark every operation as `implemented`, `planned`, `blocked-by-client`, or `unsupported` with a reason. If the official guide, client, or observed DSM behavior disagrees, stop and record the discrepancy instead of guessing.

## 2. Track versions and compatibility

Track these version dimensions separately. Never use a single `version` field to describe all of them:

1. **Provider version**: the published `synology-community/synology` version, released with a Git tag and built by GoReleaser. Follow Semantic Versioning (SemVer):
	- patch: fixes that preserve the provider contract;
	- minor: backward-compatible resources, data sources, actions, attributes, or API coverage;
	- major: breaking schema, state, behavior, supported-runtime, or dependency changes.
2. **Go client version**: the `go-synology` module version pinned in `go.mod` and recorded in `go.sum`. Review API/interface changes, indirect dependencies, and security advisories before upgrading.
3. **Synology API version**: the exact API version passed to DSM for each method, for example API version `2` for one method and `3` for another. This is not the provider version and must be recorded per operation.
4. **DSM/package compatibility**: the minimum and tested DSM version, File Station or package version, architecture constraints, required permissions, and known behavior differences.

For every new operation or client upgrade:

- record all four dimensions in the coverage matrix and documentation;
- define the minimum supported version and the tested version range;
- test the lowest supported DSM/package version when feasible, plus the current supported version;
- detect unsupported API versions from DSM and return an actionable diagnostic;
- do not silently fall back to a different API version when request or response semantics differ;
- keep provider feature flags or capability checks explicit and deterministic.

### Compatibility matrix

Maintain a compatibility matrix for each API family or release. At minimum, it should contain:

| Provider release | `go-synology` version | DSM/package range | API version/method | Terraform/OpenTofu range | Status |
|---|---|---|---|---|---|
| `vX.Y.Z` | pinned module version | minimum to tested | exact operation versions | tested CLI/runtime range | supported/limited/unsupported |

Use `supported`, `limited`, or `unsupported` deliberately. Explain limitations such as missing DSM permissions, unavailable endpoints, changed response fields, or unavailable provider framework features. Do not claim compatibility solely because authentication succeeds.

### Breaking changes and state migrations

- Treat removal or renaming of a resource, data source, action, attribute, function, or output as a major-version concern unless a documented compatibility layer exists.
- Treat changing an attribute type, meaning, default, ForceNew behavior, identity, sensitivity, or normalization as a state/schema compatibility event.
- Before changing state shape, add the appropriate Terraform Plugin Framework state upgrader or an equivalent backward-compatible read path, and test upgrades from every supported prior state version.
- Prefer additive schema changes in minor releases. Use deprecation warnings, migration documentation, and a removal target before removing an existing field.
- Keep import IDs and resource identity stable. If identity must change, provide an explicit migration path and document the required Terraform/OpenTofu commands.
- Never use `go mod tidy`, dependency upgrades, or generated documentation changes as a reason to conceal an unrelated breaking provider change.

### Release and dependency discipline

- derive release artifacts from an immutable Git tag; do not publish a version based only on a local build or branch name;
- ensure the version and commit injected by GoReleaser are available in provider diagnostics or debug output without leaking credentials;
- update changelog/release notes with added, changed, deprecated, fixed, security, and compatibility entries;
- review `go.mod`, `go.sum`, and transitive dependency changes separately from API implementation changes;
- pin minimum toolchain and provider framework requirements, and test them in CI;
- for security fixes, document the affected versions, fixed version, mitigation, and whether state or configuration changes are required;
- verify provider package checksums and signatures through the normal registry/release process.

Do not increment the provider major version merely because Synology publishes a new API version. A new Synology API version is a provider-breaking change only when it changes the exposed Terraform/OpenTofu contract or drops a previously supported DSM/package range.

## 3. Extend the typed client first

The Go client owns transport and protocol details. The Terraform provider owns configuration, lifecycle, diagnostics, and state. Prefer adding a typed method to `go-synology` or upgrading to a version that provides it.

A client addition normally contains:

- request and response structs with explicit JSON/form tags;
- API method constants with exact name, version, method, and error summaries;
- a method on the family interface and its implementation;
- pagination, streaming, or task helpers where required;
- unit tests for encoding, decoding, API versions, errors, and edge cases.

Keep the client method context-aware. Never construct raw API requests, manually concatenate query strings, or duplicate session handling in provider resources/actions. Avoid breaking exported interfaces unless the change is necessary; update all mocks and consumers in the same change.

If the required client method does not exist upstream, do not simulate completion in the provider. Create or update a standalone upstream client contract with exact models, errors, API version, tests, and acceptance criteria; mark the coverage entry `blocked-by-client` or `upstream-contract-ready`. Only change it to `implemented` after the provider pins a released client version or immutable reviewed commit and the focused provider tests pass.

## 4. Select the Terraform/OpenTofu abstraction

Choose the smallest abstraction that matches the remote behavior:

- **Data source**: read-only information, lookup, search, listing, capability, permission, or task status.
- **Resource**: durable remote object with stable identity, read-after-create, drift detection, and update/delete semantics.
- **Action**: imperative or one-shot operation such as upload, download, copy, move, delete, compress, extract, or task control.

Do not model every endpoint as a resource. Do not represent an operation that only starts work as durable state unless the remote task itself has a stable lifecycle. Use explicit `synology_<package>_<operation>` names consistent with the existing provider.

Terraform/OpenTofu compatibility requirements:

- use the Terraform Plugin Framework already used by the repository;
- define typed schemas and nested objects instead of opaque JSON where the contract is stable;
- mark credentials, tokens, passwords, file contents, private keys, and signed URLs as sensitive;
- use plan modifiers, validators, import state, and not-found removal consistently;
- make list results deterministic through documented ordering or stable sorting;
- avoid relying on provider-local behavior that differs between Terraform and OpenTofu;
- avoid changing existing state shape without a migration and compatibility review.

## 5. Validate inputs before DSM calls

Add schema-level and execution-level validation for:

- required values, mutually exclusive arguments, and dependent arguments;
- API-specific enums, ranges, page sizes, archive formats, and timeouts;
- paths, shared-folder roots, Unicode, spaces, separators, and duplicate paths;
- destination containment for copy, move, extract, and archive operations;
- upload/download size limits and output format;
- retryability and whether an operation is safe to repeat.

Return actionable diagnostics without exposing secrets or raw authenticated URLs. Use the provider’s existing diagnostic style and error wrapping.

## 6. Handle asynchronous APIs deliberately

For APIs that return a task ID:

1. Start the operation through the typed client.
2. Decide explicitly whether the Terraform surface is blocking or returns a task reference.
3. If polling, use context cancellation, an explicit deadline, bounded exponential backoff, and a maximum poll interval.
4. Preserve task ID, progress, final result, partial failures, and DSM error details.
5. Treat timeout and cancellation as distinct outcomes.

Never use an unbounded loop, unconditional fixed sleep, or silently ignored task status. Do not retry a non-idempotent operation unless the API contract proves it safe.

## 7. Apply Go and repository standards

For changed Go code:

- follow the repository’s `.github/instructions/style.instructions.md`;
- keep packages cohesive and avoid generic utility sprawl;
- use descriptive names and preserve local error/diagnostic conventions;
- keep exported APIs documented when required by Go tooling;
- use `gofmt` and the repository’s formatting/lint targets;
- avoid unrelated refactors and generated metadata churn.

For tests:

- follow `.github/instructions/testing.instructions.md`;
- prefer table-driven tests, subtests, and `tt` test cases;
- do not ignore test errors;
- test both success and representative DSM failures;
- use mocked client/API tests for deterministic behavior;
- use acceptance tests for real DSM semantics, permissions, version differences, and streaming only;
- gate acceptance tests with the repository’s existing environment conventions.

Focused validation should run before broad validation:

```sh
gofmt -w <changed-go-files>
go test ./synology/provider/<family>/...
go test ./synology/provider/...
go test ./...
go vet ./...
```

Run the Makefile checks when available. Do not claim acceptance coverage without a configured DSM test environment.

## 8. Security requirements

Treat every DSM API addition as a security-sensitive integration.

### Credentials and sessions

- never log passwords, OTPs, session IDs, API tokens, cookies, signed URLs, private keys, or file contents;
- use the existing provider session and cache mechanisms;
- keep session cache files and temporary artifacts permission-restricted;
- mark sensitive Terraform attributes and action outputs explicitly;
- avoid placing secrets in resource IDs, URLs, error messages, or state unless unavoidable and documented.

### Transport and requests

- use HTTPS by default and preserve certificate validation;
- do not add an insecure TLS bypass or disable hostname verification to make a test pass;
- use request, response, upload, download, and task deadlines;
- use bounded retries with backoff and retry only transient/idempotent failures;
- apply response-size and archive-expansion limits;
- avoid SSRF by validating user-supplied URLs and never allowing arbitrary internal destinations without an explicit, documented contract.

### Filesystem and archive safety

- canonicalize and validate paths at the correct trust boundary;
- prevent traversal through `..`, encoded separators, symlinks, archive entries, and alternate path forms;
- require extracted/copied destinations to remain inside the requested shared-folder boundary;
- stream large files and clean up temporary files on success, error, cancellation, and timeout;
- use restrictive permissions for temporary files and never write secrets to world-readable locations.

### Provider behavior and supply chain

- validate all API responses before mapping them into state;
- avoid panics from malformed or partial DSM responses;
- do not add dependencies without checking maintenance, license, vulnerability, and transitive-risk impact;
- pin and review dependency updates;
- ensure diagnostics and logs cannot be used to exfiltrate sensitive response data.

## 9. Complete the feature

For every supported operation, update the full surface in the same change:

- typed client models, method, errors, and tests;
- provider implementation and registration;
- schema validation, lifecycle/action behavior, and import where applicable;
- unit, mocked API, and acceptance tests at the appropriate level;
- generated documentation and examples;
- permissions, version limitations, and security notes;
- API coverage matrix.

Also update the compatibility matrix, release notes, deprecation/migration guidance, and dependency records when the change affects any version dimension.

Before finishing, verify that existing resources and actions still pass, unsupported operations remain documented with reasons, and the implementation matches the official guide rather than only a successful happy-path request.