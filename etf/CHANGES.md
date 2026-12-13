# Current ETF changes

This tree is a snapshot of the live ETF Omni-Bot scripts with the following
local changes relative to the legacy package:

- `global_scripts/mapgoals/mapgoal_flag.gm`
  - Enables `InternalGoalState.FlagState` so ETF goalitems expose at-base /
    dropped / carried state and the carrier entity.
- `scripts/goals/goal_flag.gm`
  - Uses `GoalState`/`GetOwner` instead of the ET grab/carry helpers.
  - Maps `FLAG_*` to `CAPPOINT_*`.
  - Role-gates flag attack for defenders.
  - Repaths when a dropped flag moves and recovers from stuck paths.
- `scripts/goals/goal_flagdefense.gm`
  - Role-gated defense goal.
  - Paths to the own flag and holds nearby (no `MoveTowards` into walls).
  - Chases enemy carriers with LOS/path checks, stuck recovery, and timeout.
- `scripts/goals/goal_grenade.gm`
  - Generic offhand grenade goal; the game interface owns prime/cook/throw
    timing.
  - Keeps normal combat aim while cooking and releases the high-priority aim
    request after the throw.
- `scripts/goals/goal_combatmovement.gm`
  - Generic approach/hold/backoff movement around the current weapon range.
  - Never overrides an active objective path (`Bot.IsFollowingPath` binding).
  - Honors `DisableCombatMovement` and skips movement while camp/snipe holds or
    the Engineer buildout goal is active.
  - Keeps the legacy dodge/strafe behavior.
- `scripts/goals/goal_rolemanager.gm`
  - Class-based role preferences: sniper/heavy/engineer defend;
    recon/paramedic/agent attack; soldier/grenadier/pyro flexible.
- `scripts/etf_classmanager.gm`
  - Penalizes class changes that do not fit the bot's assigned role.
- `scripts/weapons/weapon_axe.gm`, `weapon_knife.gm`, `weapon_spanner.gm`
  - Melee desirability corrected to real reach (0-40 instead of 0-64) and
    lowered below guns so melee is a fallback.
- `scripts/goals/goal_engineer.gm`
  - Engineer buildout v1: place an autosentry toward the enemy approach,
    yield to the normal pickup goals when more cells are needed, then place a
    supply station once affordable.
  - Uses the real ETF dispenser interaction: `supply ammo <entityId>` while
    within the 50-unit range.
  - Uses buildable status events for sentry/dispenser health/level and the
    supply station position.
  - Sentry facing is set by building from the enemy side while facing back
    toward the base.
  - Not yet included: dispenser/sentry upgrades and sentry rotation.
- `scripts/goals/goal_pickupitems.gm`
  - Watch radius increased to 600 for nearby dropped ammo.
  - Engineers treat low cells (spanner ammo) as a reason to pick up ammo, even
    when their current gun's nails/shells are full.
- `scripts/mapgoals/mapgoal_backpack.gm`
  - New `BACKPACK` map goal type for static ETF `func_goalinfo` resupply bags.
    The game interface creates these goals at map load, so bots can query and
    path to them from anywhere.
- `scripts/goals/goal_resupply.gm`
  - Shared ammo/health resupply goal, modeled on the TF2 bot separation of
    `CTFBotGetAmmo` / `CTFBotGetHealth` from class buildout.
  - Uses a reachable-target check, a large search area, and gives up on a
    vanished target, stuck path, or failed path instead of retrying forever.
  - Prefers the nearest reachable static backpack; if a visible bag gives
    nothing (ETF `clientstats` gating), blocks static bags briefly and falls
    back to dropped player backpacks/ammo boxes.
  - Engineers treat cells below the next building cost as an ammo need.
  - Friendly supply stations are treated as ammo sources with the TF2
    `CTFBotGetAmmo` dispenser rule: non-engineers use any active station, and
    engineers use any active station before their first sentry, but only a
    level 3 station once they have a sentry. Stations that are building,
    disabled, destroyed, or recently out of ammo are skipped.
  - Supply stations are used with the real ETF interaction
    (`supply ammo <entityId>`), not by standing nearby.

The following C++ changes are in the Omni-Bot source repository, not in this
script repo:

- ETF aim/trace offsets corrected for Q3F player origins.
- ETF-specific distance-scaled aim tolerance.
- Turn interpolation clamp to prevent close-range aim oscillation.
- Projectile aim uses the eye position.
- `Bot.GetGrenadeAmmo` binding.
- `Bot.IsFollowingPath` binding.
- ETF minigun movement gate when firing.
- `Bot.GetSentryStatus` / `Bot.GetDispenserStatus` bindings backed by the
  `TF_MSG_SENTRY_STATS` / `TF_MSG_DISPENSER_STATS` events.
- Dispenser status now reports level and max health.
- `Bot.GetWeaponAmmo` direct ammo query, bypassing the weapon fire-mode cache
  (needed for engineer cells on the spanner).
- `Bot.GetNearestEntityByCategory` searches the bot's global dynamic-entity
  records for the nearest matching category, including entities never seen;
  used for long-range dropped backpack/ammo runs. Static resupply is handled
  through map goals instead.
- ETF entity flags now expose `LEVEL2`/`LEVEL3` for supply stations as well as
  sentries, so scripts can apply the TF2-style "fully upgraded dispenser"
  selection rule.
