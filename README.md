# Devbox template

A firewalled devbox for Claude Code. The container starts as root, applies an outbound allow-list, and then
runs the workload as `node`.

## Use it in a new project

The files of this repo land in the project as the `.devbox` directory. The Dockerfile, the compose
file and the scripts assume that name.

1. In the project root, run:
   `git subtree add --prefix=.devbox git@github.com:codeborne/devbox-template.git main --squash`
   If you reach GitHub through an SSH alias from `~/.ssh/config`, put the alias in place of `git@github.com`.
2. Set `COMPOSE_PROJECT_NAME` in `.devbox/.env`.
3. Add the hosts of the project to `.devbox/allowed-domains.conf`.
4. If you want to connect to a server running inside the devbox, add the port to `.devbox/inbound-ports.conf`.
5. If the project needs a JDK other than 25, change `TEMURIN_VERSION` in the `Dockerfile`.
6. Run `.devbox/restart.sh` on the host.

`--squash` keeps the history of this repo out of the project. The project gets one commit with the
template files and one merge commit. The squash commit records the template commit it came from, so a
later `git subtree pull` merges only what changed since.

## Scripts

All scripts live in `.devbox` and run on the host.

The devbox sees `.devbox` read-only. The scripts in it run on the host, and the firewall reads
its allow-list from it as root. Thus the agent in the devbox cannot change them. Edit these files
on the host. A git command in the devbox that must write to `.devbox`, for example a merge that
touches it, fails. Run that command on the host.

- `.devbox/restart.sh` reads `GH_TOKEN` from 1Password, then rebuilds and
  starts the container. It needs the `op` CLI. Claude Code installs its plugin
  from GitHub with this token.
- `.devbox/shell.sh` opens a shell as `node`.
- `.devbox/firewall-restart.sh` applies the allow-list again without a
  rebuild.
- `.devbox/start-rc.sh` runs `restart.sh`, then starts Claude Code in the
  container with Remote Control. Arguments go to `claude remote-control`.

## Update a project

Run `.devbox/update.sh`. It pulls the template with `git subtree pull --squash`, which merges only
what changed since the last pull and keeps the project's own edits. If the project and the template
changed the same lines, git leaves conflict markers. Resolve them and commit.

With an SSH alias: `GITHUB_SSH=github-cb .devbox/update.sh`.

## Upgrade a project from the old layout

Older projects have the template as a `.devcontainer` directory, with the scripts
`devcontainer-restart.sh`, `devcontainer-shell.sh` and `devcontainer-firewall-restart.sh` in the
project root. Some projects have the newer name `.devbox` with the scripts inside, but no subtree.
The steps are the same for both. Where a step says `.devcontainer`, use the name of your directory.

The running devbox is not affected before step 8. Docker names the volumes after
`COMPOSE_PROJECT_NAME`, so the volumes stay when that name stays the same.

1. Copy the directory aside: `cp -a .devcontainer /tmp/devbox-old`.
2. Remove the old files: `git rm -r .devcontainer devcontainer-*.sh`.
3. Commit the removal. `git subtree add` refuses to run with a dirty working tree.
4. Add the template:
   `git subtree add --prefix=.devbox git@github.com:codeborne/devbox-template.git main --squash`
5. Compare the copy with the new directory: `diff -r /tmp/devbox-old .devbox`.
6. Put the settings of the project back into the new files: `COMPOSE_PROJECT_NAME` in `.env`, the
   hosts in `allowed-domains.conf`, the ports in `inbound-ports.conf`, and the additions of the
   project to `docker-compose.yml` (an `include:` block, volumes, ports, environment). Keep the
   template version of the Dockerfile and the scripts, unless the project changed `TEMURIN_VERSION`.
   Commit these edits as one commit. `update.sh` merges later template changes on top of it.
7. Replace the old names in the rest of the project, for example in `CLAUDE.md`, the README or CI:
   `grep -rn devcontainer --exclude-dir=.git .`. The line `ENV DEVCONTAINER=true` in the Dockerfile
   is correct and stays.
8. Run `.devbox/restart.sh`. The template now gives the devbox its own `node_modules` volume, so
   run `npm ci` in the devbox after the first start.
9. Make sure that `docker volume ls` shows no new volumes for the project name, except
   `<name>_node-modules`. A new set of volumes means that `COMPOSE_PROJECT_NAME` changed in step 6.

## The GitHub token

The devbox gets the GitHub token as the environment variable `GH_TOKEN`. That is the simplest
form, but an environment variable reaches every process that Claude starts, and `docker inspect`
on the host shows it. A compose secret puts the token in the file `/run/secrets/gh_token`
instead. Only the git credential helper then reads it, at the moment git needs it. Both forms
are readable from a shell in the devbox, so the file form protects against leaks through child
processes, logs and `docker inspect`, not against the agent.

We keep the environment variable for now. The devbox has no Docker socket and runs on a
single-user machine, where the gain is small. A move to the file form needs a compose `secrets:`
block, a git credential helper in the Dockerfile in place of `gh auth setup-git`, and a
`gh auth login --with-token` at container start if `gh` must stay logged in.

## Playwright

The build context is the repository root, so the image can read
`package-lock.json`. If the lock file pins Playwright, the image installs the
Chromium build of that version. If not, it installs the newest one.
`Dockerfile.dockerignore` limits the build context to the files the image needs.
