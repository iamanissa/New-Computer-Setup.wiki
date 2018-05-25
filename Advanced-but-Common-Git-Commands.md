### Rebasing
```bash
$ git checkout master
$ git pull
$ git checkout <branchname> # go to branch you are working on
$ git rebase master
$ git push -f
```

OR

```bash
git fetch origin            # Updates origin/master
git rebase origin/master    # Rebases current branch onto origin/master
git push -f
```

### Removing branch deleted remotely but not locally
This also assist with autocomplete in terminal. If you have old branches, terminal will still look at those to autocomplete against, so removing them will allow terminal to only autocomplete based off active/current branches.

```bash
$ git fetch -p
```

### Checkout Remote branch
```bash
$ git checkout --track origin/branchname
```
Based on the remote branch `origin/branchname`, we now have a new _local_ branch named "branchname"
