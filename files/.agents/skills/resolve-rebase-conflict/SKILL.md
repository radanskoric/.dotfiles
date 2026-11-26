---
name: resolve-rebase-conflict
description: Resolve a git rebase conflict.
disable-model-invocation: true
---

I am performing a git rebase and I ran into conflicts.

Check `command -v mergiraf`. If available, run `mergiraf solve <file>` on conflicted files and review its resolutions. Otherwise, warn that Mergiraf is missing and continue manually. Resolve any remaining conflicts manually.

Analyse the change, check the surrounding code, the history of the current branch, and the target branch and resolve the conflict.

Assume that the target branch is the more authoritative answer. If a conflict doesn't have a clear resolution, stop and ask for my feedback. 

Do not stage the changes, just resolve the conflicts and give me a summary of the changes.

End with an overview of the upstream changes that were adopted, how they conflicted with the changes in this branch and how you resolved the conflicts.
