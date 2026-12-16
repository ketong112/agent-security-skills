# Continuity Backup

## Verify the last backup before you claim anything

- Check the record before you answer when the last backup ran, where it went or what it holds. Search memory and the earlier chat for the backup itself, not only for a local archive file with a similar name.

- Separate a local archive from a backup the user actually holds. A file that never left this machine protects nothing if the account or machine is lost, so never describe it as the last backup without saying it stayed local.

- State the date, the destination and the size from evidence you just checked. Say plainly that a part is unverified when the record does not settle it, instead of filling the gap from memory.

- Ask which destination the user means only after the record check fails to settle it.

## Build the backup the situation needs

- Match the backup to the risk. A small core file set is a quick snapshot, an incremental copy covers what changed since the last copy that left this machine, and a full copy replaces a stale base.

- Measure the size and the file count before you build or send anything large. State both numbers when you report, so a surprisingly small backup is visible at once rather than discovered by the user.

- Exclude secrets, credentials, large binaries, dependencies and build output from every backup. Scan file names and file contents for secret patterns before anything is pushed or uploaded, and drop hits before the transfer rather than after it.

- Keep source and clones apart. Copy or push source the user owns, and record each third party clone by its remote address and commit in a restore manifest, with local changes kept as a patch plus new files.

## Get it off this machine and prove it landed

- Use the destination already recorded for this user and this kind of backup. Check memory for the standing destination before you invent a new one or ask again.

- Verify a code backup repository is private before the first push, and verify it again from the remote after pushing. A source backup must never be public.

- Confirm the transfer from the destination side. Read back the uploaded file or the pushed commit and report that proof, not only the local command that sent it.

- Apply the standing intake rule for new work. When a new source repository or clone appears and a standing backup rule covers it, add it to the backup in the same flow instead of waiting for a reminder.

## Report what is missing as well as what landed

- Name every exclusion and every part that timed out, failed or stayed local. Record unfinished parts in the manifest or log so the next backup picks them up instead of assuming they landed.

- Report the destination, the date, the size, the file count and the proof in one short message. Leave out routine detail the user did not ask for.

- Update the memory record of the last backup when the transfer is proven, with its date, destination, size and exclusions. The next answer about backup history should come from that record, not from reconstructing it under pressure.
