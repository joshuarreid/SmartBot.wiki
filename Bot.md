# Bot.py
The bot class is what the main program calls. It listens to the messages in the group chat waiting for a command to be called.

## Methods

### Bot.listen(self)
Listens for commands in the chat by retrieving the message after the most previous one. After it refreshes (2 second intervals), if a new message is sent in the group chat it checks if there is a !{command} present. If a command is present inside the message, it calls the command handler to execute the command.
       

```python
    def listen(self):
        while True:
            fetchedMessageList = []
            fetchedMessageList = list(group.messages.list_after(message_id=self.recentMessageID))
            if len(fetchedMessageList) != 0:
                mostRecentMessage = fetchedMessageList[0]
                botResponse = self.command_handler.execute(mostRecentMessage.text, mostRecentMessage.name,
                                                           mostRecentMessage.user_id)
                self.recentMessageID = mostRecentMessage.id

                if botResponse == "!reboot":
                    client.bots.post(bot_id=bot_id, text="Rebooting!")
                    print("Bot is rebooting")
                    break

            time.sleep(2)

```
