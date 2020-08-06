While the repository uses [commitizen](https://github.com/commitizen/cz-cli) to guide you through writing excellent commit messages, if it doesn't run for you or you are committing in an environment that doesn't support it, the following structure should be used for writing commit messages:

```
:emoji:(scope) Subject
```

Where `:emoji:` is one of the active entries in the [emoji commit helpers emoji list](https://github.com/chromeos/static-site-scaffold-modules/blob/master/modules/emoji-commit-helpers/lib/emoji.js) (either an entry's `emoji` or `code` value) and lowercase, the `scope` is the `name` value of one of [this project's scopes](https://github.com/chromeos/chromeos.dev/blob/trunk/.commitrc.yml) and lowercase, and the subject is sentence case with a min-length of 3 and a max-length of 50. Emoji, scope, and subject are always required. You can optionally add a long description (body) and an issue the commit closes; there are no restrictions to what you can write in the body. Merge commits are also allowed; if you have a merge commit and `git-cz` activates, you can close it (usually `CTRL+C`) and the message you've written will be used.
