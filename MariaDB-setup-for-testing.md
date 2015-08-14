MariaDB setup for testing
=========================

Please make sure to install, securly configure and start your MariaDB server.
Now to a new user `travis`, type the following after opening a mariadb console
with `mysql -u root`:

```
CREATE USER 'travis'@'localhost' IDENTIFIED BY '';
GRANT ALL PRIVILEGES ON *.* TO 'travis'@'localhost' WITH GRANT OPTION;
quit
```

After that you login with `mysql -u travis` and create the tables:

```
CREATE DATABASE tablespec;
CREATE DATABASE cross_reference;
CREATE DATABASE special_types;
```

Now you should be able to run the tests.

