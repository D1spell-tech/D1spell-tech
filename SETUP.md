# Profile README automation

Profile repository: https://github.com/D1spell-tech/D1spell-tech

## Automatically updated statistics

The workflow at `.github/workflows/update-profile-stats.yml` updates these assets:

- `profile/github-stats.svg`: a locally stored GitHub Stats card, including the overall rank. It is generated daily and when the profile README or workflow changes.
- `assets/total-project-stars.json`: the combined star count for the two projects highlighted on the profile: `D1spell-tech/weboscope` and `D1spell-tech/droid-tune`. Shields.io renders this JSON as one badge.

The two language cards in the README continue to use GitHub Profile Summary Cards:

- `repos-per-language`: language distribution in repositories.
- `most-commit-language`: language distribution across commit contributions.

## Profile visitors

A reliable unique-visitor counter is not available for GitHub profile README images. GitHub proxies README images through Camo, so external counter services cannot see the original visitor IP address or browser. A badge such as Komarev therefore counts image requests/page views, not unique people.

To avoid presenting page views as unique visitors, no profile-view counter is included.

## Manual update

Open the repository's **Actions** tab, select **Update profile statistics**, and choose **Run workflow** to refresh the cards and project-star total manually.
