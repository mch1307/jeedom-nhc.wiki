# Raspberry PI2

## Install NodeJS v 4.4.3

    wget https://nodejs.org/dist/v4.4.3/node-v4.4.3-linux-armv7l.tar.xz
    tar -xvf node-v4.4.3-linux-armv7l.tar.xz 
    cd node-v4.0.0-linux-armv7l
    sudo cp -R * /usr/local/
 
Then test install:

    sudo node -v
    sudo npm -v

## Setup supervisor

    sudo apt-get install supervisor
    
edit /etc/supervisor/conf.d/jeedom-nhc.conf


    supervisorctl reread  
    supervisorctl update 