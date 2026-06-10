# Online-fix.me tutorial for Linux users

> The only official domains are [online-fix.me](https://online-fix.me) and [cs.rin.ru](https://cs.rin.ru)

## Usage
- Bypass steam family restrictions
- Play cracked games together

## Installation
1. Download the mod for your game and install it
2. Put `WINEDLLOVERRIDES="OnlineFix64=n;SteamOverlay64=n;winmm=n,b;dnet=n;steam_api64=n;winhttp=n,b" %command%` into the launch options of the game
3. Start the game

> You must be online for it to work properly

## How it works
The crack spoofs the appid of the game to be 480. 480 is the Steam ID of a developer testing server for steam networking. So Steam thinks that you are playing Spacewar (appid 480) instead of your game.
