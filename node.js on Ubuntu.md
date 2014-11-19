First, install nodejs from the PPA repository (see also [http://askubuntu.com/a/83290](http://askubuntu.com/a/83290)):

```
sudo add-apt-repository ppa:chris-lea/node.js
sudo apt-get update
sudo apt-get install nodejs
```

To prevent problems with access rights of globally installed node modules (the ones where use use npm install -g) we suggest to create your own folder for storing these modules. This could look like this for example:

```
mkdir ~/.npm_global
sudo npm config set prefix ~/.npm_global -g
```

If you did this, the binaries that npm installs globally (e.g. `grunt`) will be linked from `~/.npm_global/bin`. Therefore you have to add this path to your `PATH` variable. You can do this by adding the following line to `~/.bash_aliases`.

```
export PATH="$PATH:$HOME/.npm_global/bin"
```

Now you are ready to install the few global node modules that we need for Scenarioo.

```
npm install -g yo grunt-cli bower phantomjs
```