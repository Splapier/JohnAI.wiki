
# Livechat Setup (Optional)
:information_source: This is purely optional, only necessary if you want the AI to interact with livechat on YouTube/Twitch/Kick.

Create a **.env** file inside of the root directory and add as much of the following as desired:
```
#For all
CONVERSATION_LOG_FILE=path/to/conversation_log.csv
HIGH_CHAT_VOLUME=False #Many viewers typing into chat(s)

#For YouTube
YT_FETCH=False
YT_OAUTH2_JSON=client_secret.json
YT_CHANNEL_ID=YourYTChannelID
LAST_NEXT_PAGE_TOKEN=HandledAutomatically

#For Twitch
TW_FETCH=False
TW_CHANNEL=YourChannelName
TW_OWNER_ID=HandledAutomatically
TW_BOT_NAME=YourBotAccountName
TW_BOT_ID=HandledAutomatically
TW_CLIENT_ID=YourClientID
TW_CLIENT_SECRET=YourClientSecret
TW_MAX_MESSAGES=10

#For Kick
KI_FETCH=False
KI_CHANNEL=YourChannelName
```
<details>
<summary>Variable Explanations</summary>

* CONVERSATION_LOG_FILE: The .csv file which the user message AND the LLM response is written to
* HIGH_CHAT_VOLUME: Boolean. Designed to handle chat message clearing more often in live chats with more chat messages appearing. Set False if chat moves slowly.
 
**YouTube**:
* YT_FETCH: (Boolean) True if fetching youtube live chat messages
* YT_OAUTH2_JSON: The OAUTH JSON file that you get from your Dev console
* YT_CHANNEL_ID: Your YouTube channel id (NOT channel name)
* LAST_NEXT_PAGE_TOKEN: Last fetched messages from live chat -- HANDLED BY PROGRAM DO NOT TOUCH
* YT_API_KEY: Your YouTube project's API key #Deprecated in favor of OAUTH2

**TWITCH**:
* TW_FETCH: (Boolean) True if fetching twitch livechat messages
* TW_CHANNEL: Your Twitch channel name -- whatever you named your channel
* TW_OWNER_ID: The ID of your channel (streaming channel NOT the bot channel) -- Handled Automatically
* TW_BOT_NAME: Your bot account's name
* TW_BOT_ID: The ID of your bot account (NOT the streaming channel's) -- Handled Automatically
* TW_CLIENT_ID: Get it from the twitch developer console where you made your application.
* TW_CLIENT_SECRET: Get it from the twitch developer console where you made your application.

**KICK**:

* KI_FETCH: (Boolean) True if fetching Kick livechat messages
* KI_CHANNEL: Your Kick channel name.
</details>

<details>
<summary> YouTube and Twitch API setup guide</summary>

## YouTube API (Optional)
The official guide here: https://developers.google.com/youtube/v3/live/getting-started

Basic steps:
1. Navigate to the [Google API Console](https://console.cloud.google.com/apis/credentials)
2. Create a new project
3. Back at the credentials page, use the **CREATE CREDENTIALS** to generate an API key
4. Paste the API key in the **.env** file in the **YT_API_KEY** #deprecated
5. Go through the **OAuth consent screen** and setup OAuth for your project.
6. Back at the credentials page, download the **JSON** file of your OAuth client.
7. Go to Settings on youtube.com (click user icon top right)
8. Go to Advanced settings and copy the **Channel ID** to **YT_CHANNEL_ID** in **.env** file

## Twitch API (Optional)
The official guide: https://twitchio.dev/en/stable/getting-started/quickstart.html

1. Navigate to [dev.twitch](https://dev.twitch.tv/) and login with your streaming channel -- Might work with the bot as well, unsure.
2. Navigate to console (top-right click -> console) Create a new application.
2.1. OAuth Redirect URL(s) maybe can be whatever. Just some localhost like `https://localhost:8080` or `http://localhost:4343/oauth/callback` -- May not even be needed with modern system
2.2. Category is just `Chat Bot`
2.3. Client Type is `Confidential` -- You can make it `Public` if you want to.
2.4. Remember to take the `Client ID` and `Client SECRET` -- YOU WON'T SEE THE SECRET AGAIN, YOU'LL NEED TO MAKE A NEW SECRET IF YOU FORGET/LOSE IT.
3. Paste the information to the **.env** file. 
</details>