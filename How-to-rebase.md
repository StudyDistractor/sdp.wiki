1. Switch to the branch that you want to merge into, using `git switch branch-to-be-merged`
2. Fetch the latest changes from the remote repository with `git fetch`
3. [OPTIONAL] Squash the commits that you want to combine into a single commit using interactive rebase, using the following command: `git rebase -i HEAD~[#_OF_COMMITS_TO_SQUASH+1]`
4. In the interactive rebase editor, mark the commits you want to squash with "squash" or "s", except for the last commit, which should be marked with "pick" or "p". Save and close the editor.
5. After the interactive rebase is complete, rebase your changes on top of the latest changes from the remote repository with `git rebase origin/main`
6. If there are any conflicts, resolve them and continue the rebase: `git rebase --continue`. Repeat this step as many times as necessary until the rebase is complete.
7. Once the rebase is complete, force push your changes to the remote repository with `git push -f`.
