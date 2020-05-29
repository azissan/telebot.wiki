## Table of contents:
* [Installation](#installation)
* [Configuration](#configuration)
  * [Initialize](#initialize)
  * [Automatic delete cron job](#delete_config)
  * [Schedule](#schedule)
  * [Logging](#logging)
* [Test](#test)
## Provider
#### Installation
This instruction need docker & docker-compose installed on your VM, follow this instruction to [install docker](https://github.com/azissan/telebot/wiki/Install-docker-&-docker-compose-on-Ubuntu-16.04)

##### Step 1
* Assume you are on user home directory

        $ pwd
        /home/myuser

* Clone source code from github repository 

        $ git clone https://github.com/jaya-p/tnpc-telebot-provider.git
        $ cd telegram-message-provider

##### Step 2
* Create docker image and container for Python 3.7, telegram_provider, PostgreSql 12, Nginx 1.17 and run it.

        $ docker-compose up -d

##### Step 3

* Creating new migrations to django models

        $ docker-compose exec django_telegram_provider python manage.py migrate

***

#### Configuration

    Please note if you change the code you must to do this command below after finish editing.
    $ docker-compose down
    $ docker-compose up -d

##### Initialize
```python

# telegram_message_provider/settings.py line 19

URL_AGGREGATOR = 'http://<aggregator-IP>'
AGGREGATOR_TOKEN = '<admin-aggregator-token>'
```
`URL_AGGREGATOR` is for Aggregator IP address

`AGGREGATOR_TOKEN` is for Aggregator admin token, get admin token on aggreagor click [here](https://github.com/azissan/telebot/wiki/Install-docker-&-docker-compose-on-Ubuntu-16.04)

```python
# telegram_message_provider/settings.py line 23

BOT_TOKEN = '995067009:AAEOyrMFOKyoMmJTm3P120XjpFiTvrNe7ko'
CHAT_ID = '225725469'
SEND_TIMER = 30
```
`CHAT_ID` is for telegram `chat_id`, click [here](#) to get `chat_id`

`BOT_TOKEN` is for telegram `bot_token`, click [here](#) to get `bot_token`

`SEND_TIMER` is timer for BOT to send message to telegram chat in seconds



##### Delete_config

```python

# telegram_message_provider/settings.py line 29

DAYS = 3
```
This config will automatically delete data Counter and Alarm which is 3 days old, for example if today is 23 March 2020 it will do subtraction with 3 days so application will delete data which is 20 March 2020.

#### Test
To start test Provider you need to run a command in django_telegram_provider container with this:

    $ docker-compose exec django_telegram_provider python manage.py test

You should see output similar like this below if all test is pass

    ----------------------------------------------------------------------
    Ran 6 tests in 2.181s

    OK
    Destroying test database for alias 'default'...

