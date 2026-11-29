# ArcBlock 2026 articles: what DIDMail already matches, and where it lags

Status: review of the 2026 article index (`https://www.arcblock.io/zh/articles/2026/`)
checked on 2026-11-29 against this workspace's implementation.

## Method

- The 2026 index paginates by month; `/zh/articles/2026/` itself renders no article
  links without JavaScript, so the inventory was taken from the English/Chinese
  index plus the month pages (`/zh/articles/2026/<mm>/`, 122 unique slugs).
- Read in full (16): `stake-for-gas-and-deterministic-admission-guard`,
  `deterministic-cbor-instant-settle-and-serverless-edge-chain`,
  `passkey-account-guard-inbox-and-agent-firewall`,
  `verifiable-ledger-core-in-every-arc`,
  `isomorphic-verifiable-ledger-wallet-light-node`,
  `blockchain-three-db-storage-evolution`, `verifiable-single-sequencer-and-hotstuff-finality`,
  `from-blocklet-server-to-arc`, `blocklet-server-transition`, `app-engine-chain-upgrade`,
  `did-identity-evolution`, `ocap-three-generations`, `unified-nft-ft-composable-assets`,
  `declarative-dsl-smart-contract-nft`, `passkey-wallet-architecture`,
  `wallet-should-check-its-own-account`, `arc-mcp-for-agents`.
- The remaining entries were classified from their published summaries. This is a
  product/architecture review, not a compatibility test against the listed SDKs.

## Timeline that matters for this workspace

| Date | Article | Consequence |
| --- | --- | --- |
| 2026-08-02 | From Blocklet Server to ARC | ARC is the runtime; Blocklet Server is legacy |
| 2026-08-14 | ARC supports MCP 2026-07-28 | stateless `/mcp` + OAuth resource metadata |
| 2026-10-03 | Three generations of OCAP | OCAP becomes an AFS access surface, not a chain widget |
| 2026-10-22 | Blocklet Server 1.x retirement | Launcher and legacy Store retire 2026-12-31 |
| 2026-11-04/05 | Passkey wallet architecture; wallet should check its own account | passkey-native accounts, light verification |
| 2026-11-11 | Chain upgrade / Agentic L1; DID evolution | key rotation, DID Document, SD-JWT, bitmap status, agent delegation |
| 2026-11-13/14 | Unified NFT/FT; declarative DSL contracts; | assets and contracts are DIDs/NFTs, no Turing-complete VM |
| 2026-11-15 | Three-DB SQLite ledger | Ledger DB / State DB / Index DB separation |
| 2026-11-16/17 | Verifiable ledger core; isomorphic wallet ledger | Merkle proofs, checkpoints, wallet-side verification |
| 2026-11-18 | Single sequencer + HotStuff-Lite finality | instant settle, no blockHeight clock |
| 2026-11-19 | Passkey account guard, four-state inbox | AccountGuard modules, inbound quarantine |
| 2026-11-20 | DID-TLS mesh; encrypted NFT credentials | transport and credential envelope changes |
| 2026-11-21 | Deterministic CBOR, no Protobuf, edge chain | CBOR wire format, 99.4% smaller SDK |
| 2026-11-22..29 | Stake-for-X series (gas, token, bid, quality, card, distributor), bonding curve | staking primitives are protocol-level |

## Our current baseline

- Runtime: local ARC `2.0.0-beta.77` (2026-11-07, upgraded 2026-11-29) serving the `didmail-server`
  blocklet; the packaged binary disables the embedded payment service.
- Server SDK: `@ocap/client`, `@ocap/util`, `@ocap/wallet`, `@ocap/asset`, `@ocap/mcrypto`,
  `@arcblock/did`, `@arcblock/did-util` and `@arcblock/vc` at **1.33.6** since
  2026-11-29; the local CBOR alias points at `@ocap/message` 1.33.6.
- Chain: `beta.abtnetwork.io`; transactions are submitted as
  `sendTx(tx: base64(canonical CBOR))`; sender gas eligibility is enforced by the
  node (`SENDER_GAS_STAKE_REQUIRED`, one self-staked native token).
- Client: Flutter; canonical CBOR codec already used for TransferV3 payments and
  now for stake; `sendTx` submission verified (stake tx `5E882776…`, 2026-11-29).
  The client still ships `ocap.pb.dart` (931 KB, 26,206 lines).
- Identity: Ed25519 DIDs, device-key archives, ARC passkey only as a web login
  method; no P-256 passkey account, no AccountGuard, no four-state inbox.
- Storage: the local node is AFS-native (instance AFS, `auth.db`, and the beta.77
  `space-self-data.db`). Ledger/State/Index are **chain-side** databases owned by
  the chain node; a local ARC node consumes them over RPC and is not expected to
  run them. The local storage boundary is therefore not a three-DB gap.
- Payment confirmation: server policy `arcblock-committed` or
  `arcblock-dolt-ledger/1`; the client verifies `getTx` + `getChainInfo`, not a
  Merkle path or checkpoint.

## Storage boundary

The Ledger/State/Index split described in the November articles is a **chain**
capability: the chain node runs `@ocap/statedb-sqlite` and serves
`getLatestCheckpoint`, `getLedgerEntry` and `getMerkleProof`. The local ARC node
is a blocklet host and keeps AFS-backed instance storage; not running a ledger is
correct, not a gap. Client work therefore targets proof verification and SDK
adapters, never a local ledger replay or index rebuild.

