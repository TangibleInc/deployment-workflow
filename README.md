# Tangible Plugin Deployment Workflow

Reusable GitHub Actions workflow for building and deploying Tangible WordPress plugins.

## Features

- ✅ Builds plugin ZIP archives using `git archive` with `.gitattributes`
- ✅ Includes Composer dependencies automatically
- ✅ Creates GitHub Releases for tagged versions
- ✅ Deploys to custom asset library via rsync/SSH
- ✅ Sends deployment metadata to logging system
- ✅ Supports branch-specific and tagged releases

## Usage

### 1. Add to your plugin repository

Create `.github/workflows/deploy.yml` in your plugin repository:

```yaml
name: Deploy Plugin

on:
  push:
    branches:
      - master
      - develop
  tags:
    - '*'

jobs:
  deploy:
    uses: tangible/deployment-workflow/.github/workflows/deploy.yml@v1
    secrets:
      TANGIBLE_PIPELINE_SSH_KEY: ${{ secrets.TANGIBLE_PIPELINE_SSH_KEY }}
      CITI_DEPLOY_SSH_KEY: ${{ secrets.CITI_DEPLOY_SSH_KEY }}
      CITI_DEPLOY_SERVER: ${{ secrets.CITI_DEPLOY_SERVER }}
      CITI_DEPLOY_USER: ${{ secrets.CITI_DEPLOY_USER }}
```

### 2. Configure repository secrets

Add these secrets to your plugin repository (Settings → Secrets and variables → Actions):

**Required for private dependencies:**
- `TANGIBLE_PIPELINE_SSH_KEY` - Base64-encoded SSH private key for accessing private repos

**Required for asset library deployment:**
- `CITI_DEPLOY_SSH_KEY` - Base64-encoded SSH private key for deployment server
- `CITI_DEPLOY_SERVER` - Deployment server domain/IP
- `CITI_DEPLOY_USER` - Deployment server username

### 3. Add `.gitattributes` to your plugin

Create `.gitattributes` in your plugin repository root:

```gitattributes
# Export ignore - development files
/.gitattributes export-ignore
/.gitignore export-ignore
/.git export-ignore
/.github export-ignore
/.editorconfig export-ignore
/.babelrc export-ignore

# Documentation
/README.md export-ignore
/docs-dev export-ignore

# Node/npm files
/node_modules export-ignore
/package.json export-ignore
/package-lock.json export-ignore

# Composer dev dependencies
/vendor/tangible/builder export-ignore

# Build/dev files
*.sass-cache export-ignore
/_* export-ignore
```

### 4. Configure plugin metadata

#### Option A: In `package.json` (recommended)

```json
{
  "name": "my-plugin",
  "version": "1.0.0",
  "deployTarget": "plugins/my-plugin",
  "productId": "12345"
}
```

#### Option B: Via workflow inputs

```yaml
jobs:
  deploy:
    uses: tangible/deployment-workflow/.github/workflows/deploy.yml@v1
    with:
      deploy-target: "plugins/my-custom-path"
      product-id: "12345"
      php-version: "8.2"
    secrets:
      # ... secrets here
```

## Plugin Requirements

Your plugin must have:

1. **Main PHP file** named `{repository-name}.php` with standard WordPress headers:
   ```php
   /**
    * Plugin Name: My Plugin
    * Version: 1.0.0
    * Description: Plugin description
    */
   ```

2. **`.gitattributes`** file with `export-ignore` rules (see above)

3. **(Optional)** `readme.txt` with changelog for release notes

4. **(Optional)** `composer.json` for dependencies

## Workflow Inputs

| Input | Type | Default | Description |
|-------|------|---------|-------------|
| `php-version` | string | `'8.1'` | PHP version to use for Composer |
| `deploy-target` | string | - | Override deploy target from package.json |
| `product-id` | string | - | Override product ID from package.json |
| `skip-asset-deploy` | boolean | `false` | Skip deployment to asset library |
| `skip-log-system` | boolean | `false` | Skip sending metadata to log system |

## Workflow Secrets

| Secret | Required | Description |
|--------|----------|-------------|
| `TANGIBLE_PIPELINE_SSH_KEY` | No | For private GitHub repositories |
| `CITI_DEPLOY_SSH_KEY` | No | For asset library deployment |
| `CITI_DEPLOY_SERVER` | No | Asset library server domain |
| `CITI_DEPLOY_USER` | No | Asset library server user |

