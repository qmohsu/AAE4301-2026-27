# Register a team · AAE4301
[**GitHub Group Pages**](groups/README.md) · [**How to Submit (Google Slides)**](https://docs.google.com/presentation/d/1hij1cGPeFhQFFFmbJKsns1rkVM0XhThsdaKB9WbOcfA/preview)

## 1. Choose together

[Compare time slots](GROUP_SCHEDULE.md) together. For your first choice and every backup, make sure everyone can attend the full 90-minute simulator session and the entire Case Study presentation slot. Discuss conflicts privately with Li-Ta or Martin. All groups use the same IC workshop time. G01–G23 have five places each. G24–G26 have four. Four students applying for a five-place group should be ready to welcome one more teammate.

**Still looking for teammates?** A student on their own, a team of two or three, or a team with no workable slot can use [one matching request](https://github.com/qmohsu/AAE4301-2026-27/issues/27). If you already have a request, update it rather than posting again.

## 2. Open one pull request in W1

**Registration is closed until the course announcement.** This board is public. Your GitHub profile, fork, commits, PR and comments are visible to anyone. Check your profile and commit email before posting. If you have a privacy or access concern, contact the teaching team privately first.

1. Choose a **team leader** to open the PR and another member to review it. Confirm that everyone agrees to publish their full name, GitHub username and submission URLs next to the group schedule. Contact Li-Ta or Martin privately before posting if anyone has concerns. Read the [schedule](GROUP_SCHEDULE.md). Issues #1–26 show slots and status only.
2. The **team leader** forks the course repository when W1 registration opens. In the fork, create a branch such as `register-G01`. Start from the latest course `main`. Find your first choice in [Group pages](groups/README.md) and edit its existing file, e.g. `groups/G01.md`. Fill the member rows only. List roster names and GitHub usernames, leader first and reviewer second. Leave the submission cells unchanged.
3. Commit on that branch. Open a **Pull request** from your branch to `qmohsu/AAE4301-2026-27` → `main`. Title it `Register G01`. Complete the **Registration** section of the [PR template](.github/PULL_REQUEST_TEMPLATE.md). List up to two distinct backup IDs, indicate Saturday availability and confirm full lab attendance for every choice. Share the PR link with the reviewer.
4. The **reviewer** opens **Files changed** and leaves a review comment checking the names, team size, the lab and presentation times for each choice and the proposed file. For example, “G01 has five seats. All five can attend the full lab and the 31 March presentation.” Flag a conflict privately.
5. The **leader** replies, makes corrections on the same branch and asks the reviewer to recheck. Submit by **Fri 15 Jan 2027, 18:00 HKT**. Keep one registration PR open per team. No separate PRs for backups or comments to register. Do not push directly to the course `main`.

In W1, enter names only in the group page, once per member. Keep unused rows blank. Use a GitHub no-reply address for public commits. Keep student IDs, contact details, timetables, grades and files private. No submission links are required for registration.

## 3. Follow the same PR through W2

| Status | What to do |
| --- | --- |
| [Open](https://github.com/qmohsu/AAE4301-2026-27/pulls?q=is%3Apr+is%3Aopen) | Respond to reviews. A request does not reserve a slot. |
| Alternative agreed | In the same PR, update the title and ID. Restore your first-choice page to the latest course `main` and edit only the new group’s existing page. Check that the PR changes just that file. The reviewer checks again. |
| [Merged](https://github.com/qmohsu/AAE4301-2026-27/pulls?q=is%3Apr+is%3Amerged) | Li-Ta Hsu or Martin (Lead TA) can merge a registration PR after the roster and capacity checks. Check the private confirmation for your final ID. |
| Closed without merge | Contact Li-Ta or Martin privately if you still need a place. |

Li-Ta and Martin share responsibility for private enrolment checks, duplicate requests and team matching. If requests clash, teams with fewer feasible choices have priority. Early submission gives no priority. Agree on an alternative before changing IDs. Issues show Available, Pending or Confirmed for each slot. Use [#27](https://github.com/qmohsu/AAE4301-2026-27/issues/27) only for matching.

Check your proposed allocation in W2 and flag conflicts privately within 48 hours. The first simulator groups, G01–G04, should be confirmed by Fri 22 Jan for Mon 25 Jan.

## 4. Use one private workspace

Once confirmed, select **Use this template** on the public [team template](https://github.com/qmohsu/AAE4301-Case-Study-Template) to create one private `AAE4301-Gxx` repository. Invite only teammates, Li-Ta (`qmohsu`) and Martin (`Qian9921`). After confirmation, open a new public PR to put your private team repository URL in the W2 row of your [group page](groups/README.md). In the private copy of `GROUP_INFO.md`, match each full name to the member’s GitHub username and link their contributions.

- [Flight Simulator record](https://github.com/qmohsu/AAE4301-Case-Study-Template/blob/main/Flight-Simulator/README.md) · Record each member's observation, explanation and limitation in your own copy.
- [IC Workshop record](https://github.com/qmohsu/AAE4301-Case-Study-Template/blob/main/IC-Workshop/README.md) · Compare AM and FM spectra and speech clarity. Keep evidence for W7.
- **Case Study** · Keep the same team and confirm the topic in W6. Submit one deck in `slides/` in your private team repository. Include the system diagram and failure analysis in the slides. Post one merged PR link in the Case Study row. Present the version merged by the common deadline.

Your team decides how to rotate the Author and Reviewer roles. Everyone takes each role at least once. Record the two names for each PR in the private [team PR log](https://github.com/qmohsu/AAE4301-Case-Study-Template/blob/main/GROUP_INFO.md#author-and-reviewer-rotation). Follow [How to submit](https://github.com/qmohsu/AAE4301-Case-Study-Template#how-to-submit) in the team template. Keep assessed work off this registration board. Use your own account for both roles.

## 5. Post links after confirmation

Use a new `Update Gxx …` PR on the same group page for each submission. Each student posts their A1 and A2 commit links. For each team item, the Author posts the merged private PR link. Follow the [link guide](SUBMISSIONS.md). Keep links out of Issues and PR descriptions.
