## Metriky

Do `/etc/docker/daemon.json`:
```
{
  "metrics-addr" : "adresa-dockeroveho-interface:9323",
  "experimental" : true
}
```

## IPtables

Docker přidává kotel vlastních pravidel. Pokud mu je něco přepíše za běhu, stačí restart dockeru a on si je tam vrátí.

Pokud firewall zakazuje přístup z kontejneru na docker interface, lze přidat povolovací pravidlo: `iptables -I INPUT cislo-zakazovaciho-pravidla -i nazev-bridge-s-kontejnerem -j ACCEPT`