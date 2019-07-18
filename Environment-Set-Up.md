## Trouble Shooting: `npm install -g` Permission error
Tried:sudo, but would cause more permission error with some other packages eg. sass

Solution(not perfect): `sudo chown -R $USER /usr/local/lib/node_modules`

[ Fabian von Ellerts's Answer](https://stackoverflow.com/questions/33725639/npm-install-g-less-does-not-work)

## How to Update Node.js to Latest Version

`sudo npm cache clean -f`

`sudo npm install -g n`

`sudo n stable` 