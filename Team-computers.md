Each and every computer of a team must use the ICPC Latam/Maratona Linux.

## Enabling a (virtual) computer to make submissions to BOCA

Team computers must be enabled to make submissions (to submit a run,
as said during these contests) before they are allowed to do so.
Enabling a computer is a task that must be performed by the local
site organisation, and requires a site password which must remain
secret (no team must know that password). **In the newest linux image**
**(that is, Maratona-Linux-20181025.ova), this password is asked**
**during the first boot, and will not be used anymore in that computer**
**afterwards. So if you are using the newest image, you should ignore**
**these instructions below to run the scripts.**

Computer can be enabled for submissions any time before the contests,
but it is recommended that this be done only a couple of days before
the event. Each computer must be enabled only once.

In order to enable a computer for submissions, you need to answer a
few questions that are posed in the first time the computer is booted.
That is enough to have the computer enabled. With the old version of
the linux images (when the enabling process was not automatically
invoked during the first boot), the steps were (not to be used with
the new images):

+ Log in with the user `latam-admin`
  - The standard password is `latam-admin`
  - Change this password to a strong password that is not known by
    people outside the organisation. In particular, teams must never
    know this password, ever!

+ After logging in, open a console terminal and execute:
```
sudo boca-auth-runs USUARIOSEDE
```
  - The "USUARIOSEDE" must be replaced by the username of your site, which
    has been provided to you by the global system organization.
  - That script will request you to type the corresponding password, which
    also has been provided to you - always keep this password secret!

+ If that command returns a successful message, then your computer is ready
  to be used by a team. If you entered the information during the first boot
  (as with the new Linux images, then the computer is already ready to be used).
  Never leave a computer logged in with the user `latam-admin`, and every give
  the password of that linux user to teams.

### How many times should I execute `boca-auth-runs`?

 - Only once per computer;
 - It is recommended to enable the computer only a day or two before the event.

## User `icpc`

Teams will use the `icpc` linux user to access the (virtual) computer, and then
they have all the tools that are available for the contest there. In no case
must the teams have access to other linux users.