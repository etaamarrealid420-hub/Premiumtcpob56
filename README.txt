-ᴛꫝɴᴠɪʀ-Rx
============

SETUP
-----
1. pip install -r requirements.txt
2. Open YOUR_UID_AND_PASSWORD.json and paste your own bot UID and password
   (region: BD, IND, SG, ... ).
3. Start with:  python main.py

YOUR_UID_AND_PASSWORD.json
--------------------------
uid         = bot account UID
pass        = bot account password
region      = account region
login_mode  = auto (default) | main | alt
              auto = main login first, alternative login if it fails
              alt  = use only the alternative login (try this if the bot
                     logs in but emotes do not work)

COMMANDS
--------
Squad : /join <uid> (admin)  /5  /exit
Emote : 1,2,3...  <name>  /e <uid> <emote>  /evo <uid> <1-21>  /evos  /sevos  /sticker  /menu
Bundle: /b <1-13>
Admin : /on  /off
Help  : /help (also read aloud)
Fun   : /love <name>   /gali <name> (playful roast)
AI    : /ai <question>  (put your Gemini key in AYAN_ai.json)
Voice : /play3, /play4 ... plays voice2/AYAN3.mp3, AYAN4.mp3 ...
Bye   : /exit plays a goodbye voice (own file: AYAN_bye.mp3)
Music : /play <song>  /play 2  /pause  /resume  /stop  /say <text>  /music

MUSIC / MIC SYSTEM
------------------
Invite the bot to your squad, then in squad chat:
  /play <song name>   the bot searches YouTube, downloads the song and plays
                      it live in the squad voice (a YouTube link also works)
  /stop               stop the music
  /say <text>         the bot speaks the text in the squad voice (TTS)
  /music              music help + status
Needs ffmpeg installed on the server (Termux: pkg install ffmpeg,
Ubuntu: sudo apt install ffmpeg, Windows: add ffmpeg to PATH).
The bot leaves the voice channel by itself after 5 idle minutes and
re-joins automatically on the next /play.

AUTO FEATURES
-------------
* Sticker / title replies: a random evo-gun emote (different each time).
* When the bot becomes ACTIVE it sends "Welcome to -ᴛꫝɴᴠɪʀ-Rx - Status:
  ACTIVE" (green dot) to the clan chat and to every friend. When it stops
  (Ctrl+C, stop, or the 7-hour restart) it sends the same with a red OFFLINE.
  Offline notice cannot be sent if the process is killed or the network dies.

FILES
-----
main.py                 launcher (restarts the bot only if it crashes)
AYAN_bot.py             bot code
AYAN_core.py            main login
AYAN_login_alt.py       alternative login
AYAN_music.py           music / mic (voice) system
Pb2/                    protocol helper files

SOCIAL
------
YouTube: @tanvirxmals7 | TikTok: @tanvirxmals7 | Telegram: @tanvirxmals7
Owner: AYAN

NEW MUSIC FEATURES
------------------
/play <song>   plays the song, then similar songs nonstop until /stop
/play 2        loops AYAN.mp3 (put your long audio beside main.py with this name)
/stop, /stop 2 stops everything
+20 / -50      sets volume (saved, stays after restarts)
The music state is saved in AYAN_music_state.json and continues after a restart.

Save disk space, shrink the long audio before uploading:
  ffmpeg -i big.mp3 -ac 1 -b:a 32k AYAN.mp3
Remove packages that are no longer needed:
  pip uninstall -y google python-telegram-bot Pillow pytz google-play-scraper PyJWT
  pip cache purge
