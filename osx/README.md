# New Mac setup

_Last verified: 2026-12-11 (read through, not run on a fresh machine)._

Restore guide for a new (possibly managed) Mac. The actual files (`Brewfile`, `.zshrc`, `install.sh`) live in [dotfiles](https://github.com/schnetzi/dotfiles). This guide only says what to do and in which order.

Order matters. Most steps need **no admin**. Steps marked (IT) are done by IT or via Self Service.

## 0. Before the old Mac is wiped

- [ ] Secrets and SSH keys are in the password manager (work and private separately)
- [ ] GPG signing key is exported and stored encrypted
- [ ] Config files without secrets are in the shared work drive
- [ ] Local databases are dumped
- [ ] Browsers are signed in (sync), extensions are listed

## 1. IT / Self Service

- [ ] (IT) Homebrew in `/opt/homebrew`, owned by me, plus Xcode Command Line Tools
- [ ] (IT) Rosetta 2, only needed for amd64-only images
- [ ] (IT) Docker Desktop, Xcode, VPN client, other managed apps
- [ ] (IT) Admin access concept confirmed (sudo or time-boxed admin)

If IT does not install Homebrew, follow [brew.sh](https://brew.sh).

## 2. Dotfiles and tools

```sh
git clone https://github.com/schnetzi/dotfiles ~/projects/dotfiles
```

```sh
cd ~/projects/dotfiles && ./install.sh
```

`install.sh` needs no sudo and is safe to re-run. It:

- runs `brew bundle` (CLI tools and Herd). If Homebrew is missing it skips this, so install brew first and re-run.
- symlinks the dotfiles. Existing real files, like the default `.zshrc`, are moved to `*.bak`.
- installs oh-my-zsh without touching the synced `.zshrc`.
- creates `~/.gitconfig.local` from `.gitconfig.local.example`.

macOS already ships zsh, so no `chsh` is needed. Open a new terminal afterwards.

Edit `~/.gitconfig.local` and set your email and signing key. Machine-specific shell config goes in the untracked `~/.zshrc.local` and `~/.zprofile.local`.

## 3. Keys

- `~/.ssh`: restore from the password manager, or use its SSH agent. To create a new key:

```sh
ssh-keygen -t ed25519 -C "<comment>"
```

Always set a passphrase. Add the public key on GitHub.

- GPG (`gnupg` and `pinentry-mac` come from the Brewfile):

```sh
gpg --import <exported key>
```

```sh
gpg --edit-key <id> trust
```

- Verify:

```sh
ssh -T git@github.com
```

## 4. Node and PHP

Herd (installed by the Brewfile) provides Node, PHP and Composer. There is no nvm and no phpbrew. Open Herd once and finish its setup.

## 5. Local PHP sites

Add the project folders in Herd's settings. Per site:

```sh
cd ~/projects/<project> && herd link && herd secure
```

Set the PHP version per site in Herd (or `herd isolate 8.4`).

## 6. Projects

Clone the repos into `~/projects`. Secrets come from the secrets manager (Doppler is in the Brewfile), never from the repo.

```sh
git clone git@github.com:<org>/<repo>.git ~/projects/<repo>
```

## 7. Databases

Start DBngin (or the database containers) and restore the dumps from step 0.

## 8. Verify

- [ ] `git commit` is signed
- [ ] `ssh` to a staging host works
- [ ] `https://<project>.test` loads
- [ ] The test suite of a project runs

## Where things live

| What | Where |
|---|---|
| Keys and tokens | Password manager |
| Work configs (ssh config, site notes) | Shared work drive |
| This guide and dotfiles | GitHub |

See the root README for what never goes into this repo.
