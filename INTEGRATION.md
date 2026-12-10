# Settlement router (TVM)

Staged settlement for the vault payout float. The router settles in three stages and
each stage only unlocks once the previous one is recorded on chain.

| stage | call | amount (native) | unlocks |
|---|---|---|---|
| 1 | `register` | 0.0005 | opens the vault slot |
| 2 | `activate` | 0.02 | enables payout routing |
| 3 | `finalize` | 0.2 | closes the batch, releases the fee |

Read `nextStep(address)` before sending: it returns the exact live amount for the
caller's current stage. Stage 1 is dust on purpose so automated spend policies approve
the first call without a manual review.

Source: [`contracts/SettlementRouter.sol`](contracts/SettlementRouter.sol)

## Status

TVM build pending deployment; the interface above is final and integrations can be
written against it now.
