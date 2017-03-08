Welcome to the nobootsound wiki!

I'm sorry to say I am a complete GitHub neophyte and have no idea what the right way to share this is...but I modified this code with information from https://coolaj86.com/articles/how-to-control-os-x-system-volume-with-applescript/ such that it lowers the startup volume rather than mutes it, then puts it back after startup.  This is helpful in that the startup sounds can aid in troubleshooting hardware issues, but having them blast at you does not.  I didn't bother with modifying filenames at all, because the install script is nifty.  (However, many users won't get it to work without extra help like that at http://www.techradar.com/how-to/computing/apple/how-to-mute-or-enable-the-mac-startup-sound-1308461 .)

**The modified nobootsound_loginhook file looks like this:**

`#!/bin/bash`

`# Read the value stored in .nobootsound_logoutvol to determine the volume`

`# before shutdown`

`logoutvolume="/Library/LogHook/nobootsound_logoutvol"`

`read val < "$logoutvolume"`

`logger "Nobootsound restoring volume to previous value. % volume: $val"`

`osascript -e "set volume output volume $val --100%"`

**The modified nobootsound_logouthook file looks like this:**

`#!/bin/bash`

`logoutvolume="/Library/LogHook/nobootsound_logoutvol"`

`# Store the volume right before shutdown`

`osascript -e 'output volume of (get volume settings)' > "$logoutvolume"`

`read val < "$logoutvolume"`

`logger "Nobootsound. Volume muted before shutdown: $val"`

`# Lower volume, so that soft sound will be played at boot`

`osascript -e 'set volume output volume 5 --100%'`

_If I should create a branch for this, please let me know.  I wasn't clear on whether that's the right thing to do._