# VoicePilot

Hold a key, say what you want, and Claude does it on your PC.

**[Download the installer](../../releases/latest)** for 64-bit Windows 10 or 11. You need your own Claude API key.

![The welcome screen, asking for a Claude API key, microphone, talk key and monthly spending cap](docs/img/welcome.png)

## Install
Needs 64-bit Windows 10 (version 2004 or newer) or Windows 11, and a microphone.

1. Run `VoicePilot-Setup-1.0.0.exe`. It is not signed, so Windows may say "Windows protected your PC". If you trust where
   you got it, click More info, then Run anyway.
2. Create your own API key at https://platform.claude.com/ (API use is paid separately from most Claude plans).
3. Open VoicePilot, paste the key in the welcome window, choose your microphone, talk key and monthly cap, then click Start.

To remove it, use Windows Settings, Apps. That leaves your settings in `%USERPROFILE%\.voicepilot` and your key in Windows
Credential Manager under "VoicePilot", so delete those too if you want nothing left.

F8 below means the talk key you chose.

## Controls
| Do this | What happens |
|---|---|
| Hold F8 and talk | Gives it a request; while it is working, corrects it |
| Drag the mic | Moves it; it remembers where you left it |
| Click the speaker beside the mic | Turns talking out loud on or off. Answers still show as text |
| Right-click the mic | Type a request, Auto / Fast / Smart, this month's spending, Settings, Close |
| Click the mic, press Esc or say "stop" while it is talking | Quiets it |
| Click the mic, or tap F8 | Keeps listening, no key needed, until a minute of quiet. Click, tap or say "stop listening" to end it sooner |
| Click the mic while it is blue | Stops the task |
| Esc, or say "stop" while holding F8 | Stops it |
| Move the mouse yourself | It pauses at its next action |
| When it asks permission | Say "yes", "no", or what to do ("click Next"). It listens for the answer even if the mic was off. Tapping F8 or the buttons also work |
| Say "click Send" yourself | Counts as permission for that one click, so it does not ask |
| "Take a screenshot", "save this window to my photos" | Saves a picture file in Pictures, Screenshots folder. "Where's my screenshot?" opens it |
| "Make youtube.com an app" | Puts an icon on your desktop that opens the site in its own Chrome window |
| "Minimize this", "snap Chrome left", "close Spotify", "make it medium" | Moves, sizes, switches to or closes a window. It can still ask you to save |
| "Next song", "set the volume to 30 percent" | Controls music and sound |
| "What's on my clipboard?", "copy that" | Reads or fills the clipboard, only when you ask. The text is never logged |
| "Read this page to me", "summarize this" | Reads all the text of the window in use, even what is scrolled out of view. Password boxes are skipped |
| "Open my latest download", "find my resume" | Looks in Desktop, Documents, Downloads and Pictures only. Asks before opening programs or scripts, and never deletes |
| "Remind me at 5 to call Sam", "set a 10 minute timer", "what timers do I have?", "cancel the first one" | Says it out loud and shows a Windows notification |
| "Write a prompt in Claude asking for ..." | Types it and leaves it unsent. Add "and send it" to send it too |
| Auto / Fast / Smart | Auto starts on Fast (Claude Haiku 5.5) and moves to Smart (Claude Sonnet 5.6, slower and dearer) for puzzles and hard tasks |
| Say "remember..." | Saves an instruction for next time; say "forget..." or edit the list in Settings to remove it |
| Settings | Key, cap, microphone, hands-free wake word, spoken replies, words it mishears |

## Good to know
- While a task runs, pictures of your main screen go to Anthropic. Close anything private first.
- Speech is turned into text on this PC. The microphone stays open while the app runs, but sound is thrown away
  unless you hold F8, turn on the mic button, or turn on hands-free. With the mic button on, a TV or another person
  can be taken as a request, or as a yes while it is asking.
- It asks before clicking buttons it recognises as send, buy, delete and similar, and will not type in password
  fields it can detect. Some apps hide their button names, so watch it around anything important.
- The cap uses the app's own estimate of cost. Set a spending limit in the Claude Console as well.
- It sees the main monitor only, and cannot control programs running as administrator.

- Reminders survive a restart, but VoicePilot has to be open for them to go off on time. Any it missed are read out the next
  time it opens.
- "Ugh", "um" and the like are ignored. If you stop partway ("open the..."), it waits about 2 seconds for the rest.
- "cloud", "claw", "clog" and "quad" become "Claude" only where an app name belongs ("open cloud"), so "Google Cloud"
  still works. Other words you add to the list in Settings are changed everywhere.

## Files
Saved instructions are in `instructions.txt` and the task log is in `logs` (kept 14 days). The log includes what you
asked for and each step, but only the length of anything typed. Turn it off in Settings.

Settings, spending, the speech model and `voicepilot.log` are in `%USERPROFILE%\.voicepilot`.
The API key is in Windows Credential Manager under "VoicePilot".
