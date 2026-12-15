Guide for maintainers
====

This guide is intended for maintainers of this project,
i.e. anybody with direct push access to the git repository.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## Continuous integration

The [CI workflow](https://github.com/hibernate/quarkus-local-cache/actions/workflows/ci.yml) builds and tests pull requests and branch pushes.

## Release

Open [Publish release or snapshot](https://github.com/hibernate/quarkus-local-cache/actions/workflows/publish.yml),
select the branch, choose **Release**, and enter the version. Select **Dry run** to rehearse the release.
Follow the link in the run summary for publishing progress. See the [shared publishing guide](https://github.com/hibernate/.github/blob/main/PUBLISHING.md) for scheduling and recovery.
