## Git Overview
For traversing the services in Git use the commands such as `git checkout -b <branch-name>`, `git pull` and `git push`.

Avoid using commands like `meta git add`, `meta git commit`, or `meta git push` as it is rarely following good Gitflow practices to have multiple commits you'd like to make all at once across multiple repositories within a single MSE.

## Configuring Git Bash with Git Hooks and Aliases

All Java files in every service should comply with [Google's Java Style Guide](https://google.github.io/styleguide/javaguide.html). This ensures that the code remains clean, consistent and documented throughout future RPM sprints. The pre-commit hook is located in the `.env-config` directory. It scans through staged Java files using CheckStyles and flags any styling issues. It is the developer's job to fix them. However, this task is made a little easier if the environment is properly configured. Running `env-config.sh` will handle this configuration. The steps to configure the environment are as follows (instructions are provided as if on Windows, but this script can also be run on OSX, a *nix OS or FreeBSD):

1. Open Git bash
2. Navigate to the cloned meta repo
3. Run `./env-config.sh`
4. Run `source ~/.bash_profile`
5. Test by running `google-style-formatter --help`. An explanation of the different flags (options) provided by the formatter should appear.

**NOTE:** `env-config.sh` targets the expected default shell used by the target OS. For OSX/MacOS users, step four will be the same as above. But for Linux and FreeBSD users, the command will be `source ~/.bashrc` and `source ~/.tcshrc`, respectively.