## [ May be a little outdated due to frequent updates ]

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
##### `history` - show last 30 messages with a character, not available for CharacterAI
##### `last-request-cost` - check how many tokens was used for the last OpenAI request
##### `messages-format` - show current messages format for the whole server or certain character
##### `jailbreak-prompt` - show current jailbreak prompts for the whole server or certain character

## 🎲 `/update` Commands
###### ⚡Available only for the server owner and users who have a manager role that was set in the config file under `"discord_bot_manager_role"` label
##### `avatar` - set character avatar
##### `name` - set character name
##### `delay` - set time in seconds that character will wait before responding, default value is `1`, and `5` if responding to another character
##### `messages-format` - change messages format
##### `quotes` - enable or disalbe "quotes" that contain the text of user message that character is responding on
##### `swipes` - enable or disalbe arrow reaction-buttons
##### `api` - change API, not available for CharacterAI
##### `cai-history-id` - change current CharacterAI history
##### `call-refix` - change call prefix
##### `frequency-penalty` - number between -2.0 and 2.0; positive values penalize new tokens based on their existing frequency in the text so far, decreasing the model's likelihood to repeat the same line verbatim, default value is `0.9`, available only for OpenAI integrations
##### `presence-penalty` - number between -2.0 and 2.0; positive values penalize new tokens based on whether they appear in the text so far, increasing the model's likelihood to talk about new topics, default value is `0.9`, available only for OpenAI integrations 
##### `jailbreak-prompt` - change jailbreak prompt
##### `max-tokens` - change length of character responses, default value is `200`, available only for OpenAI integrations 
##### `temperature` - the creativity of the answer; lower value - the answers are more logical, but less creative; higher value - the answers are more creative, but less logical, default value is `1.05`, available only for OpenAI integrations 

## 🎲 Other 'per-server' Commands
###### ⚡Available only for the server owner and users who have a manager role that was set in the config file under `"discord_bot_manager_role"` label
##### `clear-channel-webhooks` - delete all characters from this channel
##### `clear-server-webhooks` - delete all characters from this server
##### `delete-webhook` - delete certain character from this channel
##### `reset-character` - forget all history and start the chat from beginning
##### `say` - make some character say a thing
##### `hunt-user` - make character respond on the messages of certain user (or another character)
##### `stop-hunt-user` - as it says
##### `set-default-messages-format` - change messages format used for all new characters on this server by default
##### `set-default-jailbreak-prompt` - change jailbreak prompt used for all new characters on this server by default
##### `set-random-reply-chance` - make random character from this channel respond on the messages with certain chance
##### `set-server-cai-user-token` - change cAI user token for this server, [how to get](https://github.com/drizzle-mizzle/Character-Engine-Discord/wiki/Important-Notes-and-Additional-Guides#get-characterai-user-auth-token)
##### `drop-server-cai-user-token` - use owner's cAI user token
##### `set-server-openai-api-token` - change OpenAI API token for this server
##### `drop-server-openai-api-token` - use owner's OpenAI API token
##### `set-default-messages-format` - change messages format used for all new characters on this server by default
##### `set-swipes-remove-delay` - set time after that swipe reaction buttons will be removed from the message

## 🎲 `/admin` Commands
###### ⚡Available only for the user whos ID is placed in the config file under `"hoster_discord_id"` label
##### `list-servers` - show servers where bot is currently in
##### `block-server` - leave the server and add it to the black list, bot will refuse to join it again
##### `unblock-server` - as it says
##### `shout-out` - send message in each channel where bot have sent messages before
##### `leave-all-servers` - as it says
##### `shutdown` - kill the bot
##### `set-game` - set game status
##### `set-status` - set presence status
##### `ping` - pong

## 🎲 `/help` Commands
##### `help-how-to-use`
##### `help-messages-format`