## What already matches

| Direction | State |
| --- | --- |
| Deterministic CBOR wire format | matches for payments and stake |
| `sendTx` submission (no typed mutation) | matches; typed `sendTransferV3Tx` is not exposed |
| Stake-for-Gas self-stake primitive | matches (`toStakeAddress(owner, owner)`, 1 token) |
| ARC runtime instead of Blocklet Server | matches (local ARC instance) |
| AFS-backed instance storage | matches at the app level |
| AUP Web Device UI for the server | matches at the surface level |
| DID-based identity for mail and assets | matches the ABT DID layout |

## Where we lag

| # | Direction (article) | Our implementation | Severity |
| --- | --- | --- | --- |
| 1 | Verifiable ledger core, Merkle proofs, signed checkpoints (11-16/17) | We trust the server's `getTx`/`getChainInfo`; no Merkle path or checkpoint verification (the chain owns the ledger, the client only lacks proofs) | High for the security story |
| 2 | Ledger/State/Index three-DB SQLite (11-15) | Chain-side by design; a local node does not host a ledger. Our gap was consuming the new evidence: confirmation now uses `getLedgerEntry` under `arcblock-statedb-sqlite/1` | Addressed on the app side; no local DB split needed |
| 3 | Instant settle, no blockHeight, HotStuff-Lite (11-18) | Confirmation now accepts `blockHeight: 0` via the statedb policy; some docs still mention height-based profiles | Mostly closed; docs to finish |
| 4 | Deterministic CBOR everywhere (11-21) | Payments + stake are CBOR, but 931 KB of protobuf remains and `TransactionCodec` still carries protobuf paths | Medium; client size and dual codec risk |
| 5 | Passkey-native P-256 accounts, AccountGuard, four-state inbox (11-19) | Ed25519 only; passkey is a login method, not an account guard; inbound mail has no quarantine state machine | High for account safety |
| 6 | DID evolution: rotation, DID Document, SD-JWT, bitmap status, agent delegation (11-11) | Static DID + device keys; no rotation commitment, no delegation model | High for agent features |
| 7 | Sponsored gas (`gasStakeHeaders` JWT) + deterministic admission guard (11-24) | Self-stake only; admission lives in the node, no sponsorship path | Medium |
| 8 | Declarative DSL contracts / unified NFT-FT (11-13/14) | Mail/namecard logic is TypeScript + server APIs, not chain DSL | Medium; product-level choice |
| 9 | MCP 2026-07-28 (08-14) | The server routes `/mcp`, but stateless + OAuth resource metadata is unverified | Medium |
| 10 | AFS-UI addressing and Web Device (09, 10) | Server UI is AUP Web Device; no AFS-UI addressing or in-page review loop | Low |

## Recommended sequence

P0 — make the security story true for what we already ship:

1. Record in `client/docs/mobile-migration.md` and the client payment docs that
   confirmation is **server-attested**, not Merkle-verified, until the light
   verification work lands.
2. Replace the remaining protobuf transaction path with canonical CBOR and delete
   the generated `ocap.pb.dart` consumers where CBOR covers the flow; keep the
   stake builder as the reference for the CBOR-only shape.
3. Verify the node's `/mcp` surface against the 2026-07-28 requirements (stateless
   transport, protected-resource metadata) before advertising it.

P1 — align with the pending ARC/chain generation:

4. Track the chain/SDK release that exposes Merkle proofs and the statedb
   evidence surface. A local node keeps AFS storage and does not run the chain's
   Ledger/State/Index databases; only the confirmation and SDK adapters move.
5. Adopt `@ocap/ledger-core` proof verification in the client (Merkle path +
   checkpoint) for payments, then for mail delivery evidence.
6. Add passkey-native account guard and a four-state inbound inbox model to the
   server protocol; the mailbox link flow is the natural first passkey surface.

P2 — product differentiation once the base is current:

7. Sponsored gas for new mailboxes (application-funded `gasStakeHeaders`) instead
   of asking every user to self-stake.
8. Agent delegation (`VerifyDelegation`, veto timelock) for the assistant surface,
   with DID key rotation commitments.
9. Move contract-like rules (mail policy, namecard terms) toward declarative DSL
   where the chain expresses them natively.

## P1-6 status (2026-11-29)

Passkeys are available (`KeyType.PASSKEY`, ARC login-config, 6 of 9 local users)
and already back the ARC approval step of mailbox association. `AccountGuard` and
an on-chain inbox are **not** in the chain schema shipped with `@ocap/client`
1.19.15, so both stay documented as unavailable; the mail product can adopt the
four-state inbox only as an application-level model. Details and reproducible
checks: [passkey, AccountGuard and inbound inbox](passkey-account-guard.md).

## Boundaries

- The retirement notice covers Blocklet Server 1.x hosted services, not the local
  ARC instance we run; its data lives in the instance AFS and is unaffected.
- Several November capabilities (`@ocap/ledger-core`, chain-level CBOR-only,
  passkey accounts) are described as in progress or newly merged; availability in
  a given ARC release and on `beta.abtnetwork.io` must be checked before relying
  on them.
- The article inventory itself is derived from month pages; a few 2026 entries
  may be missing if the site paginated differently at review time.
