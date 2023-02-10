## Metriky

Do `/etc/docker/daemon.json`:
```
{
  "metrics-addr" : "127.0.0.1:9323",
  "experimental" : true
}
```

## IPtables

Docker přidává kotel vlastních pravidel. Pokud mu je něco přepíše za běhu, stačí restart dockeru a on si je tam vrátí.