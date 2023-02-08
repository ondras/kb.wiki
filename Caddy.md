## Matcher

...musí být jen `@name`, `*` nebo `/path`. Tj. nikoliv třeba `:8080`. Takže zápis

```
neco {
  reverse_proxy :8080 cil:port
}
```

**neznamená** proxování :8080->cil:port, ale proxování veškerého trafficu na dva různé upstreamy.

## HTTPS pro hostname

Když je `site address` včetně hostname, automaticky se používá HTTTPS.

```
neco:8080 {
  # automaticke HTTPS, nezavisle na portu
}

:8080 {
  # bez HTTPS
}
```

Výjimky: port 80, direktiva `auto_https`.