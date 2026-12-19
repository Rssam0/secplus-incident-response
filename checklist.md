# Incident response checklist, the short one

The version I would want open in front of me. Written from the exam phases, so it doubles as revision.

## Preparation

- [ ] IR plan written, roles named
- [ ] Contact list current, including out of hours
- [ ] Logging on, retention long enough to investigate
- [ ] Backups restored at least once, not just taken
- [ ] A known way to isolate a host without destroying evidence

## Detection and analysis

- [ ] Confirm it is real, write down the time
- [ ] No reboot, no delete, no wipe
- [ ] Capture memory before powering anything off
- [ ] Copy the logs somewhere the attacker cannot reach
- [ ] Start the chain of custody record

## Containment

- [ ] Short term: isolate the host or disable the account
- [ ] Block the outbound indicator at the edge
- [ ] Decide what has to stay up for the business

## Eradication

- [ ] Remove the payload and the persistence
- [ ] Disable accounts that were created or abused
- [ ] Patch the way in, not just the symptom

## Recovery

- [ ] Restore from a backup that was checked
- [ ] Watch it for a day before calling it done

## Lessons learned

- [ ] What worked, what did not
- [ ] What goes into the next cycle
- [ ] Update the plan so the next person starts from a better place
