# Blablador-bot GitHub App

The review workflow can post as **Blablador-bot** with the dog icon. A GitHub App is an organization-level registration, not a repository: this directory only holds its manifest and icon. No separate repository or webhook server is needed because the workflow mints an installation token to post the review comment.

## Register the app

1. In a browser signed in to GitHub with admin access to `HelmholtzAI-FZJ`, open [register.html](register.html) (or copy [manifest.json](manifest.json) into **Organization settings → Developer settings → GitHub Apps → New GitHub App**).
2. On the GitHub page, keep the name `Blablador-bot`, upload [blablador-bot.png](blablador-bot.png) as the app icon, and click **Create GitHub App**.
3. In the app settings, note the **App ID**, generate a **private key** (`.pem`), and install the app on the repositories to be reviewed.
4. Store the private key as the secret `BLABLADOR_BOT_PRIVATE_KEY` and pass the App ID to the workflow:

```yaml
jobs:
  review:
    uses: HelmholtzAI-FZJ/blablador-review/.github/workflows/blablador-review.yml@main
    with:
      bla_repository: <owner>/<repo>
      app_id: <app id>
    secrets:
      BLABLADOR_API_KEY: ${{ secrets.BLABLADOR_API_KEY }}
      BLABLADOR_BOT_PRIVATE_KEY: ${{ secrets.BLABLADOR_BOT_PRIVATE_KEY }}
```

Without `app_id`, the workflow posts with the repository's `GITHUB_TOKEN` (`github-actions[bot]`).

The manifest sets `contents: read`, `issues: write` and `pull_requests: write`, with no webhook events.
