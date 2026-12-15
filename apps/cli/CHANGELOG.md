# agentpond

## 0.11.4

### Patch Changes

- 212ba12: Update vulnerable dependencies in the workspace used to build the CLI and ingestion service, and refresh certificate bundles in the Python examples.

  Preserve the existing ingestion payload for missing usage when parsing with the updated Zod version.

- Updated dependencies [212ba12]
  - @agentpond/core@0.8.3
  - @agentpond/duckdb@0.3.15
  - @agentpond/fastify-ingest@0.3.14
  - @agentpond/files-sdk@0.4.1
  - @agentpond/firebase@0.8.1
  - @agentpond/supabase@0.8.1
  - @agentpond/vercel@0.7.1

## 0.11.3

### Patch Changes

- 4ed17d9: Update the Vercel Eve example to Eve 0.31.0 and keep Vercel OpenTelemetry external during bundling.
- c64bdbf: Upgrade shared storage to Files SDK 3.1 and support Google Cloud Storage 8 without a peer dependency allowance. Storage integrations now require Node.js 22 or later; applications supplying their own Files client must upgrade to Files SDK 3.1 or later in the 3.x line. Existing AgentPond storage configuration and stored traces remain compatible.
- c64bdbf: Update Fastify and vulnerable storage-related transitive dependencies to patched releases.
- Updated dependencies [c64bdbf]
- Updated dependencies [c64bdbf]
  - @agentpond/files-sdk@0.4.0
  - @agentpond/firebase@0.8.0
  - @agentpond/supabase@0.8.0
  - @agentpond/vercel@0.7.0
  - @agentpond/fastify-ingest@0.3.13

## 0.11.2

### Patch Changes

- Updated dependencies [c26ce1a]
  - @agentpond/duckdb@0.3.14
  - @agentpond/fastify-ingest@0.3.12
  - @agentpond/firebase@0.7.2

## 0.11.1

### Patch Changes

- Updated dependencies [df67ad9]
  - @agentpond/core@0.8.2
  - @agentpond/files-sdk@0.3.2
  - @agentpond/firebase@0.7.2
  - @agentpond/supabase@0.7.2
  - @agentpond/vercel@0.6.2
  - @agentpond/duckdb@0.3.13
  - @agentpond/fastify-ingest@0.3.12

## 0.11.0

### Minor Changes

- 1f90e19: Add a non-mutating `agentpond init check` preflight with concise human output and provider-owned structured JSON.

### Patch Changes

- Updated dependencies [ad333ea]
  - @agentpond/core@0.8.1
  - @agentpond/duckdb@0.3.12
  - @agentpond/fastify-ingest@0.3.11
  - @agentpond/files-sdk@0.3.1
  - @agentpond/firebase@0.7.1
  - @agentpond/supabase@0.7.1
  - @agentpond/vercel@0.6.1

## 0.10.0

### Minor Changes

- 2686ab9: Add Netlify Blobs and Oracle Cloud Object Storage support to Files SDK environments, the CLI, and the ingestion service.

### Patch Changes

- a0176e9: Teach the instrumentation skill to use application-owned trace lifecycle boundaries.
- 731bfce: Harden tracing guidance with exact versions and sensitive trace-data warnings.
- 4e595b6: Consolidate Vercel, Supabase, and Firebase storage on Files SDK adapters, add named `FilesObjectStore.fromFiles` construction, expose retry and timeout settings on platform exporters, and keep optional Firebase Admin loading lazy.
- Updated dependencies [2686ab9]
- Updated dependencies [4e595b6]
  - @agentpond/core@0.8.0
  - @agentpond/files-sdk@0.3.0
  - @agentpond/vercel@0.6.0
  - @agentpond/supabase@0.7.0
  - @agentpond/firebase@0.7.0
  - @agentpond/duckdb@0.3.11
  - @agentpond/fastify-ingest@0.3.10

## 0.9.0

### Minor Changes

- bf77db3: Add Azure Blob Storage support to Files SDK environments and the AgentPond CLI.

### Patch Changes

- Updated dependencies [bf77db3]
  - @agentpond/core@0.7.0
  - @agentpond/files-sdk@0.2.0
  - @agentpond/duckdb@0.3.10
  - @agentpond/fastify-ingest@0.3.9
  - @agentpond/firebase@0.6.1
  - @agentpond/supabase@0.6.2
  - @agentpond/vercel@0.5.3

## 0.8.0

### Minor Changes

- b5a6ce0: Consolidate manual remote storage and container ingestion on Files SDK, validate adapter-required configuration for supported bucket providers, remove legacy local, S3, and GCS environment formats, keep persistent storage settings authoritative, reject accidental environment reinitialization, and keep platform-native Firebase, Supabase, and Vercel storage.
- 7c7a8c0: Support Files SDK projects in `agentpond init`, add dependency-free filesystem environments for real trace verification, and provide an environment-driven Files SDK span exporter.

