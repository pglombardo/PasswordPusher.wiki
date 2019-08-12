If you wish to automate creation of passwords, you can do so through the JSON API.  It is done by hitting the password endpoint (`/p.json`) with a POST-request.

The following POST data is required for `Content-Type: application/x-www-form-urlencoded`:

    password[payload]: mypassword 
    password[expire_after_days]: 10
    password[expire_after_views]: 2

if you are executing a POST with `ContentType: application/json`, instead use valid JSON in the POST body:

```json
{
 "password": 
  {
    "payload": "mypassword",
    "expire_after_days": "2",
    "expire_after_views": "10" 
   }
}
```
_See also [#106](https://github.com/pglombardo/PasswordPusher/issues/106#issuecomment-520257587) about using JSON with POST._

You can test it in your browsers' Javascript console by going to the front page of Password Pusher and enter:

    $.post('https://pwpush.com/p.json',{ 'password[payload]': 'mypassword', 'password[expire_after_days]': '2', 'password[expire_after_views]': '10' }, function(data) { alert(data.url_token) } )

Or do it via `curl`:

    curl -X POST --data "password[payload]=mypassword&password[expire_after_days]=2&password[expire_after_views]=10" https://pwpush.com/p.json

### Swift Example

See [this issue](https://github.com/pglombardo/PasswordPusher/issues/94#issuecomment-427871524) where [@broadwaycodez](https://github.com/broadwaycodez) provides a Swift example for accessing the JSON API.

### Note

The examples above use `https://pwpush.com/p.json`.  If you are running your own version of PasswordPusher, make sure to change this URL to where you have the application hosted.   The default for the development environment is: `http://127.0.0.1:3000/p.json`.

### See also

Some public tools using this API:
- [Kamil Procyszyn](https://twitter.com/kprocyszyn/status/970413009511251968) put together a nice PowerShell script for Password Pusher in this [tools repository](https://github.com/kprocyszyn/tools).
- [lnfnunes](https://github.com/lnfnunes) created a [NodeJS CLI](https://github.com/lnfnunes/pwpush-cli) wrapper for Password Pusher to be easily used in the terminal.