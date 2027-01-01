# How we work

Work starts with an issue and ends with a merged pull request:

**Issue → Ready → Draft → Review → Approved → Merged**

Clyde works with us on GitHub as `clydebytes-clyde`.

| Stage | On GitHub | Meaning |
|---|---|---|
| Issue | Open issue | Something to fix, add or do. It may still need detail. |
| Ready | Issue with the label `ready` | The "Ready when" list is complete. Work can start. |
| Draft | Draft pull request, linked to the issue | In progress, or on hold. It cannot be merged. |
| Review | Pull request marked ready, with a reviewer requested | The reviewer can start. |
| Changes requested | The reviewer's answer on the pull request | The author, or the person assigned, makes the changes. |
| Approved | The reviewer's answer on the pull request | It can be merged. |

The assignees are the people whose turn it is, on an issue and on a pull request.

## 1. Start with an issue

Every change has an issue. Search for an existing one first. If there is none, open one with a form: **Feature**, **Bug** or **Task**. Keep one subject to each issue.

An issue has two lists:

- **Ready when:** what we need to know before work starts. When every box is ticked, add the label `ready`. Remove the label if a question opens again.
- **Done when:** what must be true before the issue can close. The review checks the work against this list.

A very small change to documents can go straight to a pull request.

## 2. Pick it up

Assign yourself to an issue with the label `ready`. To give it to Clyde, assign Clyde. If an assigned issue is not ready, complete its "Ready when" list first.

## 3. Open a pull request

Open it as a draft, fill in the template and link the issue with `Closes #`. Keep it a draft while you work. The team reviews and tests its own work while it is a draft. To put it on hold later, convert it back to a draft.

## 4. Review

1. **Ask.** Mark the pull request ready and choose one or more people under Reviewers. To ask Clyde, choose Clyde. One approval is enough, unless the pull request says otherwise.
2. **Comment.** Comments go on the lines they are about. Points that must change come first and start with "Blocking". Small fixes are suggestions that can be committed with one click.
3. **Change.** The author makes the changes, or assigns somebody else. To hand them to Clyde, assign Clyde. Add new commits and do not rewrite the history, so each change can be followed. Whoever fixes a point replies with the commit and resolves the conversation.
4. **Ask again.** Use the "Re-request review" icon next to the reviewer's name.

## 5. Approve and merge

- Nobody approves their own work.
- Work produced by Clyde is reviewed and tested within the team first. It then needs the approval of a code owner or an organisation owner.
- Clyde reviews pull requests opened by others, and approves them only after all tests pass on the latest commit.
- A new commit after an approval needs a new approval.
- A change to documents only needs no app test.
- Every box in the checklist is ticked or has a reason next to it, and the pull request says what was not tested.

An approved pull request can be merged. A merge does not release anything: a release is a separate decision. Versions have three numbers: `MAJOR.MINOR.PATCH`.

## Commits

Clyde commits as Clyde. If you ask Clyde for work and want the commits in your own name, say so in the request. Clyde still opens the pull request, so that you can approve it.

## Ideas for later

An idea or a fault that the pull request does not need becomes an issue with the label `from review`, linked from the pull request. It does not hold up the merge.
