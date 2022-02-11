# Plan
The website will be running on a Raspberry Pi 3b (already owned) connected to my home network

I am still trying to obtain a domain, it will most likely be from Freenom, google hosting services, or GitHub student tools

if the website goes down, I will be able to remote into the Pi, and if this solution does not work, I can simply address the issue manually when I get home.

The website will be updated when a groupmate asks to, significantly large changes are made, and multiple times a week.

There will be a guide created to assist non deployment managers in updating the website if the deployment manager is unavailable.

# To Update
* remote into home pc using parsec.

* open remote desktop on home pc and put in ip 10.0.0.99

* log into pi using remote desktop (usr:"pi" pass:"raspberry")

* open terminal in raspi

* type in following order

* cd ~/dominators

* git pull

* cd

* sudo reboot

# To Install New Requirements

once in terminal, do the following:

* cd ~/dominators

* source delp/bin/activate

* pip install -r requirements.txt

* cd

# Nginx config file
```
 server {

    server_name www.delp.rocks;



    location / {

        include proxy_params;

        proxy_pass http://unix:/home/pi/dominators/delp.sock;

    }


    listen [::]:443 ssl ipv6only=on; # managed by Certbot
    listen 443 ssl; # managed by Certbot
    ssl_certificate /etc/letsencrypt/live/www.delp.rocks/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/www.delp.rocks/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot

}


server {
    if ($host = www.delp.rocks) {
        return 301 https://$host$request_uri;
    } # managed by Certbot



    listen 80;

    listen [::]:80;

    server_name www.delp.rocks;
    return 404; # managed by Certbot


} 
```

# Service File
```
[Unit]
Description=Gunicorn instance to serve delp web project
After=network.target

[Service]
User=pi
Group=www-data
WorkingDirectory=/home/pi/dominators
Environment="PATH=/home/pi/dominators/delp/bin"
ExecStart=/home/pi/dominators/delp/bin/gunicorn -w 3 --bind unix:delp.sock -m 007 main:app
Restart=always

[Install]
WantedBy=multi-user.target
```