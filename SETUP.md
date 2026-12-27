# Profile README setup

The profile repository already exists: https://github.com/D1spell-tech/D1spell-tech

Copy these files into its default branch:

- Replace the existing `README.md` with this draft.
- Add `README.ru.md`.
- Add `assets/profile-banner.png`.

No GitHub Actions workflow or personal access token is required for the selected hosted counters and cards:

- Profile views: Komarev Profile Views Counter.
- Project stars: Shields.io GitHub Stars badges.
- Overall stats/rank: github-readme-stats.
- Repository and commit language cards: GitHub Profile Summary Cards.

The hosted GitHub Profile Summary Cards API aggregates up to its top 100 repositories by stars. Its current documentation describes `most-commit-language` as a commit-language card and supports repositories owned by other users in its exclusion list, so it is suitable as a lightweight view of public commit contributions. If the account later grows beyond that coverage or exact completeness becomes important, move card generation into GitHub Actions using the project's own token-based workflow.

The Profile Views Counter counts image requests/page hits, not unique visitors. All external badge/card images are third-party hosted services and may be cached, rate-limited or temporarily unavailable.

No changes have been pushed to GitHub by preparing this draft.
