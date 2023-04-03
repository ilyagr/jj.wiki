[jj_undo_still_bugged.tar.gz](https://github.com/ilyagr/jj/files/11127944/jj_undo_still_bugged.tar.gz)


[lf-test.tar.gz](https://github.com/ilyagr/jj/files/11131112/lf-test.tar.gz)

```
jj op restore 8bbd5
```

[test_repo.tar.gz](https://github.com/ilyagr/jj/files/11131128/test_repo.tar.gz)

```
jj op restore 02a  #Does nothing
jj rebase -s a -d @--
# May need to fix the path to source repo in .git/config
jj git push
then restore to before rebase
```

[test_repo_after.tar.gz](https://github.com/ilyagr/jj/files/11131129/test_repo_after.tar.gz)
