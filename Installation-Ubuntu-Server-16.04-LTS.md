# OS installation
1. Boot installation media
2. Select `English`
3. Select `Install Ubuntu Server`
4. Select `English - English`
5. Select `United States`
6. Select `No`
7. Select `English (US)`
8. Select `English (US)`
9. Enter a hostname
10. Optionally enter a full name
11. Enter a username
12. Enter a password
13. Do not encrypt home directory
14. Timezone is correct
15. Select `Guided - use entire disk`
16. Select disk
17. Select `Finish partitioning and write changes to disk`
18. Select `Yes`
19. Configure proxy
20. Select `Install security updates automatically`
21. Add `OpenSSH server`, then continue
22. GRUB to MBR: Select `Yes`
23. Select `Continue`

# Post-OS installation installations
1. Login
2. `sudo nano /etc/sysctl.conf`
3. Change `vm.swappiness = 60` to `vm.swappiness = 20`
4. Save and exit
5. `sudo shutdown -r now`
6. `sudo apt update`
7. `sudo apt dist-upgrade`
8. `sudo shutdown -r now`

MongoDB installation
1. `sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 2930ADAE8CAF5059EE73BB4B58712A2291FA4AD5`
2. `echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu xenial/mongodb-org/3.6 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.6.list`
3. `sudo apt update`
4. `sudo apt install -y mongodb-org`
5. `sudo service mongod start`

Node.js installation
1. `curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -`
2. `sudo apt install -y nodejs`

# Optional installations
1. `sudo apt install htop`
2. Configure SSH

# Configuration
1. `cd ~`
2. `git clone https://github.com/iaace-NA/SupportBot`
4. Add `config.json` to `~/SupportBot/` as an edited copy of `config-example.json`
5. Add API keys and owner IDs to `config.json`
6. `sudo npm install pm2 -g`
7. `cd api`
8. `npm install`
9. `cd ../discord`
10. `npm install`
11. TLS keys have to be setup in `/data/keys/`

# Startup
1. `cd ~/SupportBot`
2. `pm2 start main.json`