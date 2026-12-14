# Maintaining the Hapio JavaScript SDK

This guide is for the Hapio team. Contributors outside the team should follow the [Contributing](README.md#contributing) section in the README instead.

## Repository layout

- `src/lib/` – the hand-written client (HTTP handling, errors, retries, pagination)
- `src/generated/` – files generated from the OpenAPI spec. They are committed, but never edited by hand
- `scripts/` – the generator, the consistency check and the test runner
- `test/` – unit tests, type tests (`test/types/`) and the live test (`test/live/`)

Only `src/` is published to npm (see `files` in `package.json`).

## Regenerating the client

The OpenAPI spec is a build input that only maintainers have. It is not in the repository and not published to npm. When the API changes:

1. Get `Hapio-API.v1.yaml` from the API maintainers. Put it in the repository root (it is git-ignored) or in a parent directory, or point to it with `HAPIO_SPEC=/path/to/Hapio-API.v1.yaml`
2. Regenerate and test:

   ```bash
   npm install
   npm run generate
   npm test
   npm run test:types
   npm run check
   ```

3. Commit the updated files in `src/generated/`
4. If the spec version changed, update the version mentioned in the introduction of `README.md`

`npm run check` does not regenerate anything. It only verifies that the three generated files (`operations.js`, `operations.d.ts` and `openapi.d.ts`) agree with each other, so it also works without the spec.

## Live test

`npm run test:live` runs every operation against the real API, creating and deleting its own data. It is not part of `npm test` or CI. It needs a token for a **dedicated, empty test project**, and it refuses to run if the project already contains locations, resources, services, bookings or booking groups:

```bash
HAPIO_TOKEN=<token of an empty test project> npm run test:live
```

- It sends more requests than the API allows per minute, so it relies on the `retry` option and can take a minute or more.
- It fails if a new operation is added to the spec without a step that exercises it. After a regeneration that adds operations, add steps for them in `test/live/full-cycle.test.js`.
- One step sends parallel requests for the same slot. It prints a warning, without failing, if the API accepts more than one of them.

Run it before each release.

## Releasing

The package is published to npm as `@hapio/hapio-sdk`. `publishConfig.access` is set to `public`, because scoped packages are otherwise published as private.

1. Make sure CI passes on `main` and that the live test passes
2. Bump the version (this also creates a commit and a tag):

   ```bash
   npm version patch   # or minor / major
   ```

3. Check what will be published, then publish:

   ```bash
   npm pack --dry-run
   npm publish
   ```

4. Push the commit and the tag: `git push --follow-tags`

`npm publish` runs `prepublishOnly` (unit tests, type tests and `npm run check`) and `prepack` (`npm run check`). It does not regenerate from the spec, so regenerate and commit first if the API has changed.

## CI

`.github/workflows/ci.yml` runs on pushes to `main` and on pull requests, on Node.js 20.19, 22 and 24. It runs `npm ci`, the unit tests, the type tests, `npm run check` and `npm pack --dry-run`. It does not run the live test or the generator.
