# Symfony + Docker Starter

A minimal [Symfony 6.1](https://symfony.com) application skeleton wired to PostgreSQL
and Docker Compose, used as a starting point for new PHP projects.

## What's included

- Symfony 6.1 with Doctrine ORM and migrations
- PostgreSQL 14 via Docker Compose
- Security, form, validator, mailer, messenger, notifier bundles
- PHPUnit wired up in `phpunit.xml.dist`
- `.env` template following the [Symfony convention](https://symfony.com/doc/current/configuration.html#configuration-environments)

## Requirements

- PHP 8.1+
- Composer
- Docker (for the database)

## Quick start

```bash
composer install
docker compose up -d
php bin/console doctrine:database:create
php bin/console doctrine:migrations:migrate
symfony serve
```

## Structure

```
bin/            console and phpunit entry points
config/         bundle, route and service configuration
migrations/     Doctrine migrations
public/         web root
src/            application code (Controller, Entity, Repository)
templates/      Twig templates
tests/          PHPUnit tests
```

## License

MIT — see [LICENSE](LICENSE).
