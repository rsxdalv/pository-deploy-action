# pository-deploy-action

GitHub Action to upload Debian packages to a [Pository](https://github.com/rsxdalv/pository) instance.

## Usage

### API key authentication (classic)

```yaml
- name: Upload to Pository
  uses: rsxdalv/pository-deploy-action@main
  with:
    host: ${{ secrets.POSITORY_URL }}
    api-key: ${{ secrets.POSITORY_API_KEY }}
    file: dist/*.deb
```

### GitHub OIDC authentication (no secrets)

Requires the job to have `id-token: write` permission and the Pository server
to support OIDC (v0.2.0+).

By default, the server allows any **private** repository under the configured
`oidcAllowedOwners` (default: `rsxdalv`) to upload a package whose name matches
the GitHub repository name — zero config required on the server for the common case.

```yaml
jobs:
  build-and-publish:
    permissions:
      contents: read
      id-token: write   # required for OIDC
    steps:
      - name: Upload to Pository
        uses: rsxdalv/pository-deploy-action@main
        with:
          host: ${{ secrets.POSITORY_URL }}
          use-oidc: true
          file: dist/*.deb
```

## Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `host` | ✅ | — | URL of the Pository instance |
| `api-key` | only if `use-oidc` is false | `''` | API key with write permission |
| `use-oidc` | ❌ | `false` | Use GitHub OIDC instead of API key |
| `oidc-audience` | ❌ | `pository` | OIDC token audience (must match server config) |
| `file` | ✅ | — | Path, glob, or newline-separated list of `.deb` files |
| `repo` | ❌ | `default` | Repository name in Pository |
| `distribution` | ❌ | `stable` | Distribution name |
| `component` | ❌ | `main` | Component name |

## Outputs

| Output | Description |
|--------|-------------|
| `package-name` | Name of the last uploaded package |
| `package-version` | Version of the last uploaded package |
| `package-architecture` | Architecture of the last uploaded package |
| `packages-uploaded` | Total number of packages successfully uploaded |

## OIDC authorization model

The server uses **convention by default, explicit override by exception**:

- A private repo `rsxdalv/my-service` automatically gets to upload package `my-service` — no server configuration needed.
- Overrides are configured in `config.yaml` for special cases:

```yaml
oidcOverrides:
  rsxdalv/mono-repo:
    - service-a
    - service-b
  rsxdalv/deployment-bot:
    - '*'
```
