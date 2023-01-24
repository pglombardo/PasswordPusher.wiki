
## Ephemeral

```sh
git clone git clone https://github.com/pglombardo/PasswordPusher.git
cd PasswordPusher
bundle install
docker build . -f ./containers/docker/pwpush-ephemeral/Dockerfile -t pwpush-e-private:latest
```

## PostgreSQL

```sh
git clone git clone https://github.com/pglombardo/PasswordPusher.git
cd PasswordPusher
bundle install
docker build . -f ./containers/docker/pwpush-postgres/Dockerfile -t pwpush-p-private:latest
```

## MySQL or MariaDB

```sh
git clone git clone https://github.com/pglombardo/PasswordPusher.git
cd PasswordPusher
bundle install
docker build . -f ./containers/docker/pwpush-mysql/Dockerfile -t pwpush-m-private:latest
```

# Related

* https://hub.docker.com/u/pglombardo