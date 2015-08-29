Please make sure to install, configure, and start your PostgreSQL server before invoking the following instructions.

To create a new `travis` user for PostgreSQL type:

```
createuser -P -e travis
```

When it asks for a password just leave it blank.

It may be necessary to switch user to your `postgres` user before issuing the command.

Issue the following commands to create the databases:

```sql
psql -c 'create database tablespec owner travis;' -U postgres
psql -c 'create database cross_reference owner travis;' -U postgres
psql -c 'create database special_types owner travis;' -U postgres
```