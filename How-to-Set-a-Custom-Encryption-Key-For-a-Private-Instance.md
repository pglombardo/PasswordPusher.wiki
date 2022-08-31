Password Pusher encrypts sensitive data in the database. This requires a randomly generated encryption key for each application instance.

If you are hosting your own private instance of Password Pusher, it's suggested to create and set your own custom encryption key for the application.

# Encryption Key Generator

Every Password Password instance includes a key generator at the path `/pages/generate_key`.  See the [example on pwpush.com](https://pwpush.com/en/pages/generate_key).

# Setting the Encryption Key

The generated custom encryption key can be applied by setting an environment variable for the application: `PWPUSH_MASTER_KEY`.

`PWPUSH_MASTER_KEY=0c110f7f9d93d2122f36debf8a24bf835f33f248681714776b336849b801f693`

[Configuration.md](https://github.com/pglombardo/PasswordPusher/blob/master/Configuration.md#application-encryption) also outlines this.

# Note

If you change the encryption key on an application instance that already has data, the historical data won't be able to be read.