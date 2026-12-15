# @agentpond/otel

## 0.1.9

### Patch Changes

- Updated dependencies [212ba12]
  - @agentpond/core@0.8.3

## 0.1.8

### Patch Changes

- 3248cf3: Add AI SDK 7 integration coverage for the OpenTelemetry exporter and its GenAI trace path.
- Updated dependencies [df67ad9]
  - @agentpond/core@0.8.2

## 0.1.7

### Patch Changes

- Updated dependencies [ad333ea]
  - @agentpond/core@0.8.1

## 0.1.6

### Patch Changes

- Updated dependencies [2686ab9]
  - @agentpond/core@0.8.0

## 0.1.5

### Patch Changes

- Updated dependencies [bf77db3]
  - @agentpond/core@0.7.0

## 0.1.4

### Patch Changes

- Updated dependencies [b5a6ce0]
- Updated dependencies [7c7a8c0]
  - @agentpond/core@0.6.0

## 0.1.3

### Patch Changes

- Updated dependencies [7874a1b]
  - @agentpond/core@0.5.1

## 0.1.2

### Patch Changes

- Updated dependencies [77afda6]
  - @agentpond/core@0.5.0

## 0.1.1

### Patch Changes

- Updated dependencies [710fd11]
  - @agentpond/core@0.4.2

## 0.1.0

### Minor Changes

- 59084e9: Add a Node.js OpenTelemetry exporter that writes traces directly to AgentPond object storage without an ingestion service.

  For Langfuse instrumentation, pass the exporter as `new LangfuseSpanProcessor({ exporter })`. For OpenInference or other standard OpenTelemetry instrumentation, use it as the Node SDK's `traceExporter` or wrap it in an OpenTelemetry span processor. The exporter stores OTLP JSON resource spans under the existing `otel/<project-id>/...` layout, so `agentpond sync` reads them without any CLI or storage migration.

  Firebase applications can use `createFirebaseSpanExporter()` to derive the project ID and storage bucket from the initialized default Firebase Admin app.

### Patch Changes

- Updated dependencies [59084e9]
- Updated dependencies [d00fb6a]
- Updated dependencies [871339c]
  - @agentpond/core@0.4.1