## How It Works

### For Branches (e.g., `master`, `develop`)

1. Builds ZIP: `my-plugin-latest.zip` or `my-plugin-develop-latest.zip`
2. Uploads as workflow artifact
3. Deploys to: `branches/plugins/my-plugin/{branch-name}/`
4. Does NOT create a GitHub Release

### For Tags (e.g., `1.0.0`, `mu-1.0.0`)

1. Builds ZIP: `my-plugin-1.0.0.zip`
2. Uploads as workflow artifact
3. Creates GitHub Release with ZIP attached
4. Deploys to: `plugins/my-plugin/` (or `plugins/my-plugin-mu/` for prefixed tags)
5. Copies ZIP to `lib/static/` for download endpoint

## Archive Creation

The workflow uses `git archive` with `.gitattributes` for clean, reproducible builds:

1. Installs Composer dependencies (`composer install --no-dev`)
2. Temporarily stages `vendor/` folder with `git add -f`
3. Creates archive with `git archive` (respects `.gitattributes`)
4. Unstages `vendor/` folder

This ensures:
- Development files are excluded (via `.gitattributes`)
- Production dependencies are included
- No files are committed that shouldn't be

## Deploy Metadata

Each deployment generates a `deploy-meta.json` file containing:

```json
{
  "activity": "git",
  "timestamp": "2025-10-01 12:00:00",
  "name": "my-plugin",
  "src": "github",
  "type": "tag",
  "tag": "1.0.0",
  "version": "1.0.0",
  "title": "My Plugin",
  "download": "my-plugin-1.0.0.zip",
  "deployPath": "plugins/my-plugin",
  "productId": "12345",
  "changelog": "..."
}
```

This metadata is:
- Included in the deployed folder as `deploy-meta.json`
- Sent to `https://log.tangible.one` for tracking

## Examples

### Minimal Setup

```yaml
# .github/workflows/deploy.yml
name: Deploy
on:
  push:
    tags: ['*']

jobs:
  deploy:
    uses: tangible/deployment-workflow/.github/workflows/deploy.yml@v1
```

### Custom Configuration

```yaml
# .github/workflows/deploy.yml
name: Deploy
on:
  push:
    branches: [master, develop]
    tags: ['*']

jobs:
  deploy:
    uses: tangible/deployment-workflow/.github/workflows/deploy.yml@v1
    with:
      php-version: '8.2'
      deploy-target: 'plugins/my-custom-path'
    secrets:
      TANGIBLE_PIPELINE_SSH_KEY: ${{ secrets.TANGIBLE_PIPELINE_SSH_KEY }}
      CITI_DEPLOY_SSH_KEY: ${{ secrets.CITI_DEPLOY_SSH_KEY }}
      CITI_DEPLOY_SERVER: ${{ secrets.CITI_DEPLOY_SERVER }}
      CITI_DEPLOY_USER: ${{ secrets.CITI_DEPLOY_USER }}
```

### Skip Certain Steps

```yaml
jobs:
  deploy:
    uses: tangible/deployment-workflow/.github/workflows/deploy.yml@v1
    with:
      skip-asset-deploy: true  # Only create GitHub Release
      skip-log-system: true    # Don't send to log system
```

## Versioning

This workflow uses semantic versioning. Use tags to reference specific versions:

- `@v1` - Latest v1.x.x (recommended, gets bug fixes)
- `@v1.0.0` - Specific version (pin for stability)
- `@main` - Latest development version (not recommended)

## Migration from Bitbucket

If you're migrating from Bitbucket Pipelines:

1. The workflow is a direct replacement for the `build-plugin.sh` script
2. Environment variable mappings:
   - `BITBUCKET_REPO_SLUG` → `github.event.repository.name`
   - `BITBUCKET_TAG` → `github.ref_name` (when `github.ref_type == 'tag'`)
   - `BITBUCKET_BRANCH` → `github.ref_name`
   - `BITBUCKET_COMMIT` → `github.sha`
3. Secrets remain the same names, just add them to GitHub
4. Archive creation is simplified with `.gitattributes`

## Support

For issues or questions, please open an issue in the `tangible/deployment-workflow` repository.
