## Kolize pravidel

Pokud jednomu requestu vyhovuje více pravidel, bere se to nejdelší (!). Příklad:

```
service1:
  labels:
    - traefik.http.routers.service1.entrypoints=private
    - traefik.http.routers.service1.rule=Host(`toto.je.test`)

service2:
  labels:
    - traefik.http.routers.service1.entrypoints=private
    - traefik.http.routers.service2.rule=PathPrefix(`/x`)
```

...požadavek na `toto.je.test/x` skončí v `service1`.