# aas-core3.2-typescript

Manipulate, verify and de/serialize Asset Administration Shells based on the version 3.2 of the meta-model.

aas-core3.2-typescript is part of the [Eclipse AAS Core Works](https://projects.eclipse.org/projects/dt.aascw) project.

The SDK is not available yet. The npm package [@aas-core-works/aas-core3.2-typescript] is a placeholder.

[@aas-core-works/aas-core3.2-typescript]: https://www.npmjs.com/package/@aas-core-works/aas-core3.2-typescript

Please see the [Changelog](CHANGELOG.md) for the list of changes between versions.

## Contributing

Before your contribution can be accepted, you must electronically sign the [Eclipse Contributor Agreement (ECA)].
To do so, create an [Eclipse Foundation account] with the same email address you use for your git commits, and sign the ECA from your account page.
The `eclipsefdn/eca` check on each pull request verifies this.

Do not report vulnerabilities through public issues; see [SECURITY.md](SECURITY.md).

[Eclipse Contributor Agreement (ECA)]: https://www.eclipse.org/legal/ECA.php
[Eclipse Foundation account]: https://accounts.eclipse.org/user/register

## Releasing

Create a GitHub release with a v-prefixed semantic version tag, for example v1.2.3 or v1.2.3-rc.1.
The publish workflow derives the package version from the tag, publishes to npm through trusted publishing with provenance, and commits the updated package.json and package-lock.json back to main.
