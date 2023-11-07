# Introduction

`DATABASE_URL` is an environment variable that is set for the application (commonly in the Docker container) which decide which backend store will be used.

There are three types:

1. SQLite3: this is ephemeral and lost on container restart
2. PostgreSQL: The Postgres Database - persistent
3. Mysql (or MariaDB): Persistent

# 