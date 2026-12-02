# ms-storage

Internal gRPC microservice that manages user-uploaded files (post images, event covers, avatars) on the Volontariapp platform: presigned uploads, scanning, attachment to entities and cleanup.

## Overview

- No file bytes go through ms-storage: clients upload directly to S3-compatible storage (MinIO locally) with a presigned POST, into a quarantine bucket (`S3_PRIVATE_BUCKET`).
- After upload, each file is validated (magic bytes, ClamAV `clamd` scan, Sharp re-encoding) before it is published to the public bucket. Depending on the entity's validation policy this runs synchronously in `ConfirmUpload` or asynchronously through a `storage.scan_file` job handled by worker-storage. A synchronous scan that fails technically switches to asynchronous when the policy allows it.
- Domain services (ms-event, ms-post, ms-user) attach files to their entities with `ConfirmFileAttachment` through `@volontariapp/storage-client`. Entities reference a `file_id`, never a URL.
- The owner of a file always comes from the internal token (`CurrentUser`), never from the request payload. Calls without the internal token are rejected by `GrpcInternalGuard`.
- Business logic and persistence live in `@volontariapp/domain-storage`; the processing pipeline in `@volontariapp/storage-pipeline` (both in npm-packages).

The full design (in French) is in the [docs repository, `stockage-fichiers/`](https://github.com/Volontariapp/docs/tree/main/stockage-fichiers).

## gRPC API

Service `StorageService` (contract in [proto-registry](https://github.com/Volontariapp/proto-registry)):

| Method | Purpose |
| :--- | :--- |
| `GenerateUploadUrl` | Checks MIME type and declared size against the entity policy, creates the pending file record and returns a presigned POST to quarantine |
| `ConfirmUpload` | Checks the object exists in quarantine, then runs the SYNC pipeline or queues the ASYNC scan |
| `ConfirmFileAttachment` | Reserves files for an entity, all or nothing, and returns their metadata and scan status |
| `GetFileMetadata` | Reads file metadata |
| `DeleteFile` | Deletes a file of the caller that is still pending; reserved or attached files are released only through lifecycle events. Idempotent on an already deleted file |

## Asynchronous messages

Rows are written to the service's own `jobs_outbox` and `event_queue` tables (transactional outbox) by `@volontariapp/domain-storage`, then relayed by the outbox runners:

- Jobs: `storage.scan_file` (ASYNC validation), `storage.cleanup_files` (purge of orphaned files).
- Events: `storage.file_scanned`, `storage.file_rejected`, `storage.attachment_rejected`.

### File purge command

`src/commands/request-file-purge.ts` is the entry point of the `ms-storage-purge` Kubernetes CronJob (`node dist/commands/request-file-purge.js`). It writes one `storage.cleanup_files` job when `ORPHANED` files are waiting; worker-storage performs the purge.

## Getting started

### Prerequisites

- Node.js >= 24.14.0
- Yarn 4 (`corepack enable`)
- From `ci-tools/docker-compose.yml`: `postgres-storage` (port 5437), `minio` with `minio-init` (port 9000) and `clamd` (port 3310)
- The internal public key at `certs/internal.pub` (distributed by `yarn meta certs` from the [meta](https://github.com/Volontariapp/meta) workspace)

### Install and run

```bash
yarn install
yarn migration:run:local
yarn start:local
```

With the default config, gRPC listens on `0.0.0.0:5006` (`MS_STORAGE_URL`) and HTTP on port 3006. Swagger is served at `/api`.

```bash
curl http://localhost:3006/health
```

### Tests

```bash
yarn test               # unit tests
yarn test:integration   # integration tests, need PostgreSQL (MS_STORAGE_TEST_DB_HOST, default localhost)
yarn test:migration     # schema migration test (MS_STORAGE_MIGRATION_TEST_DB_HOST, default localhost)
yarn lint
```

`start:*`, `migration:run:*` and `migration:revert:*` exist for `local`, `dev`, `test` and `prod`.

## Configuration

Loaded from `config/<env>.config.json` over `config/default.config.json`, overridden by the environment variables of `config/custom-env-vars.json`, and validated by `CustomConfig` (`src/config/base-config.ts`, `s3-config.ts`, `scanner-config.ts`).

| Variable | Purpose |
| :--- | :--- |
| `PORT` | HTTP port, default 3006 |
| `DB_HOST`, `DB_PORT`, `DB_USERNAME`, `DB_PASSWORD`, `DB_NAME`, `DB_MAX_POOL_SIZE`, `DB_SSL` | PostgreSQL connection |
| `LOGGER_LEVEL`, `LOGGER_FORMAT` | Logger level and format |
| `INTERNAL_PUBLIC_KEY_PATH` | Public key used to verify the internal token |
| `MS_STORAGE_URL` | gRPC bind address of this service |
| `MS_USER_URL`, `MS_POST_URL`, `MS_EVENT_URL`, `MS_SOCIAL_URL`, `MS_WS_URL` | Service addresses required by the shared config |
| `S3_ENDPOINT`, `S3_REGION`, `S3_ACCESS_KEY`, `S3_SECRET_KEY` | S3 connection |
| `S3_PUBLIC_BUCKET`, `S3_PRIVATE_BUCKET` | Public bucket and quarantine bucket |
| `S3_PUBLIC_ENDPOINT` | Endpoint reachable by the mobile client, used only to sign upload URLs |
| `S3_PUBLIC_BASE_URL` | Base of public file URLs (CDN or public endpoint) |
| `PRESIGNED_URL_TTL` | Presigned URL lifetime in seconds (default 900) |
| `S3_USE_PATH_STYLE` | Path-style S3 addressing (true for MinIO) |
| `SCANNER_HOST`, `SCANNER_PORT` | ClamAV `clamd` address |
| `SCANNER_TIMEOUT_MS` | Above this, a SYNC scan switches to ASYNC (post, event) or fails with 503 (avatar, badge) |

## Project structure

```text
src/
├── main.ts                    # bootstrap: gRPC microservice, HTTP health, Swagger
├── app.module.ts
├── commands/                  # request-file-purge (CronJob entry point)
├── config/                    # CustomConfig, S3 and scanner config, TypeORM data source
├── migrations/
│   ├── common/                # outbox tables shared by every service
│   └── domain/                # files schema
├── modules/storage/           # controllers, DTOs, service, transformer, exceptions
└── test/                      # unit and integration tests
```

## CI

`.github/workflows/ci.yml` uses the reusable workflows of [ci-tools](https://github.com/Volontariapp/ci-tools): lint, build and tests, image build and push, the cross-service end-to-end suite (`e2e-matrix.json`), and on `main` an update of the [deploy](https://github.com/Volontariapp/deploy) repository.

## Related repositories

- [proto-registry](https://github.com/Volontariapp/proto-registry), [npm-packages](https://github.com/Volontariapp/npm-packages) (`domain-storage`, `storage-pipeline`, `storage-client`)
- [workers-runners](https://github.com/Volontariapp/workers-runners) (worker-storage), [post-processors-runner](https://github.com/Volontariapp/post-processors-runner), [outbox-runners](https://github.com/Volontariapp/outbox-runners)
- Consumers: [ms-event](https://github.com/Volontariapp/ms-event), [ms-post](https://github.com/Volontariapp/ms-post), [ms-user](https://github.com/Volontariapp/ms-user)
- [docs](https://github.com/Volontariapp/docs), organization: https://github.com/Volontariapp
