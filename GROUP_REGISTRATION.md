# Register a team · AAE4301
[Course home](README.md) · [Compare the groups](GROUP_SCHEDULE.md) · [Team matching](https://github.com/qmohsu/AAE4301-2026-27/issues/27)

## 1. Choose together

Check the whole team's availability for the full lab and presentation. All groups use the same IC workshop time. G01–G23 have five places each. G24–G26 have four. Four students applying for a five-place group should be ready to welcome one more teammate.

**Still looking for teammates?** A student on their own, a team of two or three, or a team with no workable slot can use [one matching request](https://github.com/qmohsu/AAE4301-2026-27/issues/27). If you already have a request, update it rather than posting again.

## 2. Open one pull request in W1

**Registration is closed until the course announcement.** This board is public. Your GitHub profile, fork, commits, PR and comments are visible to anyone. Check your profile and commit email before posting. If you have a privacy or access concern, contact the teaching team privately first.

1. Choose a **team leader** to open the PR and another member to review it. Check that everyone agrees to list their full name publicly alongside the group schedule. If anyone has concerns, contact Li-Ta or Martin privately before creating the file. Read the [schedule](GROUP_SCHEDULE.md). Issues #1–26 show slots and status only.
2. The **team leader** forks the course repository when W1 registration opens. In the fork, create a branch such as `register-G01`. From `main` as your starting point, add just `groups/G01.md` for your first choice. Use the example below with your group code, size and full names as shown on the course roster. Do not edit the schedule or another team's file.
3. Commit on that branch. Open a **Pull request** from your branch to `qmohsu/AAE4301-2026-27` → `main`. Title it `Register G01`. Complete the [PR form](.github/PULL_REQUEST_TEMPLATE.md). Include up to two distinct backup IDs, Saturday availability and full-lab status. Use **Pending date** for an undated lab. Share the PR link with the reviewer.
4. The **reviewer** opens **Files changed** and leaves a review comment checking the names, team size, both time slots and the proposed file. For example, “G01 has five seats. All five can attend the full lab and the 31 March presentation.” Flag a conflict privately.
5. The **leader** replies, makes corrections on the same branch and asks the reviewer to recheck. Submit by **Fri 15 Jan 2027, 18:00 HKT**. Keep one PR open per team. No separate PRs for backups or comments to register. Do not push directly to the course `main`.

Example file for a team of five, leader first

```md
# G01

Team size: 5

- [Full name] (team leader)
- [Full name] (registration reviewer)
- [Full name]
- [Full name]
- [Full name]
```

For a team of four, set the size to 4 and omit the last line. List names once in the team file. No need to repeat them in the PR description or Issues.

Use the GitHub no-reply email for commits. Keep student IDs, contact details, personal timetables, private repository links, grades and coursework off this public board. Show staff your PR link for private identity checks.

## 3. Follow the same PR through W2

| Status | What to do |
| --- | --- |
| [Open](https://github.com/qmohsu/AAE4301-2026-27/pulls?q=is%3Apr+is%3Aopen) | Respond to reviews. A request does not reserve a slot. |
| Alternative agreed | The leader updates the title, proposed ID and filename in the same PR. Use the latest course `main` and keep the original team's file intact if the first choice is taken. The reviewer checks again. |
| [Merged](https://github.com/qmohsu/AAE4301-2026-27/pulls?q=is%3Apr+is%3Amerged) | Li-Ta Hsu or Martin (Lead TA) can merge a registration PR after the roster and capacity checks. Check the private confirmation for your final ID. |
| Closed without merge | Contact Li-Ta or Martin privately if you still need a place. |

Li-Ta and Martin share responsibility for private enrolment checks, duplicate requests and team matching. If requests clash, teams with fewer feasible choices have priority. Early submission gives no priority. Agree on an alternative before changing IDs. Issues show Available, Pending or Confirmed for each slot. Use [#27](https://github.com/qmohsu/AAE4301-2026-27/issues/27) only for matching.

Check your proposed allocation in W2 and flag conflicts privately within 48 hours. Reconfirm any undated lab once its time is available. The first simulator groups, G01–G04, should be confirmed by Fri 22 Jan for Mon 25 Jan.

## 4. Use one private workspace

Once confirmed, select **Use this template** on the public [team template](https://github.com/qmohsu/AAE4301-Case-Study-Template) to create one private `AAE4301-Gxx` repository. Share the link with the teaching team privately. Keep access limited to your team and authorised teaching staff. In the private copy of `GROUP_INFO.md`, match each full name to the member’s GitHub username and link their contributions.

- [Flight Simulator record](https://github.com/qmohsu/AAE4301-Case-Study-Template/blob/main/Flight-Simulator/README.md) · Record each member's observation, explanation and limitation in your own copy.
- [IC Workshop record](https://github.com/qmohsu/AAE4301-Case-Study-Template/blob/main/IC-Workshop/README.md) · Compare AM and FM spectra and speech clarity. Keep evidence for W7.
- **Case Study** · Keep the same team and confirm the topic in W6. Submit the final deck in `slides/` in your private team repository. Present the version merged by the common deadline.

Enter the Author’s and Reviewer’s full names for each activity in the private [team PR log](https://github.com/qmohsu/AAE4301-Case-Study-Template/blob/main/GROUP_INFO.md#author-and-reviewer-rotation). Follow [How to submit](https://github.com/qmohsu/AAE4301-Case-Study-Template#how-to-submit) in the team template. Keep assessed work off this registration board. Each member uses their own account to author a PR and review a teammate’s work during the semester.
