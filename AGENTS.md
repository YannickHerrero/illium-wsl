# Working on this repository

- Only things that need WSL at run time belong here. Anything that runs on Windows alone goes to the Illium repository or the applet collection.
- Never modify the sibling Illium repository for tasks here.
- Make one atomic commit per logical change.
- Commit only as YannickHerrero <yannick.herrero@proton.me>; check both author and committer.
- Keep private runtime data, caches and backups outside the repository and outside Illium's watched configuration tree.
- User-facing applet strings are English. Preserve Unicode in user data.
