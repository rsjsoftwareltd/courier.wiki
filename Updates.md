# Updates

Courier does not update itself unless you ask it to. This page covers how to move to a newer version, and what the **Updates**
tab in Settings does.

## The simple way: run the newer installer

Download the newer `CourierSetup.exe` from the [Releases page](https://github.com/rsjsoftwareltd/courier/releases), check its
checksum as in [Getting Started](Getting-Started), and run it over the existing install. It stops the Courier service, replaces
the program files and starts it again. Your data folder is not touched. Take a copy of it first
([Backup and Restore](Backup-and-Restore)).

## The Updates tab

<img src="https://courier.rsjsoftware.com/img/docs/updates-tab.webp" alt="General Settings, Updates: the installed version with Check for updates, the hours updates may install, and the update channel." width="1200" height="802" />

**General Settings -> Updates** is for administrators. It shows the version installed and lets you:

- **Check for updates** -- look for a newer published version and show its release notes.
- **Verify & prepare installer** and **Download verified installer** -- download the installer, check it against the checksum
  published with the release, and hand it to you to run yourself.
- **Update now** -- do the same, then run the installer for you. The Courier service restarts for a minute or two and the page
  reconnects by itself. **Recent updates** lists every result, including a failed one and why.
- **Allow automatic updates** -- off unless you turn it on. Courier then looks for a newer version as often as **Check for updates**
  says (Daily: once a night, at 03:00 or when your install hours open; Weekly: the same, on Mondays; Hourly: on the hour) and installs
  it by itself, once per version. While it is off, Courier does not look by itself.
- **Install updates automatically only between** (Advanced: turn on Show advanced settings first) -- two times on the server's clock, for example 18:00 and 07:00 (the window may
  cross midnight). An update found outside the window waits, Courier says so once in its log, and it installs inside the window:
  while it waits, Courier looks again every 15 minutes inside the window. Leave both blank to install between 03:00 and 04:00.
  **Update now** ignores the window.

A few settings on this tab, and the sign-in length on the Users tab, are tagged **Advanced**. A new Courier hides them; **General Settings -> About -> Show advanced settings** shows them. A setting changed from its usual value is always shown, whichever way that switch is set. Hiding a setting never turns it off.

Whichever way it happens, Courier will not install an installer whose checksum does not match the one published with the
release, and will not install an older version than the one running.

## Update channel

**General Settings -> Updates -> Update channel** chooses where the check looks:

- **Stable** -- public releases. It becomes the default when the first public release is out.
- **Beta (default for now)** -- try new features before the public release. Beta builds are tested by RSJ Software but may still have rough edges.
  You are also offered every public release as it comes out. Switching back to Stable never installs an older version: the server
  stays on the beta it has until a newer public release arrives. Beta needs no token.
- **Alpha** (Advanced: turn on Show advanced settings first) -- private development builds. These need a read-only GitHub token from RSJ Software.

## Where updates are read from

Today the tab reads from a private build channel and needs a read-only token, so with a public release **run the installer by
hand** as above. When Courier's updates come from the public Releases page the token goes away, and this page will say so.
**Update now** and automatic updates have not yet been proven on a real server.

## What it contacts

Checking for and downloading updates is the only time Courier contacts the internet, and only when you ask it to or turn
automatic updates on, unless you ask for a free RSJ key or add one (see [Getting Started](Getting-Started)). Courier sends nothing about you to RSJ
Software unless you ask for a free RSJ key or add one.
