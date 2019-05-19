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

1. Go to your home directory and create a directory for lending bot
```
cd ~
mkdir lending-bot
cd lending-bot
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
4. Run lending bot script once again to ensure that configurations were changed correctly.
```
python2.7 lendingbot.py
```

## Run lending bot as a background service 