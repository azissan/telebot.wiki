## Table of contents:
* [Aggregator](#aggregator)
  * [Installation](#aggregator_installation)
  * [Configuration](#aggregator_config)
    * [Logging](#aggregator_log)
    * [Initialize](#aggregator_initialize)
    * [Automatic delete cron job](#aggregator_delete_config)
  * Test
## Aggregator
#### Aggregator_Installation
This instruction need docker & docker-compose installed on your VM, follow this instruction to [install docker](https://github.com/azissan/telebot/wiki/Install-docker-&-docker-compose-on-Ubuntu-16.04)

##### Step 1
* Assume you are on user home directory

        $ pwd
        /home/myuser

* Extract telegram-message-aggregator.zip to home directory, then change directory to src

        $ unzip telegram-message-aggregator.zip
        $ cd telegram-message-aggregator/src/

##### Step 2
* Create docker image for Python 3.7, telegram_aggregator, PostgreSql 12, Nginx 1.17

        $ docker-compose build
        $ docker-compose up -d


##### Step 3
* Run a command in django_telegram_aggregator container

        $ docker exec -it django_telegram_aggregator bash

* Creating new migrations to django models

        # python manage.py migrate

* Collects the django static files

        # python manage.py collectstatic

* Finally, create super user for django admin

        # python manage.py createsuperuser

  Then type username, email and password

  You should see output similar to the follow:

        Username: admin
        Email address: admin@localhost
        Password: 
        Password (again): 
        The password is too similar to the username.
        This password is too short. It must contain at least 8 characters.
        This password is too common.
        Bypass password validation and create user anyway? [y/N]: y
    
* Now after installation you can go to browser and login with this url `https://<your-ip-address>/admin`

***

#### Aggregator_Config
##### aggregator_log
```python

# aggregator/views.py

logging.basicConfig(
        handlers=[RotatingFileHandler('aggregator.log', maxBytes=4000000, backupCount=1)],
        level=logging.DEBUG,
        format="[%(asctime)s] %(levelname)s [%(name)s.%(funcName)s:%(lineno)d] %(message)s")

```
Here is for creating log file with name `aggregator.log` in directory `...../src/telegramMessageProvider`, log file will generate automatically with maximum size 4 MB, with `backupCount=1` which mean after file size is achive maximum size(4 MB) `aggregator.log` will renamed to `aggregator.log.1` (will replace if this exist) then will generate new `aggregator.log` and so on

##### aggregator_initialize
```python

# aggregator/views.py

init_auth=('username', 'password')
init_url = 'https://<your-ip-address>/something'
init_url_alarm = 'https://<your-ip-addres/something'
```

`init_auth` is for input authentication on UIM, 

`init_url` is API end point `Counter` on UIM

`init_url_alarm` is API end point `Alarm` on UIM

##### aggregator_delete_config

```python

# aggregator/views.py

Counter.objects.filter(time_stamp__lte=timezone.localtime(timezone.now() - timedelta(days=3))).delete()
Alarm.objects.filter(time_stamp__lte=timezone.localtime(timezone.now() - timedelta(days=3))).delete()

```
These code will delete every data in database which is 3 days old, example today is 23 March 2020 then `timedelta(days=3)` will do subtraction with 3 days so application will delete data which is 20 March 2020.

##### aggregator_schedule

```python
# aggregator/updater.py

#delete counter and alarm
    scheduler.add_job(views.delete_counter_and_alarm, 'cron', hour=0, minute = 1)
    
#Counter
    #CEE
    scheduler.add_job(views.request_post_cee_cpu, 'interval', seconds=30)
    ...

#Alarm
    scheduler.add_job(views.request_post_alarm, 'interval', seconds=30)

```

* Delete scheduler `scheduler.add_job(views.delete_counter_and_alarm, 'cron', hour=0, minute = 1)`

  This code will run delete job automatically based on `hour` and `minute`.

  `hour=0, minute = 1` means will run delete schedule every day at 00:01

  you can change this with `hour=<0-23>` and `minute=<0-59>`

* Request Counter scheduler `scheduler.add_job(views.request_post_cee_cpu, 'interval', seconds=30)`

  This code will run request POST to UIM based on `seconds`.

  `seconds=30` means will run request POST schedule every 30 seconds

  you can change this with `seconds=<0-59>`

* scheduler.add_job(views.request_post_alarm, 'interval', seconds=30)
    
***






## Installation

Use the package manager [pip](https://pip.pypa.io/en/stable/) to install foobar.

```bash
pip install foobar
```

## Usage

```python
import foobar

foobar.pluralize('word') # returns 'words'
foobar.pluralize('goose') # returns 'geese'
foobar.singularize('phenomena') # returns 'phenomenon'
```

## Contributing
Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.

Please make sure to update tests as appropriate.

## License
[MIT](https://choosealicense.com/licenses/mit/)
***
***

## Provider


# Introduction

This page will cover [Aggregator](#aggregator) and [Provider](#provider) documentation.

`Aggregator` is web application for saving requested JSON data which is sent by UIM, enable you to allow or disallow provider for getting available data. Build with python 3.7, Django 2.2.7, Postgresql.

`Provider` is web application for saving requested JSON data which is sent by aggregator then will send data as message to Telegram Bot. Build with python 3.7, Django 2.2.7, Postgresql.

The picture below will explain how `aggregator` and `provider` works together:

![alt text](https://github.com/azissan/telebot/blob/master/intro_diagram.png "Simple Diagram")

    1. Aggregator send POST request to UIM
    2. UIM will send JSON data to aggregator and then aggregator will save data to database
    3. Provider send GET request to aggregator
    4. Aggregator send available data which is allow to provider
    5. Provider send available data as message to telegram Bot in group chat