### Patch Changes

- 7c7a8c0: Point guided initialization to the setup guide for direct export and Docker ingestion.
- Updated dependencies [b5a6ce0]
- Updated dependencies [7c7a8c0]
- Updated dependencies [7c7a8c0]
  - @agentpond/files-sdk@0.1.0
  - @agentpond/core@0.6.0
  - @agentpond/firebase@0.6.0
  - @agentpond/duckdb@0.3.9
  - @agentpond/fastify-ingest@0.3.8
  - @agentpond/supabase@0.6.1
  - @agentpond/vercel@0.5.2

## 0.7.0

### Minor Changes

- 7874a1b: Add automatic Supabase project setup and private Storage-backed trace export.

### Patch Changes

- 7874a1b: Harden Supabase prefix parsing and update production dependencies to versions containing current security fixes.
- Updated dependencies [7874a1b]
- Updated dependencies [7874a1b]
  - @agentpond/supabase@0.6.0
  - @agentpond/core@0.5.1
  - @agentpond/fastify-ingest@0.3.7
  - @agentpond/aws@0.3.8
  - @agentpond/duckdb@0.3.8
  - @agentpond/firebase@0.5.1
  - @agentpond/google@0.3.7
  - @agentpond/vercel@0.5.1

## 0.6.0

### Minor Changes

- 77afda6: Add automatic Vercel setup with target-aware direct span export to private Blob storage, SDK-managed runtime OIDC refresh, and provider-aware environment selection.

### Patch Changes

- Updated dependencies [77afda6]
  - @agentpond/core@0.5.0
  - @agentpond/firebase@0.5.0
  - @agentpond/vercel@0.5.0
  - @agentpond/aws@0.3.7
  - @agentpond/duckdb@0.3.7
  - @agentpond/fastify-ingest@0.3.6
  - @agentpond/google@0.3.6

## 0.5.2

### Patch Changes

- 05f8478: Show AgentPond branding before the bundled Skills setup flow.
- 05f8478: Stop Firebase setup when AgentPond skill installation is cancelled or incomplete.
- 05f8478: Honor active Firebase CLI project selections even when `.firebaserc` is absent.
- Updated dependencies [05f8478]
  - @agentpond/firebase@0.4.2

## 0.5.1

### Patch Changes

- f6a3a25: Recommend batched OpenTelemetry span export for Firebase instrumentation so each stored object can contain multiple spans.
- aa41a1d: Clarify that AgentPond supports multiple object stores while Firebase provides the automated one-command setup path.
- 710fd11: Publish the dev-server lock API with the CLI so npm installations no longer fail when loading `readDevServerLock` from `@agentpond/core`.
- Updated dependencies [710fd11]
  - @agentpond/core@0.4.2
  - @agentpond/aws@0.3.6
  - @agentpond/duckdb@0.3.6
  - @agentpond/fastify-ingest@0.3.5
  - @agentpond/firebase@0.4.1
  - @agentpond/google@0.3.5
  - @agentpond/vercel@0.4.2

## 0.5.0

### Minor Changes

- b084c36: Add Firebase-first `npx agentpond init` onboarding that installs AgentPond's instrumentation and analytics skills, with Node.js 22 support.

## 0.4.3

### Patch Changes

- d00fb6a: Add zero-config support for Firebase: Firebase optimized ingest function and storage (using the storage bucket assigned to the project, so no new infrastructure needed). Includes auto-detection of Firebase environments (works also for monorepos).
- 871339c: Unify CLI storage behavior behind environment contexts.

  Breaking: `AgentPondEnvironment` no longer exposes `storeType`; storage selection is resolved separately when an object store is needed.

- Updated dependencies [59084e9]
- Updated dependencies [d00fb6a]
- Updated dependencies [871339c]
  - @agentpond/core@0.4.1
  - @agentpond/firebase@0.4.0
  - @agentpond/aws@0.3.5
  - @agentpond/google@0.3.4
  - @agentpond/duckdb@0.3.5
  - @agentpond/fastify-ingest@0.3.4
  - @agentpond/vercel@0.4.1

## 0.4.2

### Patch Changes

- e01cbb1: Make `agentpond dev` automatically use the next open port when the requested dev server port is already in use, and make `agentpond env get dev` read the running dev server endpoint for the current AgentPond directory.
- e01cbb1: Add simple Python and TypeScript OpenInference OpenAI examples and print the trace-specific OTLP endpoint for SDKs that require a full traces URL.
- 718a6c0: Use a patched OpenTelemetry core dependency for the OpenInference OpenAI example.
- Updated dependencies [ce9373a]
  - @agentpond/duckdb@0.3.4
  - @agentpond/fastify-ingest@0.3.3

## 0.4.1

### Patch Changes

- 0943439: Add CLI version output and an interactive startup prompt for newer AgentPond releases.

