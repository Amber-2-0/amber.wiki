This page explains how to run each kind of test on your computer, and what each GitHub workflow does. The commands are the ones CI runs, in `.github/workflows/`.

For what a good test looks like, see the [testing skill](https://github.com/Amber-2-0/amber/blob/main/.github/skills/testing/SKILL.md) and `AGENTS.md`.

## Before you start

- You need `app/google-services.json` (see [Home](Home#local-firebase-configuration)).
- For the tests that use the Firebase emulators, install the Firebase CLI. CI uses version 15.30.1:
  ```bash
  npm install --global firebase-tools@15.30.1
  ```
- For the Cloud Functions, you need Node 22.

## Run the tests

### Unit and Robolectric tests

```bash
./gradlew check
```

This is what `AGENTS.md` asks you to run. To run a single test class:

```bash
./gradlew testDebugUnitTest --tests '*SavedPlacesViewModelTest'
```

### Security rules tests on the emulators

The emulator tests for the Firestore and Storage rules skip themselves when no emulator is running. To run them, start the emulators around the Gradle command, as CI does:

```bash
firebase emulators:exec --only firestore,storage './gradlew check'
```

To run a single class:

```bash
firebase emulators:exec --only firestore "./gradlew :app:testDebugUnitTest --tests '*FirestoreSecurityRulesEmulatorTest'"
```

### Tests on a device

Start an Android emulator first. CI uses API 34 with Google APIs. Some tests talk to the Firebase emulators at `10.0.2.2`, the address of your computer as seen from an Android emulator, so a physical phone can't run them.

```bash
firebase emulators:exec --project demo-amber --only auth,firestore,functions './gradlew connectedCheck -Pandroid.testInstrumentationRunnerArguments.notPackage=com.github.se.amber.e2e'
```

The tests that need the Firebase emulators skip themselves when they are not running. CI adds `-Pandroid.testInstrumentationRunnerArguments.requireFirebaseEmulators=true`, so a missing emulator makes them fail instead of skip.

### End-to-end tests

The end-to-end tests are in `app/src/androidTest/.../e2e/`. They drive the real screens against the Firebase emulators, on the fake `demo-amber` project. Start an Android emulator first.

```bash
firebase emulators:exec --project demo-amber --only auth,firestore,functions,storage './gradlew connectedDebugAndroidTest -Pandroid.testInstrumentationRunnerArguments.package=com.github.se.amber.e2e -Pandroid.testInstrumentationRunnerArguments.requireFirebaseEmulators=true'
```

### Cloud Functions tests

```bash
npm ci --prefix functions
npm test --prefix functions
```

The tests are in `functions/test/`. They use fakes, not the emulators.

### Formatting and coverage

- `./gradlew ktfmtFormat` formats the Kotlin code. CI runs `./gradlew ktfmtCheck` and fails on unformatted code.
- `./gradlew jacocoTestReport` builds the coverage report that CI sends to SonarCloud.

## What CI checks

| Workflow | When it runs | What it does |
|---|---|---|
| `ci.yml` (check `CI`) | Each push to a PR, and each push to `main` | Checks the formatting, builds the app, runs the Functions tests, the tests on a device, and the unit and rules tests. Then it sends the coverage to SonarCloud. |
| `e2e.yml` (check `End-to-end tests`) | On a PR with the `e2e` label, every night on `main`, and by hand | Runs the end-to-end tests on the Firebase emulators. On a PR without the label, the check is skipped. |
| `deploy-firestore-rules.yml` | When a push to `main` changes the Firestore rules or indexes, and by hand | Deploys the Firestore rules and indexes to the real project. |
| `deploy-functions.yml` | When a push to `main` changes `functions/` (not its tests), and by hand | Deploys the Cloud Functions. They carry `functions/storage.rules`, which new circles' buckets get (existing buckets: see below). |
| `sprint-release.yml` | On the sprint dates, and by hand | Builds the release APK and publishes a GitHub release with a changelog. |

If a deploy fails, fix the cause and re-run the workflow from the Actions tab; don't deploy from a laptop. The functions deploy reads the functions' secrets (`ROUTES_API_KEY`, `PLACES_API_KEY`), so its service account needs Secret Manager Viewer, and the functions' runtime account (`<project-number>-compute@developer.gserviceaccount.com`) needs Secret Manager Secret Accessor, both for the whole project.

To merge a PR, `main` requires one approval and the `CI` and `End-to-end tests` checks.

The SonarCloud quality gate checks the new code: at least 95% coverage, at most 3% duplicated lines, an A rating for reliability, security and maintainability, and every security hotspot reviewed.

A change to `functions/storage.rules` ships with the functions, and the buckets of new circles get it. Nothing in CI updates the buckets of existing circles: they keep their old rules until someone runs `node scripts/refreshFamilyBucketRules.js` from `functions/` (see [How the Code Works](How-the-Code-Works#one-storage-bucket-per-care-circle)).
