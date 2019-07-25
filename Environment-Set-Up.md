# AWS Side

## General Guidance
Reference: [Deploy Angular App on AWS EC2 instance](https://medium.com/@sandeeptengale/deploy-angular-app-on-aws-ec2-instance-20749f17b33e)

After ssh into ec2, set up environment:
### 1. Installations
1. Update your Ubuntu packages

`sudo yum update`

2. Install git

`sudo yum git`

3. Install npm and nodejs

Reference: [How To Install Latest Nodejs on CentOS/RHEL 7/6](https://tecadmin.net/install-latest-nodejs-and-npm-on-centos/)
`yum install -y gcc-c++ make`

`curl -sL https://rpm.nodesource.com/setup_10.x | sudo -E bash -`
Then,
`sudo yum install nodejs`

4. Install Angular CLI

`sudo npm install -g @angular/cli`

Debug[[Could not find module “@angular-devkit/build-angular”](https://stackoverflow.com/questions/50333003/could-not-find-module-angular-devkit-build-angular)]

5. Use Ngnix server
`sudo yum install -y nginx`

At this time, you may still could not see "NGNIX running page", don't worry, we could configure Ngnix later and restart to have it working successfully.

### 2. Configure Ngnix

if there were no `sites-available` or `sites-enabled`, just create them, and then "edit `http` block inside `/etc/nginx/nginx.conf` and add this line `include /etc/nginx/sites-enabled/*;`" Reference : [nginx missing sites-available directory - Mohammad AbuShady's answer](https://stackoverflow.com/questions/17413526/nginx-missing-sites-available-directory)

To avoid problems like 
1. [bind() to 0.0.0.0:80 failed (98: Address already in use)](https://easyengine.io/tutorials/nginx/troubleshooting/emerg-bind-failed-98-address-already-in-use/)
2. [Suspicious symbols on nginx config](https://serverfault.com/questions/447871/suspicious-symbols-on-nginx-config)

my final output looks like this:

### 3. Build Project
After git clone, we 

`sudo fuser -k 80/tcp`

`service nginx restart`

# Macbook Side

## Trouble Shooting: `npm install -g` Permission error
Tried:sudo, but would cause more permission error with some other packages eg. sass

Solution(not perfect): `sudo chown -R $USER /usr/local/lib/node_modules`

[ Fabian von Ellerts's Answer](https://stackoverflow.com/questions/33725639/npm-install-g-less-does-not-work)

## How to Update Node.js to Latest Version

`sudo npm cache clean -f`

`sudo npm install -g n`

`sudo n stable` 