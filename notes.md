# One incident, hour by hour

Made up. A company with forty staff, one office and a cloud file store. I wrote it as a timeline because the phases are easier to remember when you can see where they actually fall.

## Before any of it: preparation

The phase that nobody notices until it is missing. An IR plan, named roles, a contact list that works out of hours, logging that is switched on and kept long enough to investigate, backups that have been restored at least once to prove they work, and a known way to isolate a machine without destroying what is on it.

## 21:14, Tuesday: detection

Helpdesk ticket. Three people cannot open files and there is a new file called READ_ME.txt on the share. Someone notices the file server is renaming files to .locked.

Phase: detection and analysis. First moves: confirm it is real, write down the time, and do not reboot, delete or wipe anything.

## 21:30: analysis

The analyst looks at the file server and finds a scheduled task created two days earlier, a login from an account that should not be there, and an outbound connection to an address nobody recognises.

This is where order of volatility matters. Memory first, because a reboot erases it. Then the network state, then the disk, then the logs and backups that are slower to change.

## 22:05: containment

Short term containment: pull the network cable, disable the account, block the outbound address at the firewall. The machine stays powered on until memory is captured.

Why not just wipe it: because the evidence and the root cause both live on it.

## 23:00: eradication

Remove the scheduled task, the payload, and the account that was created. Then fix the way in: an RDP port open to the internet with a weak password.

## The next morning: recovery

Restore the file server from backup. Check the backup is clean before restoring it, then watch the restored server for a day before calling it done.

## Day three: lessons learned

What worked, what did not, and what changes. The exposed RDP port would have shown up in a scan months earlier, so that scan goes into the vulnerability management cycle.

## The forensics terms that came up

- Chain of custody: who had the evidence, when, and what they did with it, written down as it happens.
- Order of volatility: memory, then network state, then disk, then logs and backups.
- Evidence types here: file system artifacts, logs, a memory capture, a network capture.
- Legal hold: nothing that might be needed gets deleted.
- Tabletop exercise: walking through this same scenario with no malware at all, just the conversation.

## IR, BCP and DR are three different things

- IR deals with the incident in front of you.
- BCP keeps the business running while it happens.
- DR brings the systems back after the damage.

The exam likes to swap these three, so it is worth saying them out loud in that order.
