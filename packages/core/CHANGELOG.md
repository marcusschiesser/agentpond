# @agentpond/core

## 0.8.3

### Patch Changes

- 212ba12: Update vulnerable dependencies in the workspace used to build the CLI and ingestion service, and refresh certificate bundles in the Python examples.

  Preserve the existing ingestion payload for missing usage when parsing with the updated Zod version.

## 0.8.2

### Patch Changes

- df67ad9: Normalize AI SDK 7 GenAI agent steps, messages, tool data, models, and token usage when ingesting OpenTelemetry traces.

## 0.8.1

### Patch Changes

- ad333ea: Classify standard OpenTelemetry GenAI operations as AgentPond generations, agents, tools, embeddings, workflows, and retrievers.

## 0.8.0

### Minor Changes

- 2686ab9: Add Netlify Blobs and Oracle Cloud Object Storage support to Files SDK environments, the CLI, and the ingestion service.

## 0.7.0

### Minor Changes

- bf77db3: Add Azure Blob Storage support to Files SDK environments and the AgentPond CLI.

## 0.6.0

### Minor Changes

- b5a6ce0: Consolidate manual remote storage and container ingestion on Files SDK, validate adapter-required configuration for supported bucket providers, remove legacy local, S3, and GCS environment formats, keep persistent storage settings authoritative, reject accidental environment reinitialization, and keep platform-native Firebase, Supabase, and Vercel storage.
- 7c7a8c0: Support Files SDK projects in `agentpond init`, add dependency-free filesystem environments for real trace verification, and provide an environment-driven Files SDK span exporter.

## 0.5.1

### Patch Changes

- 7874a1b: Harden Supabase prefix parsing and update production dependencies to versions containing current security fixes.

## 0.5.0

### Minor Changes

- 77afda6: Add automatic Vercel setup with target-aware direct span export to private Blob storage, SDK-managed runtime OIDC refresh, and provider-aware environment selection.

## 0.4.2

### Patch Changes

- 710fd11: Publish the dev-server lock API with the CLI so npm installations no longer fail when loading `readDevServerLock` from `@agentpond/core`.

## 0.4.1

### Patch Changes

- 59084e9: Add a Node.js OpenTelemetry exporter that writes traces directly to AgentPond object storage without an ingestion service.

  For Langfuse instrumentation, pass the exporter as `new LangfuseSpanProcessor({ exporter })`. For OpenInference or other standard OpenTelemetry instrumentation, use it as the Node SDK's `traceExporter` or wrap it in an OpenTelemetry span processor. The exporter stores OTLP JSON resource spans under the existing `otel/<project-id>/...` layout, so `agentpond sync` reads them without any CLI or storage migration.

  Firebase applications can use `createFirebaseSpanExporter()` to derive the project ID and storage bucket from the initialized default Firebase Admin app.

- d00fb6a: Add zero-config support for Firebase: Firebase optimized ingest function and storage (using the storage bucket assigned to the project, so no new infrastructure needed). Includes auto-detection of Firebase environments (works also for monorepos).
- 871339c: Unify CLI storage behavior behind environment contexts.

  Breaking: `AgentPondEnvironment` no longer exposes `storeType`; storage selection is resolved separately when an object store is needed.

## 0.4.0

### Minor Changes

- cb018d2: Add Vercel Blob object storage support with `AGENTPOND_STORE=vercel`.

### Patch Changes

- 8ffc5dd: Print OpenTelemetry env vars by default and map OpenInference and Vercel AI SDK OTEL spans to AgentPond observation types.

## 0.3.2

### Patch Changes

- 80d86d1: Support configuring AWS SDK S3 checksum behavior for S3-compatible storage providers such as Hugging Face Storage Buckets.

## 0.3.1

### Patch Changes

- 113f5d6: Allow environment path resolution and DuckDB ingestion sinks to use detected workspace roots from nested packages.

## 0.3.0

### Minor Changes

- faa24c2: Simplify ingestion adapters with auth options and sink-owned object-store prefixes.
- faa24c2: Align ingestion APIs around sinks and add object-store sink factories.

### Patch Changes

- faa24c2: Update dependency constraints to remove vulnerable OpenTelemetry and UUID versions.

## 0.2.0

### Minor Changes

- 25f4b0a: Publish reusable AgentPond libraries to npm and externalize them from app bundles.
