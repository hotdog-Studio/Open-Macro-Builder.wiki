How Jenkins builds, tests and releases Open Macro Builder: the stages of the `Jenkinsfile` in order, the agent each one runs on, what makes each one fail, and how SonarQube fits in. [Testing](Testing) describes the suites the stages run, and [Releasing](Releasing) describes what a green build of `develop` publishes.

## The pipeline at a glance

The pipeline is the [`Jenkinsfile`](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/Jenkinsfile), a scripted pipeline: one `node { try { stages } catch { } finally { notifyNtfy() } }`. Every branch runs the stages up to the quality gate. Only `develop` goes on to package the desktop app, build the images and release.

```mermaid
flowchart TD
    subgraph linux["Default Linux agent"]
        A[Checkout] --> B[Version]
        B --> C[Validate config]
        C --> D[Script tests]
        D --> E[Configurator install, lint, test, browser test, build]
    end
    subgraph win["Windows agent: windows-x64"]
        F[Windows Tests: Pester suite]
    end
    subgraph desk["Windows agent with a desktop: windows-desktop"]
        G[Windows Integration Tests] --> H[Windows End-to-End] --> I[Windows Configurator Tests]
    end
    E --> F --> G
    I --> J[SonarQube Analysis] --> K[Quality Gate]
    K --> L{develop?}
    L -- yes --> M[Desktop App on windows-x64] --> N[Container Images, arm64 tried on linux-arm64] --> O[Release]
    L -- no --> P[Cleanup]
    O --> P
```

