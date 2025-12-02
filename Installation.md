# AI SFX Command for Kick.com (OBS + Streamer.bot)
## Intro
> **Note:** This is "vibe coded slop" I did to see how hard it could be to implement. Sharing this in hopes to see some creative use in future streams.
> I verified it works if you follow these steps, but I'm writing this for like 2 people. HMU if you struggle.

You will need an API key from ElevenLabs. There is a free Option but you will likely exhaust this very quickly (especially if you want generations longer than 5-10 seconds).  
--> Unless you are expecting People to use this regularly it might not be worth your Troubles.   
Be Aware that unless you go to the ['creator tier'](https://elevenlabs.io/pricing?price.section=sound_effects&price.api=true#pricing-table) you are stuck with the fixed amount of gens/month with that Account (you COULD create additional ones but I don't know how they go about those).

The credit System is Setup for how a certain person thought he'd do it --> donate KICKs = you get SFX credit. With this in mind certain steps of the setup can be simplified or be tweaked eg. just limit the commands to Subs, add a cooldown to the command instead or also Award credits for Subs.


## Step 1: Download the AI SFX logic and optional files
1. Download https://github.com/ft78crdl/KICK-ELEVENLABS-SFX/archive/refs/heads/main.zip  
2. Unzip wherever you want to keep it (eg. C:\Apps\StreamerBotSFX).  

Note: This folder contains a file `config.json` which we will be updating in a few of the following steps. Open it in the Text editor to do so.


## Step 2: ElevenLabs API Setup
1. Sign up at [ElevenLabs.io](https://elevenlabs.io/).
2. When asked, choose the "Creative" platform (not sure if it asks everyone, but it's the only obvious choice with "Sound Effects" listed).
3. After being done, go to Profile > API Keys (or [click here](https://elevenlabs.io/app/developers/api-keys)).
4. Create a new key. You only need to grant access to "Sound Effects".  
<img width="523" height="560" alt="image" src="https://github.com/user-attachments/assets/56f47404-50e7-4e98-9fe8-977c25d1c66d" />  

5. Copy the presented Key you get after creating and paste it inside the quotes for `elevenlabs_api_key` in the `config.json`.


## Step 3: OBS Setup
### Enable WebSocket
First we need to make sure that the script can Control your OBS Scenes. For that we need to enable the websocket.

1. In OBS, go to Tools > WebSocket Server Settings.
2. Enable the WebSocket server.
3. Copy the Server Password and paste this password into your `config.json` file under `obs_password`.  
4. _If your Server port is something other than 4455 then also Change the number listed in the config for `obs_port`_

### Create the Sources in the OBS scene
Next we will be creating the overlay in OBS which will play the SFX.

1. Create a Group in your scene named `SFX`*.
2. Inside that group, add:
   1. Text Source (GDI+): Name it `SFX Prompt Text` _(add whatever placeholder text you want)_.
   2. Text Source (GDI+): Name it `SFX Prompt Sender` _(add whatever placeholder text you want)_.
   3. Media Source: Name it `SFX Audio 1`. Tick "Restart playback when sources becomes active".
3. Adjust things to however you want them to look. You can also add images to the group, etc.
4. Once done set the state of the group to hidden but leave the rest within visible (click the "eye" icon). 
<img width="298" height="257" alt="image" src="https://github.com/user-attachments/assets/e7d26223-997e-4660-9369-1945b770b210" />

5. Now we need to make sure we hear the SFX too. Go to Advanced Audio Properties (cog icon in mixer) → Set SFX Audio 1 to "Monitor and Output".  
<img width="352" height="257" alt="image" src="https://github.com/user-attachments/assets/829d3da2-aa94-4bce-8209-87fa22a68b7e" />  

(If not visible untick "Active source only".) 
<img width="1100" height="340" alt="image" src="https://github.com/user-attachments/assets/4b70ccd8-cb3a-4562-a14d-290aa0d51e3e" />

_I'm assuming you did a similar setup already for Kickbot TTS and have set the monitor device in the OBS settings. Otherwise do that now._  

_*the group and SFX name can be changed in the config.json but there is probably no reason to name them differently._


## Step 4: Streamer.bot setup
Streamer.bot is a cool little software that allows you tons of control over stream interactions. I'd recommend it even outside of this use case, though you gotta be less lazy than when using something like Streamlabs.  

### Basic setup   
1. Download [Streamer.bot](https://streamer.bot/api/releases/streamer.bot/1.0.1/download) (Version 1.X.X).
2. Start Streamer.bot.exe.
3. Setup the Streamer.bot login integration (required to use the KICK functions), etc. --> In general just follow their [Wiki](https://docs.streamer.bot/get-started/installation) [2](https://docs.streamer.bot/get-started/setup).
<img width="362" height="191" alt="image" src="https://github.com/user-attachments/assets/9bda60f4-5d36-4ee6-a2a0-28f67a14c7dd" />
<img width="1280" height="720" alt="image" src="https://github.com/user-attachments/assets/dcd4dbfb-4042-4a85-86c2-59c64c6c716e" />

4. You have the choice of using a bot account to send the messages as, which just means setting up another KICK account with whatever name you desire. To do so log into that account before clicking the said login button (Recommended)
<img width="1280" height="720" alt="image" src="https://github.com/user-attachments/assets/d7da00a0-d540-41e3-9ea1-a280c0d64ce8" />


### Optional: KICK plugin for additional functions
The native integration is still in active development. KICKs are not yet tracked. If you want to use those, or other things like channel point redeems we need the community kick.bot.  
(Close Streamer.bot when installing it.)

1. Download [Kick.bot plugin](https://github.com/Sehelitar/Kick.bot/releases/download/v1.1.0/Kick.bot-v1.1.0.1_SB-v1.0.zip) (for "SB-v1.0").
2. Follow the instructions as seen [here](https://github.com/Sehelitar/Kick.bot/wiki/Installation).
3. ^Since the screenshots are a bit outdated; make sure to extract the files into a subfolder `dlls` (create if required).
4. Start Streamer.bot and click "Import" at the top and locate the `actions.txt` which is within the `dlls` subdirectory.
5. In "Action & queues" right click the KickBot thing as outlined in the manual and activate the dll.
6. It should ask you to sign in as well, do that. If not prompted reopen Streamer.bot again.

### Import commands & logic
This should hopefully run smooth if you got the prerequisites done...

1. In Streamer.bot, click Import (top bar).
2. Open the `streamerbot_imports/streamerbot_commands` file included with the initial script download and import the things.

You should be getting the commands added:
* `!points` - will tell the users how many credits they have
* `!sfx` - the logic to fire the SFX script (if the user has >=100 credits)
* `!sfxon` - to enable SFX
* `!sfxoff` - to disable SFX

3. Now we need to properly link the !sfx command. Go to Actions tab and select it from the list.
4. Find the Sub-Action "Run a Program". Double-click it to edit.
<img width="1660" height="718" alt="image" src="https://github.com/user-attachments/assets/f8c18f9a-3c65-44d1-962a-5bd853809383" />

5. We now need to point it towards the directory where you unzipped the script and `streamerbotsfx.exe`. Adjust both the `Target` and `Working Directory` accordingly.  
<img width="600" height="571" alt="image" src="https://github.com/user-attachments/assets/fd5e2d29-9fc7-4061-9205-0eadeac03203" />  
  
  
IF you installed the optional Kick.bot plugin also import `streamerbot_imports/streamerbot_KICKs` the same way. Discard whatever sub actions you're not going to use after the import.

## Step 5: Verify setup



## Optional: Setup local SFX files
You can spice things up (or save money) by using local SFX files. This is entirely optional and only partially makes sense to handle with the script but it's there as a functionality.  
Place whatever .mp3 you want to use in the `/sfx_library` sub directory where you extracted the script and then add them in the `library_map` section of the `config.json`. Enter the prompt you want it to trigger and the filename.  
Example: `"airhorn": "my_airhorn_sound.mp3"`. Now, if you type "!sfx airhorn", it will play that file instead of generating the effect.  
(The OBS playback length will be set dynamically to match your mp3 and bypasses the generated length set otherwise.)
