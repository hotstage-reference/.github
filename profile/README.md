# Hotstage reference runs

[Hotstage](https://github.com/hotstage/hotstage) runs GitHub Actions workflows locally, using GitHub's official runner in one fresh virtual machine per job.

This organisation holds public forks of public repositories and runs their workflows on GitHub-hosted runners, at low volume, to measure Hotstage's parity with GitHub Actions. The results are compared with the same workflows run locally. Nothing here is used for any other purpose.

- Every repository here is a public fork, never a copy, and keeps its upstream licence.
- Runs use GitHub-hosted standard runners only.
- Runs happen in occasional, scheduled cycles, not continuously.

## Removing a fork

If you maintain an upstream repository and want its fork removed from this organisation, open an issue in [hotstage/hotstage](https://github.com/hotstage/hotstage/issues) naming the repository. We will delete the fork and leave it out of future runs.

## Trademarks

Hotstage is not affiliated with or endorsed by GitHub, Inc. GitHub and GitHub Actions are trademarks of GitHub, Inc.
