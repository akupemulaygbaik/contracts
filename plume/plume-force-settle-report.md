# Target

https://github.com/immunefi-team/attackathon-plume-network/tree/main/plume

https://github.com/immunefi-team/attackathon-plume-network

In-scope staking contracts under `plume/src/` (`PlumeStaking.sol`, `PlumeStakingRewardTreasury.sol`, `facets/*`, `lib/PlumeRewardLogic.sol`). Upstream: https://github.com/plumenetwork/contracts/tree/main/plume

# Summary

The missing access control on `ValidatorFacet.forceSettleValidatorCommission` (plume/src/facets/ValidatorFacet.sol:746) will cause a permanent loss of all unclaimed staking rewards for the stakers of a slashed validator, as any unpermissioned attacker will backrun a routine governance slash with a single gas-only call that advances the validator's reward-settlement timestamp past the slash without accruing the pending reward segment, permanently zeroing every dependent `claim()` and the `earned()` view.

# Root Cause

In plume/src/facets/ValidatorFacet.sol:746, the choice to expose `forceSettleValidatorCommission` as an external, unauthenticated entry point is a mistake, because it routes into `PlumeRewardLogic.updateRewardPerTokenForValidator`, whose slashed-validator branch (plume/src/lib/PlumeRewardLogic.sol:145-155) advances `validatorLastUpdateTimes[validatorId][token]` to `block.timestamp` but intentionally skips accruing the pending `[lastUpdate, slashedAt)` reward segment.

The claim path is designed to compensate for this lazily. For slashed validators, `calculateRewardsWithCheckpoints` deliberately does not call `updateRewardPerTokenForValidator` — the author documents why (plume/src/lib/PlumeRewardLogic.sol:391):

```solidity
// We DO NOT call updateRewardPerTokenForValidator here because
// its logic is incorrect for slashed validators.
```

Instead, it rebuilds the missing segment as a tail — `currentCumulative += (effectiveEndTime - validatorLastUpdateTime) * rate` with `effectiveEndTime = slashedAtTimestamp` (plume/src/lib/PlumeRewardLogic.sol:398-418) — and the gate in `_calculateRewardsCore` (plume/src/lib/PlumeRewardLogic.sol:270-274) returns zero whenever `effectiveEndTime <= lastUserRewardUpdateTime` or the cumulative has not advanced beyond the staker's paid pointer.

`forceSettleValidatorCommission` therefore lets any caller collapse that tail: after the call, `validatorLastUpdateTimes = block.timestamp > slashedAtTimestamp`, so the tail segment is empty, the gate triggers, and every caught-up staker's reward calculation returns `(0, 0, 0)` — permanently, because the sole writer of `validatorRewardPerTokenCumulative` in the entire codebase is the accrual line at plume/src/lib/PlumeRewardLogic.sol:177, which is unreachable for a slashed validator.

The asymmetry proves this is a bug, not a design choice: the deactivation path settles before flipping state — `setValidatorStatus(false)` calls `_settleCommissionForValidatorUpToNow` while the validator is still active and records a zero-rate checkpoint (plume/src/facets/ValidatorFacet.sol:272-284) — while `_performSlash` (plume/src/facets/ValidatorFacet.sol:785) skips the settlement entirely. The protocol's intent that slashed validators' stakers keep their accrued rewards is explicit in the claim guard (plume/src/facets/RewardsFacet.sol:449-450): "Allow claims from slashed validators - users should be able to claim preserved rewards."

# Internal Pre-conditions

- A validator V needs to be slashed through the governance path (`voteToSlashValidator`) — a routine protocol event (e.g. a misbehaving validator) that stakers can neither influence nor foresee.
- At least one staker of V needs to hold unclaimed rewards with a "caught-up" paid pointer (`userRewardPerTokenPaid == validatorRewardPerTokenCumulative`). This is the default state: it holds for every staker when no settlement has occurred since the reward rate was last set (quiet-validator case — then ALL stakers are caught up simultaneously), and by construction for every staker who staked at or after the last settlement, because `_initializeRewardStateForNewStake` (plume/src/facets/StakingFacet.sol:930) initializes a new staker's paid pointer to the cumulative at entry.
- The attacker's call needs to land before the affected stakers claim; same-block backrun of the slash transaction guarantees this, and victims have no signal to race — their `earned()` view still displays the full entitlement until the attack lands.

