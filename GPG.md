- `gpg -k` list public, `gpg -K` list secret
- `sec#` chybí, `ssb>` na kartě
- ve WSL viz https://github.com/ondras/wsl/blob/master/.bashrc
- identity viz [.gitconfig](https://github.com/ondras/dotfiles/blob/master/.gitconfig)

### Bootstrap z Yubikey

```sh
gpg --import public.key
gpg --card-status
```

### GPG agent forwardovaný na špatný x-display

```sh
killall gpg-agent
rm -rf /var/run/user/1001/gnupg
echo test | gpg -s  # pusti agenta
```

...a pak znova ssh.