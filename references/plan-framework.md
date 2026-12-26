# Plan framework

Use this reference when converting analysis into a plan.

## Required plan inputs

Market inputs:

- verified instrument and product type;
- direction or scenario;
- entry zone and trigger;
- stop/invalidation price;
- one or more targets;
- estimated fee and slippage per side.

Sizing inputs:

- account equity in the quote currency;
- maximum account loss percent for this idea;
- maximum margin allocation percent;
- maximum leverage;
- optional maximum notional exposure percent.

Treat account risk and margin allocation as different caps. Leverage changes
margin required, but it must not increase the accepted stop loss.

## Level construction

For a long, the stop must be below the worst entry price. For a short, it must
be above the worst entry price. Place invalidation beyond a structural level
with enough volatility allowance to avoid treating ordinary noise as thesis
failure. State the structure and the ATR multiple used.

Targets should correspond to liquidity, prior swing levels, measured moves, or
another inspectable method. Reject a target when net reward after estimated
costs is non-positive.

## Position sizing

For a linear instrument, use the same units as `scripts/risk_plan.py`.
Enter percentage caps as percentage points (1 means 1%). Tier fractions are
multipliers (0.5 means half). Use the upper entry boundary for a long and
the lower boundary for a short as the calculator's sizing price.

```text
risk_budget = account_equity * max_account_risk_pct / 100 * risk_fraction
margin_budget = account_equity * max_margin_pct / 100 * margin_fraction
round_trip_cost = entry_worst * 2 * (fee_bps_per_side + slippage_bps_per_side) / 10000
loss_per_unit = abs(entry_worst - stop) + round_trip_cost
units_by_risk = risk_budget / loss_per_unit
units_by_margin = margin_budget * tier_leverage / entry_worst
units_by_notional = account_equity * max_notional_pct / 100 / entry_worst
```

Omit the notional candidate when the cap is absent. Take the smallest
quantity, round down to the lot size, then recompute estimated loss,
margin and notional. Report which cap bound the calculation. If the size
rounds to zero, no whole lot fits. Check the caps again at any different
entry price, particularly the upper end of a short entry range where the
same quantity has a higher notional.

### Check the units

Take 10,000 of equity, 1% risk, 20% margin, 2x leverage, full tier
fractions, a long entry at 100, stop at 95 and a lot size of 1. Set fees
and slippage to zero for this arithmetic check. Risk allows 20 units and
margin allows 40. A 12.5% notional cap allows 1,250 of exposure, or 12.5
units. Rounding down gives 12 units, 1,200 notional, 600 margin and 60
loss at the stop. Without the optional cap, risk binds at 20 units.

Do not estimate liquidation price without the exchange's margin mode, contract
specification, maintenance-margin tier, and existing position context.

## Tier semantics

- **Conservative**: half of the maximum risk budget and margin allocation; 1x
  leverage unless the product requires otherwise.
- **Balanced**: three quarters of the maximum risk budget and margin allocation;
  no more than 2x leverage.
- **Aggressive**: may use the full user-defined caps. "Aggressive" never means
  exceeding them.

The tiers are exposure choices for the same valid setup, not three unrelated
predictions. If the setup is invalid, all tiers become no-trade.

## Output checklist

For each tier include:

- entry basis and trigger;
- units and unit definition;
- notional exposure, margin required, and leverage;
- stop price, loss at stop, and percent of equity;
- targets and net R:R;
- cap that constrained size;
- thesis invalidation and time stop.

Also show a no-trade branch. Common no-trade reasons include low data coverage,
conflicting higher timeframes, insufficient R:R, stale price, abnormal spread,
or an event risk that invalidates technical levels.
