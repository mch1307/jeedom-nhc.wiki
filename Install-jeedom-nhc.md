# Installation
This guide will setup jeedom-nhc in /opt/jeedom-nhc and it will be setup to run as www-data user. 
The path and user can easily be adapted to suit your needs. Please note that in case of such modification, the supervisor configuration file will need to be changed accordingly.

    cd /tmp
    wget https://github.com/mch1307/jeedom-nhc/archive/master.zip
    unzip master.zip
    cd jeedom-nhc-master
    sudo mkdir -p /opt/jeedom-nhc
    sudo cp -R * /opt/jeedom-nhc
    sudo chown -R www-data:www-data /opt/jeedom-nhc
    cd /opt/jeedom-nhc
    sudo npm install

# Configuration
The configuration is handled in conf.js and should work fine as is. 

The custom config, reflecting the local needs (ip, hostnames, keys, ...) needs to be done using NODE ENV.

The following variables are needed before launching the app:

    JEEHOST: hostname running Jeedom
    JEEAPI: Jeedom JSONRPC Api key
    JEEURL: Jeedom root url
    NHCHOST: Ip address/hostname of Niko Home Control

supervisor can be used in order to run the app, more info can be found on the Wiki