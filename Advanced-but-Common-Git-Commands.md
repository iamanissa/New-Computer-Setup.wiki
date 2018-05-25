### Rebasing
```bash
$ git checkout master
$ git pull
$ git checkout <branch work on>
$ git rebase master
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
