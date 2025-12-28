# Usage/tips
## Available commands
See [available commands](https://github.com/ft78crdl/KICK-ELEVENLABS-SFX/wiki/Commands) for help on how to use them.   
The most important one is obviously `!sfx` 😊. Don't think much else needs to be explained.

## Customize length of generated SFX
Open the `config.json` in an editor and change the `max_duration` value to X seconds (default is 20).

## Elevenlabs prompt influence
This is [defined](https://audio-generation-plugin.com/elevenlabs-mastering-sound-effect-prompts/) by them the following way:  
Prompt Influence Slider: This controls how closely the AI adheres to your prompt. A higher setting means the AI will try to match your description exactly, while a lower setting allows for more creative interpretation. Experiment with this to find the perfect balance between precision and unexpected creativity.  
  
To change it open `config.json` in an editor and adjust `prompt_influence` to something between 0.0 and 1.0. Fishtank supposedly uses a value above 0.5.

## Manually adjust user credits
You can edit points from within Streamer.bot though for minor point adjustments see the `!tip` command instead.  
The credits are stored as a "persistent global user variable". To see those open the "Global Variables":
<img width="771" height="124" alt="image" src="https://github.com/user-attachments/assets/ff44564a-6154-4637-a3b3-a60451d95ca7" />  

Then switch to the "persistent user globals" tab and select whatever user you want or add them (if they're not listed yet). Then either edit the `userPoints` variable to the desired value or add it in:
<img width="800" height="500" alt="image" src="https://github.com/user-attachments/assets/2a3d7f95-2a92-45dd-99c0-20a3d5d598a4" />