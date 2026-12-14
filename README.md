# Routes Project

Project, which by given two endpoints, A and B, returns the shortest path between them (composed of multiple direct roads), the minutes needed to travel that road, and the information about the filling stations, fuels along the way.

See the Laravel Readme in /docs/README.md

## Requirements
- Either [Docker](https://docker.com/) (recommended), or
- PHP 8.3+, Composer 2, and MySQL 5.7+ / MariaDB 10.3+

## How To Run

### With Docker (recommended)
1. Clone the project and `cd` into its directory.
2. Create `.env` from `.env.example` and point it at the `db` container:
   ```dotenv
   DB_HOST=db
   DB_DATABASE=routes-db
   DB_USERNAME=root
   DB_PASSWORD=
   ```
3. Build and start the containers: `docker compose up -d --build`
4. Install the PHP dependencies inside the container (the project folder is mounted over the image, so `vendor/` comes from your checkout):
   `docker compose exec laravel-app composer install`
5. Generate the app key: `docker compose exec laravel-app php artisan key:generate`
6. Migrate and seed the database: `docker compose exec laravel-app php artisan migrate --seed`
7. Open http://localhost:8000

Stop everything with `docker compose down`. The database is kept in `./db`.

### Without Docker
1. Clone the project and `cd` into its directory.
2. Create `.env` from `.env.example`, then create the database named in `DB_DATABASE` (default `routes-database`).
3. Install dependencies: `composer install`
4. Generate the app key: `php artisan key:generate`
5. Migrate and seed the database: `php artisan migrate --seed`
6. Start the application: `php artisan serve`

### Tests
```bash
php artisan test
```
The feature tests use the `mysql_testing` connection; create the database named in `TEST_DB_DATABASE` first.

## Deployment
The app is not currently deployed anywhere. The `Dockerfile` in the project root builds a production image (PHP 8.4 + Apache), which can be run on any container host.

## SendGrid
The application has email sending functionality (in the Contact Us page - `/contacts/create`).

To use it, you should create a Single Sender, then obtain an API Key from https://sendgrid.com and then save it in the ```.env``` configuration file, alongside 
other needed information.

```dotenv
# example SendGrid configuration
SENDGRID_EMAIL=<your.email@example.com>
SENDGRID_NAME=<your.name>
SENDGRID_API_KEY=<your.sendgrid.api.key>
```

## Gmail Setup
Besides SendGrid, we use Gmail to send the tokens for password resetting.

You will need to configure the following `.env` variables. Gmail requires 2-Step Verification and an [App Password](https://myaccount.google.com/apppasswords) for `MAIL_PASSWORD`; your normal account password will not work.

Feel free to use your own mail provider and its specific settings.

```dotenv
MAIL_MAILER=<smtp||your.setting.here>
MAIL_HOST=<smtp.gmail.com||your.setting.here>
MAIL_PORT=<465||your.setting.here>
MAIL_USERNAME=<your.sender_username>
MAIL_PASSWORD=<your.app_password>
MAIL_ENCRYPTION=<ssl||your.setting.here>
MAIL_FROM_ADDRESS=<your.sender_email>
MAIL_FROM_NAME="${APP_NAME}"
```

## Acknowledgements

The resources, frameworks and platforms used for creating/distributing/testing the application

- PHP - https://php.net/
- Laravel - https://laravel.com/
- Bulma - https://bulma.io/
- Docker - https://docker.com/
- GitHub - https://github.com/
- SendGrid - https://sendgrid.com/
- Gmail - https://mail.google.com/
- MySQL/MariaDB - https://mariadb.org/ - in local development environment
- PostgreSQL - https://www.postgresql.org/ - in production environment
- Apache HTTP Server - https://httpd.apache.org/
- Taniko/Dijkstra - https://github.com/taniko/dijkstra/
- See `composer.json` and `package.json` for full list of dependencies

##### Art
- Splash Screen - https://www.reddit.com/r/mapmaking/comments/dbwlsi/region_map_oc_free_high_res_generic_region_map/

#####  Blog Posts

https://dev.to/veevidify/docker-compose-up-your-entire-laravel-apache-mysql-development-environment-45ea

https://www.digitalocean.com/community/tutorials/how-to-set-up-laravel-nginx-and-mysql-with-docker-compose

https://www.cloudsigma.com/deploying-laravel-nginx-and-mysql-with-docker-compose/

https://maruan.medium.com/how-to-install-and-set-up-laravel-8-with-docker-compose-on-ubuntu-20-04-58149fed3e2e

https://shouts.dev/dockerize-a-laravel-app-with-apache-mariadb

https://webomnizz.com/containerize-your-laravel-application-with-docker-compose/

https://stackoverflow.com/questions/18584598/how-to-persist-a-graph-data-structure-in-a-relational-database/20304574

... and many others
