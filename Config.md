##### `"db_file_name"` - Name of the database file located in `storage` folder.
##### `"db_connection_string"` - If specified, will override the setting above; change only if you know what you're doing.
##### `"db_enable_logging"` - Log all SQL queries.
<h2>

##### `"discord_bot_token"` - Your bot token.
##### `"discord_bot_manager_role"` - The name of role that will be created on guild join; it will allow users to execute some commands.
<h2>

##### `"hoster_discord_id"` - Your discord ID, needed so you and only you could execute admin commands; [how to get](https://www.androidpolice.com/how-to-find-discord-id).
##### `"discord_logs_channel_id"` - Channel where bot will send notifications and errors; it has to be allowed to send messages there.
##### `"no_permission_file"` - Name of the gif or image file located in `storage` folder that will be displayed when user without manager role will try to execute command; set with `null` to disable.
<h2>

##### `"rate_limit"` - Amount of interactions one user is allowed to do with the bot in one minute; better leave it as it is.
##### `"max_characters_per_channel"` - Characters per channel limit, can be only 15 or less, as Discord won't allow to create more than 15 webhooks in a single channel.
<h2>

##### `"use_character_ai"` - c.ai requires to use a very heavy PuppeteerSharp library, so it can be considered unneeded.
##### `"character_ai_default_user_auth_token"` - Will be used on each server by default if owner won't specify his personal one.
##### `"character_ai_default_plus_mode"` - Set with true if you have c.ai+ on your "default" account.
##### `"puppeteer_browser_type"`
##### `"puppeteer_browser_directory"` - Directory where bot will download browser into; better leave it as it is.
##### `"puppeteer_browser_executable_path"` - Full path to the browser executable file, you better not touch it unless you REALLY need it.
<h2>

##### `"open_ai_default_api_endpoint"` - OpenAI API endpoint that will be used on each server by default, can be set with reverse-proxy.
##### `"open_ai_default_api_token"` - Will be used on each server by default if owner won't specify his personal one.
##### `"open_ai_default_model"` - "gpt-3.5-turbo" / "gpt-4"