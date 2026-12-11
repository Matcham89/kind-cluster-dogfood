# Dev Overlay

`flux/apps/dev` is the deployment target for this single-node k3d box. The applications below are deliberately excluded from this overlay.

| App | Local state | Reason |
| --- | --- | --- |
| 1password | Excluded | Needs 1Password Connect |
| agentdesktop | Excluded | Not desired |
| longhorn-system | Excluded | No iSCSI on host |
| flux-system | Excluded | Flux bootstrapped manually |
| tunnel | Excluded | No Cloudflare account |
| open-telemetry | Excluded | Webhook unusable on k3d |
| promtail | Excluded | k3d inotify limit |

Every exclusion must carry a `# LOCAL: <reason>` comment in the relevant kustomization, and this table must be updated with it.
