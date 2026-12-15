# @agentpond/ingest-service

## 0.5.2

### Patch Changes

- 212ba12: Update vulnerable dependencies in the workspace used to build the CLI and ingestion service, and refresh certificate bundles in the Python examples.

  Preserve the existing ingestion payload for missing usage when parsing with the updated Zod version.

- Updated dependencies [212ba12]
  - @agentpond/core@0.8.3
  - @agentpond/fastify-ingest@0.3.14
  - @agentpond/files-sdk@0.4.1

## 0.5.1

### Patch Changes

- bc5e8bc: Build the ingestion container from the service and its dependencies so unrelated example builds cannot block image releases.

## 0.5.0

### Minor Changes

- c64bdbf: Upgrade shared storage to Files SDK 3.1 and support Google Cloud Storage 8 without a peer dependency allowance. Storage integrations now require Node.js 22 or later; applications supplying their own Files client must upgrade to Files SDK 3.1 or later in the 3.x line. Existing AgentPond storage configuration and stored traces remain compatible.

### Patch Changes

- c64bdbf: Update Fastify and vulnerable storage-related transitive dependencies to patched releases.
- Updated dependencies [c64bdbf]
- Updated dependencies [c64bdbf]
  - @agentpond/files-sdk@0.4.0
  - @agentpond/fastify-ingest@0.3.13

## 0.4.2

### Patch Changes

- Updated dependencies [df67ad9]
  - @agentpond/core@0.8.2
  - @agentpond/files-sdk@0.3.2
  - @agentpond/fastify-ingest@0.3.12

## 0.4.1

### Patch Changes

- Updated dependencies [ad333ea]
  - @agentpond/core@0.8.1
  - @agentpond/fastify-ingest@0.3.11
  - @agentpond/files-sdk@0.3.1

## 0.4.0

### Minor Changes

- 2686ab9: Add Netlify Blobs and Oracle Cloud Object Storage support to Files SDK environments, the CLI, and the ingestion service.

### Patch Changes

- Updated dependencies [2686ab9]
- Updated dependencies [4e595b6]
  - @agentpond/core@0.8.0
  - @agentpond/files-sdk@0.3.0
  - @agentpond/fastify-ingest@0.3.10

## 0.3.0

### Minor Changes

- bf77db3: Add Azure Blob Storage support to Files SDK environments and the AgentPond CLI.

### Patch Changes

- Updated dependencies [bf77db3]
  - @agentpond/core@0.7.0
  - @agentpond/files-sdk@0.2.0
  - @agentpond/fastify-ingest@0.3.9

## 0.2.0

### Minor Changes

- b5a6ce0: Consolidate manual remote storage and container ingestion on Files SDK, validate adapter-required configuration for supported bucket providers, remove legacy local, S3, and GCS environment formats, keep persistent storage settings authoritative, reject accidental environment reinitialization, and keep platform-native Firebase, Supabase, and Vercel storage.

### Patch Changes

- Updated dependencies [b5a6ce0]
- Updated dependencies [7c7a8c0]
  - @agentpond/files-sdk@0.1.0
  - @agentpond/core@0.6.0
  - @agentpond/fastify-ingest@0.3.8

## 0.1.11

### Patch Changes

- Updated dependencies [7874a1b]
  - @agentpond/core@0.5.1
  - @agentpond/fastify-ingest@0.3.7
  - @agentpond/aws@0.3.8
  - @agentpond/google@0.3.7

## 0.1.10

### Patch Changes

- Updated dependencies [77afda6]
  - @agentpond/core@0.5.0
  - @agentpond/aws@0.3.7
  - @agentpond/fastify-ingest@0.3.6
  - @agentpond/google@0.3.6

## 0.1.9

### Patch Changes

- Updated dependencies [710fd11]
  - @agentpond/core@0.4.2
  - @agentpond/aws@0.3.6
  - @agentpond/fastify-ingest@0.3.5
  - @agentpond/google@0.3.5

## 0.1.8

### Patch Changes

- Updated dependencies [59084e9]
- Updated dependencies [d00fb6a]
- Updated dependencies [871339c]
  - @agentpond/core@0.4.1
  - @agentpond/aws@0.3.5
  - @agentpond/google@0.3.4
  - @agentpond/fastify-ingest@0.3.4

## 0.1.7

### Patch Changes

- Updated dependencies [8ffc5dd]
- Updated dependencies [cb018d2]
  - @agentpond/core@0.4.0
  - @agentpond/aws@0.3.4
  - @agentpond/fastify-ingest@0.3.3
  - @agentpond/google@0.3.3

## 0.1.6

### Patch Changes

- Updated dependencies [e06acf4]
  - @agentpond/aws@0.3.3

## 0.1.5

### Patch Changes

- Updated dependencies [80d86d1]
  - @agentpond/aws@0.3.2
  - @agentpond/core@0.3.2
  - @agentpond/fastify-ingest@0.3.2
  - @agentpond/google@0.3.2

## 0.1.4

### Patch Changes

- Updated dependencies [113f5d6]
  - @agentpond/core@0.3.1
  - @agentpond/aws@0.3.1
  - @agentpond/fastify-ingest@0.3.1
  - @agentpond/google@0.3.1

## 0.1.3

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

## 0.1.2

### Patch Changes

- d92f3ed: Publish the ingest service container image for both linux/amd64 and linux/arm64.

## 0.1.1

### Patch Changes

- 75f9e68: Publish the AgentPond ingestion service package and use its version for release images.
