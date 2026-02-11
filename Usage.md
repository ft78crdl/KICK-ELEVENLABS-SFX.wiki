# Available commands
See [available commands](https://github.com/ft78crdl/KICK-ELEVENLABS-SFX/wiki/Commands) for help on how to use them.   
The most important one is obviously `!sfx` 😊. Don't think much else needs to be explained.

# How to run (after installation)
1. Start Streamer.bot.
2. Start `run.bat` from within the directory you unzipped `KICK-ELEVENLABS-SFX` to. Don't close the window that opens!

# Help & Troubleshooting
* Within Streamer.bot, make sure you are logged into all the services.  
<details>
<summary>How to check?</summary>

The top-right will show a yellow dot if the official Kick isn't connected:  
<img width="264" alt="image" src="https://github.com/user-attachments/assets/45c0f4ae-db30-4a43-a726-072ff827a811" />
  
The bottom right will show the status on the Streamer.bot login:  
<img width="314" alt="image" src="https://github.com/user-attachments/assets/4c84c7e3-0ea8-44f2-9bbc-3e8b5a113a68" />

The Kick.bot extension will show it's sign in status on program start. Otherwise you can go "Actions" --> "KickBot" and right click the "Test" trigger and say "Test trigger" for it to open the authentication window:  
<img width="540" alt="image" src="https://github.com/user-attachments/assets/ebb8c765-9bb3-4205-8be4-9f2002972f31" />
</details>

* Ensure the SFXServer is running (start `run.bat`).
* Restart OBS if you changed things in the `config.json`.
* Verify the widget by opening it directly in your browser `http://127.0.0.1:5123/`.
* Check in the Admin panel if something is connected `http://127.0.0.1:5123/admin`.
* Ensure that "Control audio via OBS" is active and you have a monitoring device configured.
* Check the "Action History" within Streamer.bot if commands do nothing.
* Check `\logs` withing the SFX directory or Streamer.bot.

# Customize length of generated SFX
Open the `config.json` in an editor and change the `max_duration` value to X seconds (default is 23 like on FTL).

# Elevenlabs prompt influence
This is [defined](https://audio-generation-plugin.com/elevenlabs-mastering-sound-effect-prompts/) by them the following way:  
Prompt Influence Slider: This controls how closely the AI adheres to your prompt. A higher setting means the AI will try to match your description exactly, while a lower setting allows for more creative interpretation. Experiment with this to find the perfect balance between precision and unexpected creativity.  
  
To change it open `config.json` in an editor and adjust `prompt_influence` to something between 0.0 and 1.0. Fishtank supposedly uses a value above 0.5.

# SFX Library / presets
You can spice things up (or save money) by using local SFX files. This is entirely optional but I did include some examples.  
  
Place whatever .mp3 files you want to use in the `/sfx_library` sub directory where you extracted the script. They will be triggered by it's exact file name! If you don't like certain sounds just delete them from this directory.  
To turn this off completely set `enable_local_library` to `false` in the `config.json` and disable the `!sounds` command within Streamer.bot.
  
Note: the playback length will be set dynamically to match your .mp3 and bypasses the length limit defined in the config.json!

# Change SFX pricing and buy-ins
I've setup some variables to edit if you want to change the pricing structure for the SFX. In Streamer.bot go to the "Action" sections and select "SFX Settings (Run once)". There you'll find them in the "Sub-actions" section to the right. Just double click what you want to adjust. If you don't want to hand out credits for either KICKs or Subs set them to `0`. If you are considering wanting to make them free I'd recommend allowing a buy in via CP redeems to make it easier to achieve this.

<img width="1639" alt="image" src="https://github.com/user-attachments/assets/5360fa9b-4d86-4c3c-8d24-5de8743e89b7" />

# Manually adjust user credits
You can edit points from within Streamer.bot though for minor point adjustments see the `!tip` command instead.  
The credits are stored as a "persistent global user variable". To see those open the "Global Variables":  
<img width="771" alt="image" src="https://github.com/user-attachments/assets/ff44564a-6154-4637-a3b3-a60451d95ca7" />  

Then switch to the "persistent user globals" tab and select whatever user you want or add them (if they're not listed yet). Then either edit the `userPoints` variable to the desired value or add it in:  
<img width="800" alt="image" src="https://github.com/user-attachments/assets/2a3d7f95-2a92-45dd-99c0-20a3d5d598a4" />

# Widget overlays
See the general (AI) help regarding the visual overlay [here](https://github.com/ft78crdl/KICK-ELEVENLABS-SFX/tree/main/templates/overlays).  
People have not been using the overlays in V1 so the option is here with some presets and placement options but it's now harder to customize yourself. If you got a vision just let AI generate one for you based off existing ones and a screenshot of how it should look...

# Portability
You can use the widget from your computer on your local network (=Wi-fi) on mobile with the "network" address listed at the startup of `run.bat`:
````
2025-12-28 13:24:55,123 - INFO -   Widget URLs (add as Browser Source):
2025-12-28 13:24:55,123 - INFO -     Local:    http://127.0.0.1:5123/
2025-12-28 13:24:55,123 - INFO -     Network:  http://192.168.X.XX:5123/  <---- THIS
````
Just add it in like you would Kickbot. You have to keep Streamer.bot and the SFX server running while you wander about with your phone keep in mind! (Did you know it could also handle a BRB stream? Wow... so cool!)  
  
And if you know what you are doing you could also publish the service against the internet and use it from anywhere... or host it on an external server (though that would need a GUI). I'm however not offering extended support for this and will be too difficult for most... Ask AI...  eg.

<details> 
<summary>How Gemini would do it:</summary>
Yes, you can. Since you mentioned you are a novice, I strongly recommend avoiding "Port Forwarding" (the traditional method) because it exposes your home IP address to the internet and requires complex router configuration.

Instead, the easiest and safest way is to use a Tunneling Service. This creates a secure link from your computer to the internet without changing any router settings.

Here is the step-by-step guide using a free tool called ngrok.

Step 1: Get the Tool (ngrok)
1. Go to [ngrok.com](https://www.google.com/search?q=https://ngrok.com/) and sign up for a free account.
2. Download the version for Windows.
3. Unzip the downloaded file. You will see a file named `ngrok.exe`.

Step 2: Connect your Account
1. On the ngrok dashboard (in your browser), look for the "Connect your account" section.
2. Copy the command that looks like this: `ngrok config add-authtoken YOUR_TOKEN_HERE`
3. Open the folder where you unzipped `ngrok.exe`.
4. Type `cmd `in the folder's address bar (at the top) and hit Enter. A black command window will open.
5. Paste the command you copied and hit Enter.

Step 3: Publish Port 5123
1. Make sure your KICK-ELEVENLABS-SFX application is running (you should have started run.bat already).
2. In that same black command window, type the following command and hit Enter: `ngrok http 5123`
3. You will see a status screen. Look for the line that says Forwarding. It will look something like this: `Forwarding https://random-name.ngrok-free.app -> http://localhost:5123`

Step 4: Use the Link
1. The URL: Copy that `https://...ngrok-free.app` link. This is your new "public" address for the application.
</details> 

