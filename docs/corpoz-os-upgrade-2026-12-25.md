# Corpoz OS upgrade review — 2026-12-25 (HOLD)

**Review artifact only. Do not merge or deploy.** This candidate changes the upstream shared-snapshot execution model; offline checks do not establish that it is safe for Corpoz viewers.

## Exact upgrade

- Wrapper base: `82f5c5bc101d16269f5050e11ef8cf19441a3c5a` (`main`).
- Current runtime: `f224c8cbc1f9f45c9d3e4b6d7b46c99bf144b6d4`.
- Candidate runtime: `f348329877d85e98087aa80f5ff984f1d20b2b67` (10 commits ahead, upstream main; not a new formal release).
- Official starter's reviewed runtime pin remains `bda4de88`; no starter changes incorporated.
- [Exact upstream comparison](https://github.com/cloudflare/cloudflare-os/compare/f224c8cbc1f9f45c9d3e4b6d7b46c99bf144b6d4...f348329877d85e98087aa80f5ff984f1d20b2b67).

The runtime gitlink was advanced in an isolated checkout with `pnpm cf-os update --to f348329877d85e98087aa80f5ff984f1d20b2b67` after a successful dry-run of the same command. No manual pin edit.

| Commit | Change / relevance |
| --- | --- |
| `1dbf5d559` | Complete recommended blueprint connection URLs. |
| `ec5838bb9` | Capsule titles may enter title-generator inputs; review AI metadata handling. |
| `bc482518f` | Spawned-agent stop behavior. |
| `d66b51e94` | Experimental UI fixes; do not enable flags. |
| `0d5a57222` | Slack picker caching/logging; Slack not installed. |
| `4ce644214` | MultiAutocomplete and additive optional viewport argument; no breaking Bsport source contract found. |
| `d2ec3c028` | Shared per-gadget/per-commit dynamic snapshot workers; hold below. |
| `e6d76b889` | Clef 2 image classification, up to 32 images / 8 MiB combined decoded limit; pi agent/AI dependency 1.10 to 1.11; DeepSeek catalog default changes may affect fallback selection; verify explicit model ordering, privacy and costs. |
| `be1232d4c` | OAuth connect-completion helpers for GitLab/PagerDuty, not installed; existing KV helper type changes are additive or narrower, no selected provider key change identified. |
| `f34832987` | Dispose stored scheduled-hook callback after success/failure; potential workspace eviction/cost benefit, not measured in Corpoz production. |

## Blocking trust-boundary change

Upstream `docs/sharing.md` and the snapshot tests explicitly describe one dynamic Worker per workspace/gadget/commit instead of one per snapshot facet. Persistent snapshot backing remains isolated from live gadget state, and snapshot runtime still lacks network, bindings, and usable persistence. **Module-global memory can now persist across snapshot viewers and refreshes.** The regression test intentionally observes a module-global counter increment across snapshots of the same gadget; a different gadget starts independently. This is a changed isolation model, not proof of a current Corpoz data leak or cross-gadget/workspace access. Bsport's owner/allowlisted-observer live authorization code is unchanged; snapshot copies are separately granted via view-only sharing and must not be assumed protected by the live observer check.

No per-viewer/per-gadget isolation setting was found. Existing Admin Access `snapshotSharingEnabled` defaults true; disabling it affects view-only grants/open/refresh and may not immediately invalidate existing open snapshots, so it is not a silent mitigation. Actual production setting is unknown and untouched. No permission, feature, resource, OAuth, or live data change occurred.

Before approval: establish whether Corpoz uses view-only sharing, review trust policy, verify distinct-viewer and dual-copy isolation with synthetic sensitive data (module globals, refresh, writes, old/new revisions); require an approved upstream fix/alternative pin or explicit risk decision before accepting changed isolation. An alternative pin before `d2ec3c028` excludes this change and the later callback fix; it is a separate candidate, not validated or deployed here.

## Offline verification

- Both revisions installed with `pnpm install --frozen-lockfile`; Node 24.24.0, pnpm 11.25.0 (repository pin 11.17.0), Wrangler 4.167.0.
- `pnpm cf-os update --to <candidate> --dry-run` succeeded; actual update staged only the runtime gitlink.
- `pnpm cf-os check` exited 0: 702 CLI tests, 125 custom Bsport tests, 3 example gatekeeper tests, 2 reporter tests (832 total); 14 package builds/typechecks, 13 Wrangler dry-runs. Cloudflare account-side Access/storage/resource and DO migration checks explicitly skipped for lack of authentication. No live provider interaction.
- Targeted upstream workerd tests: `pnpm --dir cloudflare-os/packages/workshop-backend exec vitest run __tests__/gadget-snapshot.test.ts __tests__/overseer-hooks.test.ts __tests__/ai-models.test.ts __tests__/ai-gateway.test.ts __tests__/agent-calls.test.ts __tests__/substitute-capsules.test.ts` — 6 files, 433 passed, no failures. Passing snapshot tests attest to the new sharing behavior; not distinct-viewer confidentiality.
- Separate `pnpm lint` style phase emitted 0 errors/10 warnings; cached build failed to initialize the sandbox seccomp notification supervisor (operation not permitted). Not a passing lint command. The uncached check succeeded independently.
- Canonical generated config hashes identical for all 13 selected Workers at both pins; build order and deployment waves identical. No new resource bindings, selected gatekeepers, required vars, migration tags or Overseer schema. Router remains only public Worker. Workshop tags v0–v5 and Google v0–v9 unchanged. No custom Bsport/MCP Portal source changes required. The selected providers remain Bsport, Cloudflare, GitHub, Google, MCP and MCP Portal; the example gatekeeper remains disabled. No production config values copied here.
- Existing provider smoke tests against live account, migration/storage inventory, Access/routing, account permissions, and actual mixed-version behavior are not verified. Local generated equality is not live equivalence or a deployment result.

## Rollout and rollback gates

After the trust-policy decision and independent reviewer clearance, use approved authenticated `pnpm cf-os check` and compare the Cloudflare-side resources, Access, migration state, selected providers, secrets/binding names (never secret contents), model orders/modes and AI logging. Keep Feedback and other experimental flags unchanged. Confirm Bsport enrollment/owner/observer boundaries, read-only public V2, MCP Portal routing and custom gatekeeper permissions. Execute only through the supported cf-os CLI after all required checks; no isolated staging or new resource provisioning here. Verify all deployment waves and provider-specific smoke tests before claiming health. Do not assume rollback is safe after a durable state/migration change: reconcile live inventory and follow the existing recovery guidance. Reverting this unmerged draft is safe; no live rollback is necessary because nothing was deployed.
