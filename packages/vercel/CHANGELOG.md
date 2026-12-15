# @agentpond/vercel

## 0.7.1

### Patch Changes

- Updated dependencies [212ba12]
  - @agentpond/core@0.8.3
  - @agentpond/files-sdk@0.4.1
  - @agentpond/ingest@0.3.13
  - @agentpond/otel@0.1.9

## 0.7.0

### Minor Changes

- c64bdbf: Upgrade shared storage to Files SDK 3.1 and support Google Cloud Storage 8 without a peer dependency allowance. Storage integrations now require Node.js 22 or later; applications supplying their own Files client must upgrade to Files SDK 3.1 or later in the 3.x line. Existing AgentPond storage configuration and stored traces remain compatible.

### Patch Changes

- Updated dependencies [c64bdbf]
  - @agentpond/files-sdk@0.4.0

## 0.6.2

### Patch Changes

- Updated dependencies [3248cf3]
- Updated dependencies [df67ad9]
  - @agentpond/otel@0.1.8
  - @agentpond/core@0.8.2
  - @agentpond/files-sdk@0.3.2
  - @agentpond/ingest@0.3.12

## 0.6.1

### Patch Changes

- Updated dependencies [ad333ea]
  - @agentpond/core@0.8.1
  - @agentpond/files-sdk@0.3.1
  - @agentpond/ingest@0.3.11
  - @agentpond/otel@0.1.7

## 0.6.0

### Minor Changes

- 4e595b6: Consolidate Vercel, Supabase, and Firebase storage on Files SDK adapters, add named `FilesObjectStore.fromFiles` construction, expose retry and timeout settings on platform exporters, and keep optional Firebase Admin loading lazy.

### Patch Changes

- Updated dependencies [2686ab9]
- Updated dependencies [4e595b6]
  - @agentpond/core@0.8.0
  - @agentpond/files-sdk@0.3.0
  - @agentpond/ingest@0.3.10
  - @agentpond/otel@0.1.6

## 0.5.3

### Patch Changes

- Updated dependencies [bf77db3]
  - @agentpond/core@0.7.0
  - @agentpond/ingest@0.3.9
  - @agentpond/otel@0.1.5

## 0.5.2

### Patch Changes

- Updated dependencies [b5a6ce0]
- Updated dependencies [7c7a8c0]
  - @agentpond/core@0.6.0
  - @agentpond/ingest@0.3.8
  - @agentpond/otel@0.1.4

## 0.5.1

### Patch Changes

- Updated dependencies [7874a1b]
  - @agentpond/core@0.5.1
  - @agentpond/ingest@0.3.7
  - @agentpond/otel@0.1.3

## 0.5.0

### Minor Changes

- 77afda6: Add automatic Vercel setup with target-aware direct span export to private Blob storage, SDK-managed runtime OIDC refresh, and provider-aware environment selection.

### Patch Changes

- Updated dependencies [77afda6]
  - @agentpond/core@0.5.0
  - @agentpond/ingest@0.3.6
  - @agentpond/otel@0.1.2

## 0.4.2

### Patch Changes

- Updated dependencies [710fd11]
  - @agentpond/core@0.4.2
  - @agentpond/ingest@0.3.5

## 0.4.1

### Patch Changes

- Updated dependencies [59084e9]
- Updated dependencies [d00fb6a]
- Updated dependencies [871339c]
  - @agentpond/core@0.4.1
  - @agentpond/ingest@0.3.4

## 0.4.0

### Minor Changes

- cb018d2: Add Vercel Blob object storage support with `AGENTPOND_STORE=vercel`.

### Patch Changes

- Updated dependencies [da32a31]
- Updated dependencies [8ffc5dd]
- Updated dependencies [cb018d2]
  - @agentpond/ingest@0.3.3
  - @agentpond/core@0.4.0
