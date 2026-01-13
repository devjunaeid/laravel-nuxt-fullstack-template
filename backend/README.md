# Laravel - API template
This is a RESTful API template using Laravel(12.x) framework.

## Stack
- Base: Laravel(12.x). [documentation](https://laravel.com/docs)
- Auth: Laravel Sanctam
- Library: **Spatie** [Permission, Sluggable, media-library]
- Runtime: Laravel Octane.(Swoole)

## Template Setup.

### Pre-requisite
1. Make sure you have podman installed.[learn more..](https://podman.io/get-started)
2. Install `task` for easy commandline access inside container.[Learn more about Task..](https://taskfile.dev/)

### Project Setup.

- Clone Repo.
  - ```shell
    git clone git@github.com:devjunaeid/laravel-API-template.git
    cd laravel-API-template/ # change dir to template folder
    rm -rf .git #remove template git.
    git init # initialize git for new project.
    ```
- Create `.env`
  - ```shell
    cp .env.example .env # for UNIX system.
    ```
- Setup Database info inside `.env`.
  - ```dotenv
    # Config for pgsql(Container based).
    DB_CONNECTION=pgsql 
    DB_HOST=laravel_api_db # 127.0.0.1 for (non-container: host database)
    DB_PORT=5432
    DB_DATABASE=my_saas
    DB_USERNAME=root
    DB_PASSWORD=password
    ```
  - (This template only provide Postgres SQL support)
  - To use other database you have to modify `db` service in `podman-compose.yaml` file.
  - Or you can remove `db` service inside `podman-compose.yaml` file and use you own db instance.
- Build and run container for local development.
  - ```shell
    # this will build image based on Dockerfile & run container with dependency installation.
    task cbuild # equivalent: podman-compose up --build
    ```
- Generate `APP_KEY`(In new terminal).
  - ```shell
    # `task pa` runs artisan command inside dev container.
    # `--` used for passing parameter in task.
    task pa -- key:generate # `pa -- key:generate` = `php artisan key:generate`
    ```
- Run initial Migration.
  - ```shell
    task pa -- migrate # `pa -- migrate` = `php artisan migrate`
    ```
- Run Dev server(Visit `localhost:8000`).
  - ```shell
    task pa-serve # `pa-serve` = `php artisan octane:start --host=0.0.0.0 --port=8000 --watch`
    ```
- List all available `task` commands.
  - ```shell
    task --list #
    ```
- Learn More about any particular task commands.
  - ```shell
    task --summary `command-name`
    ```

## License

The template is open-sourced software licensed under the [MIT license](https://opensource.org/licenses/MIT).
