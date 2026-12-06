This page explains how Amber's code is organised, and the parts that are hard to follow from the code alone. It describes the code on `main`.

The classes named here have detailed KDoc. Read it before changing them.

## Where things live

| Path | What it holds |
|---|---|
| `app/src/main/java/com/github/se/amber/ui/` | Composables and their ViewModels, one folder per screen or feature. `ui/navigation/` holds the routes and the bottom bar. `ui/theme/` holds the colors and the `Constant.kt` sizes. `ui/utils/` holds shared helpers, among them `UiText`. |
| `app/src/main/java/com/github/se/amber/model/` | The data classes (`CareCircle`, `UserProfile`, `MediaItem`, `Appointment`, …) and some repository interfaces. |
| `app/src/main/java/com/github/se/amber/data/` | The repositories: everything that talks to Firebase, the disk and Android services. One folder per area (`circle/`, `media/`, `invitation/`, `appointment/`, …). |
| `app/src/main/java/com/github/se/amber/MainActivity.kt` | The navigation graph. |
| `app/src/main/res/values/strings.xml` and `values-fr/strings.xml` | All user-visible text, in English and in French. |
| `app/src/test/` | Unit and Robolectric tests, including the security rules tests. |
| `app/src/androidTest/` | Tests on a device or an emulator. `e2e/` holds the end-to-end tests. |
| `firebase/firestore/` | The Firestore security rules and indexes. |
| `functions/` | The Cloud Functions (`src/`), their tests (`test/`), and the Storage security rules (`storage.rules`). |
| `scripts/` | The script that builds the Firestore rules coverage report for SonarCloud. |
| `.github/workflows/` | CI, deploys and releases. See [Testing and CI](Testing-and-CI). |
| `.github/skills/` | The agent skills. See [Agentic Workflow](Agentic-Workflow). |
| `firebase.json` | The Firebase config, with the emulator ports. |

## How a ViewModel gets its data

We use MVVM. A composable renders the state of its ViewModel. The ViewModel calls repositories. Only repositories in `data/` talk to Firebase.

Each repository has a provider, for example `SavedPlacesRepositoryProvider`. The provider builds the Firebase implementation on first use, and keeps that single instance. A ViewModel takes its repositories as constructor parameters, with the provider's instance as the default:

```kotlin
class SavedPlacesViewModel(
    placesRepositoryOverride: SavedPlacesRepository? = null,
    ...
) : ViewModel() {
  private val placesRepository =
      placesRepositoryOverride ?: SavedPlacesRepositoryProvider.default.repository
```

The app uses the defaults. Tests pass fakes instead. Never use a provider's default instance in a test.

`MediaRepositoryProvider` is an `object` rather than a class. The media layer has a file cache and an outbox on disk, and only one instance may use each folder.

## Users, roles and care circles

- **A user** is a Firebase Auth account with a profile at `users/{uid}` (`UserProfile`). The profile has a role: `CAREGIVER` or `PATIENT`. A user without a profile goes through onboarding.
- **A care circle** is a patient and everyone around them, at `careCircles/{circleId}` (`CareCircle`). A caregiver creates it. The patient joins later with an invitation code.
- **Membership** is stored in two places: The circle lists its members in `CareCircle.memberIds` and each user lists their circles in `UserProfile.circleIds`. For Firestore, a user is a member only when both lists agree. `circleIds` lets the app find a user's circles with one read of their profile. Both lists are updated together, when a circle is created and when an invitation is redeemed.
- **People without an account** are entries of `CareCircle.people` (`Person`). Media can name them, like members.
- **The active circle:** a user can belong to several circles. `ActiveCircleRepository` remembers on the phone which one they are looking at.

## Invitations

A caregiver creates an invitation (`invitations/{code}`). It has a short code, an expiry time and the circle it opens. The code is the document id, so looking it up is one read.

The app never writes membership itself. It calls the `redeemInvitation` Cloud Function with the code. The function checks the invitation and the user's profile. Then, in one transaction, it marks the invitation as used, adds the user to `memberIds` (and to `patientId` for a patient), and adds the circle to the user's `circleIds`. Calling it again with one's own code returns the same result, so the app can retry safely. Failures come back with a `details.reason` that the app maps to a message.

## One Storage bucket per care circle

Each circle stores its files in its own Cloud Storage bucket.

1. When a circle document is created, the `provisionCareCircleBucket` Cloud Function runs. It creates a private bucket named `amber-family-<hash>`, links it to Firebase Storage, and releases `functions/storage.rules` on it.
2. It then writes the bucket name into `CareCircle.storageBucket`.
3. Until then `storageBucket` is empty, and `CareCircle.hasStorageBucket` is false. No file can be stored or read yet. The app must handle this short wait.
4. The app opens a circle's bucket with `CircleStorageProvider.forCircle(circle)`.

