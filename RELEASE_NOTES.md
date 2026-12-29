# DIALPULS release notes

> BBS Pulse for The Major BBS v10
>
> After Pulse! 1.20 (1993-1996) by Sirius Software, Inc., written by
> Robert A. Rose. This version by Marc (Dialsoft) and Claude (Anthropic
> AI).

Newest first. Each `## vX.Y.Z` section is shipped in the package as
DIALPULS\DIALPULS.RLN.

## v0.2.0 (2026-12-28) It keeps itself up to date, and you can hear it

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

## v0.1.1 (2026-12-28) First test version

> Pulse! grows up: from six graphs to a health monitor for the board, the
> PC and the internet line

This is a test version. Try it on a test board first: it hooks the calls
between the BBS, its modules and Btrieve.

What came from Pulse! 1.20
- The screen on the server's console, ALT+P, with its six graphs: data
  out, data in, and Btrieve calls, reads, writes and queries a second.
  The key, the averages and the scale reset are settings, as before.
- Opening, closing and creating files count in the total only. The old
  version took them for writes.

New on the console
- SPACE turns to the busiest modules and to the health of the board.

In the BBS, in ANSI, for holders of a key
- Dashboard with a health score, meters and charts that move by
  themselves.
- Modules: who keeps Btrieve busy, by time, calls or right now, with slow
  calls and the slowest one.
- Databases: the largest, how fast they grow, and the busiest.
- Drives: how full, and when they will be full at this pace. The busiest
  programs on the PC.
- Internet: answer time, outages, speed tests.
- History of processor, memory, Btrieve and data for an hour up to 90
  days.
- Alerts, and every time the whole board stood still, with what was
  running.
- Reports: mail one now, make one, test mail, speed test, settings.

Reports and alerts by mail
- A report every day, week or month, as an HTML mail, a PDF, or both,
  with dials and charts, in light, dark or the reader's own colors.
- Alerts when a drive runs low, the internet was gone, memory or
  processor stay high, or the BBS is stuck or stops without being shut
  down.
- Works with your own mail server: STARTTLS, SSL or none.

How it works
- DIALPULS.DLL counts inside the BBS. DIALPMON.EXE, a helper without a
  window, does everything that takes time, so it can't hold up the BBS.
  It starts and ends with the BBS.
- MONITOR=NO is the off switch: every call goes straight to Btrieve
  again, at once.
- 46 settings on two screens, all live. No activation code.

Good to know
- The mail password is typed once on the PC: run
  DIALPULS\DIALPMON.EXE. It is stored encrypted for that PC.
- "Grows a day" and "Full in" need a day of measuring first.
- A speed test every 6 hours fetches up to 100 MB and sends up to
  50 MB. SPDHRS=0 turns it off.
