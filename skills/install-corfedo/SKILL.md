---
name: install-corfedo
description: Install self-hosted Corfedo on one Docker host with its installer, then guide the user through setting up the workspace, adding repositories and connecting their coding agent. Use when the user asks to install, try, self-host or set up Corfedo on this machine or on a server they can reach over SSH, or to check, update or troubleshoot such an installation.
---

# Installing Corfedo

Corfedo installs on one Docker host with one command. You check the host, agree the choices with the user, run the
installer and hand over what it prints. The user finishes in the browser: they set up the workspace, add repositories
and sign in. You cannot do those steps for them.

The guide for people is [Install on a single host](https://docs.corfedo.ai/operate/single-host/). For Kubernetes, use
[Kubernetes](https://docs.corfedo.ai/operate/kubernetes/) instead; this skill covers the single-host installer only.

## 1. Agree where it runs

Ask the user which machine Corfedo should run on, unless they said so.

- **This machine, to try it:** Linux, or macOS with Docker Desktop. Corfedo is then at `https://corfedo.localhost`
  and only this machine can reach it.
- **A server, for a team:** Linux on amd64 or arm64. Run every command on the server, for example over SSH.

Windows and WSL 2 are not supported. macOS is for evaluation only.

## 2. Check the host

Check these requirements on the target machine and report every shortfall before you install:

- Docker Engine with Compose v2, usable without sudo
- `openssl`, `curl`, `tar`, `awk`, `sed`, `grep`, `cut` and `cmp`
- 8 GiB of memory and 2 CPUs available to Docker
- 45 GiB free in the installation directory and, on Linux, in Docker's data directory
- Downloads from GitHub and the image registries, which the installer reports when they fail

```sh
docker compose version && docker info --format '{{.MemTotal}} bytes, {{.NCPU}} CPUs'
for t in openssl curl tar awk sed grep cut cmp; do command -v "$t" >/dev/null || echo "missing: $t"; done
df -h "$HOME"
if [ "$(uname -s)" = Linux ]; then df -h "$(docker info --format '{{.DockerRootDir}}')"; fi
```

On macOS, Docker Desktop keeps images and volumes in its own virtual disk. Its size limit is under **Settings** ›
**Resources** in Docker Desktop, and `docker system df` shows what it uses.

A shortfall the user must fix, such as installing Docker, adding their user to the `docker` group or freeing disk
space, needs sudo or a decision. Tell them what is missing and ask before you change the host.

## 3. Agree the choices

Ask the user. Keep the defaults for a trial on this machine.

| Choice | Flag | Options | Default |
| --- | --- | --- | --- |
| Host name | `--host` | A name for Corfedo, such as `corfedo.example.com` | `corfedo.localhost` |
| Certificates | `--tls` | `local`: Corfedo's own certificate authority, which every browser and client must trust. `acme`: Let's Encrypt, which needs DNS for the host pointing at the server and ports 80 and 443 reachable from the internet. `files`: the user's certificate and key for the host, passed with `--certificate FILE --key FILE`. With `bundled` sign-in, DNS and certificates also cover `auth.<host>`. | `local` for `.localhost` names, otherwise `acme` |
| Let's Encrypt contact | `--acme-email` | An email address, with `acme` certificates | The first account's address. Required with `own` sign-in, which has no first account. |
| Sign-in | `--identity` | `bundled`: an account service that comes with Corfedo, at `auth.<host>`. `own`: the organization's identity provider, which the user registers Corfedo with during setup. | `bundled` |
| First account | `--admin-email` | The administrator's email address, with `bundled` sign-in | None, required |
| Index storage | `--storage-gib` | GiB for indexes | `32` |
| Installation directory | `--dir` | An absolute path where Corfedo keeps its configuration and keys | `$HOME/corfedo` |

[Install on a single host](https://docs.corfedo.ai/operate/single-host/#choose-certificates) explains each choice.
Run the disk check of step 2 again if the user picks another installation directory. The commands below write that
directory as `DIR`.

## 4. Install

Download the installer and run it with a flag for each agreed choice. `--yes` takes the default for every choice you
leave out, instead of asking.

```sh
(
  installer=$(mktemp) || exit
  trap 'rm -f "$installer"' EXIT
  curl -fsSL https://get.corfedo.ai -o "$installer" &&
    sh "$installer" install --host corfedo.example.com --tls acme --acme-email ops@example.com \
      --identity bundled --admin-email ada@example.com --yes
)
```

The command exits with the installer's status. The installer copies itself into the installation directory, so the
downloaded file is removed afterwards.

For a trial on this machine, `--admin-email EMAIL --yes` is enough. Add `--dir DIR` for another installation
directory, and `--ca FILE` when the user's certificate or identity provider comes from a private certificate
authority.

The first install downloads Corfedo's container images and can take many minutes. Give the command a long timeout
or run it in the background, and do not start it twice. If it stops, run the same command again: it continues where
it stopped.

## 5. Hand over the result

The installer ends with the address, a setup secret and, with `bundled` sign-in, the first account's temporary
password:

```text
Corfedo <version> is running at https://corfedo.example.com/

Open https://corfedo.example.com/setup and enter the setup secret:
  <setup secret>

Sign in with the first account of the account service: ada@example.com
  temporary password: <password> (you choose a new one at first sign-in; it is not shown again)
```

Give the user these lines as printed, and tell them to open the setup address. The temporary password is shown only
once. Do not write the secret or the password into files, commits or anything else.

With `local` certificates, the user must trust Corfedo's certificate authority on every machine that connects. The
certificate is `DIR/generated/caddy-root.crt` on the Corfedo host. When Corfedo runs on a server, the user copies it
to each machine that connects. The installer prints the command that trusts it, which needs sudo, so the user runs
it. Coding agents and other Node.js programs also need the file in `NODE_EXTRA_CA_CERTS`, written as a full path
because Node.js does not expand `~`, for example `export NODE_EXTRA_CA_CERTS="$HOME/corfedo/generated/caddy-root.crt"`.
[Certificates and trust](https://docs.corfedo.ai/operate/single-host/certificates-and-trust/) covers each system.

Check the installation is ready. The output ends with `Ready.`:

```sh
sh DIR/install.sh status --dir DIR
```

## 6. What the user does in the browser

Walk the user through these, one at a time, and wait for them to finish each:

1. [Set up the workspace](https://docs.corfedo.ai/get-started/workspace/): open the setup address, enter the setup
   secret, create the workspace, save the sign-in connection, test sign-in with the first account and confirm the
   administrator.
2. [Add repositories](https://docs.corfedo.ai/get-started/add-repositories/): connect a code host under
   **Settings** › **Sources** and run a rule. One or two small repositories become searchable soonest.
3. [Connect a coding agent](https://docs.corfedo.ai/get-started/connect-a-coding-agent/): Corfedo's MCP address is
   the workspace address followed by `/mcp`. For Claude Code:
   `claude mcp add --transport http corfedo https://corfedo.example.com/mcp`, then `/mcp` to sign in. The page has
   the setup for Cursor, VS Code, Codex and other agents. With `local` certificates, set `NODE_EXTRA_CA_CERTS` as in
   step 5 before you start the agent.

Once the agent is connected, the `corfedo` skill covers searching and reading the code.

## Operate the installation

Run the `install.sh` in the installation directory for later work. Pass `--dir DIR` to every command, also for the
default `$HOME/corfedo`: the installer does not find its directory from its own path. For `compose`, `--dir DIR`
comes right after `compose`.

| Task | Command |
| --- | --- |
| See the release, services, certificates and storage | `sh DIR/install.sh status --dir DIR` |
| Read a service's logs | `sh DIR/install.sh compose --dir DIR logs --tail 200 platform` |
| Update to the latest release | `sh DIR/install.sh update --dir DIR` |
| Take a recovery set | `sh DIR/install.sh backup --dir DIR` |
| Recover sign-in when no administrator can sign in | `sh DIR/install.sh recover-sign-in --dir DIR` |

`update` and `backup` stop Corfedo for a while. Ask the user before you run them.

`recover-sign-in` prints a single-use link, valid for 30 minutes, that repairs sign-in and appoints an administrator.
Run it only when the user asks for it, give them the link directly, and do not write it into files, commits or
anything else.

Never run `uninstall`, `restore` or `cleanup --remove`, or delete Docker volumes or files in the installation
directory, unless the user asks for that exact step. [Status and troubleshooting](https://docs.corfedo.ai/operate/single-host/troubleshooting/) lists common
problems and their fixes, and [Installer](https://docs.corfedo.ai/reference/installer/) lists every command and
option.
