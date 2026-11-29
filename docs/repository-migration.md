# Repository migration

The previous private `didmail-org/didmail` monorepo was the source of the migration. Current development uses the separate repositories listed in the [project overview](../README.md). Their histories start with the migrated snapshots; historical local material is retained separately.

| Previous monorepo path | Current repository |
| --- | --- |
| `packages/protocol`, `docs/protocol` | [protocol](https://github.com/didmail-org/protocol) |
| `server` | [server](https://github.com/didmail-org/server) |
| `apps/extension` | [extension](https://github.com/didmail-org/extension) |
| `apps/mobile` | removed 2026-11-29; fixtures and reference tooling moved to `client/tool` |
| `apps/flutter` | [client](https://github.com/didmail-org/client), formerly `desktop` |

The React Native repository was removed on 2026-11-29; the Flutter tooling links the canonical protocol build instead of a snapshot
authority. Active repositories have independent histories and lockfiles. Do not
recreate a monorepo for normal development or copy package dependencies together.
Historical local recovery sources are private; the workspace guide records their
ownership. This old-path table is not current runtime or restore instructions.

Use [development](development.md) for setup and
[release review](publication-review.md) before changing visibility/distribution.
