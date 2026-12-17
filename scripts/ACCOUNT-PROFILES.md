# Organization cPanel account B

Toolkit `v1.0.11` reads these names directly from the calling repository's accessible **organization variables**:

- `CPANEL_ACCOUNT_B_HOST`: cPanel server hostname without scheme or port
- `CPANEL_ACCOUNT_B_USERNAME`: cPanel login name
- `CPANEL_ACCOUNT_B_HOME`: absolute home directory for that login

It reads the **organization secret** `CPANEL_ACCOUNT_B_API_TOKEN`. The reusable workflows pass that secret to the deployment runner as `CPANEL_API_TOKEN`. Set the organization secret's repository access policy so each new project can use it. `MAIL_HOST` remains a separate required organization secret for deployment.

The project caller does not pass these account values. It uses `secrets: inherit` so the shared workflow can receive the organization secrets available to that project. GitHub resolves organization variables in the context of the calling repository. Missing host, username, home, or token values stop the runner before it contacts cPanel.

Example deployment caller for a new project:

```yaml
name: Deploy to cPanel
on:
  push:
    branches: [main]
  workflow_dispatch:
permissions:
  contents: read
jobs:
  deploy:
    uses: A1-CM/.github/.github/workflows/laravel-cpanel-reusable.yml@v1.0.11
    with:
      toolkit_repository: A1-CM/.github
      toolkit_ref: v1.0.11
      project_slug: yourproject
      project_name: Your Project
      app_url: ${{ vars.APP_URL }}
      public_dir: ${{ vars.CPANEL_PUBLIC_DIR || 'auto' }}
      cpanel_domain: ${{ vars.CPANEL_DOMAIN }}
    secrets: inherit
```

Example rollback caller:

```yaml
name: Roll back on cPanel
on:
  workflow_dispatch:
    inputs:
      steps_back:
        required: true
        default: 1
        type: number
permissions:
  contents: read
jobs:
  rollback:
    uses: A1-CM/.github/.github/workflows/laravel-cpanel-rollback-reusable.yml@v1.0.11
    with:
      toolkit_repository: A1-CM/.github
      toolkit_ref: v1.0.11
      project_slug: yourproject
      app_url: ${{ vars.APP_URL }}
      public_dir: ${{ vars.CPANEL_PUBLIC_DIR || 'auto' }}
      cpanel_domain: ${{ vars.CPANEL_DOMAIN }}
      steps_back: ${{ inputs.steps_back }}
    secrets: inherit
```

Projects pinned to `v1.0.9` continue to use the original `CPANEL_HOST`, `CPANEL_USERNAME`, `CPANEL_HOME`, and `CPANEL_API_TOKEN` names. Those older names are not changed by this tag. Toolkit `v1.0.10` remains an immutable intermediate version that requires account inputs; use `v1.0.11` for the organization-owned ACCOUNT_B names above.
