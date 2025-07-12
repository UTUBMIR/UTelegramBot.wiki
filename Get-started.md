# Simple programs

```cpp
void start(Bot& bot, const std::string& chatId) {
    bot.SendTextMessage(chatId, "Hello with a standart message!"); // send text message back in same chat, using "chatId"
}

int main() {
    Bot bot("0123456789:AAB11aaAaaaAAaaAAAAA1A-A2aAa1aaaaaA"); // your bot token

    bot.setCommand("/start", start); // call "start" function then user sends "/start" message

    bot.startLoop(); // start bot main loop (in a separate thread)

    bot.joinLoop(); // wait untill bot loop is stoped, "join to bot loop"


    return 0;
}
```
![image](https://github.com/user-attachments/assets/8536f7b3-4c80-44b0-9b3c-b428b9c4ceb2)

this code sends "_Hello with a standart message!_" each time user sends "_/start_" message or then user clicked "_start_" button.


***


```cpp
void start(Bot& bot, const std::string& chatId) {
    static std::string inlineKeyboard = Bot::CreateInlineKeyboard( // create reply markup keyboard
        BOT_INLINE_BUTTONS{
        {"yes", "yes", "no", "no"}, // {name, reply data}
        {"maybe", "maybe"} // {name, reply data}
        }
    );

    bot.SendTextMessage(chatId, "Hello with a standart message!"); // send text message back in same chat, using "chatId"
    bot.SendTextMessage(chatId, "Are you a human?", inlineKeyboard); // send text message back in same chat, using "chatId", with reply markup (buttons)
}

void yes(Bot& bot, const std::string& chatId) {
    bot.SendTextMessage(chatId, "You are a human!"); // send text message back in same chat, using "chatId"
}

void no(Bot& bot, const std::string& chatId) {
    bot.SendTextMessage(chatId, "You are a robot!"); // send text message back in same chat, using "chatId"
}

void maybe(Bot& bot, const std::string& chatId) {
    bot.SendTextMessage(chatId, "You are a human, but you are not sure!"); // send text message back in same chat, using "chatId"
}

int main() {
    Bot bot("0123456789:AAB11aaAaaaAAaaAAAAA1A-A2aAa1aaaaaA"); // your bot token

    bot.setCommand("/start", start); // call "start" function then user sends "/start" message
    bot.setReplyButton("yes", yes); // call "yes" function then user presses "yes" reply markup button
    bot.setReplyButton("no", no); // call "no" function then user presses "no" reply markup button
    bot.setReplyButton("maybe", maybe); // call "maybe" function then user presses "maybe" reply markup button

    bot.startLoop(); // start bot main loop (in a separate thread)

    bot.joinLoop(); // wait untill bot loop is stoped, "join to bot loop"


    return 0;
}
```
![image](https://github.com/user-attachments/assets/3f9ae198-68aa-4fe8-9182-e07503823501)
_pressed: yes, no, maybe_

this code sends "_Hello with a standart message!_" each time user sends "_/start_" message or then user clicked "_start_" button.
and each time user presses a button - corresponfing function calls.