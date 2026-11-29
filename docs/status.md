# Implementation status and acceptance boundaries

For maintainers deciding which capability may be advertised or released. This
is the shared product-status summary; component source and scoped evidence own
implementation details. Update rows when behavior changes instead of appending
per-run test counts or local-machine diaries.

| Area | Checked-in behavior | Acceptance boundary |
| --- | --- | --- |
| DMP/1 and clients | Canonical SDK, native ARC HTTP, browser/React Native/Flutter implementations and compatibility vectors | Target-deployment interoperability and independent security review |
| Internal member mail | Same-node bound-member delivery, signed receipt, encrypted download and one inbox | Server's [capability table](https://github.com/didmail-org/server/blob/main/docs/arc-package-runtime.md#capability-status) distinguishes isolated tests from recorded real local-account acceptance; hosted/physical-device acceptance is separate |
| External NFT mail | Paid/sponsored profiles, original-byte recovery and chain-evidence validation | Controlled real payment/mint acceptance on the intended deployment |
| ARC onboarding | Mailbox proof/approval, signed lookup/revocation and optional encrypted key archive | Trusted directory scope/credential lifetime and native redirect/session behavior per deployment |
| Native Server | HTTP, original signing, jobs, AFS storage and five-language AUP UI inside ARC | Hosted ARC and distribution remain gated; standalone Workers is retired |
| Contact/namecard recovery | Internal preparations/jobs and client verification modules | Capability and production dispatch are not advertised/enabled; follow [internal reference](https://github.com/didmail-org/server/blob/main/docs/contact-recovery.md) |
| Backups | Client encrypted archives, coordinated AFS backup and historical source import | Restore matching state, identity, historical keys and objects under the relevant operator procedure |
| Native/browser distribution | Platform source and isolated acceptance/packaging tools | Signing, store installation and actual device/browser coverage; source presence is not a release |
| Mobile clients | Flutter iOS/Android source sharing the tested mail, identity, device-key and payment modules, building debug artifacts under `com.didmail.client`; React Native tree removed on 2026-11-29 after its fixtures and tooling moved to the client | Unsigned debug builds, fixture-driven simulator/emulator smoke (sign-in, inbox, detail, back, compose with attachment, settings, landscape, accessibility text sizes, keyboard and rotation), encrypted backup export/restore, device-key export and beta-chain reads from a funded test identity are verified. Real-node member mailbox delivery (internal free delivery, with a 256 KB attachment received and openable) is verified; signed external send/payment is blocked by the packaged node's disabled payment service (documented gate); release signing, physical-device and store acceptance remain unverified. This is a new product line with no installed React Native base, so no data import path is planned, and the React Native repository is marked legacy. No mobile build has shipped. The React Native repository was removed on 2026-11-29 and the Flutter client is the mobile product line; the [migration plan](https://github.com/didmail-org/client/blob/main/docs/mobile-migration.md) records the verified scope and the remaining release gates |

## Persistent boundaries

DMP/2 ordinary/chain-VC mail is retired; retained schemas/vectors are compatibility
inputs. The current Server has one native ARC runtime. Policy, business metadata,
objects and chain do not share one transaction: unknown outcomes need original
ID/evidence reconciliation. Historical D1/R2 data is a one-time recovery source.

The Flutter client is the mobile product line, but the iOS/Android migration from
React Native is incomplete: it builds and launches, yet no signed or device-verified
release exists. It ships as a separate application (`com.didmail.client`) with its
own database; there is no installed React Native base to migrate, so no local-data
import path is planned.

Clients currently rescan/merge internal sequences rather than guarantee a durable
cross-refresh incremental watermark. Key registries are not transparency logs;
a mnemonic alone does not restore random historical device encryption keys.
Private HTTPS access does not imply an air-gapped deployment, SMTP or cross-node
member federation. The node exposes a stateless MCP surface with OAuth
protected-resource metadata, but ARC 2.0.0-beta.77 negotiates up to MCP
2025-11-25, so 2026-07-28 must not be claimed; see
[the node MCP conformance record](https://github.com/didmail-org/server/blob/main/docs/node-mcp-surface.md).

Passkey accounts are available and already used for ARC login (6 of 9 local users),
but the chain schema exposes no AccountGuard or on-chain inbox, so a passkey
strengthens ARC authorization only and mail keys stay Ed25519. The four-state
inbound model (accepted/quarantined/rejected/expired) is implemented as an
application-level inbox filter with no schema change; see
[inbound screening](https://github.com/didmail-org/client/blob/main/docs/inbound-screening.md). Payment and delivery confirmation
are node-attested: the Flutter
client validates the retained signed bytes, signatures and chain identity but does
not verify Merkle inclusion against an authenticated checkpoint, so the trust
boundary is the configured node and primary RPC. Transaction submission is
canonical CBOR on every path; the protobuf model remains only as a read-only
decoder for historical originals. [Delivery](delivery.md) owns
outcome and admission semantics.

## Evidence and release decisions

For each target record revision, runtime, command, result, skipped coverage and
what was actually exercised. Fixtures prove bounded compatibility/failure
properties, not consensus finality, availability or security certification.
[Development](development.md) routes component checks;
[publication review](publication-review.md) owns source/distribution gates, and
[hosted runtime evaluation](arc-cloudflare-deployment-research.md) owns open host
questions. No test count or local success grants a capability automatically.
