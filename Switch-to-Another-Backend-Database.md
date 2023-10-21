# Overview

This page explains how to change the database backend **if you are developing the application or running from source code**.

If you are using the Docker container, then you can ignore this page. Password Pusher already provides a pre-built [Docker container](https://github.com/pglombardo/PasswordPusher/tree/master/containers/docker) to be used with various backends.

# Development Resources

## Config file

Which database the application uses is specified in `config/database.yml`.  The default configuration has these values for the `private` environment:

    base: &base 
      adapter: sqlite3
      timeout: 5000

    private:
      database: db/private.sqlite3
      <<: *base
    
If you wanted to switch to the postgres database, you would replace the `private` block with something similar to the following:

    private: 
      adapter: postgresql
      database: yourdbname
      username: yourdbusername
      password: yourdbpassword
      pool: 5
      timeout: 5000
      encoding: utf8
      reconnect: false

or for mysql:

    private: 
      adapter: mysql
      database: yourdbname
      username: yourdbusername
      password: yourdbpassword
      pool: 5
      encoding: utf8

For more detailed instructions, see the Ruby on Rails documentation on [configuring a database](http://guides.rubyonrails.org/getting_started.html#configuring-a-database).

Note that you will also need to add in the proper database driver gem to your `Gemfile` by simply adding

    gem "pg"

or

    gem "mysql"

and then running `bundle install`.

## Environment Variable

Ruby on Rails applications will also detect and use the `DATABASE_URL` environment variable.  If this is set, it will override the `config/database.yml` settings.  See the [Ruby on Rails documentation](http://edgeguides.rubyonrails.org/configuring.html#configuring-a-database).