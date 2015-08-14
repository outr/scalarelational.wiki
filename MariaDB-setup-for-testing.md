MariaDB setup for testing
=========================

Please make sure to install, securely configure, and start your MariaDB server.
To create a new user `travis`, type the following after opening a mariadb console
with `mysql -u root`:

```
CREATE USER 'travis'@'localhost' IDENTIFIED BY '';
GRANT ALL PRIVILEGES ON *.* TO 'travis'@'localhost' WITH GRANT OPTION;
quit
```

After that you login with `mysql -u travis` create the databases:

```
CREATE DATABASE tablespec;
CREATE DATABASE cross_reference;
CREATE DATABASE special_types;
```

Now you should be able to run the tests.