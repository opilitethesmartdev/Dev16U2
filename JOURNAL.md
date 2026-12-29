---
title: "Dev16U2"
github: "https://github.com/opilitethesmartdev/dev16u2"
description: "ATmega16U2 devboard"
created_at: "2026-12-24"
total_time: "48m"
---

# December 29, 2026: First devlog: Getting started
<!-- fabricate:entry 8397 -->

I started this project because i had a salvaged arduino lying around, so why not make a devboard for it (qfn finna slime me 😭🥀).

I started with figuring all my components out, and laying them out: 
![](https://fabricate.hackclub-assets.com/21ce5708fc9e3d75cfd99ecefcfdffc3a7b5c4a995d7644a7b1f500d88f08da2/image-png/image.png)
The transistor is for power supply, because having 5v both from the pin and from USB is not good, so USB power will disable 5v power (i think 😭). I'll probably get rid of the 3v3 pin (unless i need it for sth), and yeah.
As to why i chose that massive USB-C with scary many ports: i recently desoldered everything off one of my salvage orange pis, which had 2 of these usb3 usb-c ports (but i'm obviously not gonna use usb3 🥀)

Timelapse: https://lapse.hackclub.com/timelapse/bR0Xg5Lffd1q

**Total time spent: 48m**
