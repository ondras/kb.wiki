- `gpg -k` list public, `gpg -K` list secret
- `sec#` chybí, `ssb>` na kartě
- ve WSL viz https://github.com/ondras/wsl/blob/master/.bashrc


### Bootstrap z Yubikey

```
gpg --import public.key
gpg --card-status
```
