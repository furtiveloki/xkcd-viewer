# AGENTS.md

Instructions for AI coding assistants working in this repository (Claude Code, Copilot, Cursor, Codex and others). People: see `README.md` and `CONTRIBUTING.md`.

## What this project is

`xkcdviewerPlugin`: a Logitech/Loupedeck hardware plugin (MX Creative Console, Loupedeck CT/Live) that shows the current xkcd comic split across the device's keys, with navigation keys beside it. It's built on the Logi Actions SDK in C#/.NET 10. The primary target is the MX Creative Keypad; see `docs/ai/product.md`. The folder lays itself out per device from the `DeviceType` the SDK passes in (keypad 3×3, Live S 5×3, CT 4×3), and assumes **3×3 for any other device**. These and the other folder behaviours were confirmed on hardware; see "Hardware facts" in `product.md` before changing the layout.

Release history: `CHANGELOG.md`. What is still to check on hardware: "Hardware test checklist" and "Still open" in `docs/ai/product.md`.

## Commands

Run from the repo root. Paths in `<...>` are placeholders.

| Task | Command | Side effects |
| --- | --- | --- |
| Build | `dotnet build xkcdviewerPlugin.sln` | Writes `xkcdviewerPlugin.link` into the Logi Plugin Service `Plugins` folder and asks the service to reload `xkcdviewer`, so the device runs this build |
| Safe build and test | `dotnet test tests/xkcdviewerPlugin.Tests/xkcdviewerPlugin.Tests.csproj -p:PluginDir=<scratch-dir>/pluginlink/` | Writes the `.link` file into the scratch folder instead; the reload request is still sent, which is harmless |
| Compile only | `dotnet msbuild src/xkcdviewerPlugin/xkcdviewerPlugin.csproj -restore -t:Compile -p:Configuration=Debug -p:SolutionDir=<repo root>/` | None |
| Test | `dotnet test` | Same as Build: the test project references the plugin project, so it builds it |
| Coverage | add `--collect:"XPlat Code Coverage"` to a test command | As above |
| Clean | `dotnet clean xkcdviewerPlugin.sln` | Also deletes the `.link` file, so the service falls back to the installed copy |
| Lint and analysis | Analyzers and the root `.editorconfig` run in the build (`EnforceCodeStyleInBuild`); Markdown: `rumdl check .` | As for the build; `rumdl` has none |
| Warnings as errors, as CI | add `-p:TreatWarningsAsErrors=true` to a build | As for the build |
| Dependency audit | `dotnet list xkcdviewerPlugin.sln package --vulnerable --include-transitive` | None |
| Secret scan | `gitleaks git --redact` | None |
| Hooks (once per clone) | `git config core.hooksPath .githooks` | None |
| Package | `dotnet tool restore`, then `dotnet logiplugintool pack ./bin/Release ./xkcdviewer_<file version>.lplug4` | None outside the repo |
| Verify a package | `dotnet logiplugintool verify <package>.lplug4`, and `metadata <package>.lplug4` to see what was parsed | None |

Details:

- **A build takes over the device.** Every build of the plugin project, including the one `dotnet test` does, points the Logi Plugin Service at that build's output and reloads it. A build in a second clone or worktree takes over the device too. Agents and parallel work use the safe build above.
- **A rebuild that didn't take effect.** The service sometimes refuses the reload. The first line of `%LOCALAPPDATA%\Logi\LogiPluginService\Logs\plugin_logs\xkcdviewer.log` then reads `Cannot load plugin from '...' because plugin 'xkcdviewer' is already loaded`, and the old code keeps running and writing to the same log, so the log looks fresh while the behaviour is stale. Check that line and the DLL's timestamp before debugging new code, then reload with `loupedeck:plugin/xkcdviewer/reload` or restart the Logi Plugin Service from Logi Options+. Don't kill `LogiPluginService.exe` without asking: it drives all of the user's Logitech devices.
- LogiPluginTool is a local tool pinned in `.config/dotnet-tools.json`, the same version CI uses.
- VS Code tasks in `.vscode/tasks.json` run the same commands, and the "Attach to Logi Plugin Service" launch configuration debugs the running plugin.
- More detail on the build, what it enforces and packaging: `docs/ai/tech.md`.

## Must follow

<!-- Shared by every project that uses this template. Keep this block as it is; add project rules in the next section. -->

- **Commits:** Conventional Commits (`type(scope): description`; types feat, fix, refactor, test, docs, chore, build, ci; `!` for breaking changes), explaining why, not just what. One logical change per commit, with the build and tests green. The `commit-msg` hook checks the format.
- **Where work goes:** people, and AI sessions a person is watching, commit to `main` (unless "Branch strategy" below says otherwise). Autonomous agents with no one reviewing each step work on a short-lived `agent/<topic>` branch (in its own worktree when local), open a PR and stop. They never merge their own PR or push to `main`.
- **Tests first** for new logic and bug fixes: a failing test, then the code. Never delete or weaken a test to make it pass. Keep logic out of I/O, UI and framework code so it can be tested.
- **Zero warnings:** the build, analysers and lint run with warnings as errors.
- **Secrets:** never commit secrets, tokens, keys or personal data. The `pre-commit` hook runs gitleaks.
- **External input and APIs:** treat all external input as untrusted. Don't write an external API call or data model from memory: check it against the docs, a vendored spec or a real response.
- **Markdown** must pass `rumdl check .`: blank lines around headings, lists and code blocks; no bare URLs; generics such as `List<T>` in backticks; ordered lists that increment.
- **GitHub Actions:** pin every action to a commit SHA; a top-level `permissions: contents: read`; wider scopes only on the job that needs them.
- **Ask first** before breaking changes, new dependencies, schema or API changes, deleting code, authentication, cryptography, data storage, new network calls, or permission changes.
- **Docs:** when behaviour, architecture, dependencies or commands change, update the docs below in the same commit.

