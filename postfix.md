## Aplikace `smtpd_*_restrictions`

- aplikují se všechny *sady* omezení (smtpd_helo_restrictions, smtpd_relay_restrictions, smtpd_recipient_restrictions, ...)
- pokud libovolná z nich skončí rejectem, zpráva se zahodí
- když se v *sadě* dojde na konec, výchozí je `permit`

Doporučení je
  1. v `relay` aplikovat omezení na open relay,
  1. v `recipient` aplikovat antispam

Výchozí `smtpd_relay_restrictions` jsou dostatečná, netřeba je měnit:
- `permit_mynetworks`: povolit odeslání z vnitřní sítě
- `permit_sasl_authenticated`: povolit odeslání autorizovaným
- `defer_unauth_destination`: zakázat, když cíl není lokální (či virtuální), ani v `relay_domains`

## Interakce s dovecotem

1. doručení
    ```
    virtual_transport = lmtp:dovecot:24
    ```
1. smtp autorizace
    ```
    smtpd_sasl_auth_enable = yes
    smtpd_sasl_type = dovecot
    smtpd_sasl_path = inet:dovecot:12345
    ```

## Interakce s DB
```
virtual_mailbox_domains = mysql:/etc/postfix/ext/virtual_mailbox_domains.cf
virtual_alias_maps = mysql:/etc/postfix/ext/virtual_alias_maps.cf
virtual_mailbox_maps = mysql:/etc/postfix/ext/virtual_mailbox_maps.cf
```

## SMTPd rozhraní

Ideálně dvě:
1. veřejné/příchozí (port 25, smtpd_tls_security_level=may, smtpd_milters=rspamd)
1. autorizované/odchozí (port 587 submission, smtpd_tls_security_level=encrypt, smtpd_milters=nic)
