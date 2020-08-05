# Hlavní tabulky

- **Stops**
  - `stop_id`
  - `stop_name`

- **Routes**
  - `route_id`
  - `route_short_name

- **Calendar**
  - `service_id`
  - `monday`..`sunday`
  - `start_date`, `end_date`

- **Calendar dates**
  - `service_id`
  - `date`
  - `exception_type` (1 = jede, 2 = nejede)

- **Trips**
  - `trip_id`
  - `service_id`
  - `trip_headsign`

- **Stop times**
  - `stop_id`
  - `trip_id`
  - `departure_time`

# Strategie zjištění odjezdů

## Pokud chceme dopředu seznam `service_id`:

```sql
SELECT service_id
FROM calendar 
WHERE ${dow}=1 AND start_date <= '${d}' AND end_date >= '${d}'

UNION SELECT service_id
FROM calendar_dates
WHERE date = '${d}' AND exception_type = 1

EXCEPT SELECT service_id
FROM calendar_dates
WHERE date = '${d}' AND exception_type=2
```

## Dotaz na vše kromě `service_id`

```sql
SELECT departure_time
FROM stops
LEFT JOIN stop_times ON stops.stop_id = stop_times.stop_id
LEFT JOIN trips ON trips.trip_id = stop_times.trip_id
LEFT JOIN routes ON routes.route_id = trips.route_id
WHERE stop_name = 'Družná' AND trip_headsign = 'Smíchovské nádraží' AND route_short_name = '190'
AND service_id IN (...)
```

## Před-dotazy na `stop_id` a `route_id`

```sql
SELECT stop_id  -- jedno či dvě
FROM stops 
WHERE stop_name = 'Družná'
```

```sql
SELECT route_id  -- jedno
FROM routes
WHERE route_short_name = '190'
```

```sql
SELECT departure_time
FROM stop_times
LEFT JOIN trips ON trips.trip_id = stop_times.trip_id
WHERE stop_id IN (...) AND trip_headsign = 'Smíchovské nádraží' AND route_id = ...
AND service_id IN (...)
```

## Před-dotaz na `trip_id`

```sql
SELECT trip_id  -- pár stovek
FROM trips
WHERE trip_headsign = 'Smíchovské nádraží' AND route_id = ...
AND service_id IN (...)
```

```sql
SELECT departure_time
FROM stop_times
WHERE stop_id IN (...) AND trip_id IN (...)
```

## Spojení `service_id` a `departure_time`

```sql
SELECT departure_time
FROM stop_times
LEFT JOIN trips ON trips.trip_id = stop_times.trip_id
WHERE 
    stop_id IN (
        ${...} 
    )
    AND trip_headsign = ${...}
    AND route_id = ${...}
    AND service_id IN (
        SELECT service_id
        FROM calendar 
        WHERE ${dow}=1 AND start_date <= '${d}' AND end_date >= '${d}'
        UNION SELECT service_id
        FROM calendar_dates
        WHERE date = '${d}' AND exception_type = 1
        EXCEPT SELECT service_id
        FROM calendar_dates
        WHERE date = '${d}' AND exception_type=2
    )
```

# Odkazy

- https://gist.github.com/ondras/a524e89872d29f20ba399fe49dcaa770 (sqlite schema a import)
- https://developers.google.com/transit/gtfs/reference
- https://pid.cz/o-systemu/opendata/#h-gtfs