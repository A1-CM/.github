# cPanel release cleanup and rollback

The shared `A1-CM/.github` toolkit provides cPanel deployment and rollback without shell access. LogicStrand remains pinned to `v1.0.9`. New projects can use `v1.0.11` to read the organization-managed ACCOUNT_B credentials directly.

## Deployment behavior

- The app remains in `<CPANEL_HOME>/<project>-app/releases/<release>`. `public_html` contains the managed Laravel entry point and public assets. Shared storage and `deployment-history.json` remain under `<project>-app/shared`.
- After activation, the runner checks the configured `health_path` (default `/up`) three times. A health or pre-commit finalization failure restores the previous entry point, routing rules, and overwritten public files. If the finalization response is lost after history is committed, recovery preserves the new release and warns that cleanup may be incomplete. Database migrations are **not** reversed.
- After a healthy activation, the toolkit records the new active release and at most seven previous releases. It deletes only matching project staging ZIPs in `CPANEL_HOME` and strict release-ID directories beyond that set. Failed releases and ZIPs remain until a later healthy deployment.
- The first updated run imports the current managed release and up to seven complete older releases. Incomplete releases are excluded from rollback and pruned after the healthy deployment.
- The deployer asks cPanel for other domain document roots and rejects public files that would enter a nested addon domain root. Rollback reuses this protection. Domains that share exactly the same document root intentionally share its public entry point; review those in cPanel before deployment.

## Manual rollback

Run the LogicStrand repository's **Roll back LogicStrand on cPanel** action and enter `steps_back` from `1` to `7`. `1` restores the most recently active earlier release. A completed rollback places the release it replaced first in history, so another `steps_back=1` can return to it. The action checks `/up` and restores the prior live files if that check fails.

In `v1.0.11`, deployment and rollback read `CPANEL_ACCOUNT_B_HOST`, `CPANEL_ACCOUNT_B_USERNAME`, and `CPANEL_ACCOUNT_B_HOME` organization variables and inherit the `CPANEL_ACCOUNT_B_API_TOKEN` organization secret. `v1.0.9` callers continue using the original `CPANEL_*` variable and secret names. `APP_URL` remains project-specific. `CPANEL_HEALTH_PATH` is optional. Deployment and rollback use the same concurrency group.

## Updating the toolkit

Run the toolkit tests and, where a staging cPanel account is available, a deployment and rollback. Publish an immutable toolkit tag before changing a project caller to reference it. Projects pinned to earlier tags keep their existing credential routing.

The deployment history is private and file permissions are restricted. A missing or corrupt history file stops manual rollback rather than guessing a release. The first updated deployment can import complete legacy releases before it writes history. The cPanel API token and generated application credentials are never printed in workflow output.

For projects that select a different cPanel account through organization credentials, see [account profiles](ACCOUNT-PROFILES.md).