# External Pre-conditions

None. The attack relies entirely on internal state transitions of the staking diamond and a slash event, which is a normal protocol outcome.

# Attack Path

1. Stakers stake with validator V (PoC: 3 stakers, 600 ETH total) and rewards accrue per second at the configured rate.
2. V is slashed through the real governance path (unanimous vote of the other validator admins). The stakers' pre-slash accrual is supposed to remain claimable.
3. Attacker — any address, no role, no stake, no token — observes the final slash vote and backruns it in the same block, calling `forceSettleValidatorCommission(V)`.
4. The call takes the slashed branch of `updateRewardPerTokenForValidator`: `validatorLastUpdateTimes[V][token] = block.timestamp` with no accrual persisted. The settlement pointer now sits past the slash timestamp, and the stored cumulative is never written.
5. Every affected staker's `claim()` returns exactly 0, immediately and permanently, and `earned()` also reads 0 — frontends display no loss, so victims may never learn anything happened. (PoC verifies claims stay zero 365 days later under repeated claims, and that no admin lever — re-settlement, historical-checkpoint back-fill, rate reset, `adminClearValidatorRecord` — restores the entitlement; the last one makes things worse by also wiping the stake record.)

Total attacker cost: one permissionless transaction of ~70k gas (70,236 measured in the PoC, including intrinsic cost), no race to win, no capital at risk.

# Impact

End-to-end impact, measured in the PoC (8/8 tests pass, BEFORE vs AFTER on identical scenarios):

- Quiet-validator default (no settlement since the rate was set): every staker of the slashed validator loses 100% of their accrued rewards simultaneously. PoC: 600 ETH staked, 30 days of accrual — 1,399.68 RWD of staker entitlements permanently destroyed; all three victims claim exactly 0 (re-verified 365 days later); the treasury retains the full amount with no claim path for anyone.
- Busy validator: every staker who entered in or after the last settlement block loses 100% of their accrual since entry. PoC: two stakers entering in the same settlement block lose 155.52 and 38.88 RWD respectively — their entire since-entry rewards, permanently.
- Silent: after the attack `earned()` returns 0, so staking UIs show no loss and nothing distinguishes the corrupted state from "no rewards accrued".
- Not recoverable without a contract upgrade: the only writer of `validatorRewardPerTokenCumulative` is `updateRewardPerTokenForValidator` (plume/src/lib/PlumeRewardLogic.sol:177), whose slashed branch returns before that line — no admin or user action can persist the missing accrual, and the treasury exposes no path to return the stuck funds to the affected stakers (the diamond's `adminWithdraw` can only draw the diamond's own balance, not the treasury's).
- Scope precision (proving the root cause): stakers with stale pointers (paid below the last stored cumulative) are rebuilt in full from the rate checkpoints and lose nothing; stakers of healthy validators are unaffected (the same call on them is a legitimate settlement); stakers of a merely deactivated validator are unaffected (deactivation settles first). The damage is specific to the settlement-skipping asymmetry of the slash path.
- The attacker does not profit — the destroyed value stays locked in the treasury. This is a permissionless, permanent zeroing of stakers' already-accrued rewards for ~70k gas: griefing-grade cost, victim losses equal to 100% of their pending rewards, warranting High severity.

## PoC

## Mitigation

1. Settle before flipping the slash flag: at the top of `_performSlash` (plume/src/facets/ValidatorFacet.sol:785), before `slashed = true`, call `_settleCommissionForValidatorUpToNow($, validatorId)` for every reward token — mirroring the deactivation path (plume/src/facets/ValidatorFacet.sol:272-284). This closes the asymmetry at its root: the pending pre-slash segment is accrued while the validator is still on the active code path.
2. Defense-in-depth: in the slashed branch of `updateRewardPerTokenForValidator` (plume/src/lib/PlumeRewardLogic.sol:145-155), clamp the pointer update to `min(block.timestamp, slashedAtTimestamp)` so the settlement pointer can never advance past the last valid accrual point.
3. Optionally, restrict `forceSettleValidatorCommission` (e.g. to VALIDATOR_ROLE or a keeper role) — although with (1) and (2) in place, the permissionless call becomes harmless.
