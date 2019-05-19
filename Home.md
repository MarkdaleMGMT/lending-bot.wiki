# Setting up lending bot on Linux Instance

## Install Prerequisites


1. Lending bot uses Python 2. Ensure python 2 and pip are installed
```
sudo apt install python2.7 python-pip
```

2. Check if python installed correctly
```
python2.7 --version
pip --version
```

You should see an output similar to sample shown below
```
root@phpmyadmin-ayesha:~# python2.7 --version
Python 2.7.15rc1
root@phpmyadmin-ayesha:~# pip --version
pip 9.0.1 from /usr/lib/python2.7/dist-packages (python 2.7)
```

## Download source code
We will be setting up two lending bots, one for Poloniex and the other for Bitfinex. Therefore, you need to repeat the steps in this section for both the exchanges.


1. Go to your home directory and create a directory for lending bot. Replace **_exchange_** with either **poloniex** or **bitfinex** in the command below
```
cd ~
mkdir lending-bot
cd exchange-lending-bot
```

2. Download source code into the current directory


```
git clone https://github.com/MarkdaleMGMT/lending-bot.git . 
```

## Configure and run lending bot

1. Install required python libraries
```
pip install -r requirements.txt
```

2. Run the lending bot script. This will rename the configuration file from default.cfg.example to default.cfg
```
python2.7 lendingbot.py
```
![image](https://user-images.githubusercontent.com/8964380/57977550-e68e0d00-79c8-11e9-8a48-c8cdc25b7ab9.png)

3. Edit the configurations. Make sure you edit the **[DATABASE]** and **[API]** sections.
```
nano default.cfg
```

Also, if you want to run a web portal to monitor the status of your lending bot, make sure the following config parameters are set as show below. Replace <port> with an unused port number

```
...
jsonfile = www/botlog.json
jsonlogsize = 200
...
startWebServer = true
...
customWebServerAddress = 0.0.0.0
customWebServerPort = <port>
```

4. Run lending bot script once again to ensure that configurations were changed correctly.
```
python2.7 lendingbot.py
```
> You should now have 2 folders in your root directory: **_poloniex-lending-bot_** and **_bitfinex-lending-bot_**

## Run lending bot as a background service 
The steps in this section also need to be repeated for both Poloniex and Bitfinex.

1. Create a file for the service. Replace _**exchange**_ with either **poloniex** or **bitfinex**

```
nano /lib/systemd/system/exchange-lendingbot.service
```

2. Paste the following contents in the below file. Replace _**Exchange**_ with **Poloniex**/**Bitfinex** and _**exchange**_ with  **poloniex** / **bitfinex**

```
[Unit]
Description=Exchange LendingBot service
After=network.target

[Service]
Type=simple
ExecStart=/usr/bin/python2.7 /root/exchange-lending-bot/lendingbot.py
WorkingDirectory=/root/exchange-lending-bot
RestartSec=10
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

3. Grant permissions to the service file. Replace _**exchange**_ with either **poloniex** or **bitfinex** in the command below
```
chmod 644 /lib/systemd/system/exchange-lendingbot.service
```

4. Start the service
```
sudo service exchange-lendingbot start
```

5. View the status of the service

```
sudo service exchange-lendingbot status
```

## Setup a web portal

1. Allow firewall access. Replace _**<port>**_ with the port number configured for that lending both
```
sudo ufw allow <port>/tcp
```

2. Access web portal : http://ipaddress:port/lendingbot.html

> Every time any of the configuration is changed, the lending bot service needs to be restarted
`sudo service exchange-lendingbot restart`
