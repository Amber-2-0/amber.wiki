This page describes how the Amber team builds features with AI coding agents.
The rules agents must follow are in [`AGENTS.md`](https://github.com/Amber-2-0/amber/blob/main/AGENTS.md); the role-specific
instructions are the skills in [`.github/skills/`](https://github.com/Amber-2-0/amber/tree/main/.github/skills). This page explains
how the team uses them, first as a shared process and then member by member.

## General workflow

Coding and testing happen in the same agent session; the review runs in a fresh
one. The developer drives every step, inspects what it produced and decides what
happens next. Agents never approve or
merge a PR.

### 1. Create a new branch

- Start from an up-to-date `main`:
  ```bash
  git checkout main
  git pull
  git checkout -b feature/<short-description>
  ```
- Use the existing prefixes: `feature/` for new features, `fix/` for bug fixes,
  `refactor/` for refactoring and `chore/` for maintenance.
- Agents work directly on this branch in your checkout. They do not create their own
  branches or worktrees, switch branches, commit or push unless you ask them to.

### 2. Code

- Start a session with the **coding** skill
  ([`.github/skills/coding/SKILL.md`](https://github.com/Amber-2-0/amber/blob/main/.github/skills/coding/SKILL.md)).
- Make sure the agent reads [`AGENTS.md`](https://github.com/Amber-2-0/amber/blob/main/AGENTS.md) first: MVVM, no Firebase in ViewModels, no
  hardcoded user-visible text, attribution headers.
- The code should be modular when that helps: a part that can be reused, tested on
  its own, or read more easily goes in its own function. One clear, longer function
  is better than many tiny helpers used once. The agent uses the helpers that
  already exist before writing new ones, in the UI layer (the `*Utils.kt` files)
  and in the data layer.
- Keep the PR size in check: it varies, but it should not go beyond **500–600 lines
  of production code** (tests and docs not included). Use these numbers as targets,
  not quotas.
- The coding agent does not write tests. It returns a summary, the files it changed,
  its check results and known risks.
- Read the produced code before moving on.

### 3. Write tests with the testing agent

- In the **same** session, once you have read the code, ask the agent to write the
  tests with the **testing** skill
  ([`.github/skills/testing/SKILL.md`](https://github.com/Amber-2-0/amber/blob/main/.github/skills/testing/SKILL.md)).
- The testing agent does not change production code. It adds unit, Robolectric,
  Compose UI and instrumentation tests that assert real behavior, with mocked
  network calls.
- It creates test helpers when several tests need the same setup, fixtures or fakes.
  It reuses the helpers and fakes that already exist when they fit.
- Target: the tests must give at least **95% coverage** of the new code. For a
  substantial feature, aim for around **10 unit tests** and **2–3 or more
  integration or UI tests**. Use these numbers as targets, not quotas.
- CI sends the coverage report to SonarCloud, and the SonarCloud quality gate checks
  it. The same gate also asks for at most 3% duplicated lines in new code, an A
  rating for reliability, security and maintainability, and every security hotspot
  reviewed.
- It runs the focused tests and `./gradlew check` and reports the exact commands and
  results. Read the tests with the implementation.

### 4. Review the work done

- Start a **fresh** session with the **review-checklist** skill
  ([`.github/skills/review-checklist/SKILL.md`](https://github.com/Amber-2-0/amber/blob/main/.github/skills/review-checklist/SKILL.md)).
  A fresh session does not share the coding agent's assumptions.
- The reviewer reports `OK` or `ISSUE` for each checklist point, with evidence.
  Anything it cannot verify is an `ISSUE`, not a pass.
- Fix the issues (with the coding or testing agent as needed), then review the code
  yourself. You are responsible for what gets merged.
- Open the PR with code and tests together, filling in
  [the PR template](https://github.com/Amber-2-0/amber/blob/main/.github/PULL_REQUEST_TEMPLATE.md), including screenshots and a
  navigation video for UI changes.

### 5. Get the PR merged

- `main` is protected. A PR needs one approval, and the `CI` and `End-to-end tests`
  checks must pass.
- On a PR, the end-to-end tests only run when the PR has the `e2e` label. Without the
  label, the check is skipped. They also run every night on `main`. See
  [Testing and CI](Testing-and-CI).
- Answer every review comment. Fix the code with the agent, or explain why you
  don't change it.
- Once the PR is approved, its author usually merges it. Agents never approve or
  merge.

### Working on UI

When a change touches the UI (Compose screens, components, theme, strings), the agent
**must read [`UI_CONVENTIONS_AGENT.md`](https://github.com/Amber-2-0/amber/blob/main/UI_CONVENTIONS_AGENT.md) before writing any
code**, in addition to [`AGENTS.md`](https://github.com/Amber-2-0/amber/blob/main/AGENTS.md). Say so explicitly in the prompt, for example:

> Read `AGENTS.md` and `UI_CONVENTIONS_AGENT.md` before writing any code.

The conventions cover, among other things:

- colors only through `MaterialTheme.colorScheme` roles, never raw `Color(0xFF...)`;
- typography only through `MaterialTheme.typography`;
- no magic numbers: constants go in the `Constant.kt` files, widths are relative;
- the shared button helpers (`CaregiverButton*`, `PatientButton*`) instead of
  hand-built buttons;
- all text in `strings.xml` with its French version in `values-fr/strings.xml`.

The agent keeps following this file while it writes the tests, and the review
session reads it too when the change is UI.

## Team member workflows

Each member's own way of applying the general workflow.

### [@ViktorJurczenko](https://github.com/ViktorJurczenko)

**Planning**

1. Plan the feature with Claude Code in plan mode, then improve the plan by
   prompting until it is right.
2. Save the plan to an md file and keep it up to date as the work goes on.

**Implementing a feature**

1. Open the feature branch.
2. Ask Claude Code to write everything by following the available skills. All code
   snippets are credited, using the attribution format from `AGENTS.md`.
3. Ask Claude Code to review the code it produced.
4. Review the code myself and skim through the tests.
5. Draft the PR description and read it.
6. Open the PR.

**Reviewing PRs**

I first read the PR's code myself and write a list of the problems I find. I then ask
Claude Code to review the PR and give it that list.

The review uses a skill that captures my tone, with a specific checklist and
instructions. It writes the review to a local draft file. I read and modify the
drafted response, and only then does Claude Code post it for me.

Checklist, in this order:

- **Correctness:** logic errors, edge cases (empty, null, max size, unicode,
      timezone), off-by-one, concurrency and races, error handling and resource
      cleanup, numerical issues (overflow, precision, division by zero, units).
- **Claims vs. code:** each claim in the PR description is correct, overstated
      or not verifiable, and no claim takes credit for work that already existed.
- **Tests (main focus):** every new or changed test is read in full with its
      helpers and fakes.
  - Would it fail if the fix were reverted or the rule broken?
  - Does it exercise the path it is named after?
  - Could an assertion pass for the wrong reason (a fake replaying the last value,
    a default that happens to match, an assertion that is always true)?
  - What is missing: boundaries, failure paths, cases the description claims?
  - Can tests be grouped (shared helper, two tests about the same rule merged)?
    Never ask to split tests.
- **Security:** injection, authorization gaps, secrets, unsafe deserialization,
      path traversal, permissions in CI workflows.
- **Performance:** complexity changes, only when they matter at the real sizes
      involved.
- **Design and readability:** extracting a helper or pure function, removing
      duplication, reusing an existing helper, simpler control flow, with a short
      snippet showing the shape.

Instructions:

- **Verify before claiming:** read the full file at the PR head, run the relevant
  test classes (never the full suite, which CI runs) and work out the math. Anything
  I can't verify becomes a question, not a finding.
- **Be exact:** point to the line and explain what goes wrong and when.
- **Label each finding:** blocking, suggestion, nit, question or praise.
- **Main comment:** overall assessment, then the key problems grouped by theme,
  most important first, with a separate **Tests** section. Praise when
  something is genuinely good, never forced.
- **Inline comments:** as many as necessary, one concern each. When there would be
  around 10 or more, the most important stay inline and the rest become general
  comments in the main comment, one per pattern with one or two `file:line`
  examples.
- **Verdict:** a first review with anything to change is `REQUEST_CHANGES`; only a
  first review with nothing to change is `APPROVE`. Later rounds are `APPROVE` once
  everything is addressed, otherwise `COMMENT`.
- **Don't repeat other reviewers:** read the existing reviews and CI results first.
- **Acknowledge Claude:** the main comment ends with
  `_Drafted with the help of Claude Code_`.

### [@nehachak1](https://github.com/nehachak1)

**Claude Code memory**

Claude Code keeps a memory directory so it remembers my rules without me repeating
them:

- Each file holds one fact: a rule I gave Claude Code, with why I gave it and how to
  apply it. The rules come from the coaches' and graders' feedback, from teammates'
  reviews of my PRs, and from my own corrections when Claude Code does something
  I don't want (for example "don't run the full `./gradlew check`, CI does it").
- `MEMORY.md` is the index, with one line per note. Claude Code loads it at the
  start of every session in this project.
- When a new rule overlaps an old one, the old note is updated instead of adding a
  duplicate.
- The directory is local to my computer and not shared on the repo.

**Planning**

1. Each sprint I plan at least two code PRs of 100+ lines. Related work is grouped
   into fewer, larger PRs, but parts that can be reviewed alone (for example loading
   first, playback second) become separate PRs.
2. I ask Claude Code to draft the sprint tasks in the chat first, as short todo
   checklists ending with a "Tests:" item. It creates them on the Scrum board only
   when I say so, and never edits board items on its own.

**Implementing a feature**

1. Open the branch from `main`, with the prefix that matches the change (`feature/`,
   `fix/` or `refactor/`), chosen before the first push.
2. Ask Claude Code to write the code following [`AGENTS.md`](https://github.com/Amber-2-0/amber/blob/main/AGENTS.md) (and
   [`UI_CONVENTIONS_AGENT.md`](https://github.com/Amber-2-0/amber/blob/main/UI_CONVENTIONS_AGENT.md) for UI). Every changed file gets the attribution line,
   with my `Modified by` line last.
3. Read the code, then ask for the tests. The rules for tests:
   - every changed file gets a test, or the PR says why it has none (previews and
     defaults are not tested on their own);
   - tests that share a setup are merged so the screen is not relaunched;
   - no magic numbers: fixtures go in test helpers, limits come from the production
     constants;
   - when two checks must agree (security rules and their app mirror), one test runs
     both over every input and asserts the same answer;
   - for a busy flag, list every way the flow can end (saved, cancelled, result
     lost, app killed) and test that the flag clears on each.
4. Claude Code runs only the test classes it touched, not the full suite, which CI
   runs.
5. Fix every Sonar issue before the PR is ready. A `NOSONAR` always names the exact
   rule, or the issue is marked as a false positive or won't fix in SonarCloud.
6. When I ask, Claude Code commits with the course titles (`Fix(scope): ...`) and
   pushes to the branch.
7. Draft the PR description with the team template and read it. Inside Description,
   a feature PR has what the user gets, how it behaves, a size table, the review
   order, what's in it, and the tests per file. PR titles use the team form
   (`feature: ...`, `fix: ...`).
8. Answer review comments. Claude Code drafts the replies, short and casual, and I
   read them before posting.

**Reviewing PRs**

I use Claude Code to draft my review comments, then read and edit them before
anything is posted. A question from a reviewer on my PR is answered, not treated as
a request to change the code, and fixes on a teammate's screen go to them as a
to-do instead of being made by me.

Checklist, applied to the tests as well as the code:

- **Conventions:** every rule from past feedback, for example merged tests, no magic
  numbers, no `!!`, no count-only asserts, test names that say exactly what they
  check, every changed file tested.
- **Repeated failures:** trigger the same failure twice and check that the user
  still sees the second one.
- **Tests that can't fail:** break each new behavior on purpose and check that its
  test fails. Only new behavior or behavior that slipped through before is broken,
  not the whole suite again.
- **A bug per test:** for each test, name one concrete bug it would catch. The list
  goes in the comment only if no earlier review already gave it.
- **Shared code:** after a "share this code" fix, search the whole project for
  leftover copies.
- **Mirrors:** code that mirrors rules (Firestore or Storage rules, Cloud Function
  validation) is compared with them one condition at a time.
- **Acknowledge Claude:** code snippets Claude wrote end with
  "Code generated by Claude.", and AI help is mentioned once, in the general
  comment.

### [@LaMaier](https://github.com/LaMaier)

**Implementing a feature**

Currently, I work with Claude Code. I read everything it gives me at every step. Claude does not modify anything on GitHub; I do the commits and pushes myself.

1. I create a branch for the new code.
2. First, I describe the problem and the behavior I expect. I ask for an estimation of the number of lines. 
If this is within the number of lines expected for a PR, I tell him to implement it, while following [`AGENTS.md`](https://github.com/Amber-2-0/amber/blob/main/AGENTS.md) and [`UI_CONVENTIONS_AGENT.md`](https://github.com/Amber-2-0/amber/blob/main/UI_CONVENTIONS_AGENT.md). At this point, I tell it not to write tests yet.
If this is above, I reduce the scope of the description and repeat this until I'm satisfied. 
3. I read the code it produces. For UI changes, I also check the result in the Compose preview or directly through `MainActivity`, when possible.
If needed, I ask for changes to the design, the documentation, or the robustness of the code. I read the code again after each change.
4. Once I'm satisfied with the implementation, I ask Claude Code to review all the new code and list its potential weaknesses. I go through each one and fix those that need it.
5. I ask Claude Code to write the tests, then I read them and ask for changes if needed.
6. I open the PR and write the description myself. Then I request a review.
7. I read the review comments. If a comment is relevant, I apply it myself or ask Claude Code to apply it, depending on what it involves. If I disagree, I reply to explain why.
8. I repeat this until the PR is approved.

**Reviewing PRs**

1. I read the PR description and the scrum board. 
2. I give the description to Claude Code and ask it to review the PR. I give a clear focus on the following aspects:
- check that the code follows the conventions in the agent files.
- check that the description matches both the code and the task on the Scrum board.
- look for flaky tests, and useless or misnamed tests.
- look for unused helper functions — that should be used — or code that should be extracted. 
At the same time, I read the code myself and skim the tests.
3. I go through Claude Code's findings and add the relevant ones to my review. When a finding is unclear, I ask Claude Code to explain it and, most of the time, suggest a fix or a possible solution.
4. I write (most) of the general review comments. In all cases, I put them myself on GitHub and read them all. 
5. Once the author has addressed the review, I check myself that every comment was handled. Then I ask Claude Code to review the PR again, following the previous steps.

### [@camomille299](https://github.com/camomille299)

I work with Claude in a chat, copying the files into the conversation. I read
everything Claude gives me, at every step.

**Implementing a feature**

1. Copy all the files connected to the task: those I want to modify and those
   similar to what I want to build.
2. Copy the files that give the conventions to the agent.
3. Give all of this to Claude and tell it what I want to do: a feature, a refactor
   or a bug fix.
4. Give Claude the test classes related to these files.
   - If they don't exist yet, I ask it to create them.
   - If they exist, I ask what I have to add or modify. When there are many
     changes, I ask for the complete file so I can copy it. When there are only a
     few, I make them myself.

**Reviewing PRs**

1. Copy the PR description and all the modified code and give them to Claude.
2. Give Claude the conventions files.
3. Ask Claude to list everything that doesn't follow the conventions or should be
   changed.
4. At the same time look at the changes by myself, looking for other bug that
   Claude might have missed and if the tasks purpose was completed.
5. Add the review comments to the PR.

### [@MeiliV](https://github.com/MeiliV)

**Implementing a feature**

I run Codex in read-only mode, so I can check every change it proposes and approve
the code before it goes into my files. I read the code at every step.
Codex does not modify anything in GitHub; I write commit messages myself.

1. Tell Codex which files to read and to follow the project's [`AGENTS.md`](https://github.com/Amber-2-0/amber/blob/main/AGENTS.md) and
   [`UI_CONVENTIONS_AGENT.md`](https://github.com/Amber-2-0/amber/blob/main/UI_CONVENTIONS_AGENT.md).
2. Codex also follows its own `AGENTS.md` in which I put all the feedback received from coaches and team members.
3. Describe the task to implement.
4. Ask for the tests.
5. Ask for a Jacoco report on the coverage on new code and adapt tests depending on it.
6. Ask for the formatting and the documentation.

**Reviewing PRs**

1. Read the PR description, the associated issue on the Scrum Board.
2. Read the code by myself the first time.
3. Ask Codex to review the code and report any convention that is not followed, any change out of scope, weak or flaky tests or logical issues.
4. Skim through the comments and add them manually in GitHub.

### [@feiyang2521](https://github.com/feiyang2521)

I work in Cursor on my local checkout. The agent edits the current feature
branch in place. It does not switch branches, commit, push, open or merge a PR
unless I ask. Chat with the agent is usually in Chinese; anything I paste onto
GitHub (review comments, PR description) stays in English.

**Planning**

1. Read the issue / Scrum task and the related screens on `main` (or the open
   PR) before starting.
2. Ask Cursor for a short plan: files to touch, whether it stays under the
   PR size target, and what to test. Shrink the scope if the plan is too big.
3. Keep local-only files out of the work (`AGENTS.md`, `settings.gradle.kts`,
   `gradle/gradle-daemon-jvm.properties`, `app/google-services.json`).

**Implementing a feature**

1. Create the branch from an up-to-date `main` (`feature/`, `fix/` or
   `refactor/`), or check out an existing PR branch. Merge latest `main` into
   the branch when I switch PRs or before a push that needs it.
2. Start coding with Cursor. Tell it to read [`AGENTS.md`](https://github.com/Amber-2-0/amber/blob/main/AGENTS.md)
   first, and [`UI_CONVENTIONS_AGENT.md`](https://github.com/Amber-2-0/amber/blob/main/UI_CONVENTIONS_AGENT.md)
   when the change is UI. I got my own version of AGENTS.md to let it work with more restriction. 
3. Read the code. For UI, install the build on the emulator when the bug is
   visual (layout, empty states, error under a field) and fix from what I see.
4. Ask for tests in the same session once the code looks right. Target: new-code
   Jacoco line coverage above 95%, real behavior, no default-only tests, group
   checks for the same component. Cursor runs the focused unit tests; before a
   PR I also ask for `./gradlew ktfmtCheck`, `./gradlew check` and
   `./gradlew build` and put the results in the description.
5. Commit and push only when I say so, to **Amber-2-0**
   (`https://github.com/Amber-2-0/amber`). Fill the PR template; for UI PRs add
   before/after screenshots and a short navigation clip. Update the description
   when the branch gains merge-from-main, a CI fix, or new tests.
6. When CI fails, ask Cursor to dig the job log, fix the cause, push again, and
   update the description if the bug story changed. Do not run the Firebase
   deployer.

**Reviewing PRs**

1. Read the PR description, the linked issue, and the diff myself first.
2. Ask Cursor (fresh session when it is a full review) to:
   - run the touched unit test classes twice on the PR head;
   - put `main`'s version of each changed screen back and run the new tests
     twice (they should fail if the tests really catch the bug);
   - break each new behavior on purpose (remove the popup / wire, noop
     `onDismiss`, wrong message, wrong `isPatient`, …) and report
     **Caught** vs **Not caught**;
   - check description claims vs code (issue link / `Closes`, screenshots,
     sizes, test counts).
3. Turn that into an draft English review I can paste: short overall take, what I
   ran, Caught / Not caught, then description notes. Inline comments for the
   concrete gaps (for example a missing saved-place tap test).
4. Then I double-checked using github copilot to see if there's any bug left
5. I post the review myself. 

### [@Alaabrine](https://github.com/Alaabrine)

Along with Android Studio, I use Cursor for agentic coding.

**Implementing a feature**

1. I read and understand the specs required for a feature, as described in the scrum board. 
2. In a feature branch, I prompt Cursor in Plan mode to draft an initial plan for the feature, giving it the specs I require, along with read access to the issue itself.
3. I read and iterate over the plan until I am happy with how it is.
4. Using the plan, I have the agent generate three prompts:
   - One for producing the production code.
   - One for producing the tests for the new code.
   - One for reviewing the code.

These prompts are all asked to follow [`AGENTS.md`](https://github.com/Amber-2-0/amber/blob/main/AGENTS.md) and [`UI_CONVENTIONS_AGENT.md`](https://github.com/Amber-2-0/amber/blob/main/UI_CONVENTIONS_AGENT.md).

5. I run these three the first two prompts serially (NOT in parallel). For each of the failing tests in the produced test suite, I identify the scope of the failing test, and run a bug-fixing prompt (scoped on the test's target code) where that test's success is the acceptance criteria
6. I run the review prompt (in Ask mode), and let it run as I read the code and tests that was produced, and make adjustments as needed.
7. When I'm happy with the shape of the code, I have my agent draft a PR, which I then read (and modify if needed) and open.

**Reviewing PRs**

1. I read the issue it resolves, and the PR description. If the PR is too long to be reliably reviewed, I ask for it to be split.
2. I prompt Cursor and ask it to draft a review, telling it to fetch the PR, read its description, its related issue(s), then to flag code for me to review based on convention violations and bugs/missing functionalities.
3. In parallel, I read the code myself on the PR page and try to flag more issues. I also pull the related branch and check Previews for UI PRs.
4. Based on the code I flag, and the flags that my agent makes (that I agree with), I have inline comments drafted by Cursor, which are then placed in their corresponding place in the PR.
5. I make my review decision (Approve or Request Changes).
6. Once the contributor has addressed my comments, I check that the comments I made were addressed correctly, then iteratively repeat step 3 to 6 until I am happy with the changes.