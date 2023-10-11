# Get CharacterAI user auth token
1. Go to the [site](https://character.ai/) and login into your account
2. Open [DevTools](https://www.google.com/search?q=how+to+open+dev+tools+chrome)
3. Go to Application -> Local storage -> beta.character.ai or plus.character.ai/
4. Copy string from `value` in `char_token` field<br>
  ![image](https://github.com/drizzle-mizzle/Character-Engine-Discord/assets/55811932/d08f805a-e094-4861-a281-b49a6701ff0f)

# Get character ID
- CharacterAI:<br>
  ![image](https://user-images.githubusercontent.com/55811932/208032897-71a459f4-4db3-47b0-a042-d772a3f0c01b.png)

- CharacterHub:<br>
  ![image](https://github.com/drizzle-mizzle/CharacterAI-Discord-Bot/assets/55811932/1627b0d7-aa9c-4549-b5d4-d970775b76d6)

# Make two character talk to each other
1. Simply cast the [`hunt-user`](https://github.com/drizzle-mizzle/Character-Engine-Discord/wiki/Commands#hunt-user---make-character-respond-on-the-messages-of-certain-user-or-another-character) command on both characters so they would "hunt" each other. Alternatively, you can spawn two characters in some separate channel and [`set-channel-random-reply-chance`](https://github.com/drizzle-mizzle/Character-Engine-Discord/wiki/Commands#set-channel-random-reply-chance---make-random-character-from-this-channel-respond-on-the-messages-with-certain-chance) to `100%`, but it will make them respond on literally each message in this channel.
2. Make one character say something with the [`say`](https://github.com/drizzle-mizzle/Character-Engine-Discord/wiki/Commands#say---make-some-character-say-a-thing) command, or execute [`reset-character`](https://github.com/drizzle-mizzle/Character-Engine-Discord/wiki/Commands#reset-character---forget-all-chat-history-with-a-character-and-start-the-chat-from-beginning) command to make this character send its greeting message.
3. The second character will respond on the message of the first one and they will continue talking.

# Restore CharacterAI history from your browser:
In case you want to continue a *chat history* that you started in your browser, or if you lost all your chats with the bot and want to restore some of these, you can use [`/update-character cai-history-id`](https://github.com/drizzle-mizzle/Character-Engine-Discord/wiki/Commands#cai-history-id---change-current-characterai-history) command.<br>
Steps:
  1. Open a chat with a needed character:<br>
    ![image](https://github.com/drizzle-mizzle/CharacterAI-Discord-Bot/assets/55811932/e17955ab-d000-409d-bd28-34f7e1cb223d)
  2. Go to the Saved Chats page and choose some chat:<br>
    <img width="300" src="https://github.com/drizzle-mizzle/CharacterAI-Discord-Bot/assets/55811932/8427f1ac-23fe-4515-9844-98987dbef068"/>
    <img width="300" src="https://github.com/drizzle-mizzle/CharacterAI-Discord-Bot/assets/55811932/b35df221-d869-431e-a652-cf0b9785a71a"/>

  4. Open it and look at the adress bar of your browser. You will see a link to the chat with a character and id of the *current history*, it will be right after `hist=...` part:<br>
    ![image](https://github.com/drizzle-mizzle/CharacterAI-Discord-Bot/assets/55811932/822e1152-f502-4fe9-a5b3-68a4088200f1)
  5. Copy its value (after `=`) and open Discord.
  6. Call [`/update cai-history-id`](https://github.com/drizzle-mizzle/Character-Engine-Discord/wiki/Commands#cai-history-id---change-current-characterai-history) command and specify the value as argument.
  7. That's it. Now all your subsequent messages will be sent to this chat.