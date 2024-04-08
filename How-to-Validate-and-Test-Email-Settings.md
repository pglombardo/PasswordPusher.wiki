
# Viewing the Email Settings

To better diagnose email related issues, you can open a console in the pwpush container and run the following to dump the configuration:

```
docker exec -it <containerId> /bin/bash
./bin/rails console
Rails.application.config.action_mailer.smtp_settings
```

That last command will output the Mail settings.  Validate that the settings are correct.  If you file an issue, please include this information (with sensitive information removed).

# Manually Test Email Delivery

Open a shell into the Docker container and start the "rails console":

```sh
docker exec -it <containerId> /bin/bash
./bin/rails console
```

Run this code snippet to manually send an email. Replace those email addresses with something valid:

```ruby
Mail.deliver do
  to 'your@email.com'
  from 'your@email.com'
  subject 'testing mail'
  body 'testing mail'
end
```

On error, output will be omitted.  This should identify where the issue is.  Please include this in any issue that you file.

# TLS

Some have found luck by modifying the `smtp_starttls` and `smtp_enable_starttls_auto` settings.

```sh
[1] pry(main)> Settings.mail
=> #<Config::Options raise_delivery_errors=false,
                     smtp_port=587,
                     smtp_authentication="plain",
                     smtp_enable_starttls_auto=true,
                     smtp_open_timeout=10,
                     smtp_read_timeout=10
>
```

See the [settings.yml](https://github.com/pglombardo/PasswordPusher/blob/master/config/settings.yml#L714-L720) for more details on these settings.

# Other Resources

Email configuration is unfortunately more problematic than I like given the range of setups, email servers, firewalls and more.  Thus far, there has been no easy answer to just make it work for everyone but that it ok.

We've put together this page and the community has posted suggestions and solutions.  If you are still having issues with email, please [search the issues](https://github.com/search?q=repo%3Apglombardo%2FPasswordPusher+mail&type=issues&p=2) to see the solutions others have found.

# Known Working Configurations

## GMail

```yaml
mail:
  raise_delivery_errors: true
  smtp_address: smtp.gmail.com
  smtp_port: 587
  smtp_authentication: plain
  smtp_user_name: <your gmail email>
  smtp_password: <Application-specific password>

  smtp_enable_starttls_auto: true

  smtp_open_timeout: 10
  smtp_read_timeout: 10
```

GMail requires an application specific password.  If you try to use your account password, an error is raised:

```Net::SMTPAuthenticationError: 534-5.7.9 Application-specific password required.```

See [Google: Sign in with app passwords](https://support.google.com/accounts/answer/185833?hl=en).


## Sendgrid

```yaml
mail:
  raise_delivery_errors: true

  smtp_address: smtp.sendgrid.net
  smtp_port: 587
  smtp_authentication: plain
  smtp_user_name: apikey
  smtp_password: <your password>

  smtp_starttls: true
  smtp_enable_starttls_auto: true

  smtp_open_timeout: 10
  smtp_read_timeout: 10
  mailer_sender: '"Your Name" <name@domain.com>'
```
