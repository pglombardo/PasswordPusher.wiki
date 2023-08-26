# 🔦 Troubleshooting

## Self Hosted with Proxy: Getting `http` URL for `https` hosted application

Make sure to have your proxy forward the `X-Forwarded-Host`, `X-Forwarded-Port` and `X-Forwarded-Proto` HTTP headers to the backend application.  This will allow the application to generate proper URLs.  See the [Proxies section in the Configuration.md](https://github.com/pglombardo/PasswordPusher/blob/master/Configuration.md#proxies) document for more information and an alternative option.

## Self Hosted: Stuck on "Pushing" When Pushing a Password (Text)

There has been an ongoing issue when self-hosted with a proxy that the "Push" button would get stuck in "Pushing...".  This is has been hard to diagnose, reproduce and is currently being investigated.

### Things to Try

1. Check the browser console for error messages
2. Increase the per second throttling limit to a higher value: `PWP__THROTTLING__SECOND=20`
3. Validate that the problem still occurs _without_ a proxy (to reduce the problem area)

### File an issue so we can investigate

To help in diagnosing, please file a new issue with the following information:

1. Docker container image and version running
2. Proxy in use and the relevant config
3. A copy of the browser console log
4. Set the environment variables `PWP__LOG_TO_STDOUT=true`, `PWP__LOG_LEVEL=debug` and reproduce the error (to generate debug logs)
5. Attach the container log output to the new issue
4. As a secondary option, the standard application log is available inside the container at `/opt/PasswordPusher/log/*.log`

This wiki entry will be updated as the investigation progresses.

Related issues: https://github.com/pglombardo/PasswordPusher/issues/1193

## Self Hosted: Stuck on "Pushing" When Pushing a File

There has been an ongoing issue when self-hosted with a proxy that the "Push" button would get stuck in "Pushing...".  This is has been hard to diagnose and reproduce.

### When Using `local` Storage

If you are getting `403 Forbidden` similar to the following:

<img width="456" alt="Screenshot 2023-08-26 at 11 26 43" src="https://github.com/pglombardo/PasswordPusher/assets/395132/50649a90-ee8a-4f97-886b-89f571ecb5e2">

then the application most likely hit throttling limits.

#### The Fix

Increase the throttling limits by setting `PWP__THROTTLING__SECOND` to a greater value (e.g `20`)

If that doesn't resolve the issue, consider issue [#1387](https://github.com/pglombardo/PasswordPusher/issues/1387) and if it applies to you.

#### File an issue so we can investigate

If still no solution has been found, please file a [new issue](https://github.com/pglombardo/PasswordPusher/issues/new?assignees=&labels=bug&projects=&template=bug_report.md&title=) with the following information:

1. Docker container image and version running
2. Proxy in use and the relevant config
3. A copy of the browser console log
4. Set the environment variables `PWP__LOG_TO_STDOUT=true`, `PWP__LOG_LEVEL=debug` and reproduce the error (to generate debug logs)
5. Attach the container log output to the new issue
4. As a secondary option, the standard application log is available inside the container at `/opt/PasswordPusher/log/*.log`

### When Using `amazon`, `google` or `microsoft` Storage

To push files, the application uses direct file uploads to storage from the browser.  This requires a CORs configuration.

To know if you are having a CORs issue, check your browser console.  After being stuck on "Pushing..." the browser console will show an error similar to:

<img width="864" alt="Screenshot 2023-08-09 at 18 46 23" src="https://github.com/pglombardo/PasswordPusher/assets/395132/f0d5aa6c-82d7-4876-b936-0259e03d1be4">

The address `http://127.0.0.1` in your case would be the URL where you are hosting the application.

If you are using `amazon`, `google` or `microsoft` for your `PWP__FILES__STORAGE` value read on.

Make sure that you have CORS configured for your backend storage.  [This is the relevant documentation](https://github.com/pglombardo/PasswordPusher/blob/master/Configuration.md#enabling-file-pushes) for your storage backend with instructions on how to configure CORS for your backend storage.

#### File an issue so we can investigate

If still no solution has been found, please file a [new issue](https://github.com/pglombardo/PasswordPusher/issues/new?assignees=&labels=bug&projects=&template=bug_report.md&title=) with the following information:

1. Docker container image and version running
2. Proxy in use and the relevant config
3. A copy of the browser console log
4. Set the environment variables `PWP__LOG_TO_STDOUT=true`, `PWP__LOG_LEVEL=debug` and reproduce the error (to generate debug logs)
5. Attach the container log output to the new issue
4. As a secondary option, the standard application log is available inside the container at `/opt/PasswordPusher/log/*.log`

Also help reduce the problem area by testing if the problem occurs when using the application _without_ a proxy.

Related issues: https://github.com/pglombardo/PasswordPusher/issues/794

## Informational: Unexpected "This link has expired" for Secret URL

**404 == Link Expired (Security Feature)**

The application will always show "Expired" for non existent pushes:

https://pwpush.com/p/doesnotexist

https://pwpush.com/f/doesnotexisteither

This is a security feature to obfuscate where pushes may have existed in the past.

So if you are getting the "expired" message for Secret URLs, it just means the Secret URL wasn't found and this is likely not the root cause of the issue.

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
* [Changing the Application environment to Production](https://github.com/pglombardo/PasswordPusher/wiki/Switch-to-Another-Backend-Database)

### Tip

With the internal deploy process described above, SQLite3 is provided by default for a quick and easy setup of the application.

If you plan to use PasswordPusher internally at your organization and expect to have multiple users concurrently creating passwords, it's advised to move away from SQLite3 as it doesn't support write concurrency and errors will occur.  

For example, on [https://pwpush.com](https://pwpush.com), I run the application with a Postgres database.

*Initiated from [this discussion](http://www.reddit.com/r/sysadmin/comments/yxps8/passwordpusher_best_way_to_deliver_passwords_to/c5zwts9) on reddit.*

See How to [Switch to Another Backend Database](https://github.com/pglombardo/PasswordPusher/wiki/Switch-to-Another-Backend-Database) for details.

