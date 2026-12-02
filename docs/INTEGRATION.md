# PSBBV System — Integration Contract

## Ownership boundary

System owns persistent PSBBV preferences, read-only diagnostics and explicitly confirmed cache-management operations. Core remains authoritative for shell lifecycle, global permissions, compatibility and node registration. Preferences must be versioned and atomically persisted with recovery of the previous valid file on write failure. Diagnostic exports must redact account tokens, serials, MAC addresses and other device identifiers. Do not expose arbitrary shell execution or claim privileged settings support without a documented Vita API.

## Host contract

- Node manifest: `psbbv-node.json`, manifest version 1, Node API `1.0`.
- Runtime: built-in native node; no script runtime or dynamic third-party module loading.
- Capabilities are namespaced under `system.*`; only explicitly declared permissions may be requested.
- Core decides whether the node is registered, visible, enabled and allowed to perform an operation.
- Node code reports typed results and errors; it must not change global focus or terminate the shell directly.

## Release gates

1. The repository manifest passes the pinned Core JSON Schema and its repository-specific identity checks.
2. Host-side tests cover valid and invalid input, failure paths and bounded resource use.
3. VitaSDK build succeeds with the documented toolchain.
4. Device validation is recorded separately from host CI; no hardware claim may be inferred from a passing host test.
5. The README and roadmap describe implemented behavior separately from planned capability.

## Change coordination

When the Core Node API or manifest schema changes, update the pinned schema here and in the other PSBBV node repositories in the same coordinated change set. Do not silently widen permissions or reuse another node's capability namespace.
