---
layout: post
title: Installing a trailer hitch (part 1)
date: 2026-07-04 00:00:00 +0200
tags: [trailer-hitch, towing, retrofit, wiring, vcds, coding]
---
I start with a disclaimer: the e-Golf is not allowed to tow a trailer. The car
is not designed for this, and (at least in The Netherlands) it never was
type-approved. That said, it is allowed to carry a bicycle rack on the trailer
hitch, so that is what I want to do. You do have special trailer hitches that
prevent you from towing a trailer, but that limits the options to make this as
OEM as possible.

I bought the Westfalia removable trailer hitch kit (part number `305409900113`)
that was designed for the Golf 7.5 and many others. Although not confirmed when
I bought it, the kit comes with a control unit that looked like the OEM one on
the product pictures, but with the labels removed. I could not find any
detailed sources of other people that bought this kit for the e-Golf, but I
knew some people did it. Another option would be to retrofit the retractable
trailer hitch, but that required me to source several trims that were hard to
find second-hand, or expensive new.

{% responsive_image path: "assets/posts/2026-07-04/kit.jpeg" alt: "The Westfalia kit I bought." %}

The kit comes with all the wires necessary and a clear manual. For the e-Golf,
three out of four supply wires can go in the original fuse box locations. The
fourth one can be placed in a spare fuse location. It is quite a battle to get
the wires in: the fuse box is tightly packed and loosening it requires quite
some fiddling. You also have to be very careful to unlock the purple tabs,
otherwise you cannot install the new wires. These tabs are very fragile, which
I discovered.

{% responsive_image path: "assets/posts/2026-07-04/fusebox-1.jpeg" alt: "The fuse box loosened." %}

{% responsive_image path: "assets/posts/2026-07-04/fusebox-2.jpeg" alt: "The additional supply wires." %}

All the wires go to the left rear side of the car via the left door sills.
Normally, the control unit is mounted in the bottom-left corner of the trunk,
but the e-Golf holds the control unit for the charge port here. I decided to
mount the control unit on the inside of the chassis. This way it does not
interfere with the trim and allows me to hide some wires too. I had to create
an additional grounding point, because the extra wires are too thick to fit in
the original grounding point. The chassis is normally a good grounding point,
but I did not want to strip the paint too much. I therefore added an additional
wire to the original grounding point too.

{% responsive_image path: "assets/posts/2026-07-04/install-1.jpeg" alt: "The installation location." %}

{% responsive_image path: "assets/posts/2026-07-04/install-2.jpeg" alt: "The control unit is mounted inside the chassis." %}

{% responsive_image path: "assets/posts/2026-07-04/install-3.jpeg" alt: "The additional grounding point I created. The black wire is to be sure." %}

## Coding
Once everything was connected, I could test it. Using VCDS, I enabled it in the
gateway, and I was able to reach it.

1. Go to module 19-Gateway.
2. Go to installation list.
3. Check module 69 (trailer).

{% responsive_image path: "assets/posts/2026-07-04/coding.jpeg" alt: "The module was reachable via VCDS." %}

I did not have to code the trailer module itself, but several other modules
need to know that it is installed.

For the central electronics:

1. Go to module 09-Central Electronics.
2. Use the security access login code 31347.
3. Go to adaptions.
4. Change the value of
   `ENG122979-ENG141968-Networking-Anhaengeranschlussgeraet`
   to `installed`.

For the brakes (to enable trailer stabilization):

1. Go to module 03-ABS Brakes.
2. Go to adaptions.
3. Change the value of
   `IDE04774-Vehicle and trailer stabilization`
   to `activated`.

For the park-assist module:

1. Go to module 10-Park/Steer Assist.
2. Go to coding.
3. Change byte 3, bit 0 and enable.

For the radar module:

1. Go to module 13-Auto Distance Regulation.
2. Use the security access login code 20103.
3. Go to coding.
4. Change byte 3, bit 3 and enable.

For the rear view camera:

1. Go to module 6C-Backup camera.
2. Go to coding.
3. Change byte 4, bit 0 and enable.

For the front camera:

1. Go to module A5-Front Sensors Driver Assistance.
2. Go to coding.
3. Change byte 11, bit 0 and enable.

Most guides also tell you to code the engine module, but the one in the e-Golf
does not have the bits to code. I therefore skipped this step.

These are the changes for my car. The available options depend on the modules
and versions installed, so check the labels in VCDS and write down the original
values before you change anything.

The remaining work is to mount the trailer hitch, but that is for part 2.

part 1 - [part 2][p2]

[p1]: {% post_url 2026-07-04-installing-a-trailer-hitch-part-1 %}
[p2]: {% post_url 2026-07-11-installing-a-trailer-hitch-part-2 %}
