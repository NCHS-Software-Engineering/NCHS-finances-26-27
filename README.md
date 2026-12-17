# NCHS-finances-26-27
Finances program team (Ethan, Noah, Manny)

[link](https://docs.google.com/document/d/1PlNj3rlj6Bxba8fu4xK-uUdWcCVoGzOiB4O8PtGRm9o/edit?tab=t.0#heading=h.uhxuvumo4slp) to tips for nextjs

How we will use pull requests: everyone builds their features on separate branches and opens a pull request when their code is ready. Require at least one teammate to review and approve every PR before merging it, then have everyone pull the updated main branch so nobody overwrites each other's work.
Definition of done: when all automated checks pass with green checkmarks, a teammate has approved your changes, and every review comment is resolved. At that point, there are no merge conflicts and the Merge pull request button at the bottom of the page turns green and clickable.

## Definition of Done (DoD)

A task, story, or feature is considered **Done** when all of the following criteria are met:

### Development & Testing
- [ ] **Code Complete:** All tasks for the issue are implemented in the web app and meet the functional requirements and acceptance criteria.
- [ ] **JUnit Tests Passed:** Relevant JUnit unit tests are written and pass without failures.
- [ ] **Manual & UI/UX Testing:** Manual testing has been completed across the affected web views/flows to verify behavior, layout/responsiveness, and edge cases with no regressions.
- [ ] **Code Quality & Documentation:** Code follows team style guidelines (no leftover debug statements or dead code), and relevant comments or `README` instructions are updated.

### Pull Requests, Reviews & Branching
- [ ] **Feature Branch & PR:** Work is completed on a dedicated branch off `dev`/`staging` (no direct pushes to `dev`/`staging` or `main`) and opened as a Pull Request targeting `dev`/`staging`.
- [ ] **PR Linked & Described:** The PR summarizes the changes and links to the related issue.
- [ ] **GitHub Pull Request Review:** At least one teammate submits a formal GitHub review (**Approve** or **Request changes**). Any **Request changes** feedback or inline comments must be resolved and re-reviewed before the PR is considered ready.
- [ ] **Required Approvals & Admin Merge:** The PR has the required approval(s) in place, and the **GitHub Admin** merges it into `dev`/`staging` (no self-merges).
- [ ] **Staging & Release Verification:** Changes are verified on `dev`/`staging` before merging into `main` for release.



TaskBoard Link
-------------------------------------------------------------------------
Our way of organizing stories and tasks:
[link](https://github.com/orgs/NCHS-Software-Engineering/projects/7)

Partnering approach
-------------------------------------------------------------------------
When doing a partner program day, we will do side-by-side programming.

