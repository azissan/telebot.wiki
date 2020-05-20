## Table of contents:
* [Installation](#installation)
* [Configuration](#configuration)
  * [Initialize](#initialize)
  * [Automatic delete cron job](#delete_config)
  * [Schedule](#schedule)
  * [Logging](#logging)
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

* Finally, create super user for django admin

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

# aggregator/views.py line 64

init_auth=('username', 'password')
init_url_counter = 'https://<UIM-ip-address>/something'
init_url_alarm = 'https://<UIM-ip-addres/something'
```

`init_auth` is for input authentication on UIM, 

`init_url_counter` is API end point `Counter` on UIM

`init_url_alarm` is API end point `Alarm` on UIM

##### Delete_config

```python

# aggregator/views.py line 411

Counter.objects.filter(time_stamp__lte=timezone.localtime(timezone.now() - timedelta(days=3))).delete()
Alarm.objects.filter(time_stamp__lte=timezone.localtime(timezone.now() - timedelta(days=3))).delete()

```
These code will delete every data in database which is 3 days old, for example if today is 23 March 2020 then `timedelta(days=3)` will do subtraction with 3 days so application will delete data which is 20 March 2020.

##### Schedule

```python
# aggregator/updater.py

#Delete counter and alarm
    scheduler.add_job(views.delete_counter_and_alarm, 'cron', hour=0, minute = 1)
    
#Request Counter Schedule
    #CEE
    scheduler.add_job(views.request_post_cee_cpu, 'interval', seconds=30)
    ...

#Request Alarm Schedule
    scheduler.add_job(views.request_post_alarm, 'interval', seconds=30)

```

* Delete schedule `scheduler.add_job(views.delete_counter_and_alarm, 'cron', hour=0, minute = 1)`

  This code will run delete job automatically based on `hour` and `minute`.

  `hour=0, minute = 1` means it will run delete schedule every day at 00:01

  you can change this with `hour=<0-23>` and `minute=<0-59>`

* Request Counter schedule `scheduler.add_job(views.request_post_cee_cpu, 'interval', seconds=30)`

  This code will run request POST to UIM based on `seconds`.

  `seconds=30` means it will run request POST schedule every 30 seconds

  you can change this with `seconds=<0-59>`

* Request Alarm schedule `scheduler.add_job(views.request_post_alarm, 'interval', seconds=30)`

    This code will run request POST to UIM based on `seconds`.

  `seconds=30` means it will run request POST schedule every 30 seconds

  you can change this with `seconds=<0-59>`

##### Logging
```python

# aggregator/views.py

logging.basicConfig(
        handlers=[RotatingFileHandler('aggregator.log', maxBytes=4000000, backupCount=1)],
        level=logging.DEBUG,
        format="[%(asctime)s] %(levelname)s [%(name)s.%(funcName)s:%(lineno)d] %(message)s")

```
Here is for creating log file with name `aggregator.log` in directory `...../src/telegramMessageProvider`, log file will generate automatically with maximum size 4 MB, with `backupCount=1` which mean after file size is achive maximum size(4 MB) `aggregator.log` will renamed to `aggregator.log.1` (will replace if this exist) then will generate new `aggregator.log` and so on

***

#### Test
To start test Aggregator you need to run a command in django_telegram_aggregator container with this:

    $ docker-compose exec django_telegram_aggregator python manage.py test

You should see output similar like this below if all test is pass

    ----------------------------------------------------------------------
    Ran 15 tests in 0.120s

    OK
    Destroying test database for alias 'default'...
