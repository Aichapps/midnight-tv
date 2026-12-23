# Privacy

Midnight has no account, no ads, no analytics and no server of its own. The developer receives nothing from your TV or phone.

## What stays at home

- Settings, prayer choices, hifz progress, bookmarks and profiles are stored on the TV.
- Your voice recordings and family photos go from the phone to the TV over your own Wi-Fi, and are stored there. The phone also keeps a copy of the recordings.
- Photos, videos and audio you play from the phone go straight to the TV over your Wi-Fi. The TV deletes the photos when you close them, and never stores the videos.
- Crash reports are saved on the TV only. Nobody sees them unless you send them yourself.
- Removing the apps removes this data.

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
| github.com | New versions of the apps | The version check, once a day. You can turn it off |

Voice search uses the speech service already on your TV, often Google's, under that service's own rules.

## The website

The page at aichapps.github.io/midnight-tv has no cookies, no tracking and no outside fonts. GitHub hosts it, so GitHub can see your internet address. When you press Download, your browser asks GitHub for the newest version. Your language choice is remembered in your own browser only.

## Location

The apps don't use GPS. You choose a city, and nothing more exact is used.

## Permissions worth explaining

- **Microphone (phone):** only to record your voice for the children's cards.
- **Notifications (phone):** prayer times and new versions.
- **Display over other apps (TV):** the adhan and reminders while another app is open.
- **Install apps:** only for Midnight's own updates, which Android asks you to confirm.
- **Debugging (TV):** to install Midnight from the phone, and to use the remote in other apps. You allow it on the TV, and can turn it off at any time.

## The remote and your Wi-Fi

The phone talks to the TV directly over your Wi-Fi, protected by a 4-digit PIN. This traffic is not encrypted, so use it on a network you trust. Anyone with the PIN on your Wi-Fi can control Midnight, and the whole TV if you turned on **Remote in every app**.

## Questions

Open an [issue](../../issues/new/choose). Issues are public, so leave out personal details.
