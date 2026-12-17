---
date: 2026-12-16T23:54:34-05:00
categories: [computer]
tags: [linux, computer, touch, purchase]
id: 4903
name: starlite-v
guid: 'https://www.tobymackenzie.com/blog/2026/12/16/starlite-v'
---

StarLite Mk V
=============

Last year, I bought a [StarLite Mk V](https://us.starlabs.systems/pages/starlite) from StarLabs.  This is my first Linux-first device, meaning built for Linux, ensuring good Linux support of all components.  Another big selling point for me was that the firmware of the device is Coreboot + EDK II, meaning open source.  I also liked the small, portable size, touchscreen, and tablet form factor with reasonable specs.  I'm hoping this will finally be the device to which I can move to run Linux as my main OS.  Even though I've had it for over a year now and haven't yet switched over, I've been using it more and more and I think I'm getting close.  I'm liking it.
<!--more-->

I like the idea of the form factor in part because I can use my mechanical keyboard (Nuphy Air 75), or any other portable keyboard, or I can go without completely and depend on the on-screen keyboard.  The latter option was a problem though, as LUKS encrypted drives don't provide one and it seems confusing to add one.  I had been needing to carry a physical keyboard everywhere just for that.  Luckily, OpenSuse has allowed me to easily set up a Yubikey to unlock it without keyboard.

The computer is nice and light to fit in my thin bag, but with my mechanical board doesn't fit that well.  A thinner board would fit nicely, but I was liking the idea of mechanical everywhere.  I didn't order the StarLabs detachable keyboard, due to my plans for using the mechanical board.

The hardware in general fits my needs well.  I haven't done any heavy processing yet, but the N350 should be good enough for me, coming from a 2020 i3.  The 16GB of RAM should be plenty for any virtual machine stuff I would want to do, though a full Qubes-like setup, which I've been considering, with lots going at once, might be too much for it.  The screen seems nice enough, glossy but I got the [matte "paper" screen protector](https://viascreens.com/screen-protector/starlabs/starlite-mk-v-12-5/paper) from ViaScreens, which is quite nice.  Touch works well.  The pen works, though I've barely tried it.  Has two USB C ports that support charging, kind of a minimum for me now.  Battery is not as good as the Mac but not bad.  I got the [stand case](https://us.starlabs.systems/collections/accessories/products/starlite-mk-v-protective-case?variant=53588650131836), which works nicely for a MS Surface-like stand plus some edge and back protection.

The Coreboot is cool, not just for the open source ethos, but the fairly frequent updates through Fwupd that have had actual improvements.  When I first got it, there were a few problems, such as with power state, but those have mostly been fixed.  Power management in general has improved.  The Fwupd update process has been improved.  BIOS lock and password, and some other features were added since I got it too.  It looks like their more expensive laptops are getting even more features.  Updates have happened about every month or two, and look forward to them.

I had ordered it with Qubes preinstalled when I got it, but quickly gave up on that.  The biggest reason was that touch in the VMs just didn't work well, and since I like touchscreen, that was pretty much a non-starter.  Also the interface was a bit convoluted and not the nicest looking.  I tried Ubuntu, which worked nice, but I kind of don't like the direction going, such as Snaps and possible AI stuff among other things.  I tried Fedora Atomic but had trouble getting used to the software management procedures, and updates seemed heavier than they should've.  I settled on OpenSuse Slowroll for now, mainly because I really like its update philosophy:  rolling, with security and bug fixes when they come, but other updates only once a month.  I'm hoping this makes for less constant updating.  I've liked the distro so far, especially after [adding Distrobox for dev](/content/blog/2026/12/15/distrobox.md).

Shipping cost from the UK to the US was reasonable, though I'm not sure if that would still be the case.  It did take a while to ship out, which is not unusual for small tech hardware companies that ship in batches.

I still have some setup things to figure out before I become comfortable enough to fully move over as my main computer, but am getting close.  Then I'll have a lot of files to transfer.  I think I will be happy with the device once I move to it fully.
