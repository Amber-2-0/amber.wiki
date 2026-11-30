# UX Testing Report — 3 December

> [!NOTE]
> **Scope:** what we did with the [M2 report](https://github.com/ViktorJurczenko/amber/wiki/UX-Testing-Report/7eeb3e32f516bd899f4ba2a19f88adb514fe13cc) since 12 November, the new issues from UX testing at the end of November, and the coach feedback on M2. Everything here is tracked under [#53 Take UX Testing into account](https://github.com/ViktorJurczenko/amber/issues/53) on the Scrum Board.<br>
> **Last updated:** 3 December 2026

## At a glance

**20 open tasks** for #53 on the Scrum Board: 6 from UX testing, 8 from the coaches’ M2 feedback, 2 from PR reviews and 4 other follow-ups. They are all in Sprint 8 or 9.

> [!IMPORTANT]
> **Fix first:** the P0 tasks. They leave people stuck or hide memories.
>
> 1. A caregiver without a circle is stuck on an empty Home ([#247](https://github.com/ViktorJurczenko/amber/issues/247)).
> 2. Family members can’t see or fix what they uploaded ([#51](https://github.com/ViktorJurczenko/amber/issues/51)).
> 3. Texts don’t show on a person’s page ([#305](https://github.com/ViktorJurczenko/amber/issues/305)).
> 4. The Create invitation screen doesn’t say which circle the code is for ([#268](https://github.com/ViktorJurczenko/amber/issues/268)).
> 5. Signing in offline sends people to Google’s error screen ([#251](https://github.com/ViktorJurczenko/amber/issues/251)).

| | UX testing | Coaches (M2) | PR reviews | Other |
|---|:---:|:---:|:---:|:---:|
| **P0** · blocking or missing feature | 2 | 6 | — | — |
| **P1** · confusing flow | 4 | 2 | 1 | 2 |
| **P2** · polish | — | — | 1 | 2 |

Since 12 November, **4 issues from the M2 report are fixed**, 2 are partly fixed, 2 no longer apply and the P0 sign-out warning is in review.

---

## Fixed since the M2 report

| Issue from the M2 report | Now | PR |
|---|---|---|
| Pictures can’t be zoomed | **Fixed.** Tap a picture to open it full screen and zoom. | #279 |
| Nothing on sign-in says what Amber is for; the terms line led nowhere | **Fixed.** Sign-in explains the app and links the Terms of Service and Privacy Policy. | #280 |
| “See Texts” does nothing | **Fixed.** Texts can be uploaded and read. | #5, #222, #230 |
| After pressing Back, a new role or name is silently ignored | **Fixed.** The form loads the saved profile and updates it. | #26 |
| The invite code can’t be copied or shared | **Partly fixed.** It can be copied; sharing is still missing. | #2 |
| Create profile: name not pre-filled | **Partly fixed.** It’s filled from the saved profile, not from Google yet. | #26 |
| Landscape: one field fits on the upload form (N26); the patient’s photo is cropped | **No longer applies.** The app is locked to portrait. | #300 |
| Signing out doesn’t warn about unsent photos (P0) | **In review.** | #312 |

---

## Open tasks

Click a group to open its list.

<details>
<summary><b>From UX testing</b> — 6 tasks · 2 P0</summary>

| | Task | What it fixes | Status |
|:---:|---|---|---|
| **P0** | [#51](https://github.com/ViktorJurczenko/amber/issues/51) See and edit the memories the caregiver added | After uploading, family members never see a memory again: they can’t check it arrived, fix a wrong date or person, or remove it. A memory the patient hid shows with a red border and “Hidden by …”. | Product Backlog |
| **P0** | [#305](https://github.com/ViktorJurczenko/amber/issues/305) Show texts on a person’s page | A person’s page shows their pictures and audios but not their texts. | Sprint Backlog |
| **P1** | [#52](https://github.com/ViktorJurczenko/amber/issues/52) Show the chosen picture on Upload Picture | Only “Picture selected” shows, with no preview of the photo. | Sprint Backlog |
| **P1** | [#298](https://github.com/ViktorJurczenko/amber/issues/298) Make the location field clearer | “Another place” wasn’t understood as an address field, and the places found pushed the form down or went off screen. Applies to all three upload screens. | Sprint Backlog |
| **P1** | [#299](https://github.com/ViktorJurczenko/amber/issues/299) Say what the calendar is for on Home | The calendar sits under the greeting with no title, and testers weren’t sure what it showed. Adds “Your appointments”. | Sprint Backlog |
| **P1** | [#306](https://github.com/ViktorJurczenko/amber/issues/306) Fix the add-person popup on Upload Audio | The Add button stays greyed out after filling in the names. | Sprint Backlog |

</details>

<details>
<summary><b>From the coaches (M2)</b> — 8 tasks · 6 P0</summary>

| | Task | What it fixes | Status |
|:---:|---|---|---|
| **P0** | [#247](https://github.com/ViktorJurczenko/amber/issues/247) Next steps on the caregiver Home with no circle | A caregiver without a circle (or whose circle was deleted) stays on an empty Home. Shows “You’re not in a care circle yet” with Create and Join. | Sprint Backlog |
| **P0** | [#268](https://github.com/ViktorJurczenko/amber/issues/268) Refactor the Create invitation screen | Old-looking screen, the old codes board, and nothing says which circle the code is for. | Sprint Backlog |
| **P0** | [#242](https://github.com/ViktorJurczenko/amber/issues/242) Warn about unsent photos on sign-out | Signing out deletes photos that weren’t sent, with no warning. | In Development · MeiliV · #312 |
| **P0** | [#250](https://github.com/ViktorJurczenko/amber/issues/250) Center all titles and block landscape | Titles are aligned differently across screens, and landscape broke several layouts. | In Review · feiyang2521 · #300 merged |
| **P0** | [#251](https://github.com/ViktorJurczenko/amber/issues/251) Amber’s offline message instead of Google’s error screen | Signing in offline fails with no message (M2 report N6). Also adds an offline message to account deletion. | Sprint Backlog · Alaabrine |
| **P0** | [#244](https://github.com/ViktorJurczenko/amber/issues/244) Split big files and harmonise the data layer | The same Firebase error doesn’t always give the same message on every screen. | In Development · ViktorJurczenko |
| **P1** | [#260](https://github.com/ViktorJurczenko/amber/issues/260) Camera permission popup | The camera is opened without asking for permission, and there’s no message when it’s refused. | Sprint Backlog |
| **P1** | [#261](https://github.com/ViktorJurczenko/amber/issues/261) Show errors on screen instead of toasts | Errors are 2-second toasts and easy to miss (M2 report N13). Replaces the 20 toasts with one shared message. | Sprint Backlog |

Already done from the coaches’ list: zoom on pictures (#252), what Amber is for and the terms on sign-in (#248, #249), navigation based on Firebase (#243), removing commented-out code (#253) and fixing the CI unit tests (#262).

</details>

<details>
<summary><b>From PR reviews</b> — 2 tasks</summary>

| | Task | What it fixes | Status |
|:---:|---|---|---|
| **P1** | [#263](https://github.com/ViktorJurczenko/amber/issues/263) Audio stuck or playing after leaving the screen | A card stays on Loading after a cancelled download, and removing one audio can cancel another’s download (M2 report N9). | Sprint Backlog |
| **P2** | [#257](https://github.com/ViktorJurczenko/amber/issues/257) “Saved” message after saving an appointment | Nothing confirms the appointment was saved. | Sprint Backlog |

</details>

<details>
<summary><b>Other follow-ups</b> — 4 tasks</summary>

| | Task | What it fixes | Status |
|:---:|---|---|---|
| **P1** | [#267](https://github.com/ViktorJurczenko/amber/issues/267) Upload Text: related people and location | Circle members don’t show as chips, and choosing a place doesn’t fill in the full address. | Sprint Backlog · feiyang2521 |
| **P2** | [#297](https://github.com/ViktorJurczenko/amber/issues/297) Refactor the caregiver Parameters screen | Six buttons in one list plus an explanation at the bottom; testers found it hard to scan and missed the text. | Sprint Backlog |
| **P1** | [#313](https://github.com/ViktorJurczenko/amber/issues/313) Change or remove a photo for anyone in the circle | A profile photo can only be set once, at onboarding. | Sprint Backlog |
| **P2** | [#310](https://github.com/ViktorJurczenko/amber/issues/310) Remove a profile photo (backend) | Needed for #313. | Sprint Backlog |

</details>

---

## Still open from the M2 report, with no task yet

- Place shows the address instead of its name (e.g. EPFL).
- Later months and days of this year can be chosen on upload (the year itself now stops at this year).
- No timer or red dot while recording audio (N3; a level waveform was added), and no confirmation before deleting a recording (N5).
- No confirmation of which circle a patient joined.
- Delete account: no confirm dialog and no “Account deleted” message (N10). #251 only adds an offline message there.
- Bottom bar has no labels and inactive icons are hard to see (N15).

## Next steps

1. Finish the P0 tasks (#51, #247, #251, #268, #305) before the next test build.
2. Merge #312 so sign-out warns about unsent photos.
3. Make tasks for the M2 issues above that don’t have one yet.
4. Re-test on that build with the same task list as last time: sign in, create a circle, invite the patient, upload a photo, record a voice memo, browse as the patient.
5. Test in light mode, dark mode, large text and offline every time.