| Agent label | What the stages need from it |
| --- | --- |
| none (the pipeline's default Linux node) | Node, Git, Docker. The Linux stages, SonarQube, the image build and the release run here. |
| `windows-x64` | Windows PowerShell 5.1, Pester 6.2.0 or newer installed for all users, AutoHotkey v2, Node and Git. It runs the Pester suite on every branch and packages the desktop app on `develop`. |
| `windows-desktop` | What `windows-x64` needs, plus a real, logged-in desktop that the build takes over for a few minutes, Python on `PATH`, and a way out to the npm registry, the Electron download and Playwright's Chromium download. It runs the Integration tests, the end-to-end test and the configurator's tests on every branch. One machine may carry both Windows labels. |
| `linux-arm64` | Docker. It starts the arm64 image on `develop`. |

The labels can be renamed with the globals `OMB_WINDOWS_LABEL`, `OMB_WINDOWS_DESKTOP_LABEL` and `OMB_ARM64_LABEL` (see [The globals](#the-globals)).

## How a stage fails

Four helpers at the top of the `Jenkinsfile` give the stages their behaviour:

- `runGated(cmd)` runs a shell command under `catchError(buildResult: 'FAILURE', stageResult: 'FAILURE')`, so a failing command marks the build failed but lets the stage go on to publish its report. The next line, `stopIfFailed(what)`, then stops the pipeline with `error` when the build result is `FAILURE`. That is why a red test stage still shows its JUnit report.
- `onAgent(label, minutes, body)` runs `body` on an agent with that label and gives the wait for the agent and the work `minutes` together. It returns `false` when no such agent took the work in time. A stage never falls back to another machine. The calling stage then marks the build UNSTABLE (`unstable "... (no '<label>' agent)"`), which is not a failure: the pipeline goes on, but a `develop` build that is UNSTABLE releases nothing. A failure of the work itself is thrown on and fails the build.
- `checkoutIntoWorkspace()` is how every Windows stage starts. It removes the workspace and checks the build out. When a program an earlier build left working in the workspace keeps Windows from removing the folder, it says so and checks out into the held folder, then runs `git clean -ffdx` so that nothing left there (an old result file) passes for this build's.
- `green()` is true while the build result is empty or `SUCCESS`: nothing failed and nothing was skipped.

So there are three outcomes. **FAILURE** is a test, a lint, a build step or a clean-up that failed. **UNSTABLE** is an agent that did not take the work in time, a missing credential or a failed push to the second registry. **ABORTED** is a timeout the quality gate hits when SonarQube's webhook is not set up (see [the quality gate](#11-sonarqube-quality-gate)). The pipeline also uses `properties([disableConcurrentBuilds()])`, so two builds of the job never run together.

`notifyNtfy()` runs in the final `finally`. It posts to the topic URL in `OMB_NTFY_URL` for any build that is not green (FAILURE, UNSTABLE or ABORTED, with a lower priority for UNSTABLE), and for the first green build after one. A healthy pipeline stays silent. With no URL or no credential it writes a log line and never fails the build.

## The stages, in order

Every stage below is in the `Jenkinsfile` under the name in bold.

### 1. Checkout

On the default Linux node. `deleteDir()`, then `checkout scm`. The result (`scmVars`) gives `GIT_COMMIT`, which names the images and their labels later.

### 2. Version

On the default Linux node.

1. Fetches the `v*` tags with the job's own checkout credential, because the checkout does not promise tags. With no credential visible to the pipeline it says so, relies on the tags the checkout brought, and no tag will be pushed.
2. Runs `node scripts/ci-version.mjs` and requires digits and dots (`MAJOR.MINOR.PATCH`). It sets `APP_VERSION` for later stages and `line` (`MAJOR.MINOR`) for SonarQube and the image tags.
3. Runs `node scripts/ci-release.mjs --check`. Exit 0 means this branch releases (`develop` is the only one that does); exit 3 means it does not; any other exit code fails the stage.
4. On a releasing branch it runs `node scripts/ci-release.mjs changelog`, which exits 5 with a reason when `CHANGELOG.md` has no heading `## <version> - <date>` for this build's version or has entries left under **Unreleased** ([Releasing](Releasing#the-changelog)). The stage then fails with that reason, before anything else runs, and the build takes no number.
5. On a releasing branch it names the build `#<number> v<version>`.

**Fails when:** `ci-version.mjs` prints no version, `ci-release.mjs --check` exits with anything but 0 or 3, or the changelog check fails on `develop`.

### 3. Validate config

On the default Linux node. `node scripts/validate-config.mjs config.json`, with the output written to `results/validate-config.txt` and archived. It checks `config.json`'s structure, its icon folders and that every action is a command defined in both versions. **Fails when** the validator exits 1.

### 4. Run Script Tests and Report Script Tests

On the default Linux node. `node --test` over `scripts/*.test.mjs`, with three reporters: `spec` for the log, JUnit for Jenkins (`results/node/test-results.xml`) and `lcov` (`coverage/lcov.info`) for SonarQube, using `--experimental-test-coverage`. The second stage publishes the JUnit file. **Fails when** a test fails.

### 5. Configurator Install, Lint, Test, Browser Test and Build

Five stages on the default Linux node, in `configurator/`:

| Stage | Command | Notes |
| --- | --- | --- |
| **Configurator Install** | `npm ci` | The Linux agent never starts Electron and nothing here downloads its binary: `npm ci` does not (the `electron` package has no install script), and the binary is fetched only when something requires the `electron` module or runs `install-electron`. Nothing on Linux does: the unit tests mock the module, and the desktop-app suite runs only in the Windows configurator stage. |
| **Configurator Lint** | `npm run lint` | ESLint. |
| **Configurator Test** | `npx vitest run --coverage` | JUnit to `results/configurator/junit.xml`, lcov to `coverage/configurator/lcov.info` (set in `configurator/vite.config.ts`). |
| **Configurator Browser Test** | `npx playwright install chromium`, then `npx vitest run --config vitest.browser.config.ts --coverage` | The app in headless Chromium. JUnit to `results/configurator/browser-junit.xml`, lcov to `coverage/configurator-browser/lcov.info`. Skipped, with a log line, when the global `OMB_SKIP_BROWSER_TESTS` is set. Chromium needs system libraries: an agent without them fails here with Playwright's list of what is missing. Install them once, as root, with `npx playwright install-deps chromium`, or set `OMB_SKIP_BROWSER_TESTS` until then. |
| **Configurator Build** | `npm run build` | The type check and the production build. |

**Fails when** `npm ci`, the lint, a test or the build fails.

### 6. Windows Tests

On `windows-x64`, every branch, 45 minutes for the wait and the run together. Starts with `checkoutIntoWorkspace()`, runs `powershell -NoProfile -ExecutionPolicy Bypass -File powershell\tests\run.ps1 -Ci` (the Pester suite, without its Integration tests), publishes `results/pester/test-results.xml` and archives `results/pester/coverage.xml`, then removes the workspace with `cleanWs`.

That run also measures how much of the PowerShell version's code (`powershell\lib`, `powershell\commands`, `powershell\config.ps1`) the suite executes. The build's console shows a line `Covered N% / 75%. ... analyzed Commands in ... Files.` (75 is Pester's default target; nothing fails on it), and the JaCoCo file `results/pester/coverage.xml` is archived with the build. When coverage was first measured, in builds #3 and #4 of the branch `feat/1.0.7` (26 November 2026), the suite measured 85.15% of 2,323 commands in 30 files (the console line read `Covered 85.15% / 75%. 2,323 analyzed Commands in 30 Files.`). Every change to the PowerShell version's code moves that figure, so the console line of a build, or its archived `coverage.xml`, gives the figure for the code that build ran; one well below 85% is worth a look. SonarQube cannot read PowerShell, so this figure is not part of its gate.

**Fails when** a Pester test fails (the exit code of `run.ps1` is the count of failed tests), or `run.ps1` stops before any test because Pester 6.2.0 or newer is missing. **UNSTABLE when** no `windows-x64` agent took the work in 45 minutes.

### 7. Windows Integration Tests

On `windows-desktop`, every branch, 45 minutes. `run.ps1 -Ci -Integration` runs only the tests tagged `Integration`: real windows, real key events, the real default playback device. They need a logged-in desktop, which is why the Windows Tests stage leaves them out. JUnit goes to `results/pester/integration-results.xml`. The desktop is shared and nothing else may use it meanwhile, which is why this stage and the end-to-end stage run one after the other. **Fails when** an Integration test fails. **UNSTABLE when** no agent took the work.

### 8. Windows End-to-End

On `windows-desktop`, every branch, 45 minutes for the wait and the run together (the test's own limit is 20 minutes). The stage:

1. checks out into the workspace (`checkoutIntoWorkspace()`);
2. runs the test's clean-up first, `run.ps1 -EndToEndCleanup -EarlierBuilds`, which ends what an earlier build left working in the workspace and prints each process; what it cleared does not fail this build, but a clean-up that could not do everything does;
3. runs `run.ps1 -Ci -EndToEnd` and publishes `results/pester/end-to-end-results.xml`;
4. in a `finally`, runs the clean-up again (`run.ps1 -EndToEndCleanup`), whatever happened, then removes the workspace.

An abort or a timeout ends the test's process tree, which is why the stage runs the test's own clean-up before and after. The clean-up exits 1 when it could not do everything, and that marks the build failed, as a failed test does. [The end-to-end test](Testing#the-end-to-end-test) describes what the clean-up touches. **Fails when** an end-to-end case fails, or either clean-up fails. **UNSTABLE when** no agent took the work.

When cases fail with "The stand-in '...' could not be made the active window; in front is ...", a window that is not the test's keeps the front, and on the CI agent that is most often a dialog that something else left on its shared desktop. Look at the agent's desktop, and close what is in front, before you look at the code: from 2026-11-21 to 2026-11-25 a Windows Security question that another project's tests raised there failed the end-to-end stage of every branch until the machine was restarted.

### 9. Windows Configurator Tests

On `windows-desktop`, every branch, 60 minutes. It runs the configurator's three Vitest suites with the Electron binary, so the cases that skip themselves off Windows run here. No coverage is collected: SonarQube keeps the Linux figures.

1. `checkoutIntoWorkspace()`, then in `configurator/`: `npm ci`; `npx --no install-electron`, which downloads the Electron binary or finds it in the agent user's cache and does nothing; a check for `node_modules\electron\dist\electron.exe`; and `npx playwright install chromium`. Both downloads go through the agent user's own caches (`%LOCALAPPDATA%\electron\Cache` and `%LOCALAPPDATA%\ms-playwright`), so the next build finds them.
2. If the install worked, the three suites run one after the other, each under its own `catchError`, so a red one does not hide the next: the unit tests (`windows-junit.xml`), the browser tests (`windows-browser-junit.xml`) and the desktop-app tests (`vitest.electron.config.ts`, `electron-junit.xml`, with `OMB_REQUIRE_ELECTRON=1`).
3. In a `finally`, a PowerShell step lists every process that runs from the workspace or from Playwright's browser folder, stops it, waits two seconds and lists again. What it could not stop fails the step.

The install prints `the Electron binary is in place` when `install-electron` succeeded, and stops with `the Electron binary could not be downloaded` when the download failed, or `the Electron binary is missing after install-electron`. `OMB_REQUIRE_ELECTRON=1` makes the desktop-app suite fail in place of skipping itself when the agent has no Electron binary or no display. The `catchError` calls use `catchInterruptions: false`: an abort or the stage's timeout is not caught, so the suites after it do not start, the clean-up in `finally` still runs, and the build ends as Jenkins ends an aborted or timed-out build.

What the suites listen on stays on loopback (Vite's server for the browser tests, the inspector and debugging ports of Playwright's Electron launch). **Fails when** the install fails, a suite fails or the clean-up could not stop a process. **UNSTABLE when** no agent took the work.

### 10. SonarQube Analysis

On the default Linux node. Runs the tool `SonarScanner` inside `withSonarQubeEnv()`, with `-Dsonar.projectVersion=<MAJOR.MINOR>`: SonarQube's new-code window starts again at each new `MAJOR.MINOR`, which should be when the maintainer moves the version and not every build. `OMB_SONAR_PROJECT_KEY` overrides `sonar.projectKey`. The scanner reads [`sonar-project.properties`](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/sonar-project.properties) ([below](#sonarqube)). **Fails when** the scanner fails.

### 11. SonarQube Quality Gate

Waits up to 2 minutes for the gate (`waitForQualityGate()`) and fails with `Quality gate failed: <status>` unless the status is `OK`. The SonarQube webhook must point at the Jenkins controller's `/sonarqube-webhook/` path, or the wait runs to its timeout and the build ends ABORTED.

### 12. Desktop App

`develop` only (a branch that does not release prints `Skipping the desktop app` and the stage does nothing). On `windows-x64`, 45 minutes. It checks out, then runs `npm ci`, `npm version %APP_VERSION% --no-git-tag-version --allow-same-version` (the version goes into the workspace's `package.json` and nothing is committed) and `npm run dist`, and stashes `configurator/release/*.exe`. The `npm ci` here fetches no Electron; electron-builder fetches the one it packs. **Fails when** a command fails. **UNSTABLE when** no agent took the work (`nothing is released`).

### 13. Container Images

`develop` only, on the default Linux node. For each of `amd64` and `arm64` it runs `docker buildx build --platform linux/<arch>` with `--build-arg APP_VERSION=<version>` and the `org.opencontainers.image.version` and `.revision` labels, as `omb-build:<first 8 characters of the commit>-<arch>`. The page is built once (the `Dockerfile`'s build stage runs on this machine) and copied onto each architecture's web server, so the arm64 image needs no emulation and no build on the arm64 agent. [`docker/smoke.sh`](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/docker/smoke.sh) then starts the amd64 image and asks it for the page ([Docker](Docker) says what the check does).

The arm64 image runs only on arm64, so it travels to that agent as a file (`docker save`, a stash, `docker load`). On `linux-arm64`, with 20 minutes, the same smoke check runs with the expected machine `aarch64`; the image and the workspace are removed afterwards.

**Fails when** a build or a smoke check fails. **UNSTABLE when** no `linux-arm64` agent took the work in 20 minutes (`nothing is released`).

### 14. Release

Runs the same on every branch but acts only on a green `develop` build. It tells which case it is by printing one of: `no release for branch '<name>'`, `Skipping release: the build result is <result>` (so any UNSTABLE earlier stage stops a release), or an UNSTABLE for a missing checkout credential or a missing GitHub credential. Before anything is tagged it looks for the GitHub credential (the id `omb-github` unless `OMB_GITHUB_CREDENTIALS_ID` says otherwise), so a number is taken only by a build that can publish under it. Then, in this order:

1. **The tag.** `node scripts/ci-release.mjs tag` with `VERSION` set: creates `v<version>` on `HEAD` and pushes it with the checkout credential. A tag already on this commit is a rebuild and is pushed again; one on another commit exits 4 and fails the stage. It unstashes the `.exe` files.
2. **The images.** Logs in to ghcr.io (the login lives in a folder of its own that is removed on exit), tags and pushes `<image>:<version>-amd64` and `<image>:<version>-arm64`, then `docker buildx imagetools create` makes `<image>:<version>`, `<image>:<MAJOR.MINOR>` and `<image>:latest`, each naming both architectures.
3. **The GitHub release.** `node scripts/ci-release.mjs github configurator/release/*.exe` publishes the release of `v<version>` with the two `.exe` files and `SHA256SUMS.txt`. It is last, so when it shows up, everything it names is there.
4. **The second registry**, only when `OMB_REGISTRY` is set. Pushes the amd64 image as `<version>` and then `latest` (`latest` last, since it is the tag a host that follows the registry watches). Each push has five minutes. A failure here leaves the build UNSTABLE and takes nothing back: the release is already out.

**Fails when** the tag step, the image push or the GitHub release fails. If a later step fails, run the build again: it finds the tag on the commit and carries on, replacing whatever was already published under that number.

### 15. Cleanup

Always the last stage when the pipeline gets there. Removes the images this job made, under their local names (`omb-build`), their published names and the second registry's name, and no others. Then `cleanWs` with `notFailBuild: true`.

## The globals

All are optional. They are set as Jenkins globals, are prefixed `OMB_` so that nothing leaks between jobs on a shared controller, and are listed in the `Jenkinsfile` header.

| Global | What it does |
| --- | --- |
| `OMB_NTFY_URL` | The ntfy topic URL for build notifications. None are sent when unset. |
| `OMB_SONAR_PROJECT_KEY` | Overrides `sonar.projectKey` from `sonar-project.properties`. |
| `OMB_WINDOWS_LABEL` | Label of the Windows agent (default `windows-x64`). |
| `OMB_WINDOWS_DESKTOP_LABEL` | Label of the Windows agent with a real, logged-in desktop (default `windows-desktop`). |
| `OMB_SKIP_BROWSER_TESTS` | Set to anything to skip the Configurator Browser Test stage, for an agent that lacks the system libraries headless Chromium needs. |
| `OMB_ARM64_LABEL` | Label of the arm64 agent (default `linux-arm64`). |
| `OMB_IMAGE` | Where the images are published (default `ghcr.io/hotdog-studio/open-macro-builder`). |
| `OMB_REGISTRY` | `host[:port]` of a second, private registry that also gets the `linux/amd64` image of every release, as `<version>` and `latest`. It must take a push without a login. None when unset. |
| `OMB_REGISTRY_REPO` | The repository there (default `hotdogstudio/open-macro-builder`). |
| `OMB_GITHUB_CREDENTIALS_ID` | Id of the GitHub credential (default `omb-github`). |
| `OMB_GIT_CREDENTIALS_ID` | Id of the SSH key that pushes the release tag, for when the pipeline may not read the job's own checkout credential (`scm.userRemoteConfigs`). |

Credentials the pipeline reads: a Secret text credential with the ntfy access token, and a Username with password credential (`omb-github`) holding a GitHub user and a token that may write this repository's contents (releases) and write packages (ghcr.io). Without the second, a `develop` build ends UNSTABLE and publishes nothing. [Releasing](Releasing#what-jenkins-needs) lists what Jenkins needs for a release.

## What every suite covers, and what does not run

Every suite runs in CI. What still does not run there is a test that skips itself for want of something the agent lacks: above all the conditional end-to-end cases, which run only on a desktop that has what they need, and a Pester test that skips itself in the same way, such as the one of the default playback device on a machine without one. In the first build of 1.0.7, on the Windows agent with a desktop, four end-to-end cases did not run, in each of the two macropads: `NextScreen` and `PreviousScreen` (the agent has no second monitor), `OpenPowershell` (the agent's own console is a PowerShell window that is not the test's) and `OpenCalculator (second press while it starts)` (the second press never came while the first Calculator window was still kept off the screen). Those are facts of that agent, not of every machine; [the end-to-end test](Testing#the-end-to-end-test) says what each conditional case needs. The end-to-end stage's log ends with the list of cases that did not run, with the reason, and the JUnit reports of the other stages mark each skipped test.

## SonarQube

[`sonar-project.properties`](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/sonar-project.properties) carries the project settings. The `SonarQube Analysis` stage supplies the server address and the token through `withSonarQubeEnv()`; the file holds only what the scanner reads from the checkout. The project key is `hotdog-Studio_open-macro-builder`. The first analysis creates the project if the Jenkins token may create projects; otherwise create it in SonarQube first.

| Setting | What it says |
| --- | --- |
| `sonar.sources` | `scripts`, `configurator/src`, `configurator/electron`, `configurator/scripts`, `powershell`, `ahk` and `config.json`. |
| What is analysed in full | The validator and the other scripts (JavaScript), the configurator (TypeScript) and its build scripts (JavaScript). SonarQube has no analyser for PowerShell or AutoHotkey, so `powershell/` and `ahk/` get only its text and secrets checks; their real tests run in the Windows Tests stage. The C# under `powershell/lib/cs` would need the SonarScanner for .NET and an MSBuild project, so it is left out (`**/*.cs` is excluded). |
| `sonar.exclusions` | Dependencies, `results/`, `coverage/`, `.scannerwork/`, `img/`, `qmk/`, `docs/`, the configurator's build folders (`dist`, `dist-electron`, `release`), `powershell/tests`, `ahk/tests`, and every test file (they are indexed only through `sonar.tests`). |
| `sonar.tests` and `sonar.test.inclusions` | `scripts/**/*.test.mjs`, `configurator/**/*.test.ts(x)`, `configurator/**/*.test.mjs`, `configurator/test/**`, `powershell/tests/**` and `ahk/tests/**`. A folder may sit in both lists: test files are excluded from sources and picked out here, so no file is indexed twice. |
| `sonar.javascript.lcov.reportPaths` | `coverage/lcov.info` (script tests), `coverage/configurator/lcov.info` (unit tests) and `coverage/configurator-browser/lcov.info` (browser tests). The three come from the Linux stages. |
| `sonar.coverage.exclusions` | `configurator/scripts/build-electron.mjs` (one call to esbuild) and `configurator/scripts/make-icon.mjs` (drives headless Chromium to draw the icons, and holds about 60 lines of `.ico` file-format code, `bitmapEntry` and `icoFile`, that no test reaches). They are analysed but not counted in coverage. The others (`starter.mjs`, `starter-history.mjs`, `run-electron.mjs`) count. |
| `sonar.projectVersion` | `1.0` in the file; the stage overrides it with the build's `MAJOR.MINOR`. When the maintainer moves `MAJOR.MINOR` ([Releasing](Releasing#the-version-number)), change it here too. |

### A local scan

To scan on your own machine against the same server and gate as Jenkins:

1. Put the credentials in `.env.sonar` at the repository root, which git ignores: `SONAR_HOST_URL=https://<sonarqube-host>/` and `SONAR_TOKEN=<token>`.
2. Load them into the environment and run `sonar-scanner` with `-Dsonar.qualitygate.wait=true`.

Never put `sonar.token` in `sonar-project.properties`: the file is committed.

## The Jenkins job

The job is a multibranch pipeline defined in [`ci/jenkins-job.xml`](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/ci/jenkins-job.xml). It checks out over SSH, discovers branches and tags, and scans for new commits every 2 minutes, so it needs no GitHub webhook. To create it, or update it after editing the XML, put `JENKINS_URL` and `JENKINS_CREDENTIALS_ID` (the id of an SSH key credential in Jenkins that can read the repository) in `local/ci/jenkins.env`, which git ignores, and run:

```
JENKINS_USER=<user> JENKINS_TOKEN=<api token> sh ci/create-jenkins-job.sh
```

[`ci/create-jenkins-job.sh`](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/ci/create-jenkins-job.sh) creates the job or updates it when it exists, then starts a branch scan so the first build runs at once. The job is named `open-macro-builder` unless `JOB_NAME` says otherwise. An API token is best; a password works too, using a CSRF crumb. The credentials are read from the environment and passed to `curl` on standard input, never written to disk or shown in the process list.

## Changing the pipeline

### Adding a stage

1. Put the stage in the `Jenkinsfile` where its inputs exist. Follow the pattern of a neighbour: the Linux stages use `runGated(...)`, then `stopIfFailed('...')`; a Windows stage wraps its work in `onAgent(label, minutes) { try { checkoutIntoWorkspace(); ... } finally { cleanWs(notFailBuild: true) } }`, calls `unstable ...` when `onAgent` returns false, and ends with `stopIfFailed('...')`.
2. Have the stage write JUnit XML under `results/` and publish it with `junit testResults: ..., skipPublishingChecks: true, allowEmptyResults: true`, so a red run still shows its report.
3. If a stage gives SonarQube coverage, write an lcov file under `coverage/` and add its path to `sonar.javascript.lcov.reportPaths`.
4. A stage on a Windows agent that leaves processes behind needs a clean-up in a `finally`, as the end-to-end and configurator stages have.
5. Update the header comment of the `Jenkinsfile` (its `STAGES, in order` paragraph) and this page.

### Finding out why a build failed

1. Open the build's **Console Output** and find the first line that names a stage failing. The `stopIfFailed` line (which ends `stopping pipeline`) comes after the failure, which is above it.
2. For a test stage, open the published JUnit report: it names the test.
3. For an end-to-end failure, read the block starting `The state at the failure, read before the clean-up let go of any key:` ([Testing](Testing#the-end-to-end-test) says what each line is).
4. For an UNSTABLE build, read the line that says which agent did not take the work, or which credential is missing.
