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
    
edit /etc/supervisor/conf.d/jeedom-nhc.conf as follows, customize the path of command and the environment variables to your needs:

    [program:jeedom-nhc]
    command=node /opt/jeedom-nhc/server.js
    autostart=true
    autorestart=true
    environment=NODE_ENV=production
    stderr_logfile=/var/log/jeedomnhc.err.log
    stdout_logfile=/var/log/jeedomnhc.out.log
    user=www-data
    environment=JEEHOST="jeedom IP",JEEAPI="jeedom api key",JEEURL="http://jeedom_IP (add /jeedom if needed)",NHCHOST="nhc IP",LOGLEVEL="INFO"

Update supervisor conf:

    supervisorctl reread  
    supervisorctl update 