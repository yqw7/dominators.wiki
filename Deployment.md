# Plan
The website will be running on a Raspberry Pi 3b (already owned) connected to my home network

I am still trying to obtain a domain, it will most likely be from Freenom, google hosting services, or GitHub student tools

if the website goes down, I will be able to remote into the Pi, and if this solution does not work, I can simply address the issue manually when I get home.

The website will be updated when a groupmate asks to, significantly large changes are made, and multiple times a week.

There will be a guide created to assist non deployment managers in updating the website if the deployment manager is unavailable.

# To Update
remote into home pc using parsec.

open remote desktop on home pc

log into pi using remote desktop (usr:"pi" pass:"raspberry")

open terminal in raspi

type in following order

cd ~/dominators

git pull

cd

sudo reboot

#Nginx config file