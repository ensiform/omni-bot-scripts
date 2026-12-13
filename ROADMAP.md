# Roadmap

## Near term

- **Engineer**: build/repair/upgrade sentry and dispenser, resupply, then teleporters.
- **Paramedic**: heal and revive nearby teammates.
- **Agent/Spy**: disguise, cloak, backstab, sap enemy buildings.
- **Demoman/Grenadier**: pipe traps, detpack, grenade utility.
- **Scout/Recon**: conc movement, faster flag/escort play.
- **Sniper**: defensive camp/snipe positions and zoom behavior.
- **Objective coverage**: capture-point modes, missing patrol/defense map goals, flag escort.

## Combat

The current combat layer is deliberately simple and waypoint-based:

- approach/hold at the current weapon's useful range,
- dodge/strafe while shooting,
- back off when a long-range weapon is too close,
- never override an active objective path.

Cover/peeking is not a standard TF behavior and is not planned. Further combat
work should focus on target priority (flag carrier, sentry, medic), not on
cover systems that the waypoint graph cannot support well.

## Long term

- **Recast/Detour navmesh**: replace the waypoint-only movement with generated
  navmesh data and robust path following for ETF player hulls, dynamic
  obstacles, doors, lifts, and jump/ledge links. The old master branch
  attempted this; it is not part of the current work.
- Enable/fix `ENABLE_PATH_PLANNERS` and integrate navmesh generation with the
  ETF map data and bot movement states.
