# `.github`: the organisation's shared defaults

These are the files GitHub shows for [the-vibey-project](https://github.com/the-vibey-project) as a whole.

**Looking for the software?** It is [vibey](https://github.com/the-vibey-project/vibey). The
[organisation page](https://github.com/the-vibey-project) explains what it does and how to try it.

## What each file does

- **`profile/README.md`** is the organisation's landing page.
- **`CODE_OF_CONDUCT.md`** is the default code of conduct.
- **`CONTRIBUTING.md`** is the default contributing guide. New issues and pull requests link to it.
- **`SECURITY.md`** is the default security policy, shown on each repository's **Security** tab.
- **`SUPPORT.md`** is the default help page. The issue chooser links to it.
- **`.github/ISSUE_TEMPLATE/`** holds the default issue forms and the chooser.
- **`.github/PULL_REQUEST_TEMPLATE.md`** is the default pull request template.

**A repository's own file always wins.** These files are only used where a repository has none. `vibey` has its
own copy of every one, so today they cover this repository and any that the organisation adds later. Put
something here only when it is true of every repository in the organisation.

## Change something here

Most changes are to `profile/README.md`. Write for someone who has never heard of these projects, and trace
every claim to the `vibey` repository or its published docs. [AGENTS.md](AGENTS.md) has the full rules.

1. **Set up your clone.** The package carries `vibey-gh`, so install the version that the workflows pin:

   ```bash
   pip install vibey-engine
   vibey-gh install   # adds the hooks and the managed workflows
   vibey-gh check     # checks both
   ```

2. **Commit.** Use a Conventional Commits subject. The `commit-msg` hook adds the `Made-With` line that says how
   the commit was made. `conventional-commits.yml` and `provenance.yml` check both on GitHub.
3. **Open a pull request into `develop`.** Nothing is committed to `main` directly.

**To release,** promote `develop` to `main` with a rebase merge (`vibey-gh promote`). Then run
`vibey-gh realign`, which puts `develop` back on `main`'s history.

**Do not edit the managed workflows here.** `vibey-gh install` writes them, and you can run it again safely. To
change what they do, edit their template in
[vibey](https://github.com/the-vibey-project/vibey/tree/develop/src/vibey/infrastructure/gh/templates).
The [vibey-gh guide](https://github.com/the-vibey-project/vibey/tree/develop/docs/gh) explains the rules.
