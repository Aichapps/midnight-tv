# Privacy

Midnight has no account, no ads and no analytics. It has one small server, used only if you turn on **control from anywhere** (see below). The developer can't read anything that passes through it.

## What stays at home

- Settings, prayer choices, hifz progress, bookmarks and profiles are stored on the TV.
- The voice recordings and photos for the children's cards go from the phone to the TV over your own Wi-Fi, and are stored there. The phone also keeps a copy of the recordings.
- Photos, videos and audio you play from the phone go straight to the TV over your Wi-Fi. The TV deletes the photos when you close them, and never stores the videos.
- Crash reports are saved on the TV and the phone only. Nobody sees them unless you send them yourself.
- Removing the apps removes this data.

## Calendar and TV reminders (1.5)

The paired phone reads calendar dates, the city, time zone and Hijri adjustment from the TV. The TV stores each scheduled message, time and sender identifier locally. Anyone using the TV can see or cancel reminders. A phone can list and cancel its own reminders. Delivered or cancelled entries are removed. Missed entries expire after 24 hours. If you allow display over other apps, the message may appear over another app.

In version 1.6, you can provide a custom reminder sound. The TV keeps the selected sound locally so it can play when your phone is disconnected.

## Messages for the family

From the phone you can send photos, voice messages and a few words to the TV.

- They are encrypted between the phone and the TV, at home and from away. From away they pass through Midnight's server, which can't read them and doesn't store them.
- They are stored on the TV until someone deletes them there, or you delete them from the phone. After 200, the oldest ones that were opened are deleted.
- A message the TV hasn't received yet waits on the phone, which tries again by itself. It deletes the message once it has arrived.
- Anyone using the TV can open them, and the photos can appear in its screensaver. You can turn that off: **Settings → Family**.
- The TV tells the phone that sent a message whether it was opened. A phone only sees its own messages.

## The "Call me" button

This is off until you turn it on in the phone app, for each TV.

- When someone presses **Call me** on the TV, the TV leaves a small encrypted note for your phone on Midnight's server: that a call was asked for, and when. The server can't read it and deletes it after two days.
- While this is on, your phone looks for a note about every 15 minutes, on the server or on the TV itself.
- The TV shows whether the phone has seen the request.
- The phone number you add stays on your phone.

## Seeing the TV's screen from a phone

This is off until someone allows that phone on the TV.

- The TV sends still pictures of its screen, without sound, only while the phone shows that page. A red sign stays on the TV during that time.
- The pictures are encrypted between the TV and the phone. Neither keeps them, unless you choose **Save screenshot** on the phone.
- You can turn it off for each phone on the TV: **Settings → Remote & updates → Phones**.

## Send a report

The phone app can put together a report when something doesn't work: the models and Android versions of the TV and the phone, free memory and storage, a few settings, how many phones the TV knows, the latest connection times and errors. It leaves out your PIN, your keys, your city and the phones' names. You read it first and choose who gets it. Nothing is sent by itself.

## Control from anywhere

This is off until someone allows it on the TV. When it is on:

- The TV and your phone each keep a connection to Midnight's server, which runs on Cloudflare. It passes messages from one to the other.
- The messages are encrypted on the phone and on the TV, with a key the phone got from the TV at home, over your Wi-Fi. Each phone has its own. The server doesn't have the keys.
- The server stores no messages, except the small encrypted note of the **Call me** button, for up to two days. It can see that a TV and a phone are connected, when, and how large the messages are. Cloudflare can see their internet addresses.
- On the TV you can turn it off for one phone, or for all of them.

## What the apps connect to

Like any website, these services can see your internet address when an app contacts them.

| Service | Why | What is sent |
|---|---|---|
| aladhan.com | Calculated prayer times | The coordinates of the city you chose |
| open-meteo.com | Weather and city search | The coordinates of your city, or the name you type |
| mawaqit.net | Your mosque's times, if you add it | The mosque's page address |
| mp3quran.net, everyayah.com, way2quran.com, mashreqspace.net | Recitations, Quran radio and adhkar | The recording requested |
| alquran.cloud | Quran text and translations | The surah or verse requested |
| githubusercontent.com | Tafsir | The verse requested |
| youtube.com, ytimg.com | Makkah and Madinah live, and the videos you choose from the phone, with their titles and pictures | The usual data of a YouTube video, under YouTube's own rules |
| midnight-relay.aichapps.workers.dev | Control from anywhere, only if you turn it on | Encrypted messages between your phone and your TV, and the note of the Call me button |
| aichapps.github.io | Where that server is, only if you use control from anywhere | A request for one small file |
| github.com | New versions of the apps | The version check, once a day. You can turn it off |

Voice search uses the speech service already on your TV, often Google's, under that service's own rules.

## The website

The page at aichapps.github.io/midnight-tv has no cookies, no tracking and no outside fonts. GitHub hosts it, so GitHub can see your internet address. When you press Download, your browser asks GitHub for the newest version. Your language choice is remembered in your own browser only.

## Location

The apps don't use GPS. You choose a city, and nothing more exact is used.

## Permissions worth explaining

- **Microphone (phone):** only to record your voice, for the children's cards and for messages to the family.
- **Notifications (phone):** prayer times, new versions and requests to call.
- **Display over other apps (TV):** the adhan and reminders while another app is open.
- **Install apps:** only for Midnight's own updates, which Android asks you to confirm.
- **Debugging (TV):** to install Midnight from the phone, and to use the remote in other apps. You allow it on the TV, and can turn it off at any time.

## The remote and your Wi-Fi

At home, the phone talks to the TV directly over your Wi-Fi. You type the PIN from the TV once; the phone then gets a key of its own, and its commands, the TV's answers, recordings and photos are encrypted. After ten wrong PINs the TV stops accepting new ones for a while.

What is not encrypted at home:

- Videos and audio you play from the phone. They go straight to the TV through a link that is hard to guess and ends with the playback.
- The remote in a web browser, and phone apps older than 1.2. They send the PIN as it is. If you use neither, turn them off on the TV: **Settings → Remote & updates → Phones → Browser and older phone apps**.
- An update file you send to the TV. It holds nothing private, and the TV checks that it arrived unchanged.

Anyone who can read the PIN on your TV can add a phone. The TV says so when one is added, and you can remove it there. A phone can control the whole TV if you turned on **Remote in every app**.

## Questions

Open an [issue](../../issues/new/choose). Issues are public, so leave out personal details.