## 0.4.0

### Minor Changes

- cb018d2: Add Vercel Blob object storage support with `AGENTPOND_STORE=vercel`.

### Patch Changes

- 8ffc5dd: Print OpenTelemetry env vars by default and map OpenInference and Vercel AI SDK OTEL spans to AgentPond observation types.
- Updated dependencies [b81bac2]
- Updated dependencies [8ffc5dd]
- Updated dependencies [8c73e70]
- Updated dependencies [75e592d]
- Updated dependencies [cb018d2]
  - @agentpond/duckdb@0.3.3
  - @agentpond/core@0.4.0
  - @agentpond/vercel@0.4.0
  - @agentpond/aws@0.3.4
  - @agentpond/fastify-ingest@0.3.3
  - @agentpond/google@0.3.3

## 0.3.5

### Patch Changes

- e06acf4: Support Hugging Face Storage Buckets by following redirected object downloads.
- Updated dependencies [e06acf4]
  - @agentpond/aws@0.3.3

## 0.3.4

### Patch Changes

- 80d86d1: Support configuring AWS SDK S3 checksum behavior for S3-compatible storage providers such as Hugging Face Storage Buckets.
- Updated dependencies [80d86d1]
  - @agentpond/aws@0.3.2
  - @agentpond/core@0.3.2
  - @agentpond/duckdb@0.3.2
  - @agentpond/fastify-ingest@0.3.2
  - @agentpond/google@0.3.2

## 0.3.3

### Patch Changes

- Updated dependencies [113f5d6]
- Updated dependencies [3dd8d6e]
  - @agentpond/core@0.3.1
  - @agentpond/duckdb@0.3.1
  - @agentpond/aws@0.3.1
  - @agentpond/fastify-ingest@0.3.1
  - @agentpond/google@0.3.1

## 0.3.2

### Patch Changes

- Updated dependencies [faa24c2]
- Updated dependencies [faa24c2]
- Updated dependencies [faa24c2]
- Updated dependencies [faa24c2]
- Updated dependencies [faa24c2]
- Updated dependencies [faa24c2]
  - @agentpond/aws@0.3.0
  - @agentpond/google@0.3.0
  - @agentpond/fastify-ingest@0.3.0
  - @agentpond/core@0.3.0
  - @agentpond/duckdb@0.3.0

## 0.3.1

### Patch Changes

- 1100c0d: Fix the npm README image for the How it works diagram.

## 0.3.0

### Minor Changes

- 66f2583: Add Google Cloud Storage object-store support, store selection during environment initialization, split cloud SDK integrations into provider packages, and add provider serverless ingestion handlers.
- 5f6b2e0: Require Node.js 24 or newer for the AgentPond CLI.

### Patch Changes

- f75bd8c: Migrate the CLI to Commander and add interactive environment selection with Inquirer prompts.
- 336ff84: Publish production AgentPond ingestion service images to the public GitHub Container Registry on release.
- 25f4b0a: Publish reusable AgentPond libraries to npm and externalize them from app bundles.
- Updated dependencies [25f4b0a]
  - @agentpond/aws@0.2.0
  - @agentpond/core@0.2.0
  - @agentpond/duckdb@0.2.0
  - @agentpond/fastify-ingest@0.2.0
  - @agentpond/google@0.2.0

## 0.2.0

### Minor Changes

- 3202c0a: Add a local `agentpond dev` ingestion server that writes directly to the dev DuckDB cache, makes dev sync a no-op, and blocks competing dev writes.
- 3202c0a: Add named environments with per-environment DuckDB caches and environment-file based storage configuration using `agentpond env`.

### Patch Changes

- 3202c0a: Create traces for Langfuse OTEL spans marked as app roots.

## 0.1.3

### Patch Changes

- bfed524: Simplify DuckDB sync projection by using one timestamp-ordered projection path for fresh and non-empty caches.
- 7f13eb1: Reduce memory usage during large object-store syncs by committing bounded DuckDB projection batches.

## 0.1.2

### Patch Changes

- f954296: Make observation list ordering stable when observations share a start time.
- 09684a2: Default the DuckDB cache to the current repository directory instead of the user's home directory.
- 6a4681e: Speed up DuckDB sync by batching raw event writes and timestamp-ordered projection, and rename the cache class to AgentPondCache.
- 8e5de51: Use UTC time-bucket sync for OTEL payloads and non-OTEL score manifests.

## 0.1.1

### Patch Changes

- 8310a93: Add an AgentPond skill with CLI, DuckDB schema, ingestion, and trace-analysis guidance for coding agents.
- e82eeb9: Publish AgentPond under the MIT license.
- 0a10f8c: Replace the deprecated `duckdb` package with `@duckdb/node-api` to remove deprecated transitive install warnings from npm installs.

## 0.1.0

### Minor Changes

- 69c44db: Initial release of AgentPond CLI published to npm.
