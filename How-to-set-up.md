### Option 1
Simply join my [Discord server](https://discord.gg/JtVzgJ8Znh) and add the bot to your server

### Option 2 - Host by yourself
##### 1. Go to the [Last Release](https://github.com/drizzle-mizzle/Character-Engine-Discord/releases/latest) page and download the version for your OS
  - (or [build it by yourself](https://github.com/drizzle-mizzle/Character-Engine-Discord/wiki/Build-youself))

##### 2. Create a new Discord application (you can easily find the guides on the internet, so I won't focus on this part here)
  - Enable **Message Content Intent**

  <img width="540" src="https://github.com/drizzle-mizzle/Character-Engine-Discord/assets/55811932/762d61fc-798b-47cb-a5bc-d86bc4aac8d9"/>

  - Required bot permissions:

  <img width="540" src="https://github.com/drizzle-mizzle/Character-Engine-Discord/assets/55811932/94ff16e9-346a-4935-b2b9-543fb6aee09d"/><br>
  <img width="540" src="https://github.com/drizzle-mizzle/Character-Engine-Discord/assets/55811932/9641a481-e86d-49ab-ba82-4f7914cf0a1d"/>

##### 3. Get your bot token and place it in `config.json` file under [`"discord_bot_token"`](https://github.com/drizzle-mizzle/Character-Engine-Discord/wiki/Config#discord_bot_token---your-bot-token) label
##### 4. Get your Discord ID and place it in `config.json` file under [`"hoster_discord_id"`](https://github.com/drizzle-mizzle/Character-Engine-Discord/wiki/Config#hoster_discord_id---your-discord-id-needed-so-you-and-only-you-could-execute-admin-commands-how-to-get) label
##### 5. Launch the bot
  - ##### **Windows:**
    - Simply run **Character-Engine-Discord.exe** file (you can launch it from the terminal too)
  - ##### **Linux:**
    - [⚠ Needed only if you want to use c.ai] Install [dependencies](https://github.com/puppeteer/puppeteer/blob/main/docs/troubleshooting.md#chrome-headless-doesnt-launch-on-unix) (for Debian-like distros: `sudo apt install libgtk-3-dev libnotify-dev libgconf-2-4 libnss3 libxss1 libasound2`);
    - `cd` to the project folder;
    - Execute `chmod 777 ./Character-Engine-Discord`;
    - Run it with `./Character-Engine-Discord`
  - ##### **WSL (Windows Subsystem for Linux) for those who have problems launching it on Windows and have zero Linux experience:**
    - See [How to Install Ubuntu on WSL2 on Windows](https://ubuntu.com/tutorials/install-ubuntu-on-wsl2-on-windows-10#1-overview);
    - In Windows, unzip bot archive in any convenient directory. I'll use `C:\` root directory for example;
    - Open WSL Ubuntu. 
    - [⚠ Needed only if you want to use c.ai] Execute `sudo apt update && sudo apt upgrade && sudo apt install libgtk-3-dev libnotify-dev libgconf-2-4 libnss3 libxss1 libasound2`;
    - Move to the bot directory: `cd /mnt/c/Character-Engine-Discord-x64` - `/mnt/c/` stands for the **C volume** as a mounted drive and `Character-Engine-Discord-x64` - for the folder that contains all the bot files;
    - Execute `chmod 777 ./Character-Engine-Discord`;
    - Run it with `./Character-Engine-Discord`
##### 6. Spawn the character
  - Execute [spawn command](https://github.com/drizzle-mizzle/Character-Engine-Discord/wiki/Commands#-spawn-commands) and provide any filters that you need:<br>
  <img width="580" src="https://github.com/drizzle-mizzle/Character-Engine-Discord/assets/55811932/2bb01ea3-4856-4348-8cd5-6c215bd696ed"/>

  - If you want to spawn character by its ID, set `set-with-id` parameter to `True`<br>
  **How to get ID**
    - CharacterAI:<br>
      ![image](https://user-images.githubusercontent.com/55811932/208032897-71a459f4-4db3-47b0-a042-d772a3f0c01b.png)

    - CharacterHub:<br>
      ![image](https://github.com/drizzle-mizzle/CharacterAI-Discord-Bot/assets/55811932/1627b0d7-aa9c-4549-b5d4-d970775b76d6)

##### 7. Talk with the character
  <img width="540" src="https://github.com/drizzle-mizzle/Character-Engine-Discord/assets/55811932/f4d20784-33c5-4fe9-859e-4db1062bb928"/>

##### 8. Read [wiki/Commands](https://github.com/drizzle-mizzle/Character-Engine-Discord/wiki/Commands) and [wiki/Important-Notes-and-Additional-Guides](https://github.com/drizzle-mizzle/Character-Engine-Discord/wiki/Important-Notes-and-Additional-Guides)