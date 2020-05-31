#### Step 1 Add @Botfather

Click [here](https://t.me/botfather) to add botfather, then click `Start`

#### Step 2 Create Telegram bot

Type `/newbot` then send to botfather, after that botfather will ask what's name and username for bot.

![alt text](https://github.com/azissan/telebot/blob/master/created%20telegram%20bot.png "created Telegrambot")

Copy telegram bot token from botfather, then paste in telegram-message-provider/settings.py

#### Step 3 Invite Bot to Group chat

Choose group you want then click `add member` and type username bot already created before then click add.

#### Step 4 Get `chat_id`

After bot joined in group chat then write `/help` in chat.

Open browser then write this in Url `https://api.telegram.org/bot<YourBOTToken>/getUpdates`

You will get result similar like this :

```
{"ok":true,"result":[{"update_id":100885198,
"message":{"message_id":323,"from":{"id":22569,"is_bot":false,"first_name":"Your","last_name":"Name","username":"yourusername"},
"chat":{"id":-123456820828,"title":"Bot telegram group","type":"supergroup"},"date":1590964406,"text":"/help","entities":[{"offset":0,"length":5,"type":"bot_command"}]}}]}
```
`chat id` from result on top is `-123456820828` then copy to telegram-message-provider/settings.py

If result is `{"ok":true,"result":[]}`, please remove and invite bot again.

If result is `{"ok":false,"error_code":409,"description":"Conflict: terminated by other getUpdates request; make sure that only one bot instance is running"}`, please stop provider on container.


