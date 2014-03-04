## Password API

If you wish to automate creation of passwords, you can do so through the JSON API.  It is done by hitting the password action with a POST-request. In the development environment you can use this address: http://127.0.0.1:3000/passwords.json

And you will have to send these POST variables:

    password[payload]: test 
    password[expire_after_days]: 60
    password[expire_after_views]: 1337

You can test it in your browsers javascript console by going to the frontpage of Password Pusher and type:

    $.post('http://127.0.0.1:3000/passwords.json',{ 'password[payload]': 'test', 'password[expire_after_days]': '60', 'password[expire_after_views]': '1337' }, function(data) { alert(data.url_token) } )

Or do it with curl:

    curl -d -X POST --data "password[payload]=payload&password[expire_after_days]=60&password[expire_after_views]=1337" http://127.0.0.1:3000/passwords.json
