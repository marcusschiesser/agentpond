# @agentpond/supabase

## 0.8.1

### Patch Changes

- Updated dependencies [212ba12]
  - @agentpond/core@0.8.3
  - @agentpond/files-sdk@0.4.1
  - @agentpond/otel@0.1.9

## 0.8.0

### Minor Changes

- c64bdbf: Upgrade shared storage to Files SDK 3.1 and support Google Cloud Storage 8 without a peer dependency allowance. Storage integrations now require Node.js 22 or later; applications supplying their own Files client must upgrade to Files SDK 3.1 or later in the 3.x line. Existing AgentPond storage configuration and stored traces remain compatible.

### Patch Changes

- Updated dependencies [c64bdbf]
  - @agentpond/files-sdk@0.4.0

## 0.7.2

### Patch Changes

- Updated dependencies [3248cf3]
- Updated dependencies [df67ad9]
  - @agentpond/otel@0.1.8
  - @agentpond/core@0.8.2
  - @agentpond/files-sdk@0.3.2

## 0.7.1

### Patch Changes

- Updated dependencies [ad333ea]
  - @agentpond/core@0.8.1
  - @agentpond/files-sdk@0.3.1
  - @agentpond/otel@0.1.7

## 0.7.0

### Minor Changes

- 4e595b6: Consolidate Vercel, Supabase, and Firebase storage on Files SDK adapters, add named `FilesObjectStore.fromFiles` construction, expose retry and timeout settings on platform exporters, and keep optional Firebase Admin loading lazy.

### Patch Changes

- Updated dependencies [2686ab9]
- Updated dependencies [4e595b6]
  - @agentpond/core@0.8.0
  - @agentpond/files-sdk@0.3.0
  - @agentpond/otel@0.1.6

## 0.6.2

### Patch Changes

- Updated dependencies [bf77db3]
  - @agentpond/core@0.7.0
  - @agentpond/otel@0.1.5

## 0.6.1

### Patch Changes

- Updated dependencies [b5a6ce0]
- Updated dependencies [7c7a8c0]
  - @agentpond/core@0.6.0
  - @agentpond/otel@0.1.4

## 0.6.0

### Minor Changes

- 7874a1b: Add automatic Supabase project setup and private Storage-backed trace export.

### Patch Changes

- 7874a1b: Harden Supabase prefix parsing and update production dependencies to versions containing current security fixes.
- Updated dependencies [7874a1b]
  - @agentpond/core@0.5.1
  - @agentpond/otel@0.1.3
