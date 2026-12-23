# Blablador Code Review

Review pull requests (GitHub) and merge requests (GitLab) with **Blablador** and `bla`.

The reviewer runs the pinned, signed `bla` release with only `read`, `grep` and `glob` inside a copy of the change, then posts its findings as a comment. It is designed for colleagues at Helmholtz AI / FZJ and anyone else with a Blablador API key.

## Requirements

- A Blablador API key (`BLABLADOR_API_KEY`). Ask for one at the [Blablador API access guide](https://sdlaml.pages.jsc.fz-juelich.de/ai/guides/blablador_api_access/) or through the JSC token service.
- The default reviewer model is `deepseek-v4.1-flash-at-hzdr`; override it with the `model` input (GitHub) or `BLA_MODEL` (GitLab). If the chosen model fails, the review retries with `fallback_model` / `BLA_FALLBACK_MODEL` (also defaulting to `deepseek-v4.1-flash-at-hzdr`).

## GitHub

Add a workflow in the repository you want reviewed:

```yaml
name: Blablador Code Review

on:
  pull_request:
    types: [opened, synchronize, ready_for_review, reopened]
  issue_comment:
    types: [created]

permissions:
  contents: read
  pull-requests: write
  issues: write

jobs:
  review:
    uses: HelmholtzAI-FZJ/blablador-review/.github/workflows/blablador-review.yml@main
    with:
      bla_repository: <owner>/<repo>        # repository that publishes bla releases
      model: deepseek-v4.1-flash-at-hzdr   # optional
      fallback_model: deepseek-v4.1-flash-at-hzdr  # optional
      bla_version: v4.2.0                   # optional
    secrets:
      BLABLADOR_API_KEY: ${{ secrets.BLABLADOR_API_KEY }}
```

Set `BLABLADOR_API_KEY` as a repository or organization secret.

- Runs automatically on non-draft pull requests from the same repository.
- A repository OWNER, MEMBER or COLLABORATOR can comment `/blablador-review` on a pull request to run it again (including fork pull requests).
- Posts one pull request comment with the review.
- Pin the `uses:` reference to a commit or release tag instead of `main` if you want to control when the workflow changes.
- The check is named `blablador-review`; make it required in your branch ruleset if you want the review to gate merges.

To post as **Blablador-bot** with the dog icon, register the GitHub App from [github-app/](github-app/README.md) and pass `app_id` plus the `BLABLADOR_BOT_PRIVATE_KEY` secret. Without it, comments come from `github-actions[bot]`.

## GitLab

Include the CI template in `.gitlab-ci.yml`:

```yaml
include:
  - remote: https://raw.githubusercontent.com/HelmholtzAI-FZJ/blablador-review/main/gitlab/blablador-review.yml
```

Add these masked CI/CD variables (protected off so merge-request pipelines receive them):

- `BLABLADOR_API_KEY` — the Blablador API key.
- `GITLAB_REVIEW_TOKEN` — a project access token with role Reporter and scope `api`, used only to post the review note. Reporter cannot push, approve or merge.
- `BLA_REPOSITORY` — GitHub repository (`owner/name`) that publishes `bla` releases.

The job runs on non-draft merge-request pipelines, reviews the merge request head, and posts one note. Re-run the pipeline to review again. Override the job in your `.gitlab-ci.yml` if your runners need a tag or another image/model:

```yaml
blablador-review:
  tags: [public-docker]
  variables:
    BLA_MODEL: alias-large
    BLA_FALLBACK_MODEL: deepseek-v4.1-flash-at-hzdr
```

## How it works

- Downloads the pinned `bla` release from the repository given in `bla_repository` / `BLA_REPOSITORY` and verifies `SHA256SUMS.txt` with the pinned release public key before installing it.
- Checks out the pull/merge request head, copies it as raw blobs (no `.gitattributes` export-ignore or working-tree encoding), and removes instruction files (`AGENTS.md`, `CLAUDE.md`, `.claude`, `.bla`, `.agents`, `.mcp.json`), symlinks and ignore files from the review copy.
- Runs `bla` with a read-only settings file: only `read`, `grep` and `glob` are allowed; shell, writes, network tools and reads outside the checkout are denied.
- Treats the description, diff and files as untrusted data. The GitHub token is only in the `gh` steps; the GitLab token is only in the final `curl` step, and `bla` runs with a minimal environment that does not contain either token.
- The review is a comment, not a substitute for tests.

## Files

- [.github/workflows/blablador-review.yml](.github/workflows/blablador-review.yml) — reusable GitHub workflow (`workflow_call`).
- [gitlab/blablador-review.yml](gitlab/blablador-review.yml) — GitLab CI template.

## Release key

`SHA256SUMS.txt` is signed by the Blablador release key, whose public half is pinned in both the GitHub workflow and the GitLab template. When the release key is rotated, update the pinned key in both files here as well as in the release tooling a release before it signs.

## License

[MIT](LICENSE)
