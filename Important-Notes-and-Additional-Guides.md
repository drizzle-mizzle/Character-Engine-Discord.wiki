# Get CharacterAI user auth token
1. Go to the [site](https://beta.character.ai/)
2. Open [DevTools](https://www.google.com/search?q=how+to+open+dev+tools+chrome)
3. Go to: Application > Local storage > beta.character.ai or plus.character.ai
4. Copy string from `value` in `char_token`<br>
  ![image](https://github.com/drizzle-mizzle/Character-Engine-Discord/assets/55811932/d08f805a-e094-4861-a281-b49a6701ff0f)

# Make two character talk to each other
Just cast the [`hunt-user`](https://github.com/drizzle-mizzle/Character-Engine-Discord/wiki/Commands#hunt-user---make-character-respond-on-the-messages-of-certain-user-or-another-character) command on both and make one character say something with [`say`](https://github.com/drizzle-mizzle/Character-Engine-Discord/wiki/Commands#say---make-some-character-say-a-thing) command, and the second one will respond on this message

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
  6. Call [`/update-character cai-history-id`](https://github.com/drizzle-mizzle/Character-Engine-Discord/wiki/Commands#cai-history-id---change-current-characterai-history) command and specify the value as argument.
  7. That's it. Now all your subsequent messages will be sent to this chat.