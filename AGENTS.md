# Repository instructions

## Git commit attribution

For commits on Tarikh's behalf, configure author and committer:

```sh
git config --local user.name 'Tarikh Korula'
git config --local user.email 'tarikh@getsuperculture.com'
git var GIT_AUTHOR_IDENT
git var GIT_COMMITTER_IDENT
```

Fix identity overrides first. Verify GitHub links new commits to `tarikh`. Preserve others' authorship and existing history.

If the platform fixes authorship, add trailer `Co-authored-by: Tarikh Korula <tarikh@getsuperculture.com>`.

