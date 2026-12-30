<p align="center"><img src="docs/img/banner.png" alt="VoicePilot. Hold a key, say it, and your PC does it. A voice assistant for Windows, powered by Claude."></p>

<p align="center"><a href="../../releases/latest/download/VoicePilot.zip"><img src="docs/img/button.png" width="300" alt="Download for Windows"></a></p>

<p align="center">One zip, 175 MB, for 64-bit Windows 10 or 11. You need your own Claude API key.</p>

## What it is

VoicePilot is a small microphone that sits on your desktop. Hold F8 and say what you want. Claude looks at your screen, then opens the apps, clicks and types to get it done.

The mic's colour tells you what it's doing: grey is ready, red is listening, blue is working, and amber means it has a question for you.

<p align="center"><img src="docs/img/demo.gif" width="760" alt="Animated drawing: someone asks VoicePilot to email Sam. It writes the email, asks before sending it, then sends it."></p>

## What you can say

| | |
|---|---|
| <img src="docs/img/windows.png" alt="Snap my browser to the left"><br>**Tidy up your windows.** Open, close, move and resize apps without touching the mouse. | <img src="docs/img/read.png" alt="Read this page to me"><br>**Have things read to you.** Hear a whole page, or a short summary. |
| <img src="docs/img/files.png" alt="Open my latest download"><br>**Find your files.** It looks in Desktop, Documents, Downloads and Pictures. | <img src="docs/img/remind.png" alt="Set a 10 minute timer"><br>**Stay on time.** Timers and reminders are spoken out loud and shown on screen. |

You can also ask it to write an email, look something up, play music, change the volume, take a screenshot, or remember how you like things done.

## Install it

<p align="center"><img src="docs/img/steps.png" alt="Three steps: download the zip, double-click Install VoicePilot, then talk"></p>

1. **[Download VoicePilot.zip](../../releases/latest/download/VoicePilot.zip)** and open it.
2. **Double-click Install VoicePilot.** If you see "Windows protected your PC", click **More info**, then **Run anyway**. Windows says this because the installer isn't signed.
3. **Paste in your Claude API key.** You can [create one here](https://platform.claude.com/settings/keys). Then hold F8 and talk.

## Controls

| Do this | What happens |
|---|---|
| Hold F8 | It listens until you let go |
| Tap F8, or click the mic | It keeps listening until you turn it off, or after a minute of quiet |
| Press Esc | It stops |
| Move the mouse | It pauses and lets you take over |
| Right-click the mic | Type a request, see this month's spending, or open Settings |

## Good to know

- **Your screen is shared while it works.** Pictures of your main monitor go to Anthropic, the company that makes Claude. Close anything private first. Your voice is turned into text on your own PC.
- **You pay Anthropic for what you use.** You can set a monthly cap in VoicePilot. It's based on an estimate, so set a limit in the Claude Console too.
- **It asks before risky steps it recognises,** such as sending, buying or deleting. It can still make mistakes, so watch it around anything important.
- **To remove it,** open Windows Settings, then Apps. Your settings stay in `%USERPROFILE%\.voicepilot` and your key stays in Windows Credential Manager, so delete those too if you want nothing left.

VoicePilot is an independent project, not made or endorsed by Anthropic.
