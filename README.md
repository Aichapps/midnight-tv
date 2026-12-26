<p align="center"><img src="images/banner.png" alt="Midnight, a calm home screen for Android TV" width="100%"></p>

<p align="center"><b>English</b> · <a href="README.fr.md">Français</a> · <a href="README.ar.md">العربية</a> · <a href="https://aichapps.github.io/midnight-tv/#en">Website</a></p>

Midnight turns an Android TV into a calm home for the family: prayer times and adhan, Quran, adhkar, and learning for children. A phone app installs it and works as its remote. No ads, no account.

> **[Download the latest version](../../releases/latest)**. Start with `MidnightRemote` on your phone: it installs Midnight on the TV. To hear about new versions, choose **Watch → Custom → Releases**.

Version 1.6 lets you choose the TV reminder sound and restores the phone connection if Android stops Midnight in the background. [1.6](https://github.com/Aichapps/midnight-tv/releases/tag/v1.6)

**Midnight 1.5 · One calendar for your phone and TV**

Select the date beside the TV clock to see Hijri and Gregorian dates together. Find the next White Days, Friday reminders and the last ten nights of Ramadan. Your paired phone uses the TV’s time zone and Hijri adjustment. On your phone, open Menu → Calendar & TV reminders. Pick a day, time and message. Once the TV confirms, you can put your phone away. Requires version 1.5 on both devices.

<p align="center"><img src="images/home.jpg" alt="The home screen: mosque times, weather and Quran" width="100%"></p>

<table>
<tr>
<td width="38%" align="center"><img src="images/ayat.jpg" alt="The verse being recited"><br><sub>The verse being recited</sub></td>
<td width="38%" align="center"><img src="images/mushaf.jpg" alt="The mushaf, with tajweed colours"><br><sub>The mushaf, with tajweed colours</sub></td>
<td width="24%" align="center" rowspan="2"><img src="images/remote.jpg" alt="The phone app"><br><sub>The phone app</sub></td>
</tr>
<tr>
<td width="38%" align="center"><img src="images/kids.jpg" alt="Kids and family"><br><sub>Kids and family</sub></td>
<td width="38%" align="center"><img src="images/screensaver.jpg" alt="The screensaver"><br><sub>The screensaver</sub></td>
</tr>
</table>

## What it does

**Prayer**
- Times for your city, or the times and iqama of your own mosque if it is on [Mawaqit](https://mawaqit.net)
- The adhan at each prayer, also while another app is open, with a reminder before it
- Morning, evening and after-prayer adhkar, tasbih, and an optional wake for Fajr

**Quran**
- Many reciters, grouped by qira'a, with offline surahs and radio
- The verse being recited in full screen, with translation and 13 tafsirs
- A 604-page mushaf in the riwaya of Qalun, with tajweed colours
- Memorisation in Qalun or Hafs, with a review plan

**Children**
- Picture cards, first games, Arabic letters and short du'as
- Stories of the prophets, taken from the Quran, never picturing people
- Your own voice on the cards, and cards made from your family photos

**Home**
- Your favourite apps, the weather, Makkah and Madinah live through YouTube
- Light and dark themes that follow the hour and the weather
- English, French and Arabic

**The phone app**
- Installs Midnight on the TV and tells you about new versions
- Touch pad, volume and typing, in every app once you allow it on the TV
- Browse the TV's menus on the phone, and open what you choose on the TV
- Play on the TV: share a YouTube video from your phone, or send your own photos, videos and audio
- Follow the recited verse with its tafsir, and count hifz repetitions
- See the TV's screen on the phone, with the remote under it, and save a screenshot, once you allow it on the TV
- Control the TV from anywhere, once you allow it on the TV: to help your parents with theirs, for example
- Send photos, voice messages and a few words to the TV from anywhere. They wait on its home screen, and the photos appear in the screensaver
- A simple home screen for parents: six big buttons, with one that asks you to call
- Several phones and several TVs: the TV lists its phones, and you can remove one without the others
- Sleep, wake, or turn the TV off completely
- A notification at each prayer, if you want one, with a button that stops the adhan on the TV
- English, French and Arabic

<p align="center"><img src="images/see-the-tv.jpg" alt="The phone app showing the TV's screen, with the remote under it" width="32%"><br><sub>See the TV from your phone, here on mobile data</sub></p>

## What you need

- An Android TV or Google TV with Android 8 or newer
- An Android phone with Android 7 or newer, on the same Wi-Fi

So far Midnight has been tested on one TV, a TCL with Android 11. If you try it on another, [tell us how it went](../../issues/new/choose), good or bad.

## Install

1. Download `MidnightRemote` from [Releases](../../releases) on your phone, open it, and allow the installation.
2. On the TV, open **Settings → System → About** and press OK seven times on **Android TV OS build**. Then open **Developer options** and turn on **USB debugging** (and **Network debugging** if you see it).
3. In the phone app, open **Menu → TVs**, tap your TV, then **Continue**. Choose **Allow** on the TV.
4. Finish the short setup on the TV: language, city, madhhab, mosque and adhan.

Both apps look for a new version once a day and offer to update.

## Questions

**Why does it need debugging?** Android only accepts apps from a phone after you allow it on the TV. The remote also uses it to press buttons in other apps. If you use neither, you can turn debugging off after the installation.

**My TV doesn't show up as ready.** If it only has **Wireless debugging**, turn that on. The phone app then asks for the six-digit code the TV shows under **Pair device with pairing code**.

**Which madhhab does it follow?** You choose yours, and the Hanafi Asr time is supported. The wudu and salah guides follow the Maliki school for now.

**Are the prayer times right for my city?** They are calculated with the method used in your country, which you can change. If your mosque publishes different times, follow your mosque.

**How do I go back to my old home screen?** In the phone app, open **Settings → The TV's home screen → Bring back the original home screen**. Do this **before** you uninstall Midnight: if the Google TV home screen was switched off, the TV would otherwise start with an empty screen.

**Is it on Google Play?** No, only here.

**Who can control my TV?** Only a phone where someone typed the PIN shown on the TV. Each phone then has a key of its own, and its commands are encrypted, at home too. On the TV, **Settings → Remote & updates → Phones** lists them, and removes one without the others.

**Can someone watch my TV without me knowing?** No. Seeing the screen is off until someone allows that phone on the TV, and a red sign stays on the TV while a phone is watching. It sends pictures, not video or sound, and protected films stay black.

**How does control from anywhere work?** The TV and the phone meet at a small server. The messages are encrypted between the two, so the server can't read them. It is off until someone allows it on the TV, and can be turned off there at any time. A sleeping TV can take a few minutes to answer. It is free while we test it, and may become a paid extra later; everything on your own Wi-Fi stays free.

## Privacy

No account, no ads, no tracking. [Read what the apps connect to](PRIVACY.md).

## Help and ideas

[Report a problem or suggest something](../../issues/new/choose). In the phone app, **Settings → Send a report** collects what helps to find a problem, such as the TV's model and the last errors. You see it before you send it. Please don't post your PIN or family photos.

Prayer times, the Quran and everything at home are free, and stay free. If you'd like to help with its costs, you can [support it](https://aichapps.github.io/midnight-tv/support/#en).

## Thanks

Midnight relies on the work of others:

- **Recitations:** [mp3quran.net](https://mp3quran.net), [everyayah.com](https://everyayah.com), [Way2Quran](https://way2quran.com)
- **Adhkar:** recited by Mishary Alafasy, from mashreqspace.net
- **Adhan:** IslamCan; Abdul Basit Abdus-Samad; Ragheb Mustafa Ghalwash; and the Madinah adhan from the Al-Azan app (AGPL-3.0)
- **Quran text and translations:** [alquran.cloud](https://alquran.cloud), and the King Fahd Complex for Qalun
- **Tafsir:** [tafsir_api](https://github.com/spa5k/tafsir_api)
- **Prayer times:** [Mawaqit](https://mawaqit.net), [aladhan.com](https://aladhan.com)
- **Weather and city search:** [Open-Meteo](https://open-meteo.com)
- **Icons and fonts:** Noto Emoji and Material Icons by Google (Apache 2.0), Noto Naskh Arabic (SIL OFL)

Midnight is an independent project. It is not made or endorsed by these services, by Google, or by TV manufacturers.
