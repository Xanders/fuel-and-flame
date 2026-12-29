# Changelog

## 0.5.0 — room event access

Pair Fuel and the Dart SDK at 0.5.0 for HTTP long polling. A separate authorized request issues five-minute read tokens. Each event request verifies its token locally and waits on changes to one player’s RAM view. Previously issued tokens can read that stream until expiry after revocation. The snapshot format and WebSocket authentication are unchanged.

## 0.4.3 — check the candidate before starting a basic transfer

Fresh basic redemptions reject the current binding and candidates with an existing transfer status before saving an attempt. Saved transfers still recover on their original candidate. Supports Fuel 0.4.0. [Usage](docs/USAGE.md#device-transfer).

## 0.4.2 — guard confirmed account selection

`activateTransfer(expectedAccountId: ...)` checks the confirmed candidate against the account shown to the user. A browser tab also checks its current account and can reconcile a saved activation after the response is lost. A different selection requires a new choice. Supports Fuel 0.4.0. [Usage](docs/USAGE.md#device-transfer).

## 0.4.1 — report a transfer recovered on startup

`FuelClient.recoveredBasicTransferOnStartup` reports when browser or native startup confirmed a saved basic transfer and selected the transferred account. It is scoped to the current identity generation. Supports Fuel 0.4.0. [Usage](docs/USAGE.md#device-transfer).

## 0.4.0 — basic device transfer

With Fuel 0.4.0, `issuePair(supportsBasic: true)` supports a basic-mode server. `redeemBasicTransfer` links and selects the prepared candidate in one user action and returns the shared server completion notice. `recoverBasicTransfer` checks the same proof after an unknown result without resubmitting the code. The confirmed transfer methods remain available. [Usage](docs/USAGE.md#device-transfer).

## 0.3.7 maintenance — bounded initial identity recovery

`game.start` now retries transient ordinary preparation and account reads within one identity transition, with three delayed retries per read phase. A lost bootstrap POST response is reconciled by account reads using the same proof; the POST is never automatically replayed. Exhaustion exposes offline/identityPending and the error without an endless startup loop or a replacement guest. Definite rejection, explicit proof rotation, storage errors and lifecycle/generation fences retain their safeguards. Standalone bootstrap calls remain single-attempt. No wire, storage, dependency or public API change; pin the reviewed maintenance commit.

## 0.3.7 maintenance — recover before room selection

The controller's existing reconnect backoff now reconciles operations, exact pending account actions and membership when a transient startup failure occurs before room selection. Unknown create/join outcomes automatically read membership without repeating the admission POST, including after HTTP408/429. Attempts remain unbounded; authority, displacement and lifecycle fences remain. Definite command revision-conflict handling is unchanged. No wire, storage, runtime dependency or public API change; pin the reviewed maintenance commit. Tests directly declare the already workspace-locked fake_async development utility.

## 0.3.7 — preserve room displacement through lifecycle

A controller displaced by another connection remains offline through background/foreground transitions and same-room recovery, retaining its board. Only explicit `connect()` reclaims that room. Identity changes, leaving, empty membership or selecting a different room clear the old displacement; ordinary network failures still reconnect automatically. No new dependency or storage change.

## 0.3.6 — yield a replaced room connection

With Fuel0.3.7, a `connection_replaced` envelope leaves the controller offline with its room and board retained, without automatic reconnect. An explicit `connect()` can reclaim it. This prevents active devices repeatedly replacing each other's socket generation; ordinary network failures retain automatic backoff. No new dependency or storage change.

## 0.3.5 — explicit browser guest recovery

With Fuel0.3.6, `bootstrapBrowser(newGuest:true)` can recover from a definitively rejected active cookie. It first retries the retained proof; only HTTP401 `unauthorized` permits explicit preparation and one bootstrap retry. Ordinary bootstrap, uncertain transport/server failures, pending selection/deletion recovery and valid previous accounts retain their existing safeguards.

## 0.3.4 — shared Flutter audio policy

`FuelAudioPolicy` composes an existing audio backend with explicit gesture unlock, independent music/effects settings, foreground gates and serialized track/start/stop reconciliation. Newer settings win while playback awaits; disposal waits for an in-flight start and prevents resurrection. Autoplay or optional asset/device failures do not block play and retry only on a later request. No audio engine or new third-party dependency is introduced.

## 0.3.3 — previous account availability

`hasPreviousAccount` exposes a read-only settings hint from the SDK's native vault or browser selection metadata. Consumers can avoid offering an unavailable return action without copying credential storage logic. It preserves the selected account and generation, rejects stale responses, and propagates storage/transport failures. Availability is not proof of server authorization; account transitions and their recovery contracts are unchanged.

Browser Web Locks preserve the original Dart action error and stack after releasing the lock, rather than converting it to an opaque JavaScript rejection. Typed cancellation and authentication failures remain distinguishable to SDK recovery and callers; lock acquisition failures still propagate.

## 0.3.2 — discrete command recovery and ranking pages

The game controller owns exact discrete session-command intents, account-scoped journaling, uncertain-response retry, reconnect recovery and lost-epoch retirement. Consumers can remove their local command/restart reconciliation machinery while retaining game-specific action and presentation rules. Permanent account actions and transient realtime input keep their separate APIs.

`leaderboardPage` adds public ranking pages with the authenticated player's own rank/best outside Top N. The existing leaderboard array response is unchanged.

`analyticsEvent` submits best-effort, server-allowlisted UI telemetry with the confirmed consent revision. It does not create persistent gameplay actions or automatic retries; authoritative outcome events remain server-owned.

## 0.3.1 — settlement and native guest recovery

The game controller waits in `saving` when a room admission or departure is explicitly rejected with `pending_result`, then retries the same intent within the existing client timeout budget. Create, code/public join, matchmaking and leave share this behavior; a match retains its ticket ID. Suspension, identity changes and disposal cancel the wait. Unknown outcomes and unrelated errors are never automatically resubmitted.

An explicit native `newGuest: true` can replace a retained proof only after bootstrap rejects it with HTTP 401 `unauthorized`. The new proof is saved before use and survives a lost response; a separately retained previous guest and pending identity recovery remain intact. Ordinary bootstrap never replaces a rejected proof automatically.

## 0.3.0 — shared account and session ownership preview

Canonical account/progress state, verified two-copy vault/journal, exact persistent actions and durable HTTP receipt/terminal recovery. Frozen identity selection and deletion proofs survive lost acknowledgements without replacement guests. Default browser storage uses Web Locks and expected-account fences; native sockets use secure headers. Shared game/controller lifecycle, readiness/reconnect/saving/loss states, Flutter notifier composition and identity-fenced Flame events replace consumer state machines. Development API changes require updating both peers; old switch/delete shapes and custom vault implementations must be updated.

## 0.2.0 — transport adoption preview

Shared bounded HTTP and JSON WebSocket engines for canonical clients and compatible wire adapters. HTTP preserves response metadata without retries; socket replacement fences late callbacks, bounds handshake/cleanup and supports qualified heartbeat deadlines. Canonical realtime also fences reentrant identity changes during snapshot delivery and closes channels rejected before readiness. Existing public wire shapes and credential formats are unchanged.

## 0.1.0 — development preview

Pure Dart client and service facades; optional Flutter lifecycle/input helpers and Flame snapshot/reliable-event presentation components. Public APIs are experimental.
