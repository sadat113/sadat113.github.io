# Seyed Hadi — Personal Portfolio

A bilingual (English/Persian), responsive static portfolio for the GitHub account [`@sadat113`](https://github.com/sadat113).

## Deploy to `https://sadat113.github.io/`

This site belongs in a separate repository named **`sadat113.github.io`**. Keep the existing `sadat113/sadat113` repository: GitHub uses it for the profile README, and renaming it would break that role.

### One-time setup on Windows

1. Install GitHub CLI if it is not installed:
   ```powershell
   winget install --id GitHub.cli --exact
   ```
2. Sign in to the intended GitHub account:
   ```powershell
   gh auth login
   ```
3. Extract this ZIP, open PowerShell in the extracted folder, and run:
   ```powershell
   Set-ExecutionPolicy -Scope Process Bypass -Force
   .\deploy.ps1
   ```

The script verifies the signed-in account is `sadat113`, creates the public repository if it does not exist, clones or safely reuses the matching local clone, preserves unrelated repository files, adds the Pages workflow, configures Pages to use GitHub Actions, and pushes to `main`.

It stops rather than overwriting work when the destination folder is not the expected repository or contains uncommitted changes. It does not request or store a Personal Access Token; GitHub CLI handles authentication.

### Deployment

A push to `main` triggers the workflow in `.github/workflows/deploy-pages.yml`. The workflow uploads this static site and deploys it through GitHub Pages. The first publication can take a little time after the workflow succeeds.

Official references:
- [GitHub Pages with a custom Actions workflow](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages)
- [GitHub CLI: create a repository](https://cli.github.com/manual/gh_repo_create)

## Content and accuracy

Project summaries are intentionally conservative. SecretPlay and SecretChat are presented as evolving projects/prototypes, and `MasterHttpRelayVPN-RUST` is identified as a fork. No unverifiable metrics, stars, security-audit claims, or testimonials are included.
