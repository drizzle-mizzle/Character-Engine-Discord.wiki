## 🎲 Basic
[`help`](#help) - info<br>
[`help-messages-format`](#help-messages-format) - info about messages format<br>
[`ping`](#ping) - pong

## 🎲 `/spawn` Commands
###### ⚡Available only for the server owner and users who have a manager role.
[`cai-character`](#cai-character) - spawn new character from CharacterAI<br>
[`chub-character`](#chub-character) - spawn new character from CharacterHub catalog<br>
[`aisekai-character`](#aisekai-character) - spawn new character from Aisekai catalog<br>
[`custom-character`](#custom-character) - create your own private character
##### Notes:
  - parameter [`search-query-or-character-id`](#search-query-or-character-id) - specify it with a search query if you want to find a character with finder; or with ID, if you want to spawn character with it directly
  - parameter [`set-with-id`](#set-with-id) - set to True if you want to use ID in parameter above

## 🎲 `/show` Commands
###### ⚡Available for everyone
[`all-characters`](#all-characters) - show all characters in this channel<br>
[`character-info`](#character-info) - show info about certain character<br>
[`cai-history-id`](#cai-history-id) - get ID of the current history, available only for CharacterAI integrations<br>
[`dialog-history`](#dialog-history) - show last 30 messages with a character, not available for CharacterAI<br>
[`last-request-cost`](#last-request-cost) - check how much tokens were used for the last request<br>
[`messages-format`](#messages-format) - show current messages format for the whole server or certain character<br>
[`jailbreak-prompt`](#jailbreak-prompt) - show current jailbreak prompts for the whole server or certain character

## 🎲 `/update` Commands
###### ⚡Available only for the server owner and users who have a manager role.
[`call-refix`](#call-refix) - change call prefix<br>
[`messages-format`](#messages-format) - change messages format<br>
[`jailbreak-prompt`](#jailbreak-prompt) - change jailbreak prompt<br>
[`avatar`](#avatar) - change character avatar<br>
[`name`](#name) - chage character name<br>
[`set-delay`](#set-delay) - change time in seconds that character will wait before responding, default value is `1`; if character responds to another character, minimal delay is `10`s<br>
[`toggle-quotes`](#toggle-quotes) - enable or disable "quotes", those contain the text of user message which character is responding to<br>
[`toggle-swipes`](#toggle-swipes) - enable or disable arrow buttons<br>
[`toggle-crutch`](#toggle-crutch) - enable or disable crutch button which is needed to force the character to proceed generation of his response<br>
[`set-random-reply-chance`](#set-random-reply-chance) - make character respond on the messages with certain chance<br>
[`set-cai-history-id`](#set-cai-history-id) - change current CharacterAI history<br>
[`jailbreak-prompt`](#jailbreak-prompt) - change jailbreak prompt<br>
[`open-ai-settings`](#open-ai-settings) - change OpenAI integration settings
##### Open-ai-settings notes:
  - parameter [`max-tokens`](#max-tokens) - character responses length, max `1000`
  - parameter [`temperature`](#temperature) - value between `0.0` and `2.0`; changes the creativity of character answers; lower value - the answers are more logical, but less creative; higher value - the answers are more creative, but less logical
  - parameter [`frequency-penalty`](#frequency-penalty) - value between `-2.0` and `2.0`; positive values penalize new tokens based on their existing frequency in the text so far, decreasing the model's likelihood to repeat the same line verbatim
  - parameter [`presence-penalty`](#presence-penalty) - value between `-2.0` and `2.0`; positive values penalize new tokens based on whether they appear in the text so far, increasing the model's likelihood to talk about new topics

## 🎲 Other 'per-server' Commands
###### ⚡Available only for the server owner and users who have a manager role.
[`delete-character`](#delete-character) - delete certain character from this channel<br>
[`clear-characters`](#clear-characters) - delete all characters from this channel or server<br>
[`copy-character-from-channel`](#copy-character-from-channel) - copy character from another channel (chat history will not be shared)<br>
[`set-channel-random-reply-chance`](#set-channel-random-reply-chance) - make random character from this channel respond on the messages with certain chance<br>
[`hunt-user`](#hunt-user) - make character respond on the messages of certain user (or another character)<br>
[`stop-hunt-user`](#stop-hunt-user) - as it says<br>
[`reset-character`](#reset-character) - forget all chat history with a character and start the chat from beginning<br>
[`set-server-messages-format`](#set-server-messages-format) - change messages format used for all new characters on this server by default<br>
[`drop-server-messages-format`](#drop-server-messages-format) - drop default messages format for this server<br>
[`set-server-jailbreak-prompt`](#set-server-jailbreak-prompt) - change jailbreak prompt used for all new characters on this server by default<br>
[`drop-server-jailbreak-prompt`](#drop-server-jailbreak-prompt) - drop default jailbreak prompt for this server<br>
[`set-server-cai-user-token`](#set-server-cai-user-token) - change cAI user token used on this server by default, [how to get](https://github.com/drizzle-mizzle/Character-Engine-Discord/wiki/Important-Notes-and-Additional-Guides#get-characterai-user-auth-token)<br>
[`set-server-aisekai-auth`](#set-server-aisekai-auth) - change Aisekai account used on this server by default (sign in with email + password)<br>
[`set-server-openai-api`](#set-server-openai-api) - change OpenAI API token used on this server by default<br>
[`say`](#say) - make some character say a thing<br>
[`block-user`](#block-user) - make characters ignore certain user on this server<br>
[`unblock-user`](#unblock-user) - as it says

## 🎲 `/admin` Commands
###### ⚡Available only for the actual bot owner.
[`status`](#status) - system info<br>
[`list-servers`](#list-servers) - show all servers where bot is currently in<br>
[`leave-all-servers`](#leave-all-servers) - as it says<br>
[`block-server`](#block-server) - leave the server and add it to the black list, bot will refuse to join it again<br>
[`unblock-server`](#unblock-server) - as it says<br>
[`block-user-global`](#block-user-global) - add user to the black list, bot will ignore all interactions from this user<br>
[`unblock-user-global`](#unblock-user-global) - as it says<br>
[`broadcast`](#broadcast) - send message in each channel where bot have sent messages before<br>
[`server-stats`](#server-stats) - show info about server<br>
[`shutdown`](#shutdown) - kill the bot<br>
[`relaunch-puppeteer`](#relaunch-puppeteer) - force browser relaunch, may help when CharacterAI integration begin to work bad<br>
[`set-game`](#set-game) - set game status<br>
[`set-status`](#set-status) - set presence status