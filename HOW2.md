# AI SFX Command for Kick.com (OBS + Streamer.bot)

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
2. When asked, choose the "Creative" platform.
3. After being done, go to Profile > API Keys (or [click here](https://elevenlabs.io/app/developers/api-keys)).
4. Create a new key. You only need to grant access to "Sound Effects".
5. Copy the presented Key and paste it inside the quotes for `elevenlabs_api_key` in the `config.json`.