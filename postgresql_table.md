## postgresql_table: add or drop a table in a remote database

- [Synopsis](#Synopsis)
- [Requirements](#Requirements)
- [Options](#Options)
- [Examples](#Examples)
- [Notes](#Notes)

### Synopsis

- add or drop a table in a remote database

### Requirements
These are requirements in the host that executes the module:
- psycopg2

### Options

parameter | required | default | choices | comments
--------- | -------- | ------- | ------- | --------
database  | no | postgres | | Name of the database to connect to.
login_host | no | localhost | | Host running the database.
login_user | no | | | The username used to authenticate with.
login_password | no | | | The password used to authenticate with.
login_unix_socket | no | | | Path to a Unix domain socket for local connections.
port | no | 5432 | | Database port to connect to.
schema | no | public | | Schema where to add/drop the table
name | yes | | | Name of the table
state | no | present | present, absent | The table state
owner | no | | | Owner of the table
columns | yes, only with state present | | | List of objects with name, type and null keys
primary_key | no | | | List with column names composing the primary key


### Examples

```yaml
# Create a table in my_app database named "config" with two columns, key and value. Key is the primary key
- postgresql_table:
    database: my_app
    name: config
    state: present
    columns:
      - {
        name: key,
        type: text,
        null: False
      }
      - {
        name: value,
        type: text,
        null: False
      }
    primary_key:
      - key

# Ensure that the config table is not present
- postgresql_table:
    database: my_app
    name: config
    state: absent
```

### Notes

This module uses psycopg2, a Python PostgreSQL database adapter.

You must ensure that psycopg2 is installed on the host before using this module.
If the remote host is the PostgreSQL server (which is the default case),
then PostgreSQL must also be installed on the remote host.

For Ubuntu-based systems, install the C(postgresql), C(libpq-dev), and C(python-psycopg2) packages
on the remote host before using this module.
