# Redfield Weather contributor guide

Keep the Functions API, SPA and AppHost configuration aligned. Use WSLc for local Azurite. Keep
WeatherLink credentials in user secrets.

## Verification

Build with `dotnet build RedfieldWeather.slnx -c Release -warnaserror`. Use apphost/README.md for
the local stack. Validate the Functions and static site publish steps separately. Deployments use
path-specific workflows on main.

## Pull requests

Use a branch named `work/<description>` and target `main`. Dependabot may use its own branches. Keep
documentation and tests with the change. Run
`npx --yes markdownlint-cli2@0.25.0 "**/*.md" ".github/**/*.md"` before submitting. Wait for all
required checks and resolve review conversations. Leave merges, tags and production releases to the
maintainer and configured automation.
