Code Climate offers organization-level settings which allow Owners to dictate which teams have the ability to change Issue Statuses or approve Pull Requests which are failing due to Code Climate. The default for these permissions is "Anyone who can view the repo".

### Prerequisites:
1. macOS:  This is the only platform this project supports
1. [Homebrew](https://github.com/CMSgov/macpro-quickstart-serverless/wiki/How-to:--install-Homebrew): A macOS package manager
1. [Docker Desktop](https://github.com/CMSgov/macpro-quickstart-serverless/wiki/How-to:--install-Docker-Desktop): Enables local support for containerization

### Steps:
1. Install codeclimate cli:
   ```
   brew tap codeclimate/formulae
   brew install codeclimate
   ```

1. Run `codeclimate version` to verify install.
   - Should print version info to the terminal (eg. `0.85.24`)