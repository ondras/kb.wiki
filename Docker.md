## Multi-platform build

1. nainstalovat buildx/buildkit komponentu:
    ```sh
    apt install docker-buildx-plugin
    ```
    (to přebije volání `docker build` na `docker buildx`)
1. vyrobit multi-arch builder:
    ```sh
    docker buildx create --name mybuilder --driver docker-container --bootstrap
    ```
1. přepnout na něj:
   ```sh
   docker buildx use mybuilder
   ```

## Metriky (nestojí za nic)

Do `/etc/docker/daemon.json`:
```json
{
  "metrics-addr" : "adresa-dockeroveho-interface:9323",
  "experimental" : true
}
```

## IPtables

Docker přidává kotel vlastních pravidel. Pokud mu je něco přepíše za běhu, stačí restart dockeru a on si je tam vrátí.

Pokud firewall zakazuje přístup z kontejneru na docker interface, lze přidat povolovací pravidlo: `iptables -I INPUT cislo-zakazovaciho-pravidla -i nazev-bridge-s-kontejnerem -j ACCEPT`