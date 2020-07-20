# 🔦 Troubleshooting

## Command not found: bundle

If you get something like `Command not found: bundle`, then you need to run

    gem install bundler

_If you get something like 'Command not found: gem', then you need to install Ruby. :)_

## SQLite3

If the 'bundle install' fails with 'checking for sqlite3.h... no', you have to install the sqlite3 packages for your operating system.  For Ubuntu, the command is:

```sh
sudo apt-get install sqlite3 ruby-sqlite3 libsqlite3-ruby libsqlite3-dev
```

## Running from Source

* [Switch to Another Backend Database](https://github.com/pglombardo/PasswordPusher/wiki/Switch-to-Another-Backend-Database)
* [Changing the Application environment to Production](Switch to Production Environment)