Files live at `careCircles/{circleId}/media/{file}` (media) and `careCircles/{circleId}/people/{personId}/{file}` (profile photos). The Storage rules allow JPEG, PNG and M4A files up to 25 MB, for members of the circle whose bucket it is.

Things to know:

- The Firebase emulators can't create buckets. In the emulator, the function does nothing and `storageBucket` stays empty. Tests that store files give their circle a bucket themselves.
- A bucket only receives the Storage rules when it is created. The rules file is deployed with the functions, so only new circles get a change to it. After changing `functions/storage.rules`, run `node scripts/refreshFamilyBucketRules.js` from `functions/` to update the existing buckets.

## Media

A media is a picture, an audio memo or a text. It has two parts:

- its metadata in Firestore, at `careCircles/{circleId}/media/{mediaId}` (`MediaItem`): author, date, place, people, `storagePath`, status;
- its file in the circle's bucket, at `storagePath`. A text has no file, and its `storagePath` is empty.

**Status.** `MediaStatus` is `PENDING`, `APPROVED` or `REJECTED`. The patient only sees `APPROVED` media. Moderation doesn't exist yet, so new media are `APPROVED` for now.

**Sending.** Adding a media never waits for the network:

1. `MediaOutbox` saves the media on the phone, in the app's files folder. It is kept across restarts, as it may be the only copy.
2. `MediaSendWorkerScheduler` schedules a WorkManager job (`MediaSendWorker`) for it. The job only runs with a connection, even after the app was closed.
3. Each run makes one attempt: upload the file, then write the Firestore document. A failure that may go away is retried, with waits starting at 30 seconds and doubling up to 5 hours.
4. After 10 failed attempts in a row, or a failure that retrying can't fix, the media is `FAILED`. The user can then retry or discard it.

The outbox entry goes from `WAITING` to `SENDING`, and is removed once the media is in Firebase. ViewModels see the unsent media through `MediaRepository.observeOutbox`.

**Reading.** `MediaFileCache` keeps downloaded files on the phone, so media already seen can be shown offline. It deletes the least recently used files past its size limit.

## Text in the UI

ViewModels have no `Context`, so they can't read a string resource. They expose a `@StringRes Int` or a `UiText`, and the composable turns it into text. `UiText.Resource` takes arguments, and `UiText.Plural` handles plurals. See [UI Conventions › Text and translation](UI-Conventions#text-and-translation).

## Security rules and their copy in the app

The Firestore rules (`firebase/firestore/firestore.rules`) repeat some of the app's validation. For example, `isValidPlace` must agree with `Place.isValidToSave()`, and `isValidAppointment` with the appointment's `validationError()`. The rules comments name the Kotlin function they mirror.

If you change one side, change the other in the same PR. The rules are tested in two ways:

- `FirestoreSecurityRulesTest` runs fast, without the emulator, on a Kotlin copy of the rules logic (its `FakeFirestore`);
- `FirestoreSecurityRulesEmulatorTest` and `StorageSecurityRulesEmulatorTest` run against the real rules files on the Firebase emulators.

Some rules tests use the same inputs as the app's validation tests, so both sides are checked on the same cases.

## Account deletion

Deleting an account is done by the `deleteAccount` Cloud Function. It needs a recent sign-in. The function is written so that each step can run again, and the app simply retries after a failure.

In short, it first marks the profile, so no invitation can be redeemed during the deletion. It deletes the user's invitations. In each circle, it deletes the user's media, files, stories and appointments, and removes the user from what others made. It deletes a circle and its bucket when the user was its last member. Finally it deletes the profile and the Auth account. The full order is in the KDoc of `deleteAccount` in `functions/src/deleteAccount.js`.

On the phone, `FirebaseAccountDeletionRepository` saves a marker before calling the function, in case the app dies before the answer. On success, it clears the local data and restarts the app.

## Appointment reminders

Reminders are local notifications. No server sends them.

- The phone has a single `AlarmManager` timer (`ReminderTimer`). When it goes off, `AppointmentReminderReceiver` runs `AppointmentReminderCheck`.
- The check reads the appointments of every circle of the user, shows the reminders due since the last check, and sets the timer again: for the next reminder, or for 6 hours later.
- The check also runs after the phone restarts, after an app update, and after each appointment saved on the phone (`ReminderCheckingAppointmentRepository`).

## Guidance and walking routes

The patient can be guided on foot to a destination: an appointment's place, a saved place, the place of a memory, or a search result (`Destination`). The route comes from the `getWalkingRoute` Cloud Function, which calls the Google Routes API. The API key stays on the server. The function limits how many routes each user can ask for per day, since each call is billed. The app keeps the last route on the phone (`RouteFile`), so guidance still works when the function can't be reached.
