# Backup and Restore

Everything Courier keeps is in one folder, apart from the program files, so an upgrade or an uninstall does not remove it and
backing up is mostly a matter of copying it somewhere safe.

## What to back up

`C:\ProgramData\RSJ Software\Courier\Data`, not the program folder (`C:\Program Files\RSJ Software\Courier`). It holds:

- **`courier.db`** -- the database: accounts, notices, delivery records and receipts, templates, the enrolled computers and your
  settings.
- **`certs`** -- the certificate Courier made for HTTPS, and its key.
- **`branding`** -- your school's logo, if you added one.
- **`logs`** -- the service's log. Useful when asking for help; not needed to restore.
- **`updates`** -- an installer downloaded by Update now, kept only until it is used.

Some things in the database are encrypted for this server's Windows identity: the connection secret, the Active Directory
account's password and the update token. Only the service on the same Windows installation can read them.

## Taking a backup

1. Stop the **Courier** service (**Courier -> Stop Service** in the Start menu, or Services). Stopping first means the copy is
   whole, not caught halfway through a write.
2. Copy the whole `Data` folder to a safe place, ideally off the server.
3. Start the service again.

Take one before every upgrade, as [Getting Started](Getting-Started) says.

## Restoring

1. Stop the Courier service.
2. Put the copied `Data` folder back in place of the damaged one, so the paths above are as they were.
3. Start the service and sign in.

Restoring onto the same server is the case Courier is built for. Moving to a different server has not been tried. If you do it,
expect to enter the directory account's password and the update token again, and expect that the computers may need enrolling
again.

## What a restore does not do

It brings back the history as it was at the time of the backup. A notice sent after that is not in it.

## If every administrator account is lost

Run `Courier.exe --setup-admin` from an elevated prompt in the program folder. It is for recovery only, and refuses to replace an
account that exists. See [Getting Started](Getting-Started).
