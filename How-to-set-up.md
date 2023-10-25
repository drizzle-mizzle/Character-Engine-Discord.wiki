### Option 1
**Simply [join my Discord server](https://discord.gg/JtVzgJ8Znh) and add the bot to your server.**<br>Any other info that you may need can be found there too.
<hr>

### Option 2 - Host by yourself
#### Foreword (PLEASE READ IT)
The bot is still in active development and this whole project is being managed by only one person.<br>
Thus, be ready for frequent but not really consistent little updates, lack of support, incompleteness of documentation, and that **STUFF WILL BREAK sometimes!😱**<br>
**By using it, you comply with [GPL-3.0 license](https://github.com/drizzle-mizzle/Character-Engine-Discord/blob/master/LICENSE) and oblige to distribute it under the same conditions.**<br>
Also, even though this guide is very straightforward and doesn't require you to have any programming experience, you still must have at least above-average PC-user skills to undestand some parts of it.<br>
At least, make sure you know [how to work with JSON files](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Objects/JSON#no_really_what_is_json) and [Windows Terminal](https://apps.microsoft.com/store/detail/windows-terminal/9N0DX20HK701) or [Linux Terminal](https://stackoverflow.com/a/27843605/17379773)⚡<br>

##### Basic requirements are:
- any potato CPU
- about 0.5GB of RAM if you're not going to use CharacterAI integration
- and about 1GB if you do

#### Steps:
1. [**Download**](https://docs.github.com/ru/repositories/creating-and-managing-repositories/cloning-a-repository#cloning-a-repository) and unzip the application

2. Create a new "Discord Application" (you can easily find the guides on the internet, so I won't focus on this part here)
  - Enable **Message Content Intent**

    <img width="540" src="https://github.com/drizzle-mizzle/Character-Engine-Discord/assets/55811932/762d61fc-798b-47cb-a5bc-d86bc4aac8d9"/>

  - Required bot permissions:

    <img width="540" src="https://github.com/drizzle-mizzle/Character-Engine-Discord/assets/55811932/94ff16e9-346a-4935-b2b9-543fb6aee09d"/><br>
    <img width="540" src="https://github.com/drizzle-mizzle/Character-Engine-Discord/assets/55811932/9641a481-e86d-49ab-ba82-4f7914cf0a1d"/>

3. Get your bot token and place it in `config.json` file under [**`"discord_bot_token"`**](https://github.com/drizzle-mizzle/Character-Engine-Discord/wiki/Config#discord_bot_token) label
4. Get your Discord ID and place it in `config.json` file under [**`"hoster_discord_id"`**](https://github.com/drizzle-mizzle/Character-Engine-Discord/wiki/Config#hoster_discord_id) label
5. Build and Run the application as it described [**here**](https://github.com/drizzle-mizzle/Character-Engine-Discord/wiki/Build-youself)
6. If you want to use CharacterAI, first get your user auth token as it described [**here**](https://github.com/drizzle-mizzle/Character-Engine-Discord/wiki/Important-Notes-and-Additional-Guides#get-characterai-user-auth-token) and either place it in the config file and relaunch the bot, or use `/set-server-cai-token` command. Same goes for any other API that is (or will be soon) supported.
7. Spawn the character
  - Execute any [**spawn command**](https://github.com/drizzle-mizzle/Character-Engine-Discord/wiki/Commands#-spawn-commands):<br><br>
    <img width="580" src="https://github.com/drizzle-mizzle/Character-Engine-Discord/assets/55811932/2bb01ea3-4856-4348-8cd5-6c215bd696ed"/>

  - If you want to spawn character by its ID, set `set-with-id` parameter to `True` ([**how to get an ID**](https://github.com/drizzle-mizzle/Character-Engine-Discord/wiki/Important-Notes-and-Additional-Guides#get-character-id))<br>

8. Talk with the character<br><br>
    <img width="540" src="https://github.com/drizzle-mizzle/Character-Engine-Discord/assets/55811932/f4d20784-33c5-4fe9-859e-4db1062bb928"/>

9. ⚡Read [**wiki/Commands**](https://github.com/drizzle-mizzle/Character-Engine-Discord/wiki/Commands) and [**wiki/Important-Notes-and-Additional-Guides**](https://github.com/drizzle-mizzle/Character-Engine-Discord/wiki/Important-Notes-and-Additional-Guides)⚡