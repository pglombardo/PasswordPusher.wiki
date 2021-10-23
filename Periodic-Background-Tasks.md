# Periodic Background Tasks

There are background tasks that can be run periodically on your Password Pusher instance to:

1. run through all unexpired pushes, validate and conditionally expire them
2. delete expired and anonymous records

These tasks live in `lib/tasks/pwpush.rake` and can be run as follows:

```
rails daily_expiration
rails delete_expired_and_anonymous
```

Heroku Example:

```
heroku run --app=mypwp rails daily_expiration
heroku run --app=mypwp rails delete_expired_and_anonymous
```

## Notes

* These tasks will delete unnecessary data from your Password Pusher instance.  You should make a backup of your data as a precaution before running these tasks.  I run these tasks daily on pwpush.com so they are tested and reliable.

* When a user requests to see a secret URL, we validate if that password has expired.  If so, the push payload is deleted from the database and the user gets the "This secret link has expired" message.  The `daily_expiration` task serves to expire passwords preemptively which saves on some CPU and database calls ahead of time.

* More strategy and reasoning is available in the [task definitions](https://github.com/pglombardo/PasswordPusher/blob/master/lib/tasks/pwpush.rake) to further explain the how and why it works this way
