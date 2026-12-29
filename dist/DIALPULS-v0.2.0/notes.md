
> New versions install themselves when you say so, and alerts have a sound

Updates
- BBS Pulse looks once a day whether a new version is out, and says so on
  the page Alerts, in the audit trail and by mail.
- U on the page Reports installs it, with the BBS running. The new version
  starts with the next start of the BBS. Your changes in DIALPULS.MSG are
  carried over, and the files before are kept in DIALPULS\BACKUP.
- Setting UPDATE: TELL (standard), AUTO installs by itself, OFF never
  looks. UPDHRS is how often.
- 0.1.1 can't do this yet: install this version once with Setup.

Sound
- Who is looking at BBS Pulse hears alerts: one sound for good news, one
  for a warning, one for trouble. Works with DialComm, SyncTERM and ANSI
  music. The key O switches it, and your choice is kept.
- ALARMPC=YES plays the Windows error sound on the PC at a red alert.
- Settings SOUND and SNDVOL.

Good to know
- History, settings and the mail password of 0.1.1 are kept.
- The files are not signed yet. A download is only taken from the Dialsoft
  page on GitHub, over an encrypted line, and is checked for damage; it
  can't be proven who made it. That is why TELL is the standard.

