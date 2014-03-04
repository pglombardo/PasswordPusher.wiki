To change the front page default values (days and views expiration):

You can select default, min and max values for "expire after days" and "expire after views" by changing the values in `config/environment.rb`:

    # Controls the "Expire After Days" form settings in Password#new
    EXPIRE_AFTER_DAYS_DEFAULT = 30
    EXPIRE_AFTER_DAYS_MIN = 1
    EXPIRE_AFTER_DAYS_MAX = 90

    # Controls the "Expire After Views" form settings in Password#new
    EXPIRE_AFTER_VIEWS_DEFAULT = 10
    EXPIRE_AFTER_VIEWS_MIN = 1
    EXPIRE_AFTER_VIEWS_MAX = 100

These values are also used in the Password controller range checking code.
