# Working on maytsai.com

## Repository and branch

- Work in the GitHub-connected repository at `/Users/maytsai/Documents/GitHub/maytsai.com`.
- Before editing, check the current branch and Git status. Work only on `redesign`.
- Preserve existing work, including changes May made outside the current task.
  If those changes overlap with planned edits, discuss how to proceed.
- Changes to `main` or `old_bro_version`, force-pushes, and deployments require
  separate, explicit permission from May.

## Development workflow

Discuss → Plan → Implement → Preview → Review → Update DEVLOG → Commit → Push.

1. Discuss the goal and explain the proposed change in beginner-friendly language.
2. Identify the files involved and how the change will be checked.
3. Implement one small, focused change at a time.
4. For website changes, build the site and provide a local preview. For changes
   that affect mobile layout, check a narrow screen as well.
5. Give May the result to review. Explain what changed, what was tested, and
   anything that still needs attention.
6. Update `DEVLOG.md` with the decision, its reason, the work completed, test
   results, and the next step. Label proposals as proposals.
7. Show the files to be committed and the proposed descriptive commit message.
   Ask May for approval before each commit. Include only the reviewed changes.
8. Before each push, identify the outgoing commits and confirm the destination
   is `origin/redesign`. Ask May for separate approval to push.

Keep related code and its devlog entry in the same commit when practical.
After each task, give May the date and title of the relevant devlog entry and a
brief summary. Once committed, include the short Git commit ID and message.
Until then, identify the changes as uncommitted.
