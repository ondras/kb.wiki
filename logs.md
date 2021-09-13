## objem systemd journald

```
$ cat /etc/systemd/journald.conf | grep SystemMaxUse=1G
SystemMaxUse=1G

$ systemctl restart systemd-journald
```

## stdout/stderr z procesu přidávat do syslogu

```| tee >(logger -t rri)```