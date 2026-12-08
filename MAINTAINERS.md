Guide for maintainers
====

This guide is intended for maintainers of this project,
i.e. anybody with direct push access to the git repository.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## Continuous integration

Continuous integration happens on a self-hosted Jenkins instance at https://ci.hibernate.org/job/.
Available CI jobs are:
- [Build and test](https://ci.hibernate.org/job/quarkus-local-cache/): runs the builds for pull requests and branches.
- [Dependency update](https://ci.hibernate.org/job/quarkus-local-cache-dependency-update/): updates the dependencies (e.g. Hibernate ORM)
to the latest snapshot version and builds the project. Tests whether there are any incompatible changes in the upcoming releases (of dependencies).

## Release

Open [Publish release or snapshot](https://github.com/hibernate/quarkus-local-cache/actions/workflows/publish.yml),
select the branch, choose **Release**, and enter the version. Select **Dry run** to rehearse the release.
Follow the link in the run summary for publishing progress. See the [shared publishing guide](https://github.com/hibernate/.github/blob/main/PUBLISHING.md) for scheduling and recovery.
