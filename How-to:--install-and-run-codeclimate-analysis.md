codeclimate is a command line interface for the Code Climate analysis platform. It allows you to run Code Climate engines on your local machine inside of Docker containers.

### Prerequisites:
The Code Climate CLI is distributed and run as a Docker image. The engines that perform the actual analyses are also Docker images. To support this, you must have Docker installed and running locally. We also require that the Docker daemon supports connections on the default Unix socket /var/run/docker.sock.

On macOS, we recommend using Docker for Mac.

### Installation:
macOS:
  ```
  brew tap codeclimate/formulae
  brew install codeclimate
  ```
  To update the brew package, use brew update first:
  ```
  brew update
  brew upgrade codeclimate
  ```
All Operating systems:
  ```
  curl -L https://github.com/codeclimate/codeclimate/archive/master.tar.gz | tar xvz
  cd codeclimate-* && sudo make install
  ```
  To upgrade to a newer version, just run the above steps again.

### Manual Docker Invocation:
The above packages pull the docker image and install a shell script wrapper. In some cases you may want to run the docker image directly.

To pull the docker image:
  ```
  docker pull codeclimate/codeclimate
  ```
To invoke the CLI via Docker:
  ```
  docker run \
  --interactive --tty --rm \
  --env CODECLIMATE_CODE="$PWD" \
  --volume "$PWD":/code \
  --volume /var/run/docker.sock:/var/run/docker.sock \
  --volume /tmp/cc:/tmp/cc \
  codeclimate/codeclimate help
  ```


### Project Setup

## Plugin installation
Plugins, or "engines", are the docker images that run analysis tools. Many different plugins are supported, and will only install the ones necessary to run analysis. As part of setting up your project, it is recommended to run ```codeclimate engines:install``` from within your repository before running ```codeclimate analyze```, and after adding any new plugins to your configuration file.


### Running Analysis
Run the following command from the project root directory:
   ```
   codeclimate analyze
   ```
   to run analysis and see a report on any issues in your repository.



## Environment Variables
To run codeclimate in debug mode:
  ```
  CODECLIMATE_DEBUG=1 codeclimate analyze
  ```
Prints additional information about the analysis steps, including any stderr produced by engines.




### Commands
A list of available commands is accessible by running codeclimate or codeclimate help.
```
$ codeclimate help

Available commands:
    analyze [-f format] [-e engine[:channel]] [--dev] [path]
    console
    engines:install
    engines:list
    help [command]
    prepare [--allow-internal-ips]
    validate-config
    version
```

The following is a brief explanation of each available command.

analyze Analyze all relevant files in the current working directory. All engines that are enabled in your .codeclimate.yml file will run, one after another. The -f (or format) argument allows you to set the output format of the analysis (using json, text, or html). The --dev flag lets you run engines not known to the CLI, for example if you're an engine author developing your own, unreleased image.

You can optionally provide a specific path to analyze. If not provided, the CLI will analyze your entire repository, except for your configured exclude_paths. When you do provide an explicit path to analyze, your configured exclude_paths are ignored, and normally excluded files will be analyzed.

You can also pipe in source in combination with a path to analyze code that is not yet written to disk. This is useful when you want to check if your source code style matches the project's. This is also a good way to implement integration with an editor to check style on the fly.

console start an interactive session providing access to the classes within the CLI. Useful for engine developers and maintainers.

engines:install Compares the list of engines in your .codeclimate.yml file to those that are currently installed, then installs any missing engines and checks for new images available for existing engines.

engines:list Lists all available engines in the Code Climate Docker Hub .

help Displays a list of commands that can be passed to the Code Climate CLI.

validate-config Validates the .codeclimate.yml file in the current working directory.

version Displays the current version of the Code Climate CLI.
