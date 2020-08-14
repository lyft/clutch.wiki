This page documents some common requirements and how to install them.

## NodeJS

For the build to succeed, you will need Node and NPM installed.

### OSX :green_apple: 
- Ensure `brew` is installed: https://docs.brew.sh/Installation
- `brew install node`

### Ubuntu :penguin: 
It's highly recommended to install Node and NPM from the [Nodesource PPA](https://github.com/nodesource/distributions#deb).

```
# remove old versions if necessary
sudo apt-get purge nodejs npm

# install from nodesource
curl -sL https://deb.nodesource.com/setup_14.x | sudo -E bash -
sudo apt-get install -y nodejs
```