Use this checklist before publishing a new package version.

## Before Release

- Update package version in `package.json`.
- Review public exports in `src/index.ts`.
- Review hook exports in `src/hooks/index.ts`.
- Make sure new or changed APIs are documented in [Hooks Reference](Hooks-Reference).
- Update [Examples](Examples) when common usage changes.
- Update [SSR and Compatibility](SSR-and-Compatibility) if feature availability behavior changed.

## Verify

Run:

```bash
npm run typecheck
npm run build
```

Check that `dist` contains updated JavaScript and declaration files.

## Publish

Publish to npm:

```bash
npm publish
```

`prepublishOnly` runs `npm run build` before publishing.

## After Release

- Confirm that npm shows the new version.
- Confirm that the GitHub repository points to the current README.
- Update GitHub Wiki pages if documentation changed after publishing.
- Create a GitHub release if the project uses releases.

Back to [Home](Home)

