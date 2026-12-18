# HDNET prettier-config

This packages defines the strict implementation of the HDNET Code Formatting Guidelines
from the HDNET Standard Recommendations
([HSR-15](https://wiki.hdnet.de/display/OPS/HSR-15%3A+Code-Formatierung)) as npm package
using [prettier](https://prettier.io)
through a [shareable config](https://prettier.io/docs/en/configuration.html#sharing-configurations).

## Getting started

1. Install dependencies

```bash
$ npm i -D prettier @hdnet/prettier-config
```

2. Create your prettier config file (i.e. `prettier.config.js`) and extend from @hdnet/prettier-config:

```javascript
import hdnetPrettierConfig from '@hdnet/prettier-config'

export default {
  ...hdnetPrettierConfig,
}
```

## Notes

We explicitely parse .json files as JSON which differs from the behavior within prettier itself where certain files are assigned to JSON5 or JSONC.

## Contribute

To setup current node version, you can use [nvm](https://github.com/nvm-sh/nvm)
(in this project a [.nvmrc](./.nvmrc) file is maintained).

## Release

Releases are published to npm by GitHub Actions
([publish.yml](./.github/workflows/publish.yml)) via
[trusted publishing](https://docs.npmjs.com/trusted-publishers) (OIDC), no npm token is needed.

1. Bump the version via PR, e.g. `npm version <patch|minor|major> --no-git-tag-version`,
   commit as `chore(release): Release x.y.z` and merge to `main`.
2. Create a GitHub release: new tag `x.y.z` (without `v`, matching `package.json`) on `main`, then *Publish release*.
   Merging the PR alone does not publish anything.
3. Check the run in the *Actions* tab. The new version shows up on
   [npm](https://www.npmjs.com/package/@hdnet/prettier-config) with a provenance badge.

If the run fails, fix it on `main`, delete the release and tag and create them again:
a release always runs the workflow from its tagged commit, re-running does not pick up fixes.

The trusted publisher is configured on npmjs.com (package *Settings* → *Trusted Publisher*):
organization `HDNET`, repository `prettier-config`, workflow `publish.yml`.
Publishing requires npm >= 11.5.1, which is why the workflow uses Node 24.
