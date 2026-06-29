# LiquiFact Escrow Event Schema Reference

Authoritative event reference for indexers, analytics jobs, read API
projections, and audit tooling that consume events emitted by
`escrow/src/lib.rs`.

Related docs:

- `docs/escrow-events.md` provides the shorter consumer-facing overview.
- `docs/escrow-indexer.md` describes subscription, cursoring, and
  reconciliation.
- `docs/openapi.yaml` does not expose raw Soroban events; decoded events should
  feed the API projections for escrow status, funding, settlement, claims,
  holds, attestations, allowlist state, and refunds.

## Soroban Layout

Each event is defined with `#[contractevent]`. Per the
[Soroban SDK `contractevent` model](https://docs.rs/soroban-sdk/latest/soroban_sdk/attr.contractevent.html),
the emitted topic list contains:

1. A fixed topic generated from the Rust event struct name in snake case.
2. Every field marked with `#[topic]`, in struct field order.

Fields not marked with `#[topic]` are encoded in the event data payload. The
default `#[contractevent]` data format is a map keyed by field name. Indexers
should treat field order in this document as the canonical struct order from
`escrow/src/lib.rs`.

The `name` field is a `#[topic] Symbol` in every LiquiFact event. It carries the
short routing symbol passed with `symbol_short!(...)`, such as `funded` or
`escrow_sd`.

## Event Catalog

The contract currently defines **32 event structs** with `#[contractevent]`.

### Event Symbol Map (Name → Symbol)

Indexers should filter on `topic[1]` (the `name` field) for routing; `topic[0]` is
the fixed Soroban-generated topic from the struct name.

| `name` symbol | Rust Event Struct | Emitting Entrypoint(s) | batch? | topic[0] (fixed) |
|---|---|---|---|---|
| `escrow_ii` | `EscrowInitialized` | `init` | — | `escrow_initialized` |
| `inv_cap` | `MaxUniqueInvestorsCapLowered` | `lower_max_unique_investors` | — | `max_unique_investors_cap_lowered` |
| `funded` | `EscrowFunded` | `fund`, `fund_with_commitment`, `fund_batch` | yes (N) | `escrow_funded` |
| `part_set` | `EscrowPartialSettle` | `partial_settle` | — | `escrow_partial_settle` |
| `escrow_sd` | `EscrowSettled` | `settle` | — | `escrow_settled` |
| `maturity` | `MaturityUpdatedEvent` | `update_maturity` | — | `maturity_updated_event` |
| `mtry_max` | `MaturityMaxHorizonUpdated` | `update_maturity_max_horizon` | — | `maturity_max_horizon_updated` |
| `admin` | `AdminTransferredEvent` | `accept_admin` | — | `admin_transferred_event` |
| `adm_prop` | `AdminProposedEvent` | `propose_admin`, `transfer_admin` | — | `admin_proposed_event` |
| `adm_can` | `AdminProposalCancelled` | `cancel_pending_admin` | — | `admin_proposal_cancelled` |
| `depr_xfer` | `DeprecatedTransferAdminUsed` | `transfer_admin` | — | `deprecated_transfer_admin_used` |
| `ben_rot` | `BeneficiaryRotated` | `rotate_beneficiary` | — | `beneficiary_rotated` |
| `fund_tgt` | `FundingTargetUpdated` | `update_funding_target` | — | `funding_target_updated` |
| `legalhld` | `LegalHoldChanged` | `set_legal_hold`, `clear_legal_hold`, `clear_legal_hold_after_delay` | — | `legal_hold_changed` |
| `lh_req` | `LegalHoldClearRequested` | `request_clear_legal_hold` | — | `legal_hold_clear_requested` |
| `coll_rec` | `CollateralRecordedEvt` | `record_sme_collateral_commitment` | — | `collateral_recorded_evt` |
| *(none)* | `CollateralClearedEvt` | `clear_sme_collateral_commitment` | — | `collateral_cleared_evt` |
| `sme_wd` | `SmeWithdrew` | `withdraw` | — | `sme_withdrew` |
| `inv_claim` | `InvestorPayoutClaimed` | `claim_investor_payout` | — | `investor_payout_claimed` |
| `fund_can` | `FundingCancelled` | `cancel_funding` | — | `funding_cancelled` |
| `refunded` | `InvestorRefundedEvt` | `refund` | — | `investor_refunded_evt` |
| `reg_rebind` | `RegistryRefRebound` | `rebind_registry_ref` | — | `registry_ref_rebound` |
| `dust_sw` | `TreasuryDustSwept` | `sweep_terminal_dust` | — | `treasury_dust_swept` |
| `att_bind` | `PrimaryAttestationBound` | `bind_primary_attestation_hash` | — | `primary_attestation_bound` |
| `att_app` | `AttestationDigestAppended` | `append_attestation_digest` | — | `attestation_digest_appended` |
| `att_rev` | `AttestationDigestRevoked` | `revoke_attestation_digest`, `revoke_attestation_digests` | yes (N) | `attestation_digest_revoked` |
| `att_unrev` | `AttestationDigestUnrevoked` | `unrevoke_attestation_digest` | — | `attestation_digest_unrevoked` |
| `al_ena` | `AllowlistEnabledChanged` | `set_allowlist_active` | — | `allowlist_enabled_changed` |
| `al_set` | `InvestorAllowlistChanged` | `set_investor_allowlisted`, `set_investors_allowlisted` | yes (N) | `investor_allowlist_changed` |
| `lh_cancel` | `LegalHoldClearCancelled` | `cancel_clear_legal_hold` | — | `legal_hold_clear_cancelled` |
| `upgrade`  | `ContractUpgraded` | `upgrade` | — | `contract_upgraded` |

> **Note on `collateral_cleared_evt`**: `CollateralClearedEvt` does **not** have a
> `name` topic field — its only topic is `invoice_id`.  Indexers must filter by
> `topic[0] == "collateral_cleared_evt"` to detect collateral clearance.

### Intentionally Reused Symbols

The following symbols appear on multiple entrypoints sharing the **same event struct**
(intentional — not collisions):

| Symbol | Event Struct | Entrypoints | Rationale |
|---|---|---|---|
| `funded` | `EscrowFunded` | `fund`, `fund_with_commitment`, `fund_batch` | All three are fund operations producing the same event shape. `fund_batch` emits N events in sequence. |
| `al_set` | `InvestorAllowlistChanged` | `set_investor_allowlisted`, `set_investors_allowlisted` | The batch entrypoint (`set_investors_allowlisted`) iterates per-investor, emitting one event per address. Both write the same storage key; the symbol is reused intentionally so indexers can treat single and batch uniformly. |
| `adm_prop` | `AdminProposedEvent` | `propose_admin`, `transfer_admin` | The deprecated `transfer_admin` shim delegates to `propose_admin`; both emit the same proposal event. |
| `depr_xfer` | `DeprecatedTransferAdminUsed` | `transfer_admin` | Separate observability event emitted by `transfer_admin` in addition to `adm_prop`, so indexers can flag deprecated usage. |
| `att_rev` | `AttestationDigestRevoked` | `revoke_attestation_digest`, `revoke_attestation_digests` | Single and batch revocation both emit `AttestationDigestRevoked` with the same shape. Batch emits N events. |
| `legalhld` | `LegalHoldChanged` | `set_legal_hold`, `clear_legal_hold`, `clear_legal_hold_after_delay` | All three toggle the same legal-hold flag. |

### Reviewer Guidance for Event Changes

When adding or modifying events, follow these rules:

1. **Every new event must have a unique `name` symbol.** Check
   `escrow/src/tests/coverage.rs` for the existing symbol map test.

2. **Do not reuse a symbol across different event structs.** If two entrypoints
   should emit the same event shape, they must emit the **same Rust struct**.
   If the semantics differ, create a separate struct with a different symbol.

3. **Batch operations must reuse the per-item symbol** (see `al_set`, `funded`,
   `att_rev`).  Do not invent a separate "batch done" symbol — if a batch
   completion marker is needed, document it as a separate additive event
   (e.g. `InvestorAllowlistBatchApplied` / `al_batch`).

4. **Topic 0 is generated from the Rust struct name** in snake_case.  Do not
   rename event structs without updating indexer filters that rely on
   `topic[0]`.

5. **Run `test_all_event_symbols_are_unique_across_struct_types`** after any
   event addition or rename to confirm no accidental collisions.

6. **Keep `docs/EVENT_SCHEMA.md` in sync** with the struct definitions in
   `lib.rs` — the symbol map table above is the canonical cross-reference.

## Complete Topic And Data Layout

### `EscrowInitialized`

Emitted after successful `init`.

Topics:

| Index | Field | Type | Value |
|---:|---|---|---|
| 0 | fixed event topic | `Symbol` | `escrow_initialized` |
| 1 | `name` | `Symbol` | `escrow_ii` |

Data:

| Field | Type |
|---|---|
| `escrow` | `InvoiceEscrow` |
| `funding_token` | `Address` |
| `treasury` | `Address` |
| `registry` | `Option<Address>` |
| `has_maturity_lock` | `bool` |

### `MaxUniqueInvestorsCapLowered`

Emitted after successful `lower_max_unique_investors`.

Topics:

| Index | Field | Type | Value |
|---:|---|---|---|
| 0 | fixed event topic | `Symbol` | `max_unique_investors_cap_lowered` |
| 1 | `name` | `Symbol` | `inv_cap` |
| 2 | `invoice_id` | `Symbol` | Escrow invoice id |

Data:

| Field | Type |
|---|---|
| `old_cap` | `u32` |
| `new_cap` | `u32` |

### `EscrowFunded`

Emitted after successful `fund` or `fund_with_commitment`.

Topics:

| Index | Field | Type | Value |
|---:|---|---|---|
| 0 | fixed event topic | `Symbol` | `escrow_funded` |
| 1 | `name` | `Symbol` | `funded` |
| 2 | `invoice_id` | `Symbol` | Escrow invoice id |
| 3 | `investor` | `Address` | Funding investor |

Data:

| Field | Type |
|---|---|
| `amount` | `i128` |
| `funded_amount` | `i128` |
| `status` | `u32` |
| `investor_effective_yield_bps` | `i64` |

### `EscrowSettled`

Emitted after successful `settle`.

Topics:

| Index | Field | Type | Value |
|---:|---|---|---|
| 0 | fixed event topic | `Symbol` | `escrow_settled` |
| 1 | `name` | `Symbol` | `escrow_sd` |
| 2 | `invoice_id` | `Symbol` | Escrow invoice id |

Data:

| Field | Type |
|---|---|---|
| `funded_amount` | `i128` |
| `yield_bps` | `i64` |
| `maturity` | `u64` |
| `settled_at_ledger_timestamp` | `u64` |

### `MaturityUpdatedEvent`

Emitted after successful `update_maturity`.

Topics:

| Index | Field | Type | Value |
|---:|---|---|---|
| 0 | fixed event topic | `Symbol` | `maturity_updated_event` |
| 1 | `name` | `Symbol` | `maturity` |
| 2 | `invoice_id` | `Symbol` | Escrow invoice id |

Data:

| Field | Type |
|---|---|
| `old_maturity` | `u64` |
| `new_maturity` | `u64` |

### `AdminTransferredEvent`

Emitted after successful `accept_admin`.

Topics:

| Index | Field | Type | Value |
|---:|---|---|---|
| 0 | fixed event topic | `Symbol` | `admin_transferred_event` |
| 1 | `name` | `Symbol` | `admin` |
| 2 | `invoice_id` | `Symbol` | Escrow invoice id |

Data:

| Field | Type |
|---|---|
| `new_admin` | `Address` |

### `AdminProposedEvent`

Emitted after successful `propose_admin`. The deprecated `transfer_admin`
shim delegates to `propose_admin`, so it also emits this event. When
issued from the deprecated shim, this event is paired with a follow-up
[`DeprecatedTransferAdminUsed`](#deprecatedtransferadminused) event in
the same transaction so indexers can distinguish legacy one-step callers
from those using the canonical two-step flow.

Topics:

| Index | Field | Type | Value |
|---:|---|---|---|
| 0 | fixed event topic | `Symbol` | `admin_proposed_event` |
| 1 | `name` | `Symbol` | `adm_prop` |
| 2 | `invoice_id` | `Symbol` | Escrow invoice id |

Data:

| Field | Type |
|---|---|
| `current_admin` | `Address` |
| `pending_admin` | `Address` |

### `DeprecatedTransferAdminUsed` *(planned — `#[contractevent]` not yet defined)*

This event is specified in this schema but the corresponding
`#[contractevent]` struct and emission code have **not yet been
implemented** in `escrow/src/lib.rs`.  Planned for a future release.

Once implemented, it will be emitted after successful `transfer_admin`
(the deprecated one-step admin transfer shim) in addition to the
`AdminProposedEvent` emitted by the shim's delegation to `propose_admin`.

Planned topics:

| Index | Field | Type | Value |
|---:|---|---|---|
| 0 | fixed event topic | `Symbol` | `deprecated_transfer_admin_used` |
| 1 | `name` | `Symbol` | `depr_xfer` |
| 2 | `invoice_id` | `Symbol` | Escrow invoice id |

Planned data:

| Field | Type | Notes |
|---|---|---|
| `proposed_address` | `Address` | The address proposed via the deprecated shim. |

### `BeneficiaryRotated`

Emitted after successful `rotate_beneficiary`.

Topics:

| Index | Field | Type | Value |
|---:|---|---|---|
| 0 | fixed event topic | `Symbol` | `beneficiary_rotated` |
| 1 | `name` | `Symbol` | `ben_rot` |
| 2 | `invoice_id` | `Symbol` | Escrow invoice id |

Data:

| Field | Type |
|---|---|
| `prior_sme` | `Address` |
| `new_sme` | `Address` |

### `FundingTargetUpdated`

Emitted after successful `update_funding_target`.

Topics:

| Index | Field | Type | Value |
|---:|---|---|---|
| 0 | fixed event topic | `Symbol` | `funding_target_updated` |
| 1 | `name` | `Symbol` | `fund_tgt` |
| 2 | `invoice_id` | `Symbol` | Escrow invoice id |

Data:

| Field | Type |
|---|---|
| `old_target` | `i128` |
| `new_target` | `i128` |

### `LegalHoldChanged`

Emitted after successful `set_legal_hold`; `clear_legal_hold` calls
`set_legal_hold(false)`.

Topics:

| Index | Field | Type | Value |
|---:|---|---|---|
| 0 | fixed event topic | `Symbol` | `legal_hold_changed` |
| 1 | `name` | `Symbol` | `legalhld` |
| 2 | `invoice_id` | `Symbol` | Escrow invoice id |

Data:

| Field | Type | Values |
|---|---|---|
| `active` | `u32` | `1` = enabled, `0` = cleared |

### `CollateralRecordedEvt`

Emitted after successful `record_sme_collateral_commitment`.

Topics:

| Index | Field | Type | Value |
|---:|---|---|---|
| 0 | fixed event topic | `Symbol` | `collateral_recorded_evt` |
| 1 | `name` | `Symbol` | `coll_rec` |

Data:

| Field | Type |
|---|---|
| `invoice_id` | `Symbol` |
| `amount` | `i128` |
| `prior_amount` | `i128` |

Note: this event records SME-reported collateral metadata only. It is not proof
of custody, token movement, lien, or enforceable on-chain collateral.

### `SmeWithdrew`

Emitted after successful `withdraw`.

Topics:

| Index | Field | Type | Value |
|---:|---|---|---|
| 0 | fixed event topic | `Symbol` | `sme_withdrew` |
| 1 | `name` | `Symbol` | `sme_wd` |
| 2 | `invoice_id` | `Symbol` | Escrow invoice id |

Data:

| Field | Type |
|---|---|
| `amount` | `i128` |

### `InvestorPayoutClaimed`

Emitted after the first successful `claim_investor_payout` for an investor.
Repeated claims by the same investor are idempotent no-ops and do not re-emit.

Topics:

| Index | Field | Type | Value |
|---:|---|---|---|
| 0 | fixed event topic | `Symbol` | `investor_payout_claimed` |
| 1 | `name` | `Symbol` | `inv_claim` |
| 2 | `investor` | `Address` | Claiming investor |
| 3 | `invoice_id` | `Symbol` | Escrow invoice id |

Data: empty map; this struct has no non-topic fields.

### `FundingCancelled`

Emitted after successful `cancel_funding`.

Topics:

| Index | Field | Type | Value |
|---:|---|---|---|
| 0 | fixed event topic | `Symbol` | `funding_cancelled` |
| 1 | `name` | `Symbol` | `fund_can` |
| 2 | `invoice_id` | `Symbol` | Escrow invoice id |

Data:

| Field | Type |
|---|---|
| `funded_amount` | `i128` |

### `InvestorRefundedEvt`

Emitted after successful `refund`.

Topics:

| Index | Field | Type | Value |
|---:|---|---|---|
| 0 | fixed event topic | `Symbol` | `investor_refunded_evt` |
| 1 | `name` | `Symbol` | `refunded` |
| 2 | `investor` | `Address` | Refunded investor |
| 3 | `invoice_id` | `Symbol` | Escrow invoice id |

Data:

| Field | Type |
|---|---|
| `amount` | `i128` |

### `TreasuryDustSwept`

Emitted after successful `sweep_terminal_dust`.

Topics:

| Index | Field | Type | Value |
|---:|---|---|---|
| 0 | fixed event topic | `Symbol` | `treasury_dust_swept` |
| 1 | `name` | `Symbol` | `dust_sw` |

Data:

| Field | Type |
|---|---|
| `invoice_id` | `Symbol` |
| `token` | `Address` |
| `amount` | `i128` |

### `PrimaryAttestationBound`

Emitted after successful `bind_primary_attestation_hash`.

Topics:

| Index | Field | Type | Value |
|---:|---|---|---|
| 0 | fixed event topic | `Symbol` | `primary_attestation_bound` |
| 1 | `name` | `Symbol` | `att_bind` |

Data:

| Field | Type |
|---|---|
| `invoice_id` | `Symbol` |
| `digest` | `BytesN<32>` |

### `AttestationDigestAppended`

Emitted after successful `append_attestation_digest`.

Topics:

| Index | Field | Type | Value |
|---:|---|---|---|
| 0 | fixed event topic | `Symbol` | `attestation_digest_appended` |
| 1 | `name` | `Symbol` | `att_app` |

Data:

| Field | Type |
|---|---|
| `invoice_id` | `Symbol` |
| `index` | `u32` |
| `digest` | `BytesN<32>` |

### `AllowlistEnabledChanged`

Emitted after successful `set_allowlist_active`.

Topics:

| Index | Field | Type | Value |
|---:|---|---|---|
| 0 | fixed event topic | `Symbol` | `allowlist_enabled_changed` |
| 1 | `name` | `Symbol` | `al_ena` |

Data:

| Field | Type | Values |
|---|---|---|
| `invoice_id` | `Symbol` | Escrow invoice id |
| `active` | `u32` | `1` = enabled, `0` = disabled |

### `InvestorAllowlistChanged`

Emitted after successful `set_investor_allowlisted`. The batch entrypoint
`set_investors_allowlisted` emits one event per investor in input order.

Topics:

| Index | Field | Type | Value |
|---:|---|---|---|
| 0 | fixed event topic | `Symbol` | `investor_allowlist_changed` |
| 1 | `name` | `Symbol` | `al_set` |

Data:

| Field | Type | Values |
|---|---|---|
| `invoice_id` | `Symbol` | Escrow invoice id |
| `investor` | `Address` | Updated investor |
| `allowed` | `u32` | `1` = allowed, `0` = blocked |

### `InvestorAllowlistBatchApplied` *(planned — `#[contractevent]` not yet defined)*

This event is specified in this schema but the corresponding
`#[contractevent]` struct and emission code have **not yet been
implemented** in `escrow/src/lib.rs`.  Planned for a future release.

Once implemented, it will be emitted once per `set_investors_allowlisted`
call, after all per-investor `InvestorAllowlistChanged` (`al_set`) events.
Allows indexers to identify completed batch operations without counting
individual `al_set` events.

Planned topics:

| Index | Field | Type | Value |
|---:|---|---|---|
| 0 | fixed event topic | `Symbol` | `investor_allowlist_batch_applied` |
| 1 | `name` | `Symbol` | `al_batch` |

Planned data:

| Field | Type | Values |
|---|---|---|
| `invoice_id` | `Symbol` | Escrow invoice id |
| `batch_size` | `u32` | Number of investors processed |
| `allowed` | `u32` | `1` = allowed, `0` = blocked |

## Nested Types

### `InvoiceEscrow`

Used in `EscrowInitialized.escrow`.

| Field | Type |
|---|---|
| `invoice_id` | `Symbol` |
| `admin` | `Address` |
| `sme_address` | `Address` |
| `amount` | `i128` |
| `funding_target` | `i128` |
| `funded_amount` | `i128` |
| `yield_bps` | `i64` |
| `maturity` | `u64` |
| `status` | `u32` |

Status values:

| Value | Meaning |
|---:|---|
| 0 | Open |
| 1 | Funded |
| 2 | Settled |
| 3 | Withdrawn |
| 4 | Cancelled |

## Indexer Notes

- Prefer filtering by `contractId` plus `topic[1] == name` when routing by the
  LiquiFact short event symbol. `topic[0]` is the generated Rust event-struct
  symbol.
- Use `(ledger, txHash, eventIndex)` as the idempotency cursor, as described in
  `docs/escrow-indexer.md`.
- Some useful correlation fields are data fields rather than topics:
  `CollateralRecordedEvt.invoice_id`, `TreasuryDustSwept.invoice_id`,
  `PrimaryAttestationBound.invoice_id`, `AttestationDigestAppended.invoice_id`,
  `AllowlistEnabledChanged.invoice_id`, and
  `InvestorAllowlistChanged.invoice_id`.
- Do not treat collateral or attestation events as proof of off-chain custody,
  KYC status, or legal enforceability. They are metadata/audit records emitted
  after the corresponding authenticated write succeeds.
- For admin handover routing, treat `AdminProposedEvent` as the **canonical
  two-step** signal (`propose_admin`).  The deprecated `transfer_admin` shim
  also emits `DeprecatedTransferAdminUsed` / `depr_xfer` to distinguish
  shim-originated proposals.

## Security And State Invariants

- Events are emitted only after the entrypoint guard checks and storage writes
  in the successful path.
- Unauthorized calls, invalid zero/negative amounts, overflow paths,
  double-spend paths, legal-hold blocks, and invalid state-machine transitions
  fail before event emission.
- Investor claim and refund events are deduplicated by persistent markers or
  contribution zeroing before emission.
- Event emission is O(1) for all entrypoints except
  `set_investors_allowlisted`, which emits O(n) `InvestorAllowlistChanged`
  events for `n <= MAX_INVESTOR_ALLOWLIST_BATCH`.

## Changelog

| Date | Version | Change |
|---|---|---|
| 2026-03-23 | v0.1 | Initial event schema reference |
| 2026-05-27 | v0.2 | Added initialization references and investor-cap event notes |
| 2026-05-31 | v0.3 | Issue #272: replaced drifted reference with complete `#[contractevent]` topic and data layout from `escrow/src/lib.rs` |
| 2026-06-24 | v0.4 | Added `settled_at_ledger_timestamp` field to `EscrowSettled` event; added `is_settleable` view |
| 2026-06-26 | v0.5 | Issue #379: Added `InvestorAllowlistBatchApplied` (`al_batch`) event specification (not yet implemented) |
| 2026-06-26 | v0.6 | Issue #event-test: Added event symbol map, reviewer guidance, documented `al_set` intentional reuse; marked `DeprecatedTransferAdminUsed` and `InvestorAllowlistBatchApplied` as planned; added missing events (`EscrowPartialSettle`, `CollateralClearedEvt`, `LegalHoldClearRequested`, `LegalHoldClearCancelled`, `RegistryRefRebound`); removed `settle_pool` from `EscrowSettled` (field does not exist in struct) |
| 2026-06-29 | v0.7 | Production bug fixes: renamed 3rd `AdminProposalCancelled` → `DeprecatedTransferAdminUsed`; fixed `EscrowInitialized.name` symbol `escrow` → `escrow_ii`; added missing `#[contractevent]` structs (`AttestationDigestUnrevoked`, `ContractUpgraded`, `MaturityMaxHorizonUpdated`); `DeprecatedTransferAdminUsed` is now emitted (no longer planned); marked `LegalHoldClearDelayUpdated` as dead code; updated event count to 32 |
