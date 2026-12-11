# Welcome to the Amber Wiki!

> We use a [Private Drive](https://drive.google.com/drive/u/2/folders/0AJO2sggYLG_kUk9PVA) for our meeting notes and organization.  
> The wiki contains the general conventions.

---

## New to the project?

Read these pages in this order:

1. This page: setup, naming, PR rules and agent rules.
2. [Agentic Workflow](Agentic-Workflow): how we build, test and review a feature with agents.
3. [How the Code Works](How-the-Code-Works): where things live, and the parts of the code that are hard to follow.
4. [Testing and CI](Testing-and-CI): how to run each kind of test, and what CI checks.
5. [UI Conventions](UI-Conventions): the rules for screens, theme and text.

---

## Local Firebase Configuration

To run and test Amber with Firebase services, each developer needs the Amber Firebase configuration file.

1. Downloadable file: Home page of Drive folder (please let us know if the link isn't working!)
2. Save it locally at: `app/google-services.json`
3. Sync Gradle and run the app.

> **Note:** If Google Sign-In fails after installing the file, verify with a project administrator that the SHA-1 certificate for the local debug signing key is registered in Firebase.

---

## Design & Resources

- **Figma Workspace:** [Amber M3 Design](https://www.figma.com/design/wHW7M7HObl4S22BM02lFiK/M1?node-id=0-1&p=f&t=PSaTUMAZ0ytHzksK-0)

---

## Conventions for Names and Review

- **Branch Naming:** Follow the [ToolsMint "Git Branch Naming Conventions" guide](https://www.toolsmint.com/learn/git-branch-naming-conventions).
- **Commit Messages:** Follow the [SWENT "CommitMessages" convention](https://github.com/swent-epfl/public/blob/main/bootcamp/docs/CommitMessages.md).
- **Pull Request (PR) Rules:**
  - Follow our standard [GitMore Pull Request Template](https://gitmore.io/blog/pull-request-template). Every PR fills in [our PR template](#default-pull-request-template), as `AGENTS.md` requires.
  - **Comprehensive Description:** Write a thorough summary of the feature or fix. Avoid brief or single-line descriptions; explain what was changed, why, and how to verify it.
  - **Visual Media Requirements:**
    - Attach a **screenshot** of the relevant screen(s).
    - Attach a **screen recording video** demonstrating the navigation and interaction flow.
  - **Bug Logging:** Document any bugs encountered during implementation or testing directly in the PR description, along with how they were resolved or steps to reproduce.
  - Have an agent review it before asking a teammate.
  - Focus on one specific task (CI changes included).
  - Run `./gradlew ktfmtFormat` before opening the PR.
- **Review Process:** Follow the [SWENT "Reviewing Code" convention](https://github.com/swent-epfl/public/blob/main/project/README.md#reviewing-code).

---

## Conventions for Agent Usage & Co-Authorship

### General Agent Rules

- Acknowledge the AI when it writes code.
- **Co-authored Agent Formatting:**
  - **In Files:** Put the credit lines from [`AGENTS.md`](https://github.com/Amber-2-0/amber/blob/main/AGENTS.md#crediting) at the top of each file, one `//` per line:
    ```kotlin
    // Written by [author], with assistance from [AI agent, if any]
    // Modified by [author], with assistance from [AI agent, if any]
    ```
    The author of a new file adds a `Written by` line. Each developer who changes an existing file adds a `Modified by` line under the existing ones.
  - **In Commits & PRs:** Add `Co-authored-by: Agent-Name <agent@domain.com>` at the end of commit messages and PR descriptions.
- The developer orchestrates the sessions: a **coding and testing** session first, then a **review** in a fresh session. Agents never invoke other agents.
- The developer feeds the reviewer's issues back into the coding and testing session until all issues are resolved.
- The coding and testing agents work **directly on the developer's feature branch** (`feature/[feature-name]`) in the developer's own checkout. Separate `agent/` branches or worktrees are only used if the developer asks for them.
- Agents never switch branches, commit or push unless the developer asks.
- The review agent may open the PR on `main` when authorized, but never approves or merges it; the developer makes the final decision.

### Skills

The role instructions for agents are the skills in [`.github/skills/`](https://github.com/Amber-2-0/amber/tree/main/.github/skills). The skill files are the reference; this table only says what each one is for.

| Skill | Used for |
|---|---|
| [`coding`](https://github.com/Amber-2-0/amber/blob/main/.github/skills/coding/SKILL.md) | Writing the feature or the fix. It splits code out when that helps, and uses the existing helpers. It writes no tests. |
| [`testing`](https://github.com/Amber-2-0/amber/blob/main/.github/skills/testing/SKILL.md) | Writing and running the tests, in the same session as the code. It creates test helpers when needed and reuses existing ones. It changes no production code. |
| [`review-checklist`](https://github.com/Amber-2-0/amber/blob/main/.github/skills/review-checklist/SKILL.md) | Reviewing the code and the tests in a fresh session. Each point is reported as `OK` or `ISSUE`. |

> For how we use them step by step, and how each team member works with agents, see [Agentic Workflow](Agentic-Workflow).  
> For the rules every agent follows, see [AGENTS.md](https://github.com/Amber-2-0/amber/blob/main/AGENTS.md). For UI work, agents also read [UI_CONVENTIONS_AGENT.md](https://github.com/Amber-2-0/amber/blob/main/UI_CONVENTIONS_AGENT.md) (see [UI Conventions › Text and translation](UI-Conventions#text-and-translation)).

---

## Architecture

We use **Model-View-ViewModel (MVVM)** architecture. The ViewModels **never** import Firebase.

### Architecture Diagram

<img width="1034" height="368" alt="image" src="https://github.com/user-attachments/assets/a72add4a-926e-4395-96ab-25362c483707" />


It can be looked in further details [here](https://excalidraw.com/#room=fc05d3c287f01c8fcdd8,a8dnL57vePeVSGdtKxBGcw)

> *This is a preliminary draft, which will evolve as our work progresses.*

> For where each part lives in the code, and how the data layer works, see [How the Code Works](How-the-Code-Works).

---

## Current Navigation Flow

### Navigation Diagram

<img width="196" height="381" alt="image" src="https://github.com/user-attachments/assets/697dbfb4-d162-468d-b9eb-d0c8055f21b0" />
<img width="547" height="416" alt="image" src="https://github.com/user-attachments/assets/4b5f318b-7c22-427a-a908-871214ffd329" />

This draft doesn't have the navigation connection explications, to see them look directly on the [excalidraw ( https://excalidraw.com/#json=1mE4AJfXI7IOrYmAIJZfk,g0gTnD1MbYoihyu85ND2Gg ).

> *This is a preliminary draft, which will evolve as our work progresses throughout future sprints.*

---

## Default Pull Request Template

The template lives in [`.github/PULL_REQUEST_TEMPLATE.md`](https://github.com/Amber-2-0/amber/blob/main/.github/PULL_REQUEST_TEMPLATE.md), and GitHub pre-fills every new pull request with it, so there is nothing to copy. It is reproduced below for reference:

```markdown
## Description
<!-- Provide a detailed description of the changes made. Do NOT leave a short or vague description. -->

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Refactoring / Code style update
- [ ] Documentation update
- [ ] CI/CD update

## Visual Evidence
<!-- MANDATORY FOR UI & NAVIGATION CHANGES -->
### Screenshot of Screen
<!-- Insert screenshot here -->

### Navigation Video
<!-- Insert video/GIF of navigation here -->

## Encountered Bugs & Edge Cases
<!-- Detail any bugs encountered during implementation/testing and how they were resolved. -->

## Packages / External Files Imported
<!-- Any backend files that were imported, not written by us nor AI. -->

🤖 Co-authored-by: Agent-Name <agent@domain.com>
```
