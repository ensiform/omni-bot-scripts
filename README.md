# Omni-Bot scripts

This repository contains two script baselines:

## ET upstream baseline

Snapshot of the ET-era Omni-Bot scripts from the Assembla SVN repository.

- Source: http://svn.assembla.com/svn/omnibot/Enemy-Territory/0.8/
- Revision: 4074
- Imported: 2026-12-13 13:54:37Z

Included:

- `global_scripts/`
- `et/scripts/`
- `changelog.txt`

The ET nav/waypoint data, tools, UI assets, and compiled modules were
intentionally excluded.

## ETF working tree

`etf/` is a snapshot of the live ETF Omni-Bot install from 2026-12-13,
including the current local ETF changes (flag capture/defense, grenade goal,
combat movement/engage layer, role/class preferences, and weapon handling).

Included:

- `etf/global_scripts/`
- `etf/scripts/`
- `etf/nav/*.gm` (map scripts only)

Excluded:

- `*.bak` backups
- `.way` navigation data
- compiled modules and logs

`etf/global_scripts/` is the ETF fork of the shared global scripts. It is not
guaranteed to match the ET upstream baseline one-for-one; compare it against
`global_scripts/` when migrating fixes.
