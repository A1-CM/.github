# Selecting a cPanel account for Laravel projects

Starting with toolkit `v1.0.10`, each Laravel caller supplies the cPanel server hostname, username, and home directory as workflow inputs. It maps one organization token into the reusable workflow's `CPANEL_API_TOKEN` secret. The toolkit never stores account credentials. The older `v1.0.9` workflows continue to read the original `CPANEL_HOST`, `CPANEL_USERNAME`, `CPANEL_HOME`, and `CPANEL_API_TOKEN` names; projects pinned to that tag need no changes.

For an additional account, create organization **variables** `CPANEL_ACCOUNT_B_HOST`, `CPANEL_ACCOUNT_B_USERNAME`, and `CPANEL_ACCOUNT_B_HOME`, plus an organization **secret** `CPANEL_ACCOUNT_B_API_TOKEN`. Give the secret access only to projects that deploy to this account. Keep the existing organization values for older projects. The home path must belong to the selected username; it does not necessarily follow `/home/<username>`.

A new project's deployment caller can use:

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
    uses: A1-CM/.github/.github/workflows/laravel-cpanel-reusable.yml@v1.0.10
    with:
      toolkit_repository: A1-CM/.github
      toolkit_ref: v1.0.10
      project_slug: yourproject
      project_name: Your Project
      app_url: ${{ vars.APP_URL }}
      cpanel_host: ${{ vars.CPANEL_ACCOUNT_B_HOST }}
      cpanel_username: ${{ vars.CPANEL_ACCOUNT_B_USERNAME }}
      cpanel_home: ${{ vars.CPANEL_ACCOUNT_B_HOME }}
      public_dir: ${{ vars.CPANEL_PUBLIC_DIR || 'auto' }}
      cpanel_domain: ${{ vars.CPANEL_DOMAIN }}
    secrets:
      CPANEL_API_TOKEN: ${{ secrets.CPANEL_ACCOUNT_B_API_TOKEN }}
      MAIL_HOST: ${{ secrets.MAIL_HOST }}
```

The rollback caller uses the same account variables and token:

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
    uses: A1-CM/.github/.github/workflows/laravel-cpanel-rollback-reusable.yml@v1.0.10
    with:
      toolkit_repository: A1-CM/.github
      toolkit_ref: v1.0.10
      project_slug: yourproject
      app_url: ${{ vars.APP_URL }}
      cpanel_host: ${{ vars.CPANEL_ACCOUNT_B_HOST }}
      cpanel_username: ${{ vars.CPANEL_ACCOUNT_B_USERNAME }}
      cpanel_home: ${{ vars.CPANEL_ACCOUNT_B_HOME }}
      public_dir: ${{ vars.CPANEL_PUBLIC_DIR || 'auto' }}
      cpanel_domain: ${{ vars.CPANEL_DOMAIN }}
      steps_back: ${{ inputs.steps_back }}
    secrets:
      CPANEL_API_TOKEN: ${{ secrets.CPANEL_ACCOUNT_B_API_TOKEN }}
```

Explicit secret mapping replaces `secrets: inherit`. Add any optional secret used by the project to the deployment caller's `secrets:` map. `MAIL_HOST` is required by the deployment workflow. The cPanel token remains an organization secret and is never copied into the project repository's settings or YAML. A missing account input or token stops the runner before it contacts cPanel.

For a third account, create a different set of organization names and change only the new project's caller mappings. No new toolkit tag is needed. If you rotate a token for one account, update that account's organization secret; projects using other accounts keep their tokens.
