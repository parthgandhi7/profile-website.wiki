This is the guide to set up your Virtual environment (CentOS 7).
### 1) Install Git

`yum install git`

### 2) Install [NVM](https://github.com/creationix/nvm)

`curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.34.0/install.sh | bash`
```
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"  # This loads nvm
[ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"
```

### 3) Install some version of node.js (preferably LTS)

`nvm install --lts`

### 4) Install pm2 

`npm install pm2 -g`

### 5) Install [Nginx](https://www.cyberciti.biz/faq/how-to-install-and-use-nginx-on-centos-7-rhel-7/)

`vi /etc/yum.repos.d/nginx.repo`

Paste this text in it
```
[nginx]
name=nginx repo
baseurl=http://nginx.org/packages/mainline/rhel/7/$basearch/
gpgcheck=0
enabled=1
```

Save and close the file.

To install latest stable nginx server, run the following yum command:
`sudo yum install nginx`

First enable nginx service by running systemctl command so that it start at server boot time:

`sudo systemctl enable nginx`

Start Nginx command

`sudo systemctl start nginx`

Stop Nginx command

`sudo systemctl stop nginx`

Restart Nginx command

`sudo systemctl restart nginx`

Find status of Nginx server command

`sudo systemctl status nginx`

### 6) Enable Ports

By default most of the ports are restricted by firewall on linode servers.You must open and enable port 80 and 443 using the firewall-cmd command:

`sudo firewall-cmd --permanent --zone=public --add-service=http`

`sudo firewall-cmd --permanent --zone=public --add-service=https`

`sudo firewall-cmd --reload`

Some other useful commands:

`sudo ss -tulpn` - Verify that port 80 or 443 are opened

`ip a` - To determine your server IP.

### 7) Clone this profile-website repo and do npm install (Use `nodemailer` version 0.7.1 for now)
### 8) Start the website

`pm2 start app.js --name="profile-website"`
### 9) SELinux would prevent the connection as there is no policy allowing the connection. ([reference](https://unix.stackexchange.com/questions/196907/proxy-nginx-shows-a-bad-gateway-error/198769#198769))

You should be able to just run

`setsebool -P httpd_can_network_connect true`

and then restart nginx.

`sudo systemctl restart nginx`
### 10) Add the Nginx reverse proxy configuration file:
 `sudo nano /etc/nginx/conf.d/parthgandhi7.com.conf`

```
server {
    listen 80;

    server_name parthgandhi7.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```
Also add the below config file to enable www.parthgandhi7.com also.

 `sudo nano /etc/nginx/conf.d/www.parthgandhi7.com.conf`

```
server {
    listen 80;

    server_name www.parthgandhi7.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

`sudo systemctl restart nginx`

