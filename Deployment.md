# Running the bot

While it is possible to just run `lommus.js` directly using your favourite runner, we've provided some scripts that should help you run the bot.

LoMMuS is designed to be ran from PM2. The `run daemon-*` scripts do exactly that.

| Windows | Linux |
| - | - |
| Run `npm run daemon-win`. This will run `run.ps1` which will initiate LoMMuS as a `pm2` process. Or... | Run `npm run daemon-linux`. This will initiate LoMMuS as a `pm2` process. Or... |
| Run [`_win_run.bat`](/LMMS/lommus/blob/main/scripts/_win_run.bat)<br><details><summary>**Note**</summary> This batch script is very rudimentary, and may not work as you expect it to</details> | Run [`run.old.sh`](/LMMS/lommus/blob/main/scripts/run.old.sh)<br><details><summary>**Note**</summary> This Bash script is very rudimentary, and may not work as you expect it to</details> |

Tested compatible runtimes are NodeJS and Bun. Any Node-compatible and NPM-aware JS runtimes should be able to run LoMMuS.