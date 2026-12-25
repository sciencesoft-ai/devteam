# patches/

Our code changes to upstream, as a `git format-patch` series applied in file-name order by
`scripts/prepare.sh`. Don't edit these by hand. Use `scripts/patch-dev.sh` and
`scripts/export-patches.sh` (see the top-level README).

Each patch covers one concern, and its commit message says what it changes and why.

| Patch | Purpose |
|---|---|
| `0010-distribution-read-identity-values-…` | Upstream reads its identity values (data home, port, CLI name, default agent, scheme, service names) from three modules that `scripts/distribution.py` regenerates |
| `0020-distribution-map-a-downstream-env-prefix-…` | `DEVTEAM_HOME` / `DEVTEAM_PORT` replace a `KIROCREW_HOME` / `KIROCREW_PORT` exported for another install |
| `0030-distribution-read-telemetry-feedback-and-community-…` | Telemetry beacon, install receipts, feedback survey and the nav rail's community link come from the distribution modules |
| `0040-test-i18n-read-the-product-name-from-the-distributio…` | The dashboard i18n tests read the product name from the distribution module instead of pinning "Kiro Crew" |
| `0050-branding-draw-the-product-mark-from-its-own-asset` | The product's nav mark reads `product-mark.svg`, so DevTeam can replace it while the Kiro CLI and KAS options keep Kiro's logo |
| `0060-theme-show-each-theme-in-its-own-colours-by-name-only` | The onboarding theme grid paints each theme's chip in that theme's accent; theme names lose their leading emoji in every picker |
| `0070-distribution-limit-the-harnesses-a-distribution-offers` | `_distribution.SELECTABLE_ACP_BACKENDS` narrows which harnesses users can choose; its first entry becomes the fallback no policy can remove |
| `0080-feat-stage-the-pinned-Node-ACP-adapters-into-the-des…` | `BUNDLE_ACP_ADAPTERS=1` stages the pinned `claude-agent-acp` with a Node runtime and its licence into the desktop app (`backend-dist/acp-adapters/`), sealed read-only for sandboxed processes; the Claude adapter resolver uses it after every install of the user's own |
| `0090-distribution-keep-kiro-cli-s-user-directory-in-the-d…` | `_distribution.KIRO_HOME_PARTS` puts kiro-cli's user directory (agent specs, MCP registry, crewmates, prompts, steering, skills) inside the data home; the write fences follow it, and the Kiro sign-in staging folder is created only when a Kiro harness is offered |
| `0100-fix-probe-a-data-route-before-loading-the-dashboard-…` | Upstream bug fix. After an empty token mint, the desktop shell probes `/api/status` instead of `/` to decide whether auth is off. `/` serves the SPA shell with a 200 even when a token is required. A mint that loses the race with the new gateway's secret sidecars is now retried, not followed by a bare load that keeps the previous gateway's cookie ("Session expired" right after an install) |
| `0110-distribution-write-a-copy-of-the-main-agent-spec-as-…` | `_distribution.MAIN_AGENT_COPY` (DevTeam: `devops`): every rebuild of `kirocrew.json` also writes `<name>.json`, the same spec with only `name` changed, as an owned spec the spawn-time self-heal regenerates too; `agent.default_agent` defaults to it, so new chats run it. Upstream leaves it empty and writes nothing |
| `0120-distribution-let-a-distribution-leave-the-importer-o…` | `DISTRIBUTION.firstRunImport` (DevTeam: off): first run counts the foreign-agent import chapter as done and opens on Privacy, with no scan, and `/onboarding` replays the tour alone. Settings still opens the importer. Upstream keeps it on |
