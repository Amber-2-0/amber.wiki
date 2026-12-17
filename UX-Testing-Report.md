# UX Testing Report — Final (18 December)

> [!NOTE]
> **Scope:** the final state of every task from the end-of-November UX testing, compared with the [13 December report](#previous-report--13-december) below. UX tasks were tracked under [#53 Take UX Testing into account](https://github.com/Amber-2-0/amber/issues/53) on the Scrum Board. Tasks from the coaches' M2 feedback and from PR reviews are on the board but not in this report.<br>
> **Last updated:** 18 December 2026

## At a glance

All 33 tasks from UX testing that stayed in the plan are fixed.

| Fixed | In review | Not started |
|:---:|:---:|:---:|
| 33 | 0 | 0 |

- **The last P0 bug from testing is fixed:** screens no longer show text while loading that changes once loaded ([#342](https://github.com/Amber-2-0/amber/issues/342)).
- **The 4 tasks still open on 13 December are fixed:** loading text ([#342](https://github.com/Amber-2-0/amber/issues/342)), arriving in the new circle after joining one ([#316](https://github.com/Amber-2-0/amber/issues/316)), the shared people picker ([#232](https://github.com/Amber-2-0/amber/issues/232)) and the rules for centring titles ([#337](https://github.com/Amber-2-0/amber/issues/337)).
- **Dropped:** 2 tasks, both P2: picking the place by tapping on the map (#339) and a deleted caregiver becoming a Person (#340). They were dropped on 10 December.

---

## Where each task stands

Click a group to open its list. “Who” is the person who did it.

<details>
<summary><b>Fixed</b> — 33 tasks</summary>

New since 13 December:

| | Task | Now | PR | Who |
|:---:|---|---|---|---|
| **P0** | [#342](https://github.com/Amber-2-0/amber/issues/342) Screens show text while loading that changes once loaded | While a screen loads, only the parts that won't change are shown. | #467 | Mary |
| **P0** | [#316](https://github.com/Amber-2-0/amber/issues/316) Caregiver Home says which circle you're in, and switches after joining one | After joining a circle, you arrive in the new one. | #459 | Lou-Anne |
| **P1** | [#232](https://github.com/Amber-2-0/amber/issues/232) Shared people picker | Uploads and appointments use the same people picker, and appointments can have attendees. | #489, #490, #491 | Alaa |
| **P1** | [#337](https://github.com/Amber-2-0/amber/issues/337) UI conventions: add the rules for centring titles | The UI conventions say how to centre titles. | #472 | Meili |

Fixed by 13 December:

| | Task | PR | Who |
|:---:|---|---|---|
| **P0** | [#333](https://github.com/Amber-2-0/amber/issues/333) Add a picture in the add-person popup | #391 | Alaa |
| **P0** | [#287](https://github.com/Amber-2-0/amber/issues/287) Repeat an appointment (frontend) | #414, #415, #435, #438 | Viktor |
| **P0** | [#345](https://github.com/Amber-2-0/amber/issues/345) In French, use “Retour” where nothing is being cancelled | #411 | Alaa |
| **P0** | [#297](https://github.com/Amber-2-0/amber/issues/297) Refactor the caregiver Parameters screen | #394 | Meili |
| **P1** | [#336](https://github.com/Amber-2-0/amber/issues/336) Popups: keep the header visible when scrolling | #421 | Lou-Anne, Meili |
| **P0** | [#331](https://github.com/Amber-2-0/amber/issues/331) Rename “patient / caregiver / care circle” into less medical words (Alzheimer Vaud) | #375 | Meili |
| **P0** | [#332](https://github.com/Amber-2-0/amber/issues/332) Related-person buttons: long names wrap onto several lines | #388 | Camille |
| **P0** | [#282](https://github.com/Amber-2-0/amber/issues/282) Calendar popup: a day's appointments | #386, #387 | Lou-Anne |
| **P0** | [#321](https://github.com/Amber-2-0/amber/issues/321) Patient-sized popup for adding an appointment | #379 | Lou-Anne |
| **P0** | Create profile: remove the picture you just chose | #378 | Viktor |
| **P0** | [#329](https://github.com/Amber-2-0/amber/issues/329) Change the information text on Saved places | #396 | Mary |
| **P0** | [#344](https://github.com/Amber-2-0/amber/issues/344) Media card: add space between Show more / Show less and the place | #410 | Camille |
| **P1** | [#338](https://github.com/Amber-2-0/amber/issues/338) Show a pin when the patient looks up a place | #385 | Meili |
| **P1** | [#299](https://github.com/Amber-2-0/amber/issues/299) Home: “Your appointments” above the calendar, and an explanation under it | #412 | Viktor |
| **P1** | [#233](https://github.com/Amber-2-0/amber/issues/233) Shared location field for uploads and appointments | #413 | Alaa |
| **P0** | [#306](https://github.com/Amber-2-0/amber/issues/306) Upload Audio: the Add button in the add-person popup is never enabled | #374 | Lou-Anne |
| **P0** | [#267](https://github.com/Amber-2-0/amber/issues/267) Upload Text: fix related people and location | #383 | Mary |
| **P0** | [#341](https://github.com/Amber-2-0/amber/issues/341) Person page is patient-only but caregivers can open it | #357 | Camille |
| **P0** | [#343](https://github.com/Amber-2-0/amber/issues/343) Caregiver Home reloads every time you open it | #384 | Meili |
| **P0** | [#330](https://github.com/Amber-2-0/amber/issues/330) Go somewhere: move the memories to the bottom | #349 | Neha |
| **P0** | [#305](https://github.com/Amber-2-0/amber/issues/305) Show texts on a person's page | #382 | Mary |
| **P0** | Map: open texts from the media popup | #382 | Meili |
| **P0** | [#334](https://github.com/Amber-2-0/amber/issues/334) Calendar: show today in another colour or in bold | #372 | Meili |
| **P0** | [#60](https://github.com/Amber-2-0/amber/issues/60) End-to-end test: memories on the patient's map | #352 | Neha |
| **P0** | [#35](https://github.com/Amber-2-0/amber/issues/35) End-to-end test: uploading audio through data/media | #374 | Viktor |
| **P0** | [#52](https://github.com/Amber-2-0/amber/issues/52) Upload Picture: show the chosen picture | #360 | Lou-Anne |
| **P0** | [#314](https://github.com/Amber-2-0/amber/issues/314) Searching “EPFL” saves the street address | #350, #351 | Neha |
| **P0** | [#335](https://github.com/Amber-2-0/amber/issues/335) Amber shouldn't be presented as a person | #376 | Meili |
| **P1** | [#298](https://github.com/Amber-2-0/amber/issues/298) Location field: “Enter an address”, places listed under it | #348 | Neha |

</details>

---

## Previous report — 13 December

<details>
<summary>Open the 13 December report</summary>

### At a glance

Of the 33 tasks from UX testing still in the plan:

| Fixed | In review | Not started |
|:---:|:---:|:---:|
| 29 | 1 | 3 |

- **All 5 tasks that were in review on 10 December are fixed:** the picture in the add-person popup ([#333](https://github.com/Amber-2-0/amber/issues/333)), repeating an appointment ([#287](https://github.com/Amber-2-0/amber/issues/287)), “Retour” in French ([#345](https://github.com/Amber-2-0/amber/issues/345)), the caregiver Parameters screen ([#297](https://github.com/Amber-2-0/amber/issues/297)) and the popup header ([#336](https://github.com/Amber-2-0/amber/issues/336)).
- **In review:** arriving in the new circle after joining one ([#316](https://github.com/Amber-2-0/amber/issues/316), #459).
- **One P0 bug from testing is left:** text that changes once a screen has loaded ([#342](https://github.com/Amber-2-0/amber/issues/342)), now with Mary in Sprint 10.

---

### Where each task stands

Click a group to open its list. “Who” is the person doing it.

<details>
<summary><b>Fixed</b> — 29 tasks</summary>

New since 10 December:

| | Task | Now | PR | Who |
|:---:|---|---|---|---|
| **P0** | [#333](https://github.com/Amber-2-0/amber/issues/333) Add a picture in the add-person popup | A picture can be added for the new person, and it's saved with them. | #391 | Alaa |
| **P0** | [#287](https://github.com/Amber-2-0/amber/issues/287) Repeat an appointment (frontend) | Appointments can repeat, and one or all of them can be cancelled or deleted. | #414, #415, #435, #438 | Viktor |
| **P0** | [#345](https://github.com/Amber-2-0/amber/issues/345) In French, use “Retour” where nothing is being cancelled | Screens that only leave say “Retour”. | #411 | Alaa |
| **P0** | [#297](https://github.com/Amber-2-0/amber/issues/297) Refactor the caregiver Parameters screen | The Parameters screen is easier to read. | #394 | Meili |
| **P1** | [#336](https://github.com/Amber-2-0/amber/issues/336) Popups: keep the header visible when scrolling | The header stays visible when a popup scrolls. | #421 | Lou-Anne, Meili |

Fixed by 10 December:

| | Task | PR | Who |
|:---:|---|---|---|
| **P0** | [#331](https://github.com/Amber-2-0/amber/issues/331) Rename “patient / caregiver / care circle” into less medical words (Alzheimer Vaud) | #375 | Meili |
| **P0** | [#332](https://github.com/Amber-2-0/amber/issues/332) Related-person buttons: long names wrap onto several lines | #388 | Camille |
| **P0** | [#282](https://github.com/Amber-2-0/amber/issues/282) Calendar popup: a day's appointments | #386, #387 | Lou-Anne |
| **P0** | [#321](https://github.com/Amber-2-0/amber/issues/321) Patient-sized popup for adding an appointment | #379 | Lou-Anne |
| **P0** | Create profile: remove the picture you just chose | #378 | Viktor |
| **P0** | [#329](https://github.com/Amber-2-0/amber/issues/329) Change the information text on Saved places | #396 | Mary |
| **P0** | [#344](https://github.com/Amber-2-0/amber/issues/344) Media card: add space between Show more / Show less and the place | #410 | Camille |
| **P1** | [#338](https://github.com/Amber-2-0/amber/issues/338) Show a pin when the patient looks up a place | #385 | Meili |
| **P1** | [#299](https://github.com/Amber-2-0/amber/issues/299) Home: “Your appointments” above the calendar, and an explanation under it | #412 | Viktor |
| **P1** | [#233](https://github.com/Amber-2-0/amber/issues/233) Shared location field for uploads and appointments | #413 | Alaa |
| **P0** | [#306](https://github.com/Amber-2-0/amber/issues/306) Upload Audio: the Add button in the add-person popup is never enabled | #374 | Lou-Anne |
| **P0** | [#267](https://github.com/Amber-2-0/amber/issues/267) Upload Text: fix related people and location | #383 | Mary |
| **P0** | [#341](https://github.com/Amber-2-0/amber/issues/341) Person page is patient-only but caregivers can open it | #357 | Camille |
| **P0** | [#343](https://github.com/Amber-2-0/amber/issues/343) Caregiver Home reloads every time you open it | #384 | Meili |
| **P0** | [#330](https://github.com/Amber-2-0/amber/issues/330) Go somewhere: move the memories to the bottom | #349 | Neha |
| **P0** | [#305](https://github.com/Amber-2-0/amber/issues/305) Show texts on a person's page | #382 | Mary |
| **P0** | Map: open texts from the media popup | #382 | Meili |
| **P0** | [#334](https://github.com/Amber-2-0/amber/issues/334) Calendar: show today in another colour or in bold | #372 | Meili |
| **P0** | [#60](https://github.com/Amber-2-0/amber/issues/60) End-to-end test: memories on the patient's map | #352 | Neha |
| **P0** | [#35](https://github.com/Amber-2-0/amber/issues/35) End-to-end test: uploading audio through data/media | #374 | Viktor |
| **P0** | [#52](https://github.com/Amber-2-0/amber/issues/52) Upload Picture: show the chosen picture | #360 | Lou-Anne |
| **P0** | [#314](https://github.com/Amber-2-0/amber/issues/314) Searching “EPFL” saves the street address | #350, #351 | Neha |
| **P0** | [#335](https://github.com/Amber-2-0/amber/issues/335) Amber shouldn't be presented as a person | #376 | Meili |
| **P1** | [#298](https://github.com/Amber-2-0/amber/issues/298) Location field: “Enter an address”, places listed under it | #348 | Neha |

</details>

<details>
<summary><b>In review</b> — 1 task</summary>

| | Task | PR | Who |
|:---:|---|---|---|
| **P0** | [#316](https://github.com/Amber-2-0/amber/issues/316) Caregiver Home says which circle you're in, and switches after joining one | #459 | Lou-Anne |

</details>

<details>
<summary><b>Not started</b> — 3 tasks</summary>

| | Task | Sprint | Who |
|:---:|---|:---:|---|
| **P0** | [#342](https://github.com/Amber-2-0/amber/issues/342) Screens show text while loading that changes once loaded | 10 | Mary |
| **P1** | [#232](https://github.com/Amber-2-0/amber/issues/232) Shared people picker | 10 | Alaa |
| **P1** | [#337](https://github.com/Amber-2-0/amber/issues/337) UI conventions: add the rules for centring titles | 10 | Meili |

</details>

</details>

---

## Previous report — 10 December

<details>
<summary>Open the 10 December report</summary>

### At a glance

Of the 33 tasks from UX testing still in the plan:

| Fixed | In review | Not started |
|:---:|:---:|:---:|
| 24 | 5 | 4 |

- **10 more tasks are fixed since 9 December:** the less medical words ([#331](https://github.com/Amber-2-0/amber/issues/331)), long names on the related-person buttons ([#332](https://github.com/Amber-2-0/amber/issues/332)), the calendar popup ([#282](https://github.com/Amber-2-0/amber/issues/282)), the patient-sized appointment popup ([#321](https://github.com/Amber-2-0/amber/issues/321)), removing a chosen profile picture, the place pin ([#338](https://github.com/Amber-2-0/amber/issues/338)), the Saved places text ([#329](https://github.com/Amber-2-0/amber/issues/329)), the media card spacing ([#344](https://github.com/Amber-2-0/amber/issues/344)), the calendar explanation on Home ([#299](https://github.com/Amber-2-0/amber/issues/299)) and the shared location field ([#233](https://github.com/Amber-2-0/amber/issues/233)).
- **One P0 bug from testing is left:** text that changes once a screen has loaded ([#342](https://github.com/Amber-2-0/amber/issues/342)). It moved to Sprint 10 with [#316](https://github.com/Amber-2-0/amber/issues/316) and [#232](https://github.com/Amber-2-0/amber/issues/232).
- **Dropped:** #339 (pick the place by tapping on the map) and #340 (a deleted caregiver becomes a Person). Their issues were deleted.

---

### Where each task stands

Click a group to open its list. “Who” is the person doing it this sprint.

<details>
<summary><b>Fixed</b> — 24 tasks</summary>

New since 9 December:

| | Task | Now | PR | Who |
|:---:|---|---|---|---|
| **P0** | [#331](https://github.com/Amber-2-0/amber/issues/331) Rename “patient / caregiver / care circle” into less medical words (Alzheimer Vaud) | The app uses less medical words, in English and French. | #375 | Meili |
| **P0** | [#332](https://github.com/Amber-2-0/amber/issues/332) Related-person buttons: long names wrap onto several lines | Long names wrap instead of being cut. | #388 | Camille |
| **P0** | [#282](https://github.com/Amber-2-0/amber/issues/282) Calendar popup: a day's appointments | Tapping a day opens a popup with its appointments. | #386, #387 | Lou-Anne |
| **P0** | [#321](https://github.com/Amber-2-0/amber/issues/321) Patient-sized popup for adding an appointment | Adding an appointment opens a patient-sized popup. | #379 | Lou-Anne |
| **P0** | Create profile: remove the picture you just chose | The chosen picture can be removed before saving. | #378 | Viktor |
| **P0** | [#329](https://github.com/Amber-2-0/amber/issues/329) Change the information text on Saved places | The information text is changed. | #396 | Mary |
| **P0** | [#344](https://github.com/Amber-2-0/amber/issues/344) Media card: add space between Show more / Show less and the place | There's space between them. | #410 | Camille |
| **P1** | [#338](https://github.com/Amber-2-0/amber/issues/338) Show a pin when the patient looks up a place | A pin shows on the map for the place. | #385 | Meili |
| **P1** | [#299](https://github.com/Amber-2-0/amber/issues/299) Home: “Your appointments” above the calendar, and an explanation under it | Both Homes explain the calendar. | #412 | Viktor |
| **P1** | [#233](https://github.com/Amber-2-0/amber/issues/233) Shared location field for uploads and appointments | Uploads and appointments share one location field. | #413 | Alaa |

Fixed by 9 December:

| | Task | PR | Who |
|:---:|---|---|---|
| **P0** | [#306](https://github.com/Amber-2-0/amber/issues/306) Upload Audio: the Add button in the add-person popup is never enabled | #374 | Lou-Anne |
| **P0** | [#267](https://github.com/Amber-2-0/amber/issues/267) Upload Text: fix related people and location | #383 | Mary |
| **P0** | [#341](https://github.com/Amber-2-0/amber/issues/341) Person page is patient-only but caregivers can open it | #357 | Camille |
| **P0** | [#343](https://github.com/Amber-2-0/amber/issues/343) Caregiver Home reloads every time you open it | #384 | Meili |
| **P0** | [#330](https://github.com/Amber-2-0/amber/issues/330) Go somewhere: move the memories to the bottom | #349 | Neha |
| **P0** | [#305](https://github.com/Amber-2-0/amber/issues/305) Show texts on a person's page | #382 | Mary |
| **P0** | Map: open texts from the media popup | #382 | Meili |
| **P0** | [#334](https://github.com/Amber-2-0/amber/issues/334) Calendar: show today in another colour or in bold | #372 | Meili |
| **P0** | [#60](https://github.com/Amber-2-0/amber/issues/60) End-to-end test: memories on the patient's map | #352 | Neha |
| **P0** | [#35](https://github.com/Amber-2-0/amber/issues/35) End-to-end test: uploading audio through data/media | #374 | Viktor |
| **P0** | [#52](https://github.com/Amber-2-0/amber/issues/52) Upload Picture: show the chosen picture | #360 | Lou-Anne |
| **P0** | [#314](https://github.com/Amber-2-0/amber/issues/314) Searching “EPFL” saves the street address | #350, #351 | Neha |
| **P0** | [#335](https://github.com/Amber-2-0/amber/issues/335) Amber shouldn't be presented as a person | #376 | Meili |
| **P1** | [#298](https://github.com/Amber-2-0/amber/issues/298) Location field: “Enter an address”, places listed under it | #348 | Neha |

</details>

<details>
<summary><b>In review</b> — 5 tasks</summary>

| | Task | PR | Who |
|:---:|---|---|---|
| **P0** | [#333](https://github.com/Amber-2-0/amber/issues/333) Add a picture in the add-person popup | #391 | Alaa |
| **P0** | [#287](https://github.com/Amber-2-0/amber/issues/287) Repeat an appointment (frontend) | #414, #415, #435, #438 | Viktor |
| **P0** | [#345](https://github.com/Amber-2-0/amber/issues/345) In French, use “Retour” where nothing is being cancelled | #411 | Alaa |
| **P0** | [#297](https://github.com/Amber-2-0/amber/issues/297) Refactor the caregiver Parameters screen | #394 | Meili |
| **P1** | [#336](https://github.com/Amber-2-0/amber/issues/336) Popups: keep the header visible when scrolling | #421 | Lou-Anne, Meili |

</details>

<details>
<summary><b>Not started</b> — 4 tasks</summary>

| | Task | Sprint | Who |
|:---:|---|:---:|---|
| **P0** | [#342](https://github.com/Amber-2-0/amber/issues/342) Screens show text while loading that changes once loaded | 10 | Camille |
| **P0** | [#316](https://github.com/Amber-2-0/amber/issues/316) Caregiver Home says which circle you're in, and switches after joining one | 10 | Camille |
| **P1** | [#232](https://github.com/Amber-2-0/amber/issues/232) Shared people picker | 10 | Alaa |
| **P1** | [#337](https://github.com/Amber-2-0/amber/issues/337) UI conventions: add the rules for centring titles | 9 | Lou-Anne |

</details>

</details>

---

## Previous report — 9 December

<details>
<summary>Open the 9 December report</summary>

### At a glance

Of the 35 tasks from UX testing in the Sprint 9 plan:

| Fixed | In review | Not started |
|:---:|:---:|:---:|
| 14 | 9 | 12 |

- **All the P0 bugs from testing are fixed except one.** The add-person popup on Upload Audio (#306), Upload Text (#267), the person page for caregivers (#341) and Caregiver Home reloading (#343) are fixed. Text that changes once a screen has loaded (#342) isn't started yet.
- **In review:** 9 tasks have an open PR and will be marked Fixed once they're merged.

---

---

### Where each task stands

Click a group to open its list. “Who” is the person doing it this sprint.

<details>
<summary><b>Fixed</b> — 14 tasks</summary>

| | Task | Now | PR | Who |
|:---:|---|---|---|---|
| **P0** | [#306](https://github.com/Amber-2-0/amber/issues/306) Upload Audio: the Add button in the add-person popup is never enabled | It turns on once a name is filled in, and the new person is selected right away. | #374 | Lou-Anne |
| **P0** | [#267](https://github.com/Amber-2-0/amber/issues/267) Upload Text: fix related people and location | Related people and the full address are shown and saved. | #383 | Mary |
| **P0** | [#341](https://github.com/Amber-2-0/amber/issues/341) Person page is patient-only but caregivers can open it | The person page works for caregivers too. | #357 | Camille |
| **P0** | [#343](https://github.com/Amber-2-0/amber/issues/343) Caregiver Home reloads every time you open it | It keeps what it loaded. | #384 | Meili |
| **P0** | [#330](https://github.com/Amber-2-0/amber/issues/330) Go somewhere: move the memories to the bottom | Places are grouped by kind under the search, with memories at the bottom. | #349 | Neha |
| **P0** | [#305](https://github.com/Amber-2-0/amber/issues/305) Show texts on a person's page | Texts show on a person's page, with the shared story card. | #382 | Mary |
| **P0** | Map: open texts from the media popup | Texts open from the map's media popup. | #382 | Meili |
| **P0** | [#334](https://github.com/Amber-2-0/amber/issues/334) Calendar: show today in another colour or in bold | Today stands out on the calendar. | #372 | Meili |
| **P0** | [#60](https://github.com/Amber-2-0/amber/issues/60) End-to-end test: memories on the patient's map | A caregiver's memory is checked to show as a pin on the patient's map. | #352 | Neha |
| **P0** | [#35](https://github.com/Amber-2-0/amber/issues/35) End-to-end test: uploading audio through data/media | A caregiver's audio memo is checked to go through data/media. | #374 | Viktor |
| **P0** | [#52](https://github.com/Amber-2-0/amber/issues/52) Upload Picture: show the chosen picture | The chosen picture is shown on the upload screen. | #360 | Lou-Anne |
| **P0** | [#314](https://github.com/Amber-2-0/amber/issues/314) Searching “EPFL” saves the street address | Search uses Google Places, finds real places near you and saves them by name. | #350, #351 | Neha |
| **P0** | [#335](https://github.com/Amber-2-0/amber/issues/335) Amber shouldn't be presented as a person | Mentions of Amber as a person are removed. | #376 | Meili |
| **P1** | [#298](https://github.com/Amber-2-0/amber/issues/298) Location field: “Enter an address”, places listed under it | The field says “Enter an address”, and the places show in a floating list. | #348 | Neha |

</details>

<details>
<summary><b>In review</b> — 9 tasks</summary>

| | Task | PR | Who |
|:---:|---|---|---|
| **P0** | [#329](https://github.com/Amber-2-0/amber/issues/329) Change the information text on Saved places | #396 | Mary |
| **P0** | [#331](https://github.com/Amber-2-0/amber/issues/331) Rename “patient / caregiver / care circle” into less medical words (Alzheimer Vaud) | #375 | Meili |
| **P0** | [#332](https://github.com/Amber-2-0/amber/issues/332) Related-person buttons: long names wrap onto several lines | #388 | Camille |
| **P0** | [#333](https://github.com/Amber-2-0/amber/issues/333) Add a picture in the add-person popup | #364, #391 | Alaa |
| **P0** | [#282](https://github.com/Amber-2-0/amber/issues/282) Calendar popup: a day's appointments | #386, #387 | Lou-Anne |
| **P0** | [#321](https://github.com/Amber-2-0/amber/issues/321) Patient-sized popup for adding an appointment | #379 | Lou-Anne |
| **P0** | [#313](https://github.com/Amber-2-0/amber/issues/313) Create profile: remove the picture you just chose | #378 | Alaa |
| **P0** | [#297](https://github.com/Amber-2-0/amber/issues/297) Refactor the caregiver Parameters screen | #394 | Meili |
| **P1** | [#338](https://github.com/Amber-2-0/amber/issues/338) Show a pin when the patient looks up a place | #385 | Meili |

</details>

<details>
<summary><b>Not started</b> — 12 tasks</summary>

| | Task | Who |
|:---:|---|---|
| **P0** | [#342](https://github.com/Amber-2-0/amber/issues/342) Screens show text while loading that changes once loaded | Camille |
| **P0** | [#316](https://github.com/Amber-2-0/amber/issues/316) Caregiver Home says which circle you're in, and switches after joining one | Camille |
| **P0** | [#287](https://github.com/Amber-2-0/amber/issues/287) Repeat an appointment (frontend) | Viktor |
| **P0** | [#344](https://github.com/Amber-2-0/amber/issues/344) Media card: add space between Show more / Show less and the place | Camille |
| **P0** | [#345](https://github.com/Amber-2-0/amber/issues/345) In French, use “Retour” where nothing is being cancelled | Alaa |
| **P1** | [#336](https://github.com/Amber-2-0/amber/issues/336) Popups: keep the header visible when scrolling | Meili |
| **P1** | [#299](https://github.com/Amber-2-0/amber/issues/299) Home: “Your appointments” above the calendar, and an explanation under it | Viktor |
| **P1** | [#337](https://github.com/Amber-2-0/amber/issues/337) UI conventions: add the rules for centring titles | Lou-Anne |
| **P1** | [#233](https://github.com/Amber-2-0/amber/issues/233) Shared location field for uploads and appointments | Alaa |
| **P1** | [#232](https://github.com/Amber-2-0/amber/issues/232) Shared people picker | Alaa |
| **P2** | [#339](https://github.com/Amber-2-0/amber/issues/339) Upload: pick the place by tapping on the map | Meili |
| **P2** | [#340](https://github.com/Amber-2-0/amber/issues/340) A deleted caregiver account becomes a Person | Neha |

</details>

</details>

---

## Previous report — 4 December

<details>
<summary>Open the 4 December report: what we did with the M2 report, Sprint 8, and the Sprint 9 plan</summary>

### At a glance

**Sprint 8 is closed.** 9 bug fixes from the coaches’ M2 feedback are done, including all the P0 ones that were in progress (sign-out warning, centred titles, offline message).

**Sprint 9 has 42 tasks:** 7 bug fixes, 27 features (functional bug fixes) and 8 refactors. 32 of them are P0.

> [!IMPORTANT]
> **Fix first:** the P0 bugs. They leave people stuck or show the wrong thing.
>
> 1. The add-person popup on Upload Audio can't be used: its Add button is never enabled ([#306](https://github.com/ViktorJurczenko/amber/issues/306)).
> 2. Upload Text doesn't handle related people and the location right ([#267](https://github.com/ViktorJurczenko/amber/issues/267)).
> 3. Caregivers can open the person page, which was only built for the patient ([#341](https://github.com/ViktorJurczenko/amber/issues/341)).
> 4. Screens show text while loading that changes once they're loaded ([#342](https://github.com/ViktorJurczenko/amber/issues/342)).
> 5. Caregiver Home reloads every time you open it ([#343](https://github.com/ViktorJurczenko/amber/issues/343)).
> 6. Audio gets stuck or keeps playing after you leave the screen ([#263](https://github.com/ViktorJurczenko/amber/issues/263)).

| | Bug fixes | Features | Refactors |
|---|:---:|:---:|:---:|
| **P0** | 7 | 20 | 5 |
| **P1** | — | 4 | 3 |
| **P2** | — | 3 | — |

---

### Fixed since the M2 report

| Issue | Now | PR |
|---|---|---|
| Pictures can’t be zoomed | **Fixed.** Tap a picture to open it full screen and zoom. | #279 |
| Nothing on sign-in says what Amber is for; the terms line led nowhere | **Fixed.** Sign-in explains the app and links the Terms of Service and Privacy Policy. | #280 |
| “See Texts” does nothing | **Fixed.** Texts can be uploaded and read. | #5, #222, #230, #274, #275 |
| After pressing Back, a new role or name is silently ignored | **Fixed.** The form loads the saved profile and updates it. | #26 |
| The invite code can’t be copied | **Fixed.** It can be copied. | #2 |
| Create profile: name not pre-filled | **Fixed.** It’s filled from the saved profile. | #26 |
| Signing out doesn’t warn about unsent photos (P0) | **Fixed.** Signing out warns before deleting photos that weren’t sent. | #312 |
| Titles aligned differently on each screen (coaches, P0) | **Fixed.** All titles are centred with the shared top bar. | #273, #300 |
| Signing in offline sends people to Google’s error screen (coaches, P0) | **Fixed.** Amber shows its own offline message. | #324 |
| Landscape: one field fits on the upload form (N26); the patient’s photo is cropped | **No longer applies.** The app is locked to portrait. | #300 |

### Done on the Scrum Board (Sprint 8)

The bug fixes and UX tasks closed this sprint, all under [#241](https://github.com/ViktorJurczenko/amber/issues/241) Bug fixes from coaches M2:

| | Task | Who |
|:---:|---|---|
| **P0** | [#242](https://github.com/ViktorJurczenko/amber/issues/242) Warn about unsent photos on sign-out | Meili |
| **P0** | [#250](https://github.com/ViktorJurczenko/amber/issues/250) Centre all titles and block landscape | Mary |
| **P0** | [#251](https://github.com/ViktorJurczenko/amber/issues/251) Amber’s offline message instead of Google’s error screen | Alaa |
| **P0** | [#243](https://github.com/ViktorJurczenko/amber/issues/243) Navigation based directly on Firebase |Camille |
| **P0** | [#248](https://github.com/ViktorJurczenko/amber/issues/248) Say what Amber is for |Neha |
| **P0** | [#249](https://github.com/ViktorJurczenko/amber/issues/249) Terms of Service and Privacy Policy |Neha|
| **P0** | [#252](https://github.com/ViktorJurczenko/amber/issues/252) Zoom on See Picture |Neha |
| **P0** | [#253](https://github.com/ViktorJurczenko/amber/issues/253) Remove commented-out code |Lou-Anne |
| **P2** | [#262](https://github.com/ViktorJurczenko/amber/issues/262) Cache the Robolectric jars so the CI unit tests stop failing |Viktor|

---

### Sprint 9 plan (from 5 December)

Click a group to open its list. Sizes go from really small to enormous. “Who” is the person doing it this sprint.

<details>
<summary><b>Bug fixes</b> — 7 tasks · all P0</summary>

| | Task | Size | From | Who |
|:---:|---|:---:|---|---|
| **P0** | [#306](https://github.com/ViktorJurczenko/amber/issues/306) Upload Audio: the Add button in the add-person popup is never enabled | Really small | UX testing | Lou-Anne |
| **P0** | [#267](https://github.com/ViktorJurczenko/amber/issues/267) Upload Text: fix related people and location | Medium | UX testing | Mary |
| **P0** | [#341](https://github.com/ViktorJurczenko/amber/issues/341) Person page is patient-only but caregivers can open it: send caregivers through the patient navigation | Medium | UX testing | Camille |
| **P0** | [#342](https://github.com/ViktorJurczenko/amber/issues/342) Screens show text while loading that changes once loaded (e.g. the person page title) | Medium | UX testing | Camille |
| **P0** | [#343](https://github.com/ViktorJurczenko/amber/issues/343) Caregiver Home reloads every time you open it | Medium | UX testing | Meili |
| **P0** | [#263](https://github.com/ViktorJurczenko/amber/issues/263) Audio gets stuck or keeps playing after you leave the screen | Medium | PR review | Lou-Anne |
| **P0** | [#328](https://github.com/ViktorJurczenko/amber/issues/328) Onboarding profile photo fix (Viktor's comment) | ? | PR review | Viktor |

</details>

<details>
<summary><b>Features/Functional bug fixes · P0</b> — 20 tasks</summary>

| | Task | Size | From | Who |
|:---:|---|:---:|---|---|
| **P0** | [#329](https://github.com/ViktorJurczenko/amber/issues/329) Change the information text on Saved places | Really small | UX testing | Mary |
| **P0** | [#330](https://github.com/ViktorJurczenko/amber/issues/330) Go somewhere: move the memories to the bottom | Medium | UX testing | Neha |
| **P0** | [#331](https://github.com/ViktorJurczenko/amber/issues/331) Rename “patient / caregiver / care circle” into less medical words (Alzheimer Vaud) | Small | Alzheimer Vaud | Meili |
| **P0** | [#305](https://github.com/ViktorJurczenko/amber/issues/305) Show texts on a person's page (call the display-text story) | Really small / small | UX testing | Mary |
| **P0** | [#332](https://github.com/ViktorJurczenko/amber/issues/332) Related-person buttons: long names wrap onto several lines | Really small / small | UX testing | Camille |
| **P0** | [#333](https://github.com/ViktorJurczenko/amber/issues/333) Add a picture in the add-person popup | Big | UX testing | Alaa |
| **P0** | [#282](https://github.com/ViktorJurczenko/amber/issues/282) Calendar popup: a day's appointments | 2 medium + 1 small | UX testing | Lou-Anne |
| **P0** | [#334](https://github.com/ViktorJurczenko/amber/issues/334) Calendar: show today in another colour or in bold | Small | UX testing | Meili |
| **P0** | [#60](https://github.com/ViktorJurczenko/amber/issues/60) End-to-end test: memories on the patient's map | Enormous | UX testing | Neha |
| **P0** | [#35](https://github.com/ViktorJurczenko/amber/issues/35) End-to-end test: uploading audio through data/media | Medium | UX testing | Viktor |
| **P0** | [#247](https://github.com/ViktorJurczenko/amber/issues/247) Caregiver Home with no circle: show the next steps | Really small | Coaches (M2) | Camille |
| **P0** | [#260](https://github.com/ViktorJurczenko/amber/issues/260) Camera permission popup | Enormous | Coaches (M2) | Neha |
| **P0** | [#261](https://github.com/ViktorJurczenko/amber/issues/261) Errors on screen instead of 2-second toasts: one shared helper that shows a popup | Big | Coaches (M2) | Camille |
| **P0** | [#52](https://github.com/ViktorJurczenko/amber/issues/52) Upload Picture: show the chosen picture | Medium | UX testing | Lou-Anne |
| **P0** | [#321](https://github.com/ViktorJurczenko/amber/issues/321) Patient-sized popup for adding an appointment (1 of 3 parts done) | 3 small | UX testing | Lou-Anne |
| **P0** | [#313](https://github.com/ViktorJurczenko/amber/issues/313) Create profile: remove the picture you just chose (frontend, needs #333) | Small | UX testing | Alaa |
| **P0** | [#314](https://github.com/ViktorJurczenko/amber/issues/314) Searching “EPFL” saves the street address, so the memory shows “Route Cantonale, 1015 Lausanne” instead of “EPFL” | Medium | UX testing | Neha |
| **P0** | [#316](https://github.com/ViktorJurczenko/amber/issues/316) Caregiver Home says which circle you're in, and switches to the new circle after joining one | Small | UX testing | Camille |
| **P0** | [#287](https://github.com/ViktorJurczenko/amber/issues/287) Repeat an appointment (frontend) | Enormous | UX testing | Viktor |
| **P0** | Map: open texts from the media popup (call See Texts) | Really small | UX testing | Meili |

</details>

<details>
<summary><b>Features/Functional bug fixes · P1 and P2</b> — 7 tasks</summary>

| | Task | Size | From | Who |
|:---:|---|:---:|---|---|
| **P1** | [#336](https://github.com/ViktorJurczenko/amber/issues/336) Popups: keep the header (close button and title) visible when scrolling | Small | UX testing | Meili |
| **P1** | [#299](https://github.com/ViktorJurczenko/amber/issues/299) Home: “Your appointments” above the calendar, and an explanation under it (orange circle, how it works; see Figma) | Small | UX testing | Viktor |
| **P1** | [#337](https://github.com/ViktorJurczenko/amber/issues/337) UI conventions: add the rules for centring titles | Really small | UX testing | Lou-Anne |
| **P1** | [#338](https://github.com/ViktorJurczenko/amber/issues/338) Show a pin when the patient looks up a place | Small | UX testing | Meili |
| **P2** | [#257](https://github.com/ViktorJurczenko/amber/issues/257) “Saved” message after saving an appointment | Small | PR review | Camille |
| **P2** | [#339](https://github.com/ViktorJurczenko/amber/issues/339) Upload: pick the place by tapping on the map | Big | UX testing | Meili |
| **P2** | [#340](https://github.com/ViktorJurczenko/amber/issues/340) A deleted caregiver account becomes a Person, so media that mention them keep the link | Big / enormous | UX testing | Neha |

</details>

<details>
<summary><b>Refactors</b> — 8 tasks · 5 P0</summary>

| | Task | Size | From | Who |
|:---:|---|:---:|---|---|
| **P0** | [#268](https://github.com/ViktorJurczenko/amber/issues/268) Refactor the Create invitation screen (Figma first) | Big | Coaches (M2) | Mary |
| **P0** | [#335](https://github.com/ViktorJurczenko/amber/issues/335) Amber shouldn't be presented as a person: remove it from Guidance and check other places | Really small | UX testing | Meili |
| **P0** | [#344](https://github.com/ViktorJurczenko/amber/issues/344) Media card: add space between Show more / Show less and the place | Really small | UX testing | Camille |
| **P0** | [#345](https://github.com/ViktorJurczenko/amber/issues/345) In French, “Annuler” reads oddly where nothing is being cancelled; use “Retour” there | Really small / small | UX testing | Alaa |
| **P0** | [#297](https://github.com/ViktorJurczenko/amber/issues/297) Refactor the caregiver Parameters screen (Figma “IDEA - PARAMETER CAREGIVER”) | Medium | UX testing | Meili |
| **P1** | [#298](https://github.com/ViktorJurczenko/amber/issues/298) Upload Picture: places listed under the field, and “Enter an address” instead of “Another place” | Small / medium | UX testing | Neha |
| **P1** | [#233](https://github.com/ViktorJurczenko/amber/issues/233) Shared location field for uploads and appointments | Medium | UX testing | Alaa |
| **P1** | [#232](https://github.com/ViktorJurczenko/amber/issues/232) Shared people picker | Medium / big | UX testing | Alaa |

</details>

Still on the Sprint Backlog but not in this plan: [#244](https://github.com/ViktorJurczenko/amber/issues/244) Split big files and harmonise the data layer (ViktorJurczenko).

</details>
