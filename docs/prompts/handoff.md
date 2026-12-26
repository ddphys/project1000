# Hand off work between sessions

## Sending

1. Follow `AGENTS.md` to update “As of”, your workstream’s status, “Unmerged work in Git” and “Next step” in `STATE.md`. For any open issue, describe where you got stuck, what changed and how to tell whether it helped.
2. Commit and push to the working branch. Verify the commit on GitHub. List any unpushed local edits and explain how to transfer them.
3. End with a message for the new chat. Use `Accept context. Repository <owner/repository>, branch <branch>, STATE.md: <link>. Next step — <action>.` If you could not save to GitHub, paste the summary into the message.

## Receiving

1. Open `AGENTS.md` and `STATE.md` on the specified branch.
2. Check “As of” against Git history. Verify the branches and PRs under “Unmerged work in Git”.
3. Report whether you can resume at “Next step”, what changed since the handoff and exactly which file, edit or check is missing.
4. Resume only when the user asks. First confirm what is done and what remains uncertain.
