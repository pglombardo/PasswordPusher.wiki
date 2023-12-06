# Overview

When a push expires, the password (payload) is deleted immediately from the database.  What remains is the push record with its metadata (expire settings) and the views that this push received.

The following background tasks help in expiring pushes and deleting old records that are no longer needed.

# Terminology

**Push** - one record in the Password table and its related views in the View table.  This includes the paylod (password) and the metadata about the push such as expiration settings.

**Payload** - The sensitive data posted by the user.  e.g. The password or secret note.

# Periodic Background Tasks

There are background tasks that can be run periodically on your Password Pusher instance to:

1. run through all unexpired pushes, validate and conditionally expire them
2. delete expired and anonymous records

These tasks live in `lib/tasks/pwpush.rake` and can be run as follows:

```
/opt/PasswordPusher/bin/rails daily_expiration
/opt/PasswordPusher/bin/rails delete_expired_and_anonymous
```

Heroku Example:

```
heroku run --app=mypwp rails daily_expiration
heroku run --app=mypwp rails delete_expired_and_anonymous
```

## Notes

* These tasks will delete unnecessary data from your Password Pusher instance.  You should make a backup of your data as a precaution before running these tasks.  I run these tasks daily on pwpush.com so they are tested and reliable.

* When a user requests to see a secret URL of an unexpired push, the application first validates if that password should be expired by re-validating the expiration settings.  If the push is past it's expiration, the push payload is deleted from the database and the user gets the "This secret link has expired" message.  The `daily_expiration` task serves to expire passwords _preemptively_ which saves on some CPU and database calls ahead of time.

* The secret URLs for deleted records will still show the "This Secret Link Has Expired" message as that is the default even when the secret URL is not found.  This is done for two reasons:

  1. To hide the fact if a push ever existed at a certain secret URL
  2. We don't want data for expired anonymous pushes so we delete it and show the "This Secret Link Has Expired" message as default so that old secret URLs will still be correct with the expiration message.

* Pushes that are owned by logged in users are never deleted (although their payload may have been) by these tasks so that [audit logs](https://twitter.com/pwpush/status/1437172831343755265) can be maintained.

* More strategy and reasoning is available in the [task definitions](https://github.com/pglombardo/PasswordPusher/blob/master/lib/tasks/pwpush.rake) to further explain the how and why it works this way
