## Příkazy

- `docker compose up` bere defaultní (viz níže)
- `docker compose -f neco.yml` bere explicitní
- `docker compose -p jmeno` bere bežící

Pořadí parametrů: 
  - `docker compose -f neco.yml up -d`
  - před *command* (**up**) se dávají parametry pro compose, za command se dávají parametry pro command

## yaml

- defaultní jméno je `compose.yaml`
- externí síť:
```yaml
networks:
  default:
    external: true
    name: ...
```
- externí volume:
```yaml
volumes:
  ...:
    external: true
```

## Životní cyklus kontejneru

  1. `docker compose restart` -> kontejner zůstává
  1. `docker compose down` -> kontejner se smaže
  1. `docker compose up --force-recreate` -> (re)start + znovuvytvoření kontejneru

## Spojení z kontejneru na port host systému

Do definice service v compose file přidat:
```yaml
extra_hosts:
  - "host.docker.internal:host-gateway"
```

...host pak bude přístupný jako `host.docker.internal`.

## Názvy kontejnerů

Při použití `compose` dostane každý kontejner dva aliasy, pomocí kterých je dostupný v ručně vytvořeném bridgi:
  1. název service (klíč z `services`)
  1. název kontejneru (buď ručně uvedený v `services.cosi.container_name`, nebo autogenerovaný)
