DF Designer is organized into a monorepo, managed with [pnpm workspaces](https://pnpm.io/workspaces).

> _Why not yarn?_
>
> PNPM is disk space efficient and installs faster if you have the packages cached (most of which you probably do, if you use PNPM). Other than that, there is nothing it can't do that yarn can.

Packages:
 - `extension` - The actual VSCode extension
 - `editor` - React app, which renders the DF Designer's main interface
 - `df-parser-server` - Python server for parsing and updating DFF scripts
 - `shared-types` - Shared TS declarations (shared between the editor and the extension)
 - `utils` - Utility scripts, mostly for interacting with Python from the NodeJS world

Scripts folder:
 - `install.mjs` - Checks the environment and installs Python dev dependencies (currently commented out, as there are none)
 - `buildExtension.mjs` - Build the extension as VSIX file
 - `utils.mjs` - Various scripting utilities

GitHub Actions Workflows:
 - `nightly` - build and upload a nightly build of the extension for testing
