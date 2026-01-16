Start Streamer.bot and update to ~1.0.3~ 1.0.4  
<img width="600" alt="image" src="https://github.com/user-attachments/assets/a547c740-5db6-4e34-a262-9da2c0ecfa6c" />

You'll have to re-authenticate your Kick.com accounts again since they require new API permissions. Just follow the process under "Platforms" --> "Kick" until it's all green again (Broadcaster, (Botaccount) and the Streamer.bot API):  
<img width="286" alt="image" src="https://github.com/user-attachments/assets/9b86382e-22e3-4a22-a8df-e9ee5ea83ac6" />

Import the updated actions only:
xxxxxxxxx

Delete the Kick.bot plugin action:  
<img width="576" alt="image" src="https://github.com/user-attachments/assets/4559621c-0409-4309-a543-887d76e413ba" />

Close Streamer.bot and delete the `dlls` folder (which contains the Kick.bot plug-in DLLs).

Done. You're now running on the full native Streamer.bot Kick.com integration.



### Update KICKs counter
In the "KICK Counter" action delete the "Custom" source in "Triggers":  
<img width="564" alt="image" src="https://github.com/user-attachments/assets/694ccc60-1061-4401-9f67-262f6fc17516" />

In it's place add the new "Kick > Kicks Gifted" trigger:  
<img width="589" alt="image" src="https://github.com/user-attachments/assets/4219e648-aa71-4366-8f38-9479981ad109" />

Then double click "Increment global "KICKCounter" by %amount%" sub-action and change the variable `%amount%` to `%kicks.amount%`:  
<img width="608" alt="image" src="https://github.com/user-attachments/assets/0045b855-be39-485d-b83c-2b47db7dd766" />

Done.
