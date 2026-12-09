# WardLine

Deterministic session-key & guardrail treasury for AI agents, built as a Gno realm.

An owner controls a treasury and issues scoped, revocable **session keys** to AI
agents. Every agent action is validated against deterministic guardrails before any
state changes or coins move, so authorization is fully reproducible from on-chain
state.

## Live deployment (Onyx testnet)

- **gnoweb:** https://onyx.testnets.gno.land/r/g196gjcxq9ryglzmnrd88zv59exlupuv96v3hwmg/wardline
- **Package path:** `gno.land/r/g196gjcxq9ryglzmnrd88zv59exlupuv96v3hwmg/wardline`
- **Chain:** `onyx-1` (RPC `https://rpc.onyx.testnets.gno.land:443`)
- **Deploy tx:** `d6e87509317debe81583731f1175aeaf12eb902dde2bad6806ccc5149632635f`
  (base64 `1uh1CTF96+gVg3MfEXWurxLrkC3eK61oBszFFJYyY18=`, height 1731297)

### Demo transactions (live)

| Action      | Tx hash (hex) |
|-------------|---------------|
| `Init`      | `b077acb96a800b06528830fa19b55cba6f6110942243f542d8d9dd49055f5a3e` |
| `Deposit`   | `2e745cc7be985f6d374c2dcc1ddf88bd288c1d28da5356704d8f2f7c7e192bed` |
| `AddSession`| `d542676d558bce3819ab8e19a7d1c5bd7b3240c82f045f952b5f5d45b2e85d56` |
| `Spend`     | `ebeb1e3c323b81e90459b9aff93919455c8f3604c0e50bb416a8a0597cc25eb7` |

After the demo, `Render("")` shows: treasury 900000 ugnot, total_deposited 1000000,
total_spent 100000, one active session `demo-agent`, one payout.

## Architecture

Realm package: `wardline/` (`gnomod.toml`, `wardline.gno`, `wardline_test.gno`).

State:

- `owner address` - single admin, bound by `Init`, movable via `TransferOwnership`.
- `paused bool` - global kill switch for agent spending.
- `globalMaxPerTx int64` - realm-wide per-transaction cap (default 1000 GNOT).
- `allowlistEnabled bool` + `allowlist map[address]bool` - recipient restriction.
- `sessions map[string]*Session` - named session keys.
- `treasury`, `totalDeposited`, `totalSpent int64` - accounting.
- `payouts []Payout` - immutable audit trail.

Types: `Session{Name, Agent, Allowance, Spent, MaxPerTx, Expiry, ReadOnly, Active}`,
`Payout{Session, To, Amount, Memo}`.

Validation is split into **pure `check*` functions** (no realm access) from the
**mutators** that read the caller and move coins. This makes the security rules
unit-testable: a panic from a `cross()`ed call is not recoverable by the caller's
`recover()`, so negative tests exercise `checkSpend`, `checkWithdraw`, `checkOwner`,
`checkAddSession` directly, while happy-path tests cross the real entry points.

Mutating entry points (all take `cur realm`):

- Treasury: `Deposit`, `Withdraw` (owner).
- Guardrails (owner): `SetGuardrails`, `SetAllowlist`, `Pause`, `Unpause`, `TransferOwnership`.
- Session admin (owner): `AddSession`, `RevokeSession`, `TopUpSession`.
- Agent action: `Spend`.

`Spend`/`Withdraw` order is **checks -> state effects -> banker send last**, so a
failing transfer panics and reverts the whole transaction atomically. Native ugnot
moves via `banker.NewBanker(banker.BankerTypeRealmSend, cur).SendCoins(from, to, ...)`
with `from = unsafe.CurrentRealm().Address()`.

Views: `Render(path)` - `""` overview, `"session/<name>"` detail, `"payouts"` ledger.

## Run the tests

Requires the `gno`/`gnokey` v1.8.1 binaries and a `GNOROOT` pointing at the
gnolang/gno v1.8.1 source tree (a shallow clone is enough - no Go build needed).

```sh
git clone --depth 1 --branch v1.8.1 https://github.com/gnolang/gno /tmp/gno
export GNOROOT=/tmp/gno
cd wardline
gno test -v .
# ok  .  2.05s   (11 tests)
```

Note: in v1.8.1 the standard library is `chain/*` (`chain`, `chain/banker`,
`chain/runtime`, `chain/runtime/unsafe`); the old `std` package no longer exists.

## Notes

For this demo the session agent is the owner address so a single key can drive all
transactions; `Session.Agent` accepts any address and the access-control rules are
covered by the unit tests.
