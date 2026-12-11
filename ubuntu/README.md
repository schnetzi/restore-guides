# Ubuntu (also used inside WSL)

_Last verified: 2026-12-11 (read through, not run on a fresh machine)._

Restore guide for an Ubuntu LTS machine or a WSL Ubuntu. Files live in [dotfiles](https://github.com/schnetzi/dotfiles). Its `install.sh` is written for macOS (Homebrew, `/opt/homebrew` paths), so on Linux link the files by hand, see step 4.

## 0. Before the old machine is wiped

- [ ] SSH and GPG keys are in the password manager
- [ ] Unpushed work and stashes are pushed (`git status` in every project)
- [ ] Local databases are dumped (container volumes are not backed up by themselves)
- [ ] `~/.zshrc.local` and `~/.gitconfig.local` are saved (they are not in git)

## 1. System

```sh
sudo apt update && sudo apt upgrade -y
```

```sh
sudo apt install -y git curl unzip zsh vim gnupg build-essential
```

## 2. zsh and Oh My Zsh

The installer offers to make zsh the default shell, so no separate `chsh` is needed. Answer yes.

```sh
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

Log out and in again (not needed in WSL, just open a new terminal).

The `curl | sh` and `curl | bash` installs in this guide run remote code. They come from the official projects, but open the URL and read the script first if you are unsure.

The default `robbyrussell` theme needs no special fonts.

## 3. Keys

```sh
ssh-keygen -t ed25519 -C "<comment>"
```

Always set a passphrase. Add the public key on GitHub, then verify:

```sh
cat ~/.ssh/id_ed25519.pub
```

```sh
ssh -T git@github.com
```

For commit signing, import your GPG key (`gpg --import <exported key>`) and set `signingkey` in `~/.gitconfig.local`. The dotfiles `.zshrc` already exports `GPG_TTY`.

## 4. Dotfiles

```sh
git clone https://github.com/schnetzi/dotfiles ~/projects/dotfiles
```

Link what is useful on Linux. `-b` keeps a backup (`*~`) of every file it replaces.

```sh
cd ~/projects/dotfiles && ln -sbf "$PWD/.zshrc" "$PWD/.aliases" "$PWD/.gitconfig" "$PWD/.gitignore_global" "$PWD/.vimrc" ~/
```

- `.aliases` has macOS-only entries (`localip` uses `ipconfig`). Remove or adjust them.
- `.zshrc` sources `~/.zshrc.local` if present: keep machine-specific lines there.
- `.gitconfig` includes `~/.gitconfig.local`. Create it from `.gitconfig.local.example` and set your email and signing key. Change the `gpg.program` path to `/usr/bin/gpg`.

## 5. Node

Look up the newest tag on the [nvm releases](https://github.com/nvm-sh/nvm/releases) page and put it in `NVM_VERSION`. The dotfiles `.zshrc` does not load nvm (on macOS Herd handles Node). `PROFILE=/dev/null` stops the installer from appending to `~/.zshrc`, which is a symlink into the dotfiles repo.

```sh
NVM_VERSION=<latest, e.g. v0.40.3>
```

```sh
curl -o- "https://raw.githubusercontent.com/nvm-sh/nvm/$NVM_VERSION/install.sh" | PROFILE=/dev/null bash
```

Then add the loader to the untracked `~/.zshrc.local`:

```sh
cat >> ~/.zshrc.local <<'EOF'
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && . "$NVM_DIR/nvm.sh"
EOF
```

Open a new terminal, then:

```sh
nvm install --lts && nvm alias default 'lts/*'
```

## 6. PHP and Composer

[php.new](https://php.new) installs PHP, Composer and the Laravel installer for the current user, without sudo for the tools themselves.

```sh
/bin/bash -c "$(curl -fsSL https://php.new/install/linux)"
```

Alternative with system packages from the [Ondřej Surý PPA](https://launchpad.net/~ondrej/+archive/ubuntu/php). The version below (8.4) goes stale: check the PPA for the current one and replace it.

```sh
sudo add-apt-repository ppa:ondrej/php && sudo apt update
```

```sh
sudo apt install -y php8.4-cli php8.4-mbstring php8.4-xml php8.4-curl php8.4-zip php8.4-mysql php8.4-intl composer
```

## 7. Databases and services

Run databases in containers instead of installing them on the host. Install Docker from the [official instructions](https://docs.docker.com/engine/install/ubuntu/), then:

```sh
docker run -d --name mysql -p 3306:3306 -e MYSQL_ROOT_PASSWORD=<dev password> -v mysql-data:/var/lib/mysql mysql:8
```

Use a throwaway dev password and never reuse a real one.

## 8. Verify

- [ ] `ssh -T git@github.com` works
- [ ] `git commit` is signed
- [ ] `node -v`, `php -v` and `composer -V` print versions
