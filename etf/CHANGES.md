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
    the Engineer buildout/maintenance/rotation goals are active.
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
  - Engineer buildout: place an autosentry toward the enemy approach, yield to
    shared resupply when more cells are needed, then place a supply station
    once affordable.
  - No longer blocks the buildout waiting for a freshly built station's empty
    ammo pool to regenerate; resupply owns that.
  - Uses buildable status events for sentry/dispenser health/level and the
    supply station position.
  - Sentry facing is set by building from the enemy side while facing back
    toward the base.
  - Build-spot computation and flag lookup now come from the shared engineer
    helpers.
  - Construction only. Upkeep is in `goal_engineer_maintain.gm`.
- `scripts/goals/goal_engineer_maintain.gm`
  - New maintenance goal split out of the buildout.
  - Repairs a damaged own sentry or dispenser with the spanner.
  - Upgrades the sentry before the dispenser; sentry repairs also outrank both.
  - Refills sentry shells when the sentry is full health/level 3 and the
    engineer has spare shells.
  - Yields to resupply when the engineer cannot pay the ETF cell repair or
    upgrade cost.
  - Approaches from the building's front build stand first, then the closest
    waypoint, then a direct fallback; an offset toward the bot could be below
    the deck and send the path back toward the flag.
  - Forces the spanner with a VeryHigh weapon/aim request and waits for the
    switch before attacking.
- `scripts/goals/goal_engineer_rotate.gm`
  - Rotates a finished sentry toward the enemy flag using ETF's
    `special` -> `build rotate <angle> <id>` path.
  - Runs below repair/upgrade and above ammo resupply, with a 25-second
    cooldown and a 25-degree tolerance.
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
  - Engineers treat cells below the next build, repair, or level-3 upgrade
    cost as an ammo need. The build cost is defender-gated; repair cells are
    still fetched for an attacking engineer with damaged buildings.
  - Friendly supply stations are ammo sources: any active station is eligible.
    Stations with stored ammo are preferred; dry stations are used only as a
    last resort while their pool regenerates. Stations that are building,
    disabled, or destroyed are skipped.
  - Supply stations are used with the real ETF interaction
    (`supply ammo <entityId>`), not by standing nearby, and the wait covers
    the 10-second station regen tick.
  - Other friendly stations expose level and stored ammo through
    `GetEntityStat(ent, "level"/"cells"/"shells"/"nails"/"rockets"/"armor")`.
  - Station lookup uses `GetAllType` plus an explicit team check, with
    `GetAllAlly` and own-dispenser fallbacks.
  - Own sentry/dispenser lookup falls back to the buildable-status entity when
    sensory lookup does not find it.
  - Temporary engineer diagnostics print cell need, sentry/dispenser status,
    bag/dropped counts, and station level/ammo every 5 seconds.
- `scripts/etf_utilities.gm`
  - Shared engineer helpers for flag lookup, build-spot computation,
    own-buildable lookup, buildable health/max health/level, repair stand
    position, and path/direct movement. Used by the buildout, maintenance, and
    rotation goals.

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
  sentries.
- Added `ATan2`/`atan2` math bindings; `goal_engineer_rotate` previously called
  an unbound `atan2` and raised a script error.
- `GetEntityStat` supports sentry/supply-station `level`, `health`,
  `maxhealth`, `yaw`, and station ammo pools (`shells`, `nails`, `rockets`,
  `cells`, `armor`, `grenades`), so scripts can inspect other friendly
  stations and sentry facing.
- `g_mapentDebug 1` now logs bot `supply` commands, station validity/range,
  level, and whether ammo was actually transferred.
