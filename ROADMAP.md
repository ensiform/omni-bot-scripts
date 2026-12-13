# Roadmap

## Near term

- **Engineer**: build/repair/upgrade sentry and dispenser, resupply. ETF does not
  have engineer teleporters. Buildout v1 (sentry first, dispenser when cells
  allow, interactive `supply ammo` use) is in. Shared resupply is split into
  `goal_resupply` (static backpack map goals, dropped backpacks/ammo boxes,
  and active friendly supply stations), following the TF2 bot separation of
  `CTFBotGetAmmo`/`CTFBotGetHealth` from build actions. Buildout and
  maintenance are now separate goals; repair is in
  `goal_engineer_maintain.gm`; sentry rotation is in
  `goal_engineer_rotate.gm`, with shared engineer helpers in
  `etf_utilities.gm`. Repair, upgrade, refill, and rotation are now separate
  actions rather than growing `goal_engineer` into one large state machine.
  Next upkeep work is friendly-building support and smarter rotate timing.
- **Paramedic**: heal teammates and cleanse status effects (disease, on fire)
  with the bioaxe/syringe. ETF does not have revive.
- **Agent/Spy**: disguise, cloak, and backstab. ETF does not allow sapping
  buildings.
- **Sniper**: hold strategic `CAMP`/`SNIPE` positions, watch midfield and
  alternate routes, and use the existing camp stance/peek behavior. ETF sniper
  zoom is a cgame FOV change, not a separate aiming system.
- **Demoman/Grenadier**: pipe traps, detpack, grenade utility.
- **Scout/Recon**: conc movement, faster flag/escort play.
- **Objective coverage**: capture-point modes, missing patrol/defense map goals,
  flag escort.

## Combat

The current combat layer is deliberately simple and waypoint-based:

- approach/hold at the current weapon's useful range,
- dodge/strafe while shooting,
- back off when a long-range weapon is too close,
- never override an active objective path, and honor camp/snipe
  `DisableCombatMovement`.

General cover/peeking is not a standard TF behavior. Sniper holds are the
exception: the existing `goal_camp.gm` already supports crouch/prone/peek
stances on `SNIPE` goals, and that should be tuned rather than replaced with a
general cover system. Further combat work should focus on target priority
(flag carrier, sentry, medic), not cover systems that the waypoint graph cannot
support well.

## Long term

- **Recast/Detour navmesh**: replace the waypoint-only movement with generated
  navmesh data and robust path following for ETF player hulls, dynamic
  obstacles, doors, lifts, and jump/ledge links. The old master branch
  attempted this; it is not part of the current work.
- Enable/fix `ENABLE_PATH_PLANNERS` and integrate navmesh generation with the
  ETF map data and bot movement states.
