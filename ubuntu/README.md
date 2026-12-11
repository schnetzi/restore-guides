# Ubuntu (also used inside WSL)

Restore guide for an Ubuntu LTS machine or a WSL Ubuntu. Files live in [dotfiles](https://github.com/schnetzi/dotfiles). Its `install.sh` is written for macOS (Homebrew, `/opt/homebrew` paths), so on Linux link the files by hand, see step 4.

## 1. System

```sh
sudo apt update && sudo apt upgrade -y
```

```sh
sudo apt install -y git curl unzip zsh vim gnupg build-essential
```

## 2. zsh and Oh My Zsh

```sh
chsh -s "$(which zsh)"
```

Log out and in again (not needed in WSL, just open a new terminal). Then:

```sh
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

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

Link what is useful on Linux. Existing files are replaced, so back them up first.

```sh
cd ~/projects/dotfiles && ln -sf "$PWD/.zshrc" "$PWD/.aliases" "$PWD/.gitconfig" "$PWD/.gitignore_global" "$PWD/.vimrc" ~/
```

- `.aliases` has macOS-only entries (`localip` uses `ipconfig`). Remove or adjust them.
- `.zshrc` sources `~/.zshrc.local` if present: keep machine-specific lines there.
- `.gitconfig` includes `~/.gitconfig.local`. Create it from `.gitconfig.local.example` and set your email and signing key. Change the `gpg.program` path to `/usr/bin/gpg`.

## 5. Node

Take the current version from the [nvm releases](https://github.com/nvm-sh/nvm/releases).

```sh
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/<latest>/install.sh | bash
```

```sh
nvm install --lts && nvm alias default 'lts/*'
```

## 6. PHP and Composer

[php.new](https://php.new) installs PHP, Composer and the Laravel installer for the current user, without sudo for the tools themselves.

```sh
/bin/bash -c "$(curl -fsSL https://php.new/install/linux)"
```

Alternative with system packages from the [Ondřej Surý PPA](https://launchpad.net/~ondrej/+archive/ubuntu/php):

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
