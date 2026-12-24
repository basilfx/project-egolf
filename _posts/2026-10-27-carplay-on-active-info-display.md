---
layout: post
title: CarPlay on Active Info Display
date: 2026-10-27 00:00:00 +0100
tags: [active-info-display, carplay, retrofit, infotainment, navigation]
---
A while ago, I [enabled][1] the native navigation map on the Active Info
Display (AID) while CarPlay navigation is active. That works great, but it is
still the map of the car, not the map of my phone. So when I use Google Maps
or Apple Maps via CarPlay, the AID shows a different map, with different
routes. Ideally, the AID would just show the CarPlay map.

Then I stumbled upon this [YouTube short][2], which shows exactly what I want,
on a Volkswagen. The project behind it is [VW-MHI2-Wireless-Carplay-Maps][3].
It patches the MHI2 infotainment system, so it streams the CarPlay map to the
AID. Similar work has been done for the Audi MIB2 system, which I was
aware of already.

## Compatibility
The project lists the supported combinations of infotainment firmware (the
MU version) and instrument cluster. My car has the `MHI2_ER_VWG13_P4512`
infotainment system with MU1367 (part number `5NA 035 020 D`). That firmware
is supported. My cluster, however, is a `5G1 920 795 B`, and only the 790
(AID 10.5) and 791 (AID 12.3) are on the list. As far as I know, the 795 is
basically a 791 with a different skin, which is typical for the e-Golf. So I
decided to give it a go.

I installed version 1.2.2, which comes as a complete MQB Toolbox that runs from
an SD card, similar to the [MIB2 Toolbox][4]. Roughly, these are the steps:

1. Download the full MQB Toolbox ZIP from the [releases page][5].
2. Extract the contents to the root of a FAT32-formatted SD card, without an
   extra folder in between.
3. Insert the SD card and open the toolbox via the Green Engineering Menu.
4. Go to 'Customization', then 'CarPlay Maps VC', and select the installer for
   your cluster. For the 791 (and thus my 795), this is 'Install 791 AID 12.3
   (AUTO MU)'.
5. Wait until `CPMAP_INSTALL_OK` is shown, then exit the toolbox and fully
   reboot the infotainment system.

The installer makes a backup first, and the same menu has an option to restore
the factory files. Read the instructions of the project before you start,
because they are more extensive than what I wrote here. Newer versions have a
different installer, so these steps only apply to the version I used.

I [reported back][6] to the author that it works on the 795. The 795 is not
officially supported, so if you want to try this yourself, it is at your own
risk.

## Wireless CarPlay
My car only supports wired CarPlay. For regular wireless CarPlay, I already
bought a Carlinkit Mini Ultra. However, this dongle does not support altScreen,
the CarPlay feature for a second display that is needed to show the map on the
AID. Given that this feature is built on reverse engineering, I guessed there
would be a chance that someone would have created a firmware for wireless
CarPlay for the dongle I have. And indeed, the [CatPlay][7] project does
exactly that.

{% responsive_image path: "assets/posts/2026-10-27/catplay.jpeg" alt: "The CatPlay dongle waiting for a connection with my phone." %}

This did not work out of the box. The phone was recognized, but CarPlay never
started. The dongle would pass the second screen of the car to my phone, but
did not negotiate the altScreen feature, so iOS refused the connection. I
[reported][8] this, and with some help I was able to patch it.

**Update November 2026:** my fix has been merged and is part of the latest
CatPlay release.

## Result
With everything in place, the CarPlay map is now shown on the AID, both wired
and wireless. The buttons on the steering wheel work, I can zoom the map in and
out, and I can switch back to the native map.

{% responsive_image path: "assets/posts/2026-10-27/carplay.jpeg" alt: "Google Maps on both the infotainment system and the Active Info Display." %}

[1]: {% post_url 2025-09-09-carplay-navigation-and-aid-navigation %}
[2]: https://www.youtube.com/shorts/gQpFWvGVCVU
[3]: https://github.com/omonob/VW-MHI2-Wireless-Carplay-Maps
[4]: https://github.com/jilleb/mib2-toolbox
[5]: https://github.com/omonob/VW-MHI2-Wireless-Carplay-Maps/releases/tag/toolbox-plaintext-v1.2.2
[6]: https://github.com/omonob/VW-MHI2-Wireless-Carplay-Maps/issues/38#issuecomment-6429828223
[7]: https://github.com/catplay-labs/catplay
[8]: https://github.com/catplay-labs/catplay/issues/40
