- `gpg -k` list public, `gpg -K` list secret
- `sec#` chybí, `ssb>` na kartě
- ve WSL viz https://github.com/ondras/wsl/blob/master/.bashrc
- identity viz [.gitconfig](https://github.com/ondras/dotfiles/blob/master/.gitconfig)

### Bootstrap z Yubikey

```
gpg --import public.key
gpg --card-status
```
