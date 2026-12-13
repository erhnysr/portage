# Portage

[![CI](https://github.com/erhnysr/portage/actions/workflows/ci.yml/badge.svg)](https://github.com/erhnysr/portage/actions/workflows/ci.yml)
[![npm](https://img.shields.io/npm/v/@erhnysr/portage-sdk)](https://www.npmjs.com/package/@erhnysr/portage-sdk)
[![npm downloads](https://img.shields.io/npm/dm/@erhnysr/portage-sdk)](https://www.npmjs.com/package/@erhnysr/portage-sdk)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

Portage is cross-chain USDC payout consolidation infrastructure for Arc. Applications
receive USDC from users on many source chains (Base Sepolia and other Circle Gateway
domains), have those funds consolidated into a single per-app balance on Arc, and pay
out from that balance on demand. It is built on **Circle Gateway** — Circle's unified
USDC balance — rather than raw CCTP: a user's deposit becomes spendable Gateway balance,
and Portage mints and credits it atomically on Arc. This is the v0.1 deployment on Arc
Testnet.

**Try it live (Arc Testnet):**
- Demo — move testnet USDC from Base Sepolia into a Portage ledger with your own wallet: https://portage-landing.vercel.app/demo
- Explorer — every shipment re-decoded from calldata and checked: https://portage-landing.vercel.app/explorer
- 1-minute demo video: https://youtu.be/6rOcqHVPpmk

**Arc mainnet:** a capped, unaudited pilot is live (see [Deployment — Arc mainnet](#deployment--arc-mainnet-capped-pilot)).

**Docs:** [Quickstart](docs/QUICKSTART.md) · [SDK](sdk/README.md) · [Architecture](docs/ARCHITECTURE.md) ·
[Mainnet readiness](docs/MAINNET_READINESS.md) · [Security](SECURITY.md) · [Changelog](CHANGELOG.md) ·
[Maintenance](#maintenance)

## How it works

A payout clears in three stages:

1. **Deposit.** A user deposits USDC into the Circle Gateway unified balance on a source
   chain (e.g. Base Sepolia). They sign a burn intent with their own EOA; Portage never
   holds keys. The burn intent pins `destinationCaller` to the `PortageMintForwarder` and
   `destinationRecipient` to the `PortageRouter` on Arc, and carries a `PayoutMeta`
   binding (which app and account the deposit should credit).

2. **Consolidation.** On Arc, the `PortageMintForwarder` executes the mint and credit as
   a single atomic transaction. It validates the transfer, calls `gatewayMint` (which
   mints USDC to the Router and reverts unless the attestation is Circle-signed and the
   caller matches the intent's `destinationCaller`), and credits the Router by the exact
   minted amount. The primary path, `executeMintWithMeta`, carries the `PayoutMeta` as a
   separate argument bound to the transfer's `specHash` by an EIP-712 signature from the
   source depositor — the Circle Gateway testnet transfer API returns 500 on non-empty
   `hookData`, so the burn intent is submitted with empty `hookData` and the metadata is
   bound out of band but still tamper-evident. The Router decodes the authenticated
   metadata and forwards the funds into the Core `Ledger`, crediting
   `balances[appId][account]`. A deposit that cannot be attributed to a known app is held
   in quarantine for the governor to resolve — the Router never credits the wrong app.

3. **Payout.** The application calls `PayoutEngine.payout` (or `distribute` for a batch)
   against its own isolated Ledger balance. The engine verifies the caller is the app's
   registered `payoutController`, enforces per-`referenceId` idempotency, and asks the
   Ledger to debit and release USDC to the recipient. Payouts revert while the app is
   paused.

### Contracts

Immutable Core (`contracts/core/`):

- **AppRegistry** — identity and access control. Each integrated app has an `appId`, an
  `owner` (rotates the controller and can pause the app), and a `payoutController` (the
  only key allowed to trigger that app's payouts). Holds no funds. Its owner is the
  Portage governor, expected to be a multisig.
- **Ledger** — the USDC vault and per-app accounting core. Tracks
  `balances[appId][account]`. App isolation is structural: no function can move value
  from one app's namespace into another's. `credit` is called only by the creditor
  (Router) and pulls real USDC in; `debit` is called only by the debitor (PayoutEngine)
  and is blocked while an app is paused.
- **PayoutEngine** — on-demand payout authorization. Verifies the caller is the app's
  `payoutController`, enforces per-`referenceId` idempotency, and orchestrates the Ledger
  debit. Holds no funds and has no admin.

Periphery (`contracts/periphery/`):

- **PortageRouter** — the landing zone for Gateway mints on Arc. Forwards attributable
  deposits into the Ledger and quarantines unattributable ones. The only funds it holds
  at rest are quarantined amounts awaiting governor resolution.
- **PortageMintForwarder** — the atomic mint-and-credit composition primitive described
  above.

### The custody invariant

Every credited unit in the Ledger is a real USDC token held by the Ledger, and the
Ledger's total custody equals the sum of every app's balance:

```
custodyTotal == Σ appTotal        (and appTotal == Σ per-account balances)
```

Because `credit` pulls tokens in before crediting and `debit` decrements before releasing,
the system is solvent by construction: an app can never be credited value that is not
backed by a held token, and no app's payout can draw down another app's funds. These
properties are enforced in the test suite as invariants (see below).

## Deployment — Arc mainnet (capped pilot)

A pilot of the hardened contracts (branch `mainnet-pilot`) runs on **Arc mainnet** (chain ID
`5042`), wired to Circle Gateway's mainnet minter. It is **experimental and unaudited**: the
governor is the deployer EOA, a guardian can pause outflows per app, and transfers are kept
to a few USDC. See [`docs/MAINNET_READINESS.md`](docs/MAINNET_READINESS.md) for what is still
required before real volume.

| Contract | Address |
|----------|---------|
| AppRegistry | [`0xC9f5e02BE3B4aB0c3Be643cbe09768C212E7F2ec`](https://explorer.arc.io/address/0xc9f5e02be3b4ab0c3be643cbe09768c212e7f2ec) |
| Ledger | [`0xFeA0DA56D050ccd60c6AF1Dd8ee0A2dB26057572`](https://explorer.arc.io/address/0xfea0da56d050ccd60c6af1dd8ee0a2db26057572) |
| PayoutEngine | [`0x2407D1Ed7AD33521055A113e0d20e8f815F664C0`](https://explorer.arc.io/address/0x2407d1ed7ad33521055a113e0d20e8f815f664c0) |
| PortageRouter | [`0xd398907F08017A09DA5e001e95F73CB6496F2b47`](https://explorer.arc.io/address/0xd398907f08017a09da5e001e95f73cb6496f2b47) |
| PortageMintForwarder | [`0x5209fA1407eB08f6bD6d774fC4D1DA90cf7F9FFE`](https://explorer.arc.io/address/0x5209fa1407eb08f6bd6d774fc4d1da90cf7f9ffe) |

Registered app: `portage-demo`. First live consolidation (Base → Arc, `executeMintWithMeta`):
[`0x7f8ef0a9…`](https://explorer.arc.io/tx/0x7f8ef0a9409fd7da0632dd9daf6b5977390ffff9575db3c5175729b511b7137b)
(block 26021384: Gateway mint of 1 USDC to the router, `Ledger.Credited` at log 14).

Reproduce: `node sdk/scripts/mainnet-pilot.mjs consolidate 1` (Foundry keystore, capped at 5 USDC).

## Deployment — Arc Testnet

The original v0.1 contracts run on **Arc Testnet** (chain ID `5042002`). Base Sepolia is
used solely as a source chain for USDC origin, not as a deployment target.

| Contract | Address |
|----------|---------|
| AppRegistry | `0xb803bF100F5CEb71dcC6Db20f8586A7A0901BB67` |
| Ledger | `0xEEc603760483B0689B76fb3780eE7edc2E1661b4` |
| PayoutEngine | `0xA9Ebe9fC146F6Bdb2FF5A688017eb496C56F66e0` |
| PortageRouter | `0x9eacb164e5B9D3D24b1A87437668B2245169eD4B` |
| PortageMintForwarder | `0x65473aF9a6006C20C100F6dBA174657b8D88aaed` |

Verifiable on the Arc Testnet explorer (Blockscout at `testnet.arcscan.app`):

- Ledger deployment:
  [`0x821a1b4a…`](https://testnet.arcscan.app/tx/0x821a1b4a4857872a8e23b00eabd63acec0c5c7a2fc6be2735851a45713ca969e)
- Live consolidation mint (`executeMintWithMeta`, Gateway → Arc):
  [`0x2a3f0411…`](https://testnet.arcscan.app/tx/0x2a3f04110f614c0b65938560e236583de48523ecacd05cbf595b14c244e7d056)

Network facts: RPC `https://rpc.testnet.arc.io/<KEY>`, Circle Gateway domain `26`,
gas paid in USDC, native USDC at `0x3600000000000000000000000000000000000000`.

## Build and test

Requires [Foundry](https://book.getfoundry.sh/). OpenZeppelin is vendored as a git
submodule under `lib/`, so initialize submodules before building:

```bash
git submodule update --init --recursive
forge build
forge test
```

The suite has **246 tests**, all passing (forge 1.5.1, re-run 2026-12-13; CI runs it on every
push and pull request): **95** for the Portage
core and periphery (including 14 mainnet-hardening tests), **85** for the conditional-escrow
layer and **66** for the Arena. The core includes **12 invariant checks** across the
Ledger, PayoutEngine, and periphery — covering conservation (custody plus quarantine
equals minted), solvency, app isolation (`custodyTotal == Σ appTotal`,
`appTotal == Σ per-account`), and ledger/payment reconciliation. Invariant runs are
configured at 256 runs × 128 depth in `foundry.toml`.

```bash
forge test --summary   # per-suite pass/fail breakdown
```

## Deploy

Import the deployer key into a keystore once, then run the deploy script. This needs a
real interactive terminal for the keystore password prompt, so run it in your own shell:

```bash
cast wallet import deployer --interactive   # paste the deployer private key, set a password

export ARC_RPC_URL="https://rpc.testnet.arc.io/<KEY>"
# optional: PORTAGE_GOVERNOR (a multisig; if it differs from the deployer the script
# deploys but skips wiring and prints the calls the governor must make), PORTAGE_GUARDIAN

forge script script/Deploy.s.sol:Deploy \
  --rpc-url "$ARC_RPC_URL" \
  --account deployer \
  --broadcast --skip-simulation --slow -vvvv
```

`--skip-simulation` is required. Arc's native USDC lives at
`0x3600000000000000000000000000000000000000`, and the Router constructor calls
`forceApprove` on it. A local, forkless simulation has no token at that address and
reverts with `SafeERC20FailedOperation`; on Arc the token exists, so the broadcast
succeeds. A local dry-run reverting at that approve is expected, not a bug.

The script deploys the five contracts in dependency order and, when the deployer is the
governor, wires them: the Router as the Ledger's sole creditor, the PayoutEngine as its
sole debitor, and the Forwarder as the Router's authorized crediter.

## SDK

`@erhnysr/portage-sdk` (in `sdk/`) is a TypeScript SDK built on [viem](https://viem.sh):

```bash
npm install @erhnysr/portage-sdk viem
```

It exposes two surfaces:

- **`PortageClient`** — a non-custodial client. Users sign burn intents with their own
  viem `walletClient`; the SDK never holds keys. Used to consolidate USDC from a source
  chain (e.g. Base Sepolia) into an app's balance on Arc.
- **`PortagePayouts`** — a server-side SDK for app backends. Authorizes payouts scoped to
  a single `appId`, signed by that app's `payoutController`.

Defaults target the Arc Testnet v0.1 deployment above. In v0.1 the `PayoutMeta` that
attributes a deposit to an app and account is delivered out of band and bound to the
transfer by an EIP-712 signature, as described under [How it works](#how-it-works).

## Maintenance

Portage is maintained by [@erhnysr](https://github.com/erhnysr).

- **CI.** Every push and pull request runs the full Foundry suite (unit, fuzz and invariant
  tests), the SDK typecheck and build, and a typecheck of `examples/` against the published
  SDK ([workflow](.github/workflows/ci.yml)).
- **Releases.** Each release is recorded in [CHANGELOG.md](CHANGELOG.md), tagged and published
  as a [GitHub release](https://github.com/erhnysr/portage/releases) by the
  [Release workflow](.github/workflows/release.yml) with notes taken from the changelog, and
  published to npm as [`@erhnysr/portage-sdk`](https://www.npmjs.com/package/@erhnysr/portage-sdk).
- **Security.** Report vulnerabilities privately as described in [SECURITY.md](SECURITY.md);
  the first answer comes within 72 hours.
- **Road to production.** Open findings and the audit scope are tracked in
  [docs/MAINNET_READINESS.md](docs/MAINNET_READINESS.md) and
  [docs/AUDIT_SCOPE.md](docs/AUDIT_SCOPE.md).
- **Bugs and questions.** Open an [issue](https://github.com/erhnysr/portage/issues).
- **Agents and reviewers.** [AGENTS.md](AGENTS.md) holds the build steps, network facts and the
  review rules for contract changes (solvency, app isolation, idempotency, quarantine).

## Repository layout

- `contracts/core/` — immutable Core: `AppRegistry`, `Ledger`, `PayoutEngine`.
- `contracts/periphery/` — `PortageRouter`, `PortageMintForwarder`.
- `contracts/lib/`, `contracts/interfaces/` — supporting libraries and interfaces.
- `contracts/conditions/`, `contracts/arena/` — conditional-settlement layer and the Arena
  (Coliseum) contracts.
- `script/` — deploy scripts.
- `test/` — unit, fuzz, and invariant tests.
- `sdk/` — TypeScript SDK. `examples/` — runnable SDK examples.
- `apps/arena/` — Arena (Coliseum) frontend, built on the SDK.
- `web/` — landing page (Next.js).
- `docs/ARCHITECTURE.md` — design document, kept in sync with the contracts.
- `AGENTS.md` — build, deploy and review instructions for contributors and coding agents.