## Project rules

- **Never rename the folder and command classes or their namespace** (`ComicFolder`, `LatestComicFolder`, `RandomComicFolder`, `NewComicCommand` in `src/xkcdviewerPlugin/Actions/`): users' placed buttons are stored by those names.
- **"xkcd" is always lowercase**, in prose, file names, package names and code identifiers alike (`xkcdviewerPlugin`, `IxkcdClient`), never `Xkcd` or `XKCD`. See "The xkcd Name" in `docs/ai/guidelines.md`.
- **Warnings:** the local build reports warnings but doesn't fail on them; CI builds with `TreatWarningsAsErrors=true`. Keep the build at zero warnings: a new one is a defect to fix.
- **Code style:** follow `docs/ai/guidelines.md`. The root `.editorconfig` asks for BCL type names (`String`, not `string`), `var` where the type is apparent, `this.` qualification, `_camelCase` private fields and Allman braces. The build reports most of these but **not** BCL type names or field naming, so check those yourself (`docs/ai/tech.md`).
- **Test scope:** all new business logic needs tests (`docs/ai/test-coverage.md`). SDK glue in `src/xkcdviewerPlugin/Actions/` is exempt; the pure logic inside it is not.
- **xkcd's API:** comic data comes from `https://xkcd.com/info.0.json` (latest) and `https://xkcd.com/{num}/info.0.json`. Fetch a real response and check field names and types before writing a model. Every field is untrusted input, and only `xkcd.com` and `imgs.xkcd.com` are ever requested or opened (`docs/ai/secure-coding.md`, enforced in `xkcdUrls`).
- **Check layout changes on hardware:** tests can't catch how the device draws or pages keys.
- **`PluginApi.dll`** is a reference-only, Logitech-proprietary dependency, installed with Logi Plugin Service: never commit or ship it.

## Where to look

Read these when the task needs them, not all up front.

| When you are | Read |
| --- | --- |
| Getting oriented | `docs/ai/product.md` (what it does, devices, layout, v1 scope, hardware risks) and `docs/ai/structure.md` (layout, layering, patterns) |
| Writing code | `docs/ai/guidelines.md` (style, the xkcd name, service and command patterns, testing patterns) |
| Touching network, files or input from xkcd | `docs/ai/secure-coding.md` |
| Adding or changing tests | `docs/ai/test-coverage.md` |
| Changing dependencies, build, tooling or CI | `docs/ai/tech.md` |
| Releasing | `docs/ai/release-process.md` (releases are published by CI from a `vX.Y.Z` tag) |
| Writing SDK code (commands, folders, rendering, lifecycle, haptics) | The `logi-sdk` skill (from the `logi-actions-sdk` plugin), then this project's notes: `docs/ai/sdk-quick-reference.md` (including known device gotchas), `image-rendering-simplified.md`, `icon-update-patterns.md` and `adjustable-command-pattern.md` |
| Splitting a growing class | `docs/ai/refactoring-patterns.md` |

## Docs that must change with the code

<!-- docs-sync and pr-checker read this table. -->

| Doc | Must change when |
| --- | --- |
| `README.md` | Features, devices, setup or commands users see change |
| `CHANGELOG.md` | Any user-visible change (under Unreleased) |
| `AGENTS.md` | Commands, rules or layout change |
| `docs/ai/product.md` | Scope, device layouts or hardware facts change, or a hardware check is done |
| `docs/ai/structure.md` | A file, folder, class or layer is added, moved, renamed or removed; its layout tree must match the real `src/` tree |
| `docs/ai/guidelines.md` | The change introduces a pattern other code should follow, or breaks one described there |
| `docs/ai/secure-coding.md`, `SECURITY.md` | What is requested, opened, stored or validated changes |
| `docs/ai/tech.md` | A dependency, version, build command, analyzer setting or CI step changes |
| `docs/ai/test-coverage.md` | The testing policy, test layout or test patterns change |
| `docs/ai/release-process.md` | Release steps or `release.yml` change |
| `EULA.md` | What the plugin sends, stores or opens changes |
| `docs/adr/` | A decision that is hard to reverse, or chosen over a real alternative, is made or changed (new ADR; never rewrite an accepted one) |

## CI

- `.github/workflows/build.yml` ("Build and test"), check `build-and-test`: Release build with warnings as errors, the tests, the NuGet vulnerability check, pack, `logiplugintool verify` and the package check. This is the check that proves the tests passed.
- `.github/workflows/codeql.yml`, checks `Analyze (csharp)` and `Analyze (actions)`: on pushes and PRs to `main`, and weekly.
- `.github/workflows/secret-scan.yml` ("Secret scan"), check `gitleaks`: scans the whole git history with a pinned gitleaks binary whose SHA-256 is checked. Dependabot doesn't update it: bump `GITLEAKS_VERSION` and `GITLEAKS_SHA256` together.
- `.github/workflows/markdown-lint.yml`, check `rumdl`: only on pushes and PRs that change a `.md` file.
- `.github/workflows/release.yml`: runs on `v*` tags only, after every check on the tagged commit passed.
