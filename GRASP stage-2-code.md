# GRASP Brief: Stage 2, Claude Code

**Scenario:** Building an interactive vendor RFP fit-scoring tool using the rubric signed off in Stage 1.

## Goal
A working, single-file HTML tool where entering a vendor's RFP details produces a real-time weighted fit score and a tier recommendation, usable by anyone on the team without me explaining it.

## Resources
The exact rubric and vendor summary signed off in Stage 1, including the finalized gate and weight decisions: SOC 2 Type II as a hard disqualifying gate, SLA critical response time weighted 25 percent, gaming floor kiosk compatibility weighted 20 percent, cost per endpoint per year weighted 15 percent as a soft target with no hard cutoff, deployment timeline weighted 15 percent, support hours weighted 10 percent, uptime guarantee weighted 10 percent, FedRAMP weighted 5 percent as a bonus.

Input fields: vendor name, cost per endpoint per year, SLA critical response time in minutes, uptime guarantee percent, SOC 2 Type II certified (checkbox), FedRAMP authorized (checkbox), deployment timeline in weeks, support hours (24/7 all tiers versus business hours only), gaming floor kiosk compatibility (confirmed, not confirmed, no).

Output: a 0 to 100 weighted score with a visible per-category breakdown, a tier label of Strong Fit, Consider with Conditions, or Not Recommended, and a distinct Disqualified state when the SOC 2 gate fails, separate from a low score.

## Autonomy limits
Free to decide layout, styling, and how the score updates live as fields are filled in. Not free to change the weights, the SOC 2 gate, or the tier thresholds from what Stage 1 signed off on without asking first. This is a local, standalone tool, no data leaves the browser, nothing submits anywhere.

## Sign-off point
I personally run all three vendor profiles through the finished tool and confirm the scores, the gate behavior, and the tier labels match my own manual read of who is actually the best fit, before I would trust it for a real decision.

## Proof
Tested with all three vendor profiles, including confirming NorthGuard is correctly disqualified for missing SOC 2 Type II despite otherwise strong numbers, which is the gate working as specified, not a bug. Also tested edge cases: a blank required field, a boundary uptime value, and all checkboxes left unchecked, to confirm nothing breaks or silently miscalculates. Score math is transparent enough to hand-check against the rubric weights.
