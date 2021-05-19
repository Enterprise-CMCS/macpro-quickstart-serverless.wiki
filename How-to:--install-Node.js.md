[Node.js](https://nodejs.org/en/) is a requirement of the Serverless Framework, as well as several of this project's services. This project enforces using a specific version of node, which is specified in the file `.nvmrc`, and matches the Lambda runtime.

As of 5/19/2021, the version is `v12.20.0`.

### Prerequisites:
1. macOS:  This is the only platform this project supports
1. [nvm](https://github.com/nvm-sh/nvm): This allows easy management of node versions

### Steps:
1. Install nvm:
   ```
   curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.38.0/install.sh | bash;
   source ~/.bashrc;
   source ~/.bash_profile;
   ```

1. Run `nvm -v` to verify install.
   - should print version to terminal (eg. `0.38.0`)

1. Install NodeJS:
   ```
   nvm install 12.20.0
   ```

1. Run `node --version` to verify install.
   - should print version to terminal (eg. `v12.20.0`)

1. Use the version installed:
   ```
   nvm use v12.20.0
   ```

1. This project enforces using a specific version of node.
   - It is specified in the file `.nvmrc`, and matches the Lambda runtime.

##### Alternate Method
1. Follow the [installation instructions for macOS](https://nodejs.org/en/download/package-manager/#macos) on the Node.js website.
