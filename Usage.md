Add the role `rtshome.pgsql` to your playbook (or your own role) as you would with any other role:

```yaml
    - hosts: servers
      tasks:
      roles:
        - rtshome.pgsql
```

The role itself doesn't do anything but adding it to your playbook allows you to use the provided `pgsql_*` modules:

```yaml
    - hosts: servers
      tasks:
        - postgresql_query:
            database: acme
            query: "SELECT * FROM config WHERE env = %(env)s
            parameters:
              env: production 
          register: query
      roles:
        - rtshome.pgsql
```
