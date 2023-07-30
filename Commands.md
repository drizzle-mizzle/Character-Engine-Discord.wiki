## 🎲 `/spawn` Commands
###### ⚡Available only for the server owner and users who have a manager role that was set in the config file under `"discord_bot_manager_role"` label
##### `cai-character` - spawn character from CharacterAI
##### `chub-character` - spawn character from CharacterHub catalog
###### Notes for both above:
  - parameter `search-query-or-character-id` - specify it with a search query if you want to find a character with finder; or with ID, if you want to spawn character with it directly
  - parameter `set-with-id` - set to True if you want to use ID in parameter above
##### `custom-character` - create your own private character

## 🎲 `/show` Commands
###### ⚡Available for everyone
##### `characters` - show all characters in this channel
##### `info` - show info about certain character
##### `cai-history-id` - get ID of the current history, available only for CharacterAI integrations
##### `history` - show last 15 messages with a character, not available for CharacterAI
##### `last-request-cost` - check how many tokens was used for the last OpenAI request
##### `messages-format` - show current messages format for whole server or certain character
##### `jailbreak-prompt` - show current jailbreak prompts for certain character

## 🎲 `/update-character` Commands
###### ⚡Available only for the server owner and users who have a manager role that was set in the config file under `"discord_bot_manager_role"` label
##### `
##### `
##### `
##### `
##### `
##### `


## 🎲 Other 'per-server' Commands
###### ⚡Available only for the server owner and users who have a manager role that was set in the config file under `"discord_bot_manager_role"` label
##### `clear-channel-webhooks` - delete all characters from this channel
##### `clear-server-webhooks` - delete all characters from this server
##### `delete-webhook` - delete certain character from this channel
##### `reset-character` - forget all history and start the chat from beginning
##### `say` - make some character say a thing
##### `hunt-user` - make character respond on the messages of certain user (or another character)
##### `stop-hunt-user` - as it says
##### `set-default-messages-format` - change messages format used for all new characters on this server by default;
##### `set-random-reply-chance` - make random character from this channel respond on the messages with certain chance;
##### `set-server-cai-user-token` - change cAI user token for this server;
##### `set-server-openai-api-token` - change OpenAI API token for this server;
##### `set-default-messages-format` - change messages format used for all new characters on this server by default;
##### `set-swipes-remove-delay` - set time after that swipe reaction buttons will be removed from the message;

## 🎲 `/admin` Commands
###### ⚡Available only for the user whos ID is placed in the config file under `"hoster_discord_id"` label
##### `list-servers` - show servers where bot is currently in
##### `block-server` - leave the server and add it to the black list, bot will refuse to join it again
##### `unblock-server` - as it says
##### `shout-out` - send message in each channel where bot have sent messages before
##### `leave-all-servers` - as it says
##### `shutdown` - kill the bot
##### `set-game` - set game status;
##### `set-status` - set presence status
##### `ping` - pong
