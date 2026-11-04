# Agent Settings

**Agent Settings**, under **Configuration** in the left-hand menu, is for administrators. It is where the RSJ Agent gets onto your
computers, and Courier goes onto them with it. It has two tabs: **Deploy** and **Devices**. One RSJ Agent
serves Courier and the RSJ products beside it, so a computer that already runs Groundskeeper or Caretaker already has it.

## Deploy

- **Connection secret.** Every enrolled computer presents this secret, and it belongs to Courier alone. You can show it, hide it and
  **rotate** it. Rotating it means every computer enrolled with the old one must be enrolled again.
- **Deploy the RSJ Agent.** Type the server's name as your computers reach it and choose **Download deploy script**. Run the script from
  an elevated PowerShell on a computer, or add it as a Group Policy computer startup script for many; the page lists the steps. It
  downloads the RSJ Agent from your Courier server, checks it is exactly the build the server holds, installs it and enrols it. The script
  contains the connection secret, so keep it private and delete it when the computers are done.
- **Find computers in Active Directory.** **Run AD discovery** searches the directory with the read-only account saved under **Message
  Settings -> Directory** (only your OUs if you limited Courier to them; computers not signed in for 30 days are left out).

## Devices

The **Registered** list is the computers that have the RSJ Agent and have checked in: who is signed in, the version of the RSJ Agent
and of the Courier module on each, when each was last seen and whether it is online. **Send a notice** sits beside each, and **Reset
machine key** gives a rebuilt computer a new key at its next check-in. A search box, a page size and **Refresh** help with a long list.

You do not switch Courier on. A computer with the RSJ Agent collects the Courier module by itself at its next check-in, about a minute
later, and the list shows **Installed**; a computer that runs another RSJ product's agent gets it the same way. If an install failed or
was refused, the list says why. **Remove Courier** takes the module off one computer (it asks first; the agent and the other products'
modules stay), and Courier does not put it back by itself: **Put Courier back** does, or **Install Courier** to try again after a
failure.

The other lists are what discovery found that has no RSJ Agent yet: **Unregistered**, **Unreachable** (a push could not reach it, with the
reason) and **Excluded** (left out on purpose; **Restore** puts it back). Tick computers and choose **Deploy selected** to **push** the RSJ
Agent over WinRM, with a Windows administrator account and password typed for that one push, which Courier never saves or logs. WinRM is
off by default on Windows 10 and 11, so for those use the script.

See [Getting Started](Getting-Started), [Firewall and Network](Firewall-and-Network) and [Troubleshooting](Troubleshooting).
