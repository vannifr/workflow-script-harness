# Backlog — workflow-script-harness

Convention: backlog-system (`~/projects/backlog-system/docs/convention.md`).

## Nu

Geen.

## Volgende

Geen.

## Geblokkeerd

- [ ] **Resume the npm publish** (F+C · context: publicatie · task: TASK-10)
  - Probleem: The npm publish is stalled; the 72h recovery-code suspension ended 2026-09-14 13:23 UTC and it has not been checked whether publishing works now.
  - Meerwaarde: The harness is installable from npm, so it can be shown and reused in client work (enabler, pillar consulting).
  - Oplossing: Check whether publishing works now and resume the publish; source: portfolio TASK-10.
  - Blocked 2026-12-07 (outward, owner): `npm whoami` returns 401 (not logged in) and `workflow-script-harness` is not on the registry (404); publishing needs the owner's npm login/2FA. Default: owner runs `npm login`, then the publish is done from this repo.

## Gepland

Geen.

## Later

Geen.
