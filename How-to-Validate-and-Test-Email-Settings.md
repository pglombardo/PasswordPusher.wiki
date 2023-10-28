
# Viewing the Email Settings

To better diagnose email related issues, open a console in the pwpush container and run the following:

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

On error, output should be emitted.  Please include this in any issue that you file.
