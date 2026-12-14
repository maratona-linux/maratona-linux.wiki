# Site systems manager handbook

This handbook is for the person who sets up and runs a site's machines for the regional. It follows the order you'll do things in. For quick answers, see the [FAQ](faq.md).

## Six weeks out: get set up

- [ ] Confirm with your RCD that you are the site's systems manager, and that someone is named as your backup.
- [ ] Get the site image package and its password. The password comes by email; reply to confirm you received it.
- [ ] Get access to configureitor and hotconfig.
- [ ] Join the support group. Write in English there, and never post passwords or screenshots that show them.

## Four weeks out: the network

Send your IT department a specific request. This wording has worked:

> For the programming contest on [date], the lab machines need: DHCP (no static IPs) with a lease of at least 2 hours; only one DHCP server on that network; DNS resolution and outbound HTTP, HTTPS and NTP access to the hosts in the attached list. Please keep this in place from [setup date] until the evening of [contest date], and don't run freeze or re-imaging software on these machines during that time.

Attach the host list from the wiki page [[What the local site must provide]].

Then check it yourself. Boot an Ubuntu live USB on a lab machine, on the real lab network, and run the diagnostic script. It checks DNS for the required hosts and the DHCP lease length.

How long the 5.4 GB system download takes:

| Link speed | Download time |
|---|---|
| 1 MB/s (8 Mbit/s) | about 90 min |
| 1.5 MB/s (12 Mbit/s) | about 60 min |
| 5 MB/s (40 Mbit/s) | about 18 min |
| 10 MB/s (80 Mbit/s) | about 9 min |

The lease must be comfortably longer than this, or the download fails partway. A minimum of 2 hours is recommended, ideally a 24 hours lease.

## Three weeks out: the lab

- [ ] Find out whether the lab runs freeze or re-imaging software. If it does, have it disabled for the contest machines, or plan to boot from USB or PXE.
- [ ] Book the lab free of classes from the day before the warm-up until the contest ends.
- [ ] Count machines: one per team plus at least two spares per room.
- [ ] Note which machines have Nvidia graphics. Monitors go on the integrated graphics output. If there isn't one, tell the organizers.

## Two weeks out: the first machine

- [ ] In configureitor, set the site wallpaper (the default must be replaced), the timezone and the keyboard layouts.
- [ ] Choose how machines boot. A USB stick works anywhere. A disk install avoids one stick per machine but needs permission to change the bootloader. PXE suits labs with network boot set up.
- [ ] Boot one machine all the way to the desktop.
- [ ] Try one machine of each model in the lab. Some BIOSes don't get along with the boot process.
- [ ] Check that the machine appears in hotconfig.

If the download fails, read the screen. Name-resolution errors or timeouts partway through usually mean the DHCP lease ran out. "No connection" right after getting an address usually means the BIOS clock is wrong.

## One week out: the whole lab

- [ ] Turn on SEED in configureitor for the first machine (the option is near the end of the page) and reboot it. It stays on a text screen saying it is seeding.
- [ ] Boot the other machines on the same subnet. They copy the system from the seed.
- [ ] Turn the seed back into a normal machine when you're done.
- [ ] On every machine, spares included: correct BIOS date and time, one monitor, nothing plugged in by USB except keyboard and mouse, no extra network devices.
- [ ] Every machine, spares included, boots to the desktop on the contest network.
- [ ] Keep the boot USB sticks labelled and in the contest room.

## The day before: warm-up

- [ ] Your teams appear in the hotconfig Teams tab. If not, report it.
- [ ] hotconfig shows no alerts (second monitor, USB devices, network devices, disk space).
- [ ] The site chief can log in to MOJ through the faint "organização" link at the bottom right of the contest page.
- [ ] Team credential labels are printed.
- [ ] Printing works end to end: a team requests a print in MOJ, staff see it, it comes out of your printer. The staff computer can run any OS.
- [ ] You know who is on support duty and how to join the voice room.
- [ ] Your fallback internet plan is ready (see below).

## Contest morning

- [ ] Check the venue's internet early, hours before the lock.
- [ ] All machines booted and online in hotconfig.
- [ ] Teams bound to the right machines. Finish any swaps now. Use a phone and the QR code on each lock screen. See "How do I link the teams to the machines with a phone?" in the [[FAQ]]. The hotconfig Teams tab shows the teams that have no machine.
- [ ] Spares booted and checked, sticks at hand.
- [ ] Disk usage normal on every machine.
- [ ] No phones charging from any machine, spares included.

## During the contest

The organizers issue these steps to every site at once:

| Time | Step |
|---|---|
| Start minus 30 min | Machines lock |
| Start minus 25 min | Home directories cleaned, precontest |
| Start minus 10 min | Machines unlock; teams may log in and see a countdown |
| Start | Contest begins |
| End minus 60 min | Scoreboard freezes |
| End | Contest ends |

Your job during the lock window: leave the machines locked, report any that aren't, and don't move cables or machines.

During the contest:

- Watch hotconfig for alerts and machines going offline.
- If a machine fails, move the team to a spare. The team's login binds the new machine. If you can, leave the failed machine on so the organizers can examine it.
- A compile failing with "No space left on device": reboot. If it happens again, use a spare and report it.
- A submission stuck on "Sending...": check whether the machine is online.
- A machine stuck on "Please wait": it booted while the site was locked. Ask the organizers to unlock it.
- An alert on a machine with no team: lock it from hotconfig to see which one it is.

Report every problem in the group with a photo of the screen, the team or machine, and one sentence on what you expected.

## If the venue loses internet

Maratona Linux needs the server at every boot. If the venue has no internet:

1. Tell your RCD and the support group at once.
2. Set up a Linux laptop as DHCP server and NAT gateway for the lab, with a phone or a 4G/5G router as its uplink.
3. Make sure it is the only DHCP server on the lab network. Turn off any other.
4. Give it a long lease.
5. Boot one machine, then seed the rest from it, so the slow uplink carries one download only.

Test this setup once before the contest. Under pressure it takes much longer than you think.

## After the contest

- Report that your site has closed.
- The site chief sees the site's reveal in MOJ once judging finishes, and can rehearse it privately first.
- On a slow venue connection, load the reveal in advance; its images and sounds download when it plays.
- Note anything that went wrong while you still remember it, and send it to the organizers.
