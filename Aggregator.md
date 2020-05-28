## Table of contents:
* [Installation](#installation)
* [Configuration](#configuration)
  * [Initialize](#initialize)
  * [Delete old data](#delete_config)
  * [Schedule](#schedule)
  * [Compute List](#compute_list)
* [Test](#test)
## Aggregator
#### Installation
This instruction need docker & docker-compose installed on your VM, follow this instruction to [install docker](https://github.com/azissan/telebot/wiki/Install-docker-&-docker-compose-on-Ubuntu-16.04)

##### Step 1
* Assume you are on user home directory

        $ pwd
        /home/myuser

* Clone source code from github repository 

        $ git clone https://github.com/jaya-p/tnpc-telebot-aggregator.git
        $ cd telegram-message-aggregator/src/

##### Step 2
* Create docker image and container for Python 3.7, telegram_aggregator, PostgreSql 12, Nginx 1.17 and run it.

        $ docker-compose up -d

##### Step 3

* Creating new migrations to django models

        $ docker-compose exec django_telegram_aggregator python manage.py migrate

* Collects the django static files

        # docker-compose exec django_telegram_aggregator python manage.py collectstatic

* Create super user for django admin

        # docker-compose exec django_telegram_aggregator python manage.py createsuperuser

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

#### Configuration

    Please note if you change the code you must to do this command below after finish editing.
    $ docker-compose down
    $ docker-compose up -d

##### Initialize
```python

# src/telegramMessageAggregator/settings.py from line 18

UIM_AUTH_USER = 'username'
UIM_AUTH_PASSWD = 'password'
UIM_URL_COUNTER = 'https://<UIM-ip-address>/something'
UIM_URL_ALARM = 'https://<UIM-ip-addres/something'

```

`UIM_AUTH_USER` is for input UIM username and then password in `UIM_AUTH_PASSWD`

`UIM_URL_COUNTER` is API end point `Counter` on UIM

`UIM_URL_ALARM` is API end point `Alarm` on UIM


##### Delete_config

```python

# src/telegramMessageAggregator/settings.py from line 26

DAYS = 3

```
This config will automatically delete data `Counter` and `Alarm` which is 3 days old, for example if today is 23 March 2020 it will do subtraction with 3 days so application will delete data which is 20 March 2020.


##### Schedule

```python

# src/telegramMessageAggregator/settings.py from line 29

#CEE
CEE_CPU_TIME = 30
CEE_MEMORY_TIME = 30
CEE_DISK_TIME = 30

#ScaleIO
SCALEIO_CPU_TIME = 30
SCALEIO_MEMORY_TIME = 30
SCALEIO_DISK_TIME = 30

#HPE
HPE_POWER_TIME = 30
HPE_TEMPERATURE_TIME = 30

#Juniper
JUNIPER_CPU_TIME = 30
JUNIPER_MEMORY_TIME = 30
JUNIPER_INBOUND_TIME = 30
JUNIPER_OUTBOUND_TIME = 30

#ALARM
ALARM_TIME = 30
```
Setting timer for request POST to UIM for get json data then save to aggregator db. All of those in `seconds`


##### Compute_list
```python
# src/telegramMessageAggregator/settings.py from line 56

# CEE
CEE_CPU_LIST = [1,2,3]
CEE_MEMORY_LIST = [1,2,3]
CEE_DISK_LIST = [1,2,3]

#ScaleIO
SCALEIO_CPU_LIST = [1,2]
SCALEIO_MEMORY_LIST = [1,2]
SCALEIO_DISK_LIST = [1,2]

#HPE
HPE_POWER_LIST = [1,2]
HPE_TEMPERATURE_LIST = [1,2]

#Juniper
JUNIPER_CPU_LIST = [1,2]
JUNIPER_MEMORY_LIST = [1,2]
JUNIPER_INBOUND_LIST = [1,2]
JUNIPER_OUTBOUND_LIST = [1,2]
```

***

#### Test
To start test Aggregator you need to run a command in django_telegram_aggregator container with this:

    $ docker-compose exec django_telegram_aggregator python manage.py test

You should see output similar like this below if all test is pass

    ----------------------------------------------------------------------
    Ran 15 tests in 0.120s

    OK
    Destroying test database for alias 'default'...
