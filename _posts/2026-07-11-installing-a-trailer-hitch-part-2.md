---
layout: post
title: Installing a trailer hitch (part 2)
date: 2026-07-11 00:00:00 +0200
tags: [trailer-hitch, towing, retrofit, coding]
---
In the previous part I prepared the installation of the trailer hitch. The last
thing to do was to mount the actual hitch. The trailer hitch replaces the rear
bumper bar, so the bumper had to be removed first. To ease installation, I
lifted the car on axle stands, and carefully removed the bumper with some help.

{% responsive_image path: "assets/posts/2026-07-11/bumper-1.jpeg" alt: "The clips to remove the bumper are visible after removing the tail lights." %}

{% responsive_image path: "assets/posts/2026-07-11/bumper-2.jpeg" alt: "Masking tape was used to prevent panel scratching." %}

{% responsive_image path: "assets/posts/2026-07-11/bumper-3.jpeg" alt: "The bumper removed from the vehicle." %}

{% responsive_image path: "assets/posts/2026-07-11/bumper-4.jpeg" alt: "The bumper on the ground." %}

After replacing the bumper bar, I carefully removed the chassis protection, so
the bolt holes were clean. This is required to have the bolts properly torqued.
After that, I painted the cleaned areas, mounted the bolts and sprayed
everything with underbody protection to prevent rust, just like OEM.

The manual asked to enlarge the hole in the diffuser. The diffuser already had
a cutout for the removable trailer hitch, but that does not fit the Westfalia
trailer hitch. Following the manual, I had to enlarge it by approximately 32
mm. But after mounting, I noticed that this was still too small and I had to
enlarge it quite a bit more. I am not sure whether this is a mistake in the
manual, or simply because my diffuser is different (which I do not think is the
case). Nonetheless, it is now big enough for the trailer hitch connector to fit
through and slide away if not used. This makes it invisible.

{% responsive_image path: "assets/posts/2026-07-11/wiring-1.jpeg" alt: "The wiring via the bottom of the trunk. Note the bolts that are covered up in underbody protection." %}

{% responsive_image path: "assets/posts/2026-07-11/wiring-2.jpeg" alt: "The trailer hitch connector installed." %}

At the end of the day, I was able to fully test the trailer hitch. I mounted
the bicycle rack and put a bicycle on it. There is still plenty of travel left
in the suspension, but I am not planning to mount more than one bicycle on the
rack. The trailer hitch was also properly coded, so it is shown correctly when
reversing.

{% responsive_image path: "assets/posts/2026-07-11/final-1.jpeg" alt: "Bicycle rack mounted with plenty of suspension travel left." %}

{% responsive_image path: "assets/posts/2026-07-11/final-2.jpeg" alt: "Trailer hitch properly coded when reversing." %}

I did have to fix one wiring error. The trailer hitch control unit also needs
the brake pedal signal, so I had to split that wire at the body control module
(BCM). Afterwards, I put the pin back in the wrong position of the connector. I
was able to quickly identify the problem, because the car transmits this signal
both as an analog signal and over the CAN bus, and the error pointed out that
the two did not agree.

I also tried to enable Trailer Assist, the feature that helps with steering a
trailer when reversing. I will not be towing a trailer, but I was curious
whether it could be enabled. I tried several codings and adaptions in the
park-assist module, the instrument cluster, the infotainment system and the
rear view camera, but the camera did not accept the coding. In the end I
reverted all the changes.

I still had to install the remaining interior trim after the water ingress
repair. Since I still was not able to reproduce the water ingress, I decided it
was finally time to put back the remaining trims (but one) too. The car finally
looks normal again from the rearview mirror.

I am happy that it all worked out.

[part 1][p1] - part 2

[p1]: {% post_url 2026-07-04-installing-a-trailer-hitch-part-1 %}
[p2]: {% post_url 2026-07-11-installing-a-trailer-hitch-part-2 %}
