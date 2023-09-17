# Prerequirements
1. Install [git](https://www.google.com/search?q=how+to+install+git) or [GitHub Desktop](https://desktop.github.com/) and [.NET 7 SDK](https://dotnet.microsoft.com/en-us/download) 
2. Clone the repo `git clone https://github.com/drizzle-mizzle/Character-Engine-Discord.git`
3. Go to the project directory<br>
  ![image](https://github.com/drizzle-mizzle/Character-Engine-Discord/assets/55811932/bbb99c05-f77a-412d-b481-a5b3e38b1abb)

# Build and run
1. Execute `git pull` to make sure you have all the latest updates
2. Execute `dotnet build Character-Engine-Discord.csproj` to build or re-build the application<br>
  2.1 **[Needed only if you want to use CharacterAI on Linux machine]** Install [Puppeteer dependencies](https://github.com/puppeteer/puppeteer/blob/main/docs/troubleshooting.md#chrome-headless-doesnt-launch-on-unix) (for Debian-like distros: `sudo apt install libgtk-3-dev libnotify-dev libgconf-2-4 libnss3 libxss1 libasound2`)
3. Execute `dotnet run Character-Engine-Discord.csproj` to run the application

# Compile and publish (this part can be ignored as bot can work in run mode without any problems)
1. Execute `dotnet publish Character-Engine-Discord.csproj -c Release -r linux-x64 --self-contained false`<br>
  - ###### If you use Windows or macOS, change `linux-x64` to `win-x64` or `osx-x64` accordingly;<br>
  - ###### If you use 32bit system, you can change `-x64` to `-x86`, but I can't guarantee it will work flawlessly, you're on your own here<br><br>
  ![image](https://github.com/drizzle-mizzle/Character-Engine-Discord/assets/55811932/6fad92b2-3cde-4406-ae0c-3dd2e84f7d8a)

2. Go to the `Character-Engine-Discord\bin\Release\net7.0\[win|linux|osx]-x64`
3. Your built application will lay **in the `publish` folder** ready to work.

#

- You may want to add `-p:PublishSingleFile=true` parameter to the publish command, so you could get a pretty little binary file instead of the .dll mess:

```powershell
dotnet publish Character-Engine-Discord.csproj -c Release -r linux-x64 --self-contained false -p:PublishSingleFile=true
```
- But you will have to manually copy `config.json` file and `storage` folder from `[win|linux|osx]-x64` folder to the `publish` folder.

  ![image](https://github.com/drizzle-mizzle/Character-Engine-Discord/assets/55811932/3c13b93f-26f3-4c70-948a-398f4b9eb1ee)
  
  ![image](https://github.com/drizzle-mizzle/Character-Engine-Discord/assets/55811932/3c657ac1-1fa0-4a31-8c77-bfb3c7b4ca3a)
