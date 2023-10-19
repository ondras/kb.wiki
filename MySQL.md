Přihlašování shellem / heslem:

```
mysql> SELECT user, authentication_string,plugin,host FROM mysql.user WHERE User='root';
+------+-----------------------+-------------+-----------+
| user | authentication_string | plugin      | host      |
+------+-----------------------+-------------+-----------+
| root |                       | auth_socket | localhost |
+------+-----------------------+-------------+-----------+
1 row in set (0.00 sec)
```

```
mysql> ALTER USER 'root'@’localhost’ IDENTIFIED WITH caching_sha2_password BY 'password';
```