### `.ssh/config`

```
Host *
  VisualHostKey yes
  RemoteForward /run/user/1000/bus /run/user/1000/bus  # dbus
  RemoteForward /run/user/1001/gnupg/S.gpg-agent /run/user/1000/gnupg/S.gpg-agent.extra  # gpg-agent
```

### `/etc/ssh/sshd_config`

```
StreamLocalBindUnlink yes  # smazat stary socket pri forwardovani
```
