# What is DATABASE_URL

`DATABASE_URL` is an environment variable that contains a URL string with information needed to connect to a database. This URL includes details like the database type (e.g., PostgreSQL, MySQL), the host, port, database name, and authentication credentials.

There are three types supported by the application:

1. SQLite3: this is ephemeral and lost on container restart
2. PostgreSQL: The Postgres Database - persistent
3. Mysql (or MariaDB): Persistent

See below for specific examples.

# SQLite3

SQLite3 is the default database type.  If DATABASE_URL is not specified, it will default to this ephemeral backend storage.

For SQLite3, the `DATABASE_URL` typically looks like this:

`sqlite3:db/db.sqlite3`

   - `sqlite3://` is the protocol.
   - `db/db.sqlite3` is the path to your SQLite database file.

   Example `DATABASE_URL` for SQLite3:

   ```
   sqlite3:///app/db/development.sqlite3
   ```

# PostgreSQL

   For PostgreSQL, the `DATABASE_URL` follows this format:

   ```
   postgres://username:password@hostname:port/database_name
   ```

   - `postgres://` is the protocol.
   - `username:password` are your PostgreSQL credentials.
   - `hostname` is the host where your PostgreSQL database is running.
   - `port` is the port number for the database (typically 5432).
   - `database_name` is the name of your PostgreSQL database.

   Example `DATABASE_URL` for PostgreSQL:

   ```
   postgres://myuser:mypassword@localhost:5432/mydatabase
   ```

_Note: `hostname` with underscores are not supported.  See [#1602](https://github.com/pglombardo/PasswordPusher/issues/1602)_

# MySQL

   For MySQL, the `DATABASE_URL` format is similar to PostgreSQL:

   ```
   mysql2://username:password@hostname:port/database_name
   ```

   - `mysql2://` is the protocol.
   - `username:password` are your MySQL credentials.
   - `hostname` is the MySQL server host.
   - `port` is the MySQL server port (typically 3306).
   - `database_name` is the name of your MySQL database.

   Example `DATABASE_URL` for MySQL:

   ```
   mysql2://myuser:mypassword@localhost:3306/mydatabase
   ```

_Note: `hostname` with underscores are not supported.  See [#1602](https://github.com/pglombardo/PasswordPusher/issues/1602)_


# MariaDB

   MariaDB is compatible with MySQL, so the `DATABASE_URL` format for MariaDB is the same as for MySQL:

   ```
   mysql2://username:password@hostname:port/database_name
   ```

   - `mysql2://` is the protocol.
   - `username:password` are your MariaDB credentials.
   - `hostname` is the MariaDB server host.
   - `port` is the MariaDB server port (typically 3306).
   - `database_name` is the name of your MariaDB database.

   Example `DATABASE_URL` for MariaDB:

   ```
   mysql2://myuser:mypassword@localhost:3306/mydatabase
   ```

_Note: `hostname` with underscores are not supported.  See [#1602](https://github.com/pglombardo/PasswordPusher/issues/1602)_


Remember to replace the placeholders in these examples (e.g., `username`, `password`, `hostname`, `port`, `database_name`) with the actual credentials and database information for your specific setup. The `DATABASE_URL` is a standardised way to specify database connection details and is commonly used in various deployment environments and hosting platforms.

# See Also

* [Docker Compose Files](https://github.com/pglombardo/PasswordPusher/tree/master/containers/docker/pwpush)
* Example [.dockerenv file](https://github.com/pglombardo/PasswordPusher/blob/master/containers/docker/pwpush-docker-env-file)
* [Helm Charts](https://github.com/pglombardo/PasswordPusher/tree/master/containers/helm)


