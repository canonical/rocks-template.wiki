This page walks you from an empty template to a published rock.

## 1. Create your repository

Create a new repository from the template by following GitHub's guide on [creating a repository from a template](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-repository-from-a-template). Use `canonical/rocks-template` as the template.

The repository **visibility** matters:

| Visibility | What you need to do |
|---|---|
| Public | Nothing extra. Note that [Pro-enabled rocks cannot be uploaded to GHCR](Ubuntu-Pro-rocks#public-repositories). |
| Private / Internal | Create the [`REPO_CLONER_TOKEN`](Secrets-and-permissions#repo_cloner_token) secret, otherwise the build job cannot check out the repository. |

## 2. Customize the template

| File | Action |
|---|---|
| `README.md` | Replace the placeholder with your rock's own README. |
| `CODEOWNERS` | Optional but recommended: add the teams or people responsible for the rock. See [about code owners](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners). |
| `.github/ci.yaml` | Review the defaults (GHCR upload and CVE scan enabled, one image at the repository root). See the [CI configuration reference](CI-configuration-reference). |
| `rockcraft.yaml` | **Add it.** This is your rock's [recipe](https://ubuntu.com/containers/rockcraft/docs/latest/reference/rockcraft-yaml/). See [Defining your rock](Defining-your-rock). |
| `spread.yaml` and `spread/` | **Add them** to test the rock. See [Testing your rock](Testing-your-rock). |

You do not need to edit the files under `.github/workflows/` to get started.

## 3. Build locally

Before committing, pack the rock locally with [Rockcraft](https://ubuntu.com/containers/rockcraft) to catch problems early:

```bash
sudo snap install rockcraft --classic
rockcraft pack
```

See [Defining your rock](Defining-your-rock#building-locally) for more, and [Testing your rock](Testing-your-rock#running-the-tests-locally) to run the tests.

## 4. Push and watch the pipeline

Commit your files and push them. In the **Actions** tab of your repository you will see:

- **Rock pipeline**: runs on pushes and pull requests targeting `main`, and can be started manually. It validates the configuration, builds, tests and (only on `main`) uploads the rock. See the [CI pipeline](CI-pipeline).
- **Threat monitor**: runs daily and scans the published images for vulnerabilities. See [Vulnerability scanning](Vulnerability-scanning).

After a successful run on `main`, your rock is available at:

```
ghcr.io/<owner>/<repository>/<rock-name>:<version>-<base>_edge
```

for example `ghcr.io/my-org/my-rocks/my-rock:0.1-24.04_edge`. See [how tags are derived](Defining-your-rock#image-names-and-tags).

## Next steps

- Publish to additional registries: [Publishing to registries](Publishing-to-registries)
- Host several rocks (or several versions) in one repository: [Repository layout](Repository-layout#hosting-several-rocks)
- Something failing? [Troubleshooting](Troubleshooting)
