# How we work

## Issues

Use a form: **Feature**, **Bug** or **Task**. One subject for each issue. An issue is ready to build when "Done when" is filled in.

## What the state of a pull request means

| On GitHub | Meaning |
|---|---|
| Draft | Not ready, or on hold. It cannot be merged. |
| Ready for review, with a reviewer requested | The reviewer can start. |
| Changes requested | The author, or the person assigned, makes the changes. |
| Approved | It can be merged. |
| Assignee | The person whose turn it is. |

To put a pull request on hold, convert it back to a draft.

## Steps

1. **Open** a pull request and fill in the template. Link the issue with `Closes #`. Keep it a draft until it is ready. The team reviews and tests its own work while it is a draft.
2. **Request a review.** Mark it ready and choose a reviewer. `clydebytes-clyde` is the shared team account, and a review can always be requested from it.
3. **Review.** Comments go on the lines they are about. Points that must change come first and start with "Blocking". Small fixes are suggestions that can be committed with one click.
4. **Make the changes.** The author makes them, or assigns somebody else. Add new commits and do not rewrite the history, so each change can be followed. Whoever fixes a point replies with the commit and resolves the conversation.
5. **Ask again.** Use the "Re-request review" icon next to the reviewer's name.
6. **Merge** after approval, when the checks are green.

## Who approves

- Nobody approves their own work.
- Work from the team account is reviewed and tested by the team first. An organisation owner then approves it.
- The team account approves other work only after the code review and the app test have both passed on the latest commit.
- A new commit after an approval needs a new approval.
- A change to documents only needs no app test.

## Checklist

Before the merge, every box is ticked or has a reason next to it. List what was not tested.

## Ideas for later

An idea or a fault that the pull request does not need becomes an issue with the label `from review`, linked from the pull request. It does not hold up the merge.

## Releases

A merge does not release anything. A release is a separate decision. Versions have three numbers: `MAJOR.MINOR.PATCH`.
