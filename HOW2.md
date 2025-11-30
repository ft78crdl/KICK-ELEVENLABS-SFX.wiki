# AI SFX Command for Kick.com (OBS + Streamer.bot)
## Intro
> [!NOTE]
> This is vibe coded slop I did to see how hard it could be to implement. Sharing this in hopes to see some creative use in future streams from People.  
> I more or less verified if things would work if you followed these steps but I'm also aware I'm typing this for like 2 people. HMU if you struggle.

You will need an API key from ElevenLabs. There is a free Option but you will likely exhaust this very quickly (especially if you want generations longer than 5-10 seconds).  
--> Unless you are expecting People to use this regularly it might not be worth your Troubles.  
The pricing can be seen at https://elevenlabs.io/pricing?price.section=sound_effects&price.api=true#pricing-table.   
Be Aware that unless you go to the "creator" tier you are stuck with the fixed amount of gens/month with that Account (you COULD create additional ones but I don't know how they go about those).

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




## Optional: Setup local SFX files
You can spice things up (or save money) by using local SFX files. This is entirely optional and only partially makes sense to handle with the script but it's there as a functionality.  
Place whatever .mp3 you want to use in the `/sfx_library` sub directory where you extracted the script and then add them in the `library_map` section of the `config.json`. Enter the prompt you want it to trigger and the filename.  
Example: "airhorn": "my_airhorn_sound.mp3". Now, if you type "!sfx airhorn", it will play that file instead of generating the effect.  
(The OBS playback length will be set dynamically to match your mp3 and bypasses the generated length set otherwise.)
