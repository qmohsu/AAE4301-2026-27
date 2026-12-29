# Post your submission link

[**GitHub Group Pages**](groups/README.md) · [**How to Submit (Google Slides)**](https://docs.google.com/presentation/d/1hij1cGPeFhQFFFmbJKsns1rkVM0XhThsdaKB9WbOcfA/preview)

**One page per group.** In W1 the leader [registers the group](GROUP_REGISTRATION.md). After W2 confirmation, use that same page to send Li-Ta and Martin links to the work you keep on private GitHub. You do not need a form, an email submission or a Canvas upload.

## 1. Give both staff members access

In W2, create a private team repository from the [Team Template](https://github.com/qmohsu/AAE4301-Case-Study-Template). Invite Li-Ta Hsu (`qmohsu`) and Martin Qian (`Qian9921`) to your private repositories. Check both have access before the first deadline. Only teammates and these two staff members should have access to the team copy. Keep your individual work separate, accessible only to you and both staff members.

**This page and its history are public.** Only add ordinary GitHub links in the designated cells. The URL exposes the owner, repository name and path. Use names without student IDs. Never publish files, grades, contact information, invitation or temporary download links, tokens or signed URLs. If you have a concern about public identification or access, contact Li-Ta or Martin privately before posting.

## 2. Choose the correct link

| Who updates the page | Cell | What to copy from the private repository |
| --- | --- | --- |
| Leader, once in W2 | Team repository | The URL of the private `AAE4301-Gxx` home page. |
| Each student | Your own A1 or A2 cell | Push your signed PDF to your personal `main`. Open the commit containing the PDF. Copy its URL ending in `/commit/<full SHA>`. No private team PR is needed. |
| Team Author | Flight Simulator or IC Workshop | After the Reviewer merges the private PR, copy its URL ending in `/pull/<number>`. Each group links its own record. |
| Team Author | Case Study · presentation slides | Post one link to the merged private PR for the final deck in `slides/`. Include the architecture, real failure analysis, sources and improvement in that deck. W7–9 are for practice only. |

Use **the exact submitted version**. A repository home page belongs only in the W2 setup row. A moving branch, an editable slide link or a public registration PR cannot identify the submitted work.

## 3. Update one cell by pull request

1. Sync your own fork of this course repository with the latest course `main`. Create a fresh branch for the update. If you have no fork, fork the course repository first.
2. In your fork, edit **only** the confirmed group file, e.g. `groups/G01.md`. Replace the dash in the relevant cell with `[View](URL)`. Paste the URL you copied in place of `URL`. Leave other members’ rows, times and file names intact.
3. Commit the edit. Open a pull request to `qmohsu/AAE4301-2026-27` → `main`, e.g. `Update G01 A1` or `Update G01 Case Study`. Choose the **Link update** section of the PR template. Check **Files changed**. Keep the public PR link as your receipt.
4. Only **Li-Ta or Martin** merges the public PR. Correct an open request on the same branch. If another member’s change conflicts, sync and keep both entries. After merge, check the link on the group page.

### Example · G01

For A1, change just your cell in `groups/G01.md` to `[View](https://github.com/OWNER/PRIVATE-REPO/commit/FULL-SHA)`. For the Case Study, the team Author uses `[View](https://github.com/OWNER/AAE4301-G01/pull/NUMBER)` in the Case Study row. Replace the placeholders with the real URL. Do not copy these examples as live links.

## 4. Check the deadline

- **Individual** · By the deadline in the brief, push the signed PDF to private `main` and submit the correct commit link in your public PR.
- **Team** · The Reviewer must merge the private PR into `main` by the deadline. The Author then posts its link straight away. The last reviewed version merged on time counts. An open private PR is incomplete.
- **Case Study presentation** · All 26 teams use the same cutoff, **Tue 30 Mar 2027, 18:00 HKT**. Present the exact deck merged by then.
- **Staff review** · The time Li-Ta or Martin takes to merge the public link PR does not count against you. A link correction cannot replace the on-time work with a later version. If access or review is blocked, contact either staff member privately before the deadline.

The Teaching Plan lists all other deadlines. Keep both the private version link and the public update PR for your records.
