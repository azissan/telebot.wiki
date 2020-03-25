# Introduction

This Wiki will cover [Aggregator](https://github.com/azissan/telebot/wiki/Aggregator) and [Provider](https://github.com/azissan/telebot/wiki/Provider) documentation.

`Aggregator` is web application for saving requested JSON data which is sent by UIM, enable you to allow or disallow provider for getting available data. Build with python 3.7, Django 2.2.7, Postgresql.

`Provider` is web application for saving requested JSON data which is sent by aggregator then will send data as message to Telegram Bot. Build with python 3.7, Django 2.2.7, Postgresql.

The picture below will explain how `aggregator` and `provider` works together:

![alt text](https://github.com/azissan/telebot/blob/master/intro_diagram.png "Simple Diagram")

    1. Aggregator send POST request to UIM
    2. UIM will send JSON data to aggregator and then aggregator will save data to database
    3. Provider send GET request to aggregator
    4. Aggregator send available data which is allow to provider
    5. Provider send available data as message to telegram Bot in group chat
