# Overview

If you wish to automate creation of passwords, you can do so through the JSON API.  It is done by hitting the password endpoint (`/p.json`) with a POST-request.

The following POST data is available for `Content-Type: application/x-www-form-urlencoded`.  Only `payload` is required.  If the other options are not specified, they will set to the application defaults:

    password[payload]: mypassword 
    password[expire_after_days]: 10
    password[expire_after_views]: 2
    password[note]: 'Reference Note. Encrypted & Visible Only to You. E.g. Employee, Record or Ticket ID etc..'
    password[retrieval_step]: 'true' or 'false'
    password[deletable_by_viewer]: 'true' or 'false'

if you are executing a POST with `ContentType: application/json`, instead use valid JSON in the POST body:

```json
{
 "password": 
  {
    "payload": "mypassword",
    "expire_after_days": "2",
    "expire_after_views": "10",
    "note": "Reference Note. Encrypted & Visible Only to You. E.g. Employee, Record or Ticket ID etc..",
    "retrieval_step": "true",
    "deletable_by_viewer": "false"
   }
}
```
_See also [#106](https://github.com/pglombardo/PasswordPusher/issues/106#issuecomment-520257587) about using JSON with POST._

You can test it in your browsers' Javascript console by going to the front page of Password Pusher and enter:

    $.post('https://pwpush.com/p.json',{ 'password[payload]': 'mypassword', 'password[expire_after_days]': '2', 'password[expire_after_views]': '10' }, function(data) { alert(data.url_token) } )

Or do it via `curl`:

    curl -X POST --data "password[payload]=mypassword&password[expire_after_days]=2&password[expire_after_views]=10" https://pwpush.com/p.json

# Other Endpoints

You can append `.json` to any URL and you will get a JSON response instead of HTML.

To retrieve a password:
```
curl -X GET https://pwpush.com/p/<ID>.json
```

Or to destroy a password (regardless of views/expiration) use method DELETE
```
curl -X DELETE https://pwpush.com/p/<ID>.json
```

Note that destroy is only possible if the option was set (`password[deletable_by_viewer]` was set to true) when the password record was created.

![Screen Shot 2019-09-30 at 2 12 31 PM](https://user-images.githubusercontent.com/395132/65877692-8fdc0b00-e38c-11e9-98d7-d7f24f8d8772.png)

# Query Against Private Instances

If you are running your own private instance, these API calls are available on your instance too.

Just point these calls to your own instance.  e.g. Change the `https://pwpush.com` part to where you host your private instance such as `https://pwpush.mycompany.org/p.json`

The default for the development environment is: `http://127.0.0.1:5100/p.json`.

# Swift Example

See [this issue](https://github.com/pglombardo/PasswordPusher/issues/94#issuecomment-427871524) where [@broadwaycodez](https://github.com/broadwaycodez) provides a Swift example for accessing the JSON API.

# See also

Some public tools using this API:
- [Kamil Procyszyn](https://twitter.com/kprocyszyn/status/970413009511251968) put together a nice PowerShell script for Password Pusher in this [tools repository](https://github.com/kprocyszyn/tools).
- [lnfnunes](https://github.com/lnfnunes) created a [NodeJS CLI](https://github.com/lnfnunes/pwpush-cli) wrapper for Password Pusher to be easily used in the terminal.
- [Pavel Garmashov](https://github.com/pgarm) authored a [PoSH Module](https://github.com/pgarm/pwposh) that uses the REST API.