Welcome to the **rocks-template** documentation.

This repository template gives you a ready-to-use GitHub repository for developing a [rock](https://ubuntu.com/containers/rockcraft/docs/latest/explanation/rocks/) (an OCI image built with [Rockcraft](https://ubuntu.com/containers/rockcraft)). It includes GitHub Actions workflows that **validate, build, test, publish and continuously scan** your rocks, so that you only have to provide the rock's definition and its tests.

## How it works

```
        you commit                       rocks-template CI                         result
  ┌─────────────────────┐   ┌───────────────────────────────────────────┐   ┌──────────────────────┐
  │ rockcraft.yaml      │   │ Validate → Build → Test → Upload          │   │ ghcr.io/<owner>/     │
  │ spread.yaml (tests) │──▶│  (on every push/PR; upload only on main)  │──▶│   <repo>/<name>:<tag>│
  │ .github/ci.yaml     │   │                                           │   │ + extra registries   │
  └─────────────────────┘   │ Threat monitor (daily vulnerability scan) │   └──────────────────────┘
                            └───────────────────────────────────────────┘
```

The workflows in your repository are thin wrappers around reusable workflows from [`canonical/rocks-actions`](https://github.com/canonical/rocks-actions). Their behaviour is controlled by a single file, [`.github/ci.yaml`](CI-Configuration-Reference).

## Where to start

| I want to... | Read |
|---|---|
| Create my first rock repository | [Getting Started](Getting-Started) |
| Understand what is in the template and where my files go | [Repository Layout](Repository-Layout) |
| Write the `rockcraft.yaml` and build it locally | [Defining Your Rock](Defining-Your-Rock) |
| Add and run tests for my rock | [Testing Your Rock](Testing-Your-Rock) |
| Know what the CI does and when | [CI Pipeline](CI-Pipeline) |
| Change what the CI builds or publishes | [CI Configuration Reference](CI-Configuration-Reference) |
| Publish to Docker Hub, ECR or another registry | [Publishing to Registries](Publishing-to-Registries) |
| Build rocks with Ubuntu Pro services | [Ubuntu Pro Rocks](Ubuntu-Pro-Rocks) |
| Understand the daily CVE scan | [Vulnerability Scanning](Vulnerability-Scanning) |
| Configure tokens and secrets | [Secrets and Permissions](Secrets-and-Permissions) |
| Update the pinned workflows | [Maintaining Your Repository](Maintaining-Your-Repository) |
| Fix a failing pipeline | [Troubleshooting](Troubleshooting) |

## Quick start

1. [Create a repository from this template](Getting-Started#1-create-your-repository).
2. If the repository is private or internal, [add the `REPO_CLONER_TOKEN` secret](Secrets-and-Permissions#repo_cloner_token).
3. Add your `rockcraft.yaml` (and, ideally, a `spread.yaml` with tests) at the repository root. See [Defining Your Rock](Defining-Your-Rock).
4. Smoke test locally with `rockcraft pack`.
5. Commit and push. The **Rock pipeline** runs automatically; on `main` it publishes the rock to GHCR.

> [!NOTE]
> The template ships **without** a rock. Until a `rockcraft.yaml` exists in a directory listed in `.github/ci.yaml`, the build, test and upload stages are skipped with a warning rather than failing.
