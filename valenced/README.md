# Valenced themes

Based on [valenced-plugin-template](https://github.com/Valenced/valenced-plugin-template). Each folder in `themes/` is one theme: `manifest.json`, `tsconfig.json`, `js/index.ts` and an optional `assets/` folder.

Bump `version` in the theme's `manifest.json` for every change. Pushing to `main` builds any version that isn't published yet.

Build locally: `bun install`, then `./gradlew packageAllPlugins`. It needs a GitHub token with `read:packages` (`GITHUB_TOKEN` or `GitHubPackagesPassword`).
