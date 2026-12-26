# Phone Remote

Your phone becomes a remote for your PC while you play: volumes for each app, a soundboard, YouTube and YouTube Music, Discord, clips, timers and more.

## Download

**[Download Phone Remote 1.7.0](https://github.com/Wookieboycot/phone-remote/raw/main/PhoneRemote-1.7.0.zip)** (5 MB, for Windows 11)

New in this version: Phone Remote gets its updates from this page, and tells you on your phone when there is one. It never installs one by itself. If you have 1.6.0, put the zip in the PC's Downloads folder without unpacking it, then choose **Look for an update** in Settings on your phone.

Security checks of this file, 26 December 2026:

- **Viruses:** none found (ClamAV, virus list of 24 December 2026).
- **Known security holes:** none found in the program or the parts it's made of (govulncheck, Go vulnerability database of 16 December 2026).
- **Keys, passwords and personal details:** none found in the download.
- **Mistakes in the code:** gosec and staticcheck found nothing that can be misused.

SHA-256: `3f26d37e38faf30de5994c508c58019f10ba70762fc6205b75b4d90f7523b814`

## Set it up

1. Unzip the whole folder, then open **Phone Remote Setup.exe**.
2. If Windows shows "Windows protected your PC", choose **More info**, then **Run anyway**. Windows shows this for programs it hasn't seen often. Only do this if you got the file from this page.
3. Follow the steps. When Windows asks for permission, choose **Yes**. That lets your phone reach this program through the firewall.
4. A page opens in your browser with a code. Connect your phone to the same Wi-Fi or router as the PC, scan the code with the phone's camera, and open the link in Chrome.
5. In Chrome's menu on the phone, choose **Add to home screen**.

The page on your PC also lists what is set up and what is optional. To open it again, choose Phone Remote's icon near the clock. The icon may be behind the small arrow.

## What you need

- A PC with 64-bit Windows 11. Windows 10 may work, but hasn't been tested.
- A phone with a recent browser. Chrome on Android is what it was made with.
- Optional: Google Chrome on the PC, for YouTube and YouTube Music.
- Optional: the older Discord, version 1.x. Phone Remote can't control the new Discord 2.
- Optional: NVIDIA App or Xbox Game Bar, for clips.
- Optional: VB-CABLE by VB-Audio, to play sounds through your mic.
- Optional: Wallpaper Engine, for the phone's background.

## YouTube and YouTube Music

1. In Chrome on your PC, open `chrome://extensions` and turn on **Developer mode**.
2. Choose **Load unpacked** and pick the folder shown on the pairing page.
3. Reload any YouTube tabs that were already open.

You can also copy a link in YouTube and paste it into Phone Remote's search box.

The extension updates itself when Phone Remote does. If the pairing page says it's old, choose the reload arrow on its card once.

## The Android app

Phone Remote works in your phone's browser. On Android it can also be an app of its own, which opens full screen without Chrome's bar, and sits behind the Share button in YouTube and YouTube Music. In Phone Remote on your phone, open Settings and look for **Phone Remote app**:

1. Choose **Get the app** and install it. Chrome and Android warn about apps from outside the Play Store, so you may have to allow Chrome to install apps. The app only talks to your PC, and doesn't ask for any permissions.
2. Go back and choose **Connect it**. Phone Remote opens, and from now on you find it among your phone's apps.
3. To send a song or video to your PC, press **Share** in YouTube, choose **Phone Remote**, then **Add to list**.
4. Added the wrong one? Choose **Undo** right after, or the **×** beside a song in the queue. In YouTube this works for its queue, not for your saved playlists.

The app is listed under **Paired phones** by itself. Unpairing the phone unpairs its app too.

In a small window, such as a floating one over a game, Phone Remote switches to a small layout. On OnePlus phones, **Share via floating window** in the phone's floating window settings decides whether sharing opens one.

## Discord

Discord only lets a private app control it. You make one yourself with the steps on the pairing page, under Control Discord. It's free and takes a few minutes. If that part of the page mentions an invitation, your friend shares their app with you, and you only accept the invitation and choose **Connect**. Never share a Client Secret with anyone.

## Sounds

Choose **Open the sounds folder** on the pairing page and put MP3, WAV or OGG files there. Each one becomes a button on your phone.

To let others hear them, install VB-CABLE first. If there is a **VB-CABLE (optional)** folder next to this guide, it has the installer and the steps. Then choose your real microphone on the pairing page, and choose **CABLE Output** as the microphone in Discord and in your games. Your voice then goes through Phone Remote too, so keep it running. Your mic is only on while a program listens to CABLE Output, and you can turn your voice off in Settings on your phone. VB-CABLE is a donationware, all participations are welcome: www.vb-cable.com.

## Clips and screenshots

Your PC's own recorder makes and keeps these. Turn on Instant Replay in NVIDIA's overlay, or **Record what happened** in Windows under Settings, Gaming, Captures. Your phone says so if it's off.

## Switching headset and speakers

Each app keeps its level when you switch. The whole PC's volume is the one the new device had last. Windows leaves some programs on the old device, and your phone names them.

## Lock, sleep and shut down

Hold the button. Sleep and shut down beep for 10 seconds first, so you can cancel on the phone. If a program with unsaved work holds up a shutdown, **Shut down anyway** closes it without saving.

## If something doesn't work

- **The phone can't open the page:** use the same Wi-Fi as the PC, not mobile data or a guest network. Then look at the list on the pairing page and choose **Fix** next to the firewall if it's there.
- **The page stopped working on its own:** your router may have given the PC a new number. Scan the code again. To avoid it, open Settings on your phone, press **Switch to my PC's name** if it's there, and add the page to your Home screen again.
- **A button gets a red outline:** that tap didn't reach the PC. Phone Remote connects again by itself.
- **The phone says it isn't paired:** scan the code on the pairing page again. Each code works once, for 5 minutes.
- **You hear nothing after installing VB-CABLE:** choose **Fix** next to Sounds through your mic.
- **A clip isn't saved:** check that the recorder is on. Windows blocks the shortcut when a game runs as administrator, so use the recorder's own keys there.

## Safety

Only phones you paired can control the PC, and only from your home network. To remove one, hold **Hold to unpair** on the pairing page or in the phone's Settings. Apart from what you use it for, Phone Remote only contacts GitHub, to look for a new version. The connection to your phone isn't encrypted, so use Phone Remote at home and not on public Wi-Fi.

## Update or remove it

To update, open Settings on your phone, choose **Look for an update**, then **Update**. The page your PC opens for pairing has the same button. Phone Remote downloads the new version from [its page on GitHub](https://github.com/Wookieboycot/phone-remote), makes a backup beside its own folder, and is back in a moment. Your settings, sounds and paired phones stay. Older zips and backups go to the Recycle Bin, except the last one. It only accepts versions signed by the person who makes Phone Remote.

It also looks at that page once a day, and tells you on your phone when there is a new version. It never installs one by itself. Without internet you can put the new zip in the PC's Downloads folder instead, and leave it zipped.

Opening the new **Phone Remote Setup.exe** yourself works too, but leaves the older files.

To remove it, open Windows' Settings, Apps, Installed apps, and choose Phone Remote. It asks whether to delete your settings and sounds too.
