# Passkey accounts, AccountGuard and a four-state inbound inbox (P1-6)

Status: capability check and design, 2026-11-29. No runtime behaviour changes yet.

## Capability check

| Layer | Evidence | Result |
| --- | --- | --- |
| Crypto primitive | `@ocap/mcrypto` 1.30.24 exposes `KeyType.PASSKEY = 3` | passkey keys can derive DID addresses |
| Chain schema | bundled `@ocap/client` 1.19.15 schema has no `AccountGuard`, `Inbox` or `Passkey` types; it does expose `DelegateConfig`, `DelegateTx`, `DelegateState`, `getDelegateState`, `listDelegations` | delegation primitives exist; **AccountGuard and an on-chain inbox are not available** |
| ARC login | `/.well-known/service/api/did/login-config` → `methods: ["passkey","did-connect"]` | passkey login is offered |
| ARC usage | local instance `auth.db`: 9 users, **6 with `passkeyCount > 0`**; the funded test DID has `sourceProvider: wallet`, `passkeyCount: 0` | passkey accounts are real and in use; the test DID is did-connect only |

## What the first passkey surface already is

Mailbox association runs through the ARC authorization page
(`/account/authorize` → ARC login → approve). For an account with a passkey, that
approval is already passkey-backed: the browser proves possession of the resident
credential, and the node receives the resulting ARC session. The app itself never
touches passkey material in that flow.

Constraints that follow:

- Mailbox encryption keys stay **Ed25519 and client-held**. A passkey protects the
  ARC account session; it cannot decrypt mail, and a passkey-only account without a
  bound mailbox still cannot read any message.
- The binding page must keep working for `did-connect` and wallet-backed accounts
  until every operator mandates passkeys. The local test DID is one such case.
- Account migration and key rotation stay DID-level operations; a passkey is a
  stronger authenticator for the same DID, not a replacement identity.

## AccountGuard

Not implementable against the current chain. The article describes
protocol-native modules (delegation prefixes, veto timelocks, MetaGuard); the chain
schema this SDK ships has none of those types. Until an ARC release exposes guard
transactions, the interim guard is what already ships:

- server-side admission policy (member, stake, envelope) decided before delivery;
- client-side review + `SendAuthorization` invalidation on any account/node/draft
  change;
- journal-first payment records so an uncertain submit never re-signs blindly.

These are guard-like but not on-chain enforcements; they must not be described as
AccountGuard.

## Four-state inbound inbox

The chain-level "four-state inbound inbox" is also unavailable (no `Inbox` type).
The mail product can still adopt the same state semantics at the application
layer, which is where mail admission already happens:

| State | Meaning for DIDMail | Where it can be decided |
| --- | --- | --- |
| `accepted` | sender passes member/stake/envelope policy and the message is delivered | server admission + delivery job |
| `quarantined` | delivered but held from the default inbox (unknown sender, failed namecard, over-quota attachments) | server policy result, surfaced as a separate client view |
| `rejected` | refused; retained as evidence, never shown as mail | server rejection with a problem code |
| `expired` | retention elapsed or the sender never completed payment | existing retention + job expiry |

`accepted`/`rejected`/`expired` already exist implicitly in the DMP job states.
The missing piece is `quarantined` plus an explicit client view. Implementing it
means a schema addition (a per-message admission state or policy revision) and a
migration, so it is staged rather than mixed into the payment work.

## Next steps

1. Document the passkey-backed association flow in the client binding docs (done
   here) and keep `did-connect` compatibility tests.
2. Design the `quarantined` state as a server policy outcome with a dedicated
   client view; do not reuse `rejected`, because rejected mail is evidence only.
3. Re-check the chain schema for guard/inbox types on the next ARC upgrade; if they
   appear, revisit on-chain enforcement instead of the application-layer model.

## Reproduce

```sh
# ARC login methods
curl -s -H 'Host: didmail-server.localhost:64867' \
  http://127.0.0.1:64867/.well-known/service/api/did/login-config

# Passkey key type in the installed crypto SDK (from the server repo)
cd /Users/shenxiuqiang/workspace/didmail/server
node -e "console.log(require('@ocap/mcrypto').types.KeyType)"

# Chain schema capability (bundled with @ocap/client 1.19.15)
cd /Users/shenxiuqiang/workspace/didmail/.local-private/chain-tools
python3 -c "import json;s=json.load(open('node_modules/@ocap/client/lib/schema/graphql.json'));n=[t['name'] for t in s['types']];print({k:[x for x in n if k.lower() in x.lower()] for k in ('Guard','Inbox','Passkey')})"

# Passkey enrollment on the local ARC instance
sqlite3 /Users/shenxiuqiang/workspace/didmail/server/.arc/didmail-server/.afs-data/auth.db \
  "select count(*) from cs_users where passkeyCount>0"
```
