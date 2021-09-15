## dmesg přes journald
```sh
$ journalctl -k [-f]
```

## objem systemd journald

```sh
$ cat /etc/systemd/journald.conf | grep SystemMaxUse=1G
SystemMaxUse=1G

$ systemctl restart systemd-journald
```

## stdout/stderr z procesu přidávat do syslogu

```sh
| tee >(logger -t jmeno-aplikace)
```