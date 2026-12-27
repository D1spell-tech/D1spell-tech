# Profile README automation

Profile repository: https://github.com/D1spell-tech/D1spell-tech

## Automatically updated statistics

The workflow at `.github/workflows/update-profile-stats.yml` refreshes all locally stored profile statistics every **2 hours** and can also be started manually from the Actions tab.

It updates:

- `profile/github-stats.svg`: GitHub statistics, including the overall rank.
- `profile-summary-card-output/tokyonight/1-repos-per-language.svg`: language distribution across owned repositories.
- `profile-summary-card-output/tokyonight/2-most-commit-language.svg`: language distribution across commit contributions, including public contributions to repositories owned by others.
- `assets/total-project-stars.json`: combined star count for `D1spell-tech/weboscope` and `D1spell-tech/androvanta`.

All three cards are generated in GitHub Actions and committed to this repository. This avoids depending on the public Vercel image endpoints for the statistics cards. The language-card action uses the built-in `GITHUB_TOKEN` and the workflow's `contents: write` permission; no separate token secret is configured.

## Profile visitors

A reliable unique-visitor counter is not available for GitHub profile README images. GitHub proxies README images through Camo, so external counter services cannot see the original visitor IP address or browser. A badge such as Komarev therefore counts image requests/page views, not unique people.

To avoid presenting page views as unique visitors, no profile-view counter is included.

## Manual update

Open the repository's **Actions** tab, select **Update profile statistics**, and choose **Run workflow** to refresh all cards and the combined project-star total immediately.


## Combined project-stars badge

The profile uses the repository-local `assets/total-project-stars.svg` image. The workflow queries the current star counts for Weboscope and AndroVanta through the GitHub API, adds them, and renders the total into the SVG. This avoids the third-party Shields.io dynamic endpoint in the README, so the badge is served directly from the profile repository like the other local SVG cards.
