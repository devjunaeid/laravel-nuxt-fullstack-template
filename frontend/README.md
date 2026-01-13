# Nuxt Template with minimal config

Minimal Nuxt Template with. NuxtUI, NuxtIcon, Pinia, Pinia PersistedState enabled.

## Template Setup.

### Pre-requisite
1. Make sure you have podman installed.[learn more..](https://podman.io/get-started)
2. Install `task` for easy commandline access inside container.[Learn more about Task..](https://taskfile.dev/)

### Project Setup.

- Clone Repo.
  - ```shell
    git clone git@github.com:devjunaeid/nuxt-template.git
    cd nuxt-template/ # change dir to template folder
    rm -rf .git #remove template git.
    git init # initialize git for new project.
    ```
- Build and run container for local development.
  - ```shell
    #this will build image based on Dockerfile & run container with dependency installation.
    task cbuild # equivalent: podman-compose up --build
    ```
- Run Dev server in new terminal(Visit `localhost:3000`).
  - ```shell
    task dev # `task dev` = `npm run dev`
    ```
- Build Project (Accept build arguments: optional).
  - ```shell
    task build `-- your args(optional)` # `task build` = `npm run build`
    ```
- Run Build Preview.(Visit `localhost:3000`).
  - Note: Before running preview command you have to build your project using `task build` command.
  - ```shell
    task preview # `task preview` = `npm run dev`
    ```
- Run npm commands inside local dev environment.
  - ```shell
    task npm `-- your command` # `task npm --` = `npm {then your arguments}`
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