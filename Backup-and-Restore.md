# Backup & Restore

TypeWhisper supports backing up and restoring your settings, so you can save your configuration and bring it back later or move it to another machine.

## What it does

Settings backup and restore is a built-in feature of the Linux branch. It lets you capture your TypeWhisper configuration and restore it when needed.

The **Back Up** and **Restore** buttons live on the [[About]] page, in the Settings Backup card. Back Up opens a file-save dialog; Restore opens a file-open dialog. Both buttons are disabled while a backup or restore is running.

![The Settings Backup card on the About page, with Back Up and Restore buttons](images/backup-restore.png)

## What's in a backup

A backup is a **ZIP archive** containing a `typewhisper-backup.json` manifest plus your data. Restoring a zip that is not a TypeWhisper backup (missing the manifest) is rejected.

**Included:**

- `settings.json`, `settings.json.bak`, and `linux-preferences.json`
- The `Data/` and `PluginData/` directories

**Excluded:** the `Models`, `Audio`, and `Logs` directories, plugin binaries, any executable file (`.dll`, `.so` including versioned sonames, `.dylib`, `.exe`), and — since v0.13.1 — the secret-protection key file and the quarantine file holding retired secrets.

Restore writes the root files and the `Data/` and `PluginData/` directories back. It **does not touch the `Plugins/` directory** — restore has no write path there at all, so a restore can never replace your installed plugins.

### Your secrets and the key

Your API keys and plugin secrets travel in the backup **encrypted**, exactly as they sit in `settings.json`. The key that decrypts them — `secret-protection.key`, a random per-user file — is deliberately **never** included, so an archive on its own is not enough to read them.

The practical consequence: restoring a backup onto a machine with a different key gives you back everything except the ability to decrypt those secrets, and you will be asked to re-enter the affected provider and plugin credentials. Copy `secret-protection.key` across yourself (over a channel you trust) if you want them to come with you.

A backup is also **refused outright** while any known secret cannot be decrypted, rather than writing an archive with values you would not be able to recover: *"The backup cannot be created because N protected secret(s) could not be decrypted."* Re-enter those secrets and try again.

### Restore applies on the next start

Since v0.13.1 a restore is **staged, not applied live**. Once the archive validates, its contents are written to a pending directory and the About page reports *"Backup validated and staged from N file(s). Quit and reopen TypeWhisper to apply it."* The next launch applies the staged content before anything reads it.

This closes a real hole: applying a restore to a running app left caches in memory that had been loaded from the old files, and the next save could write those stale values straight back over what you had just restored. Staging also means a restore that is interrupted leaves your existing data untouched.

## Restore validation

A restore is all-or-nothing. Every entry in the archive is validated **before anything is extracted**, and any of the following aborts the whole restore with an explanatory message, writing nothing:

- The archive is missing its `typewhisper-backup.json` manifest, or the manifest is malformed or implausibly large.
- Any entry sits under `Plugins/`.
- Any entry falls outside the allowlist that backup actually exports (`settings.json`, `settings.json.bak`, `linux-preferences.json`, `Data/`, `PluginData/`).
- Any entry uses an unsafe path (directory traversal and similar).
- Any entry outside the exported roots is an executable.

Two further limits — total expanded size and entry count — are enforced **while the archive is being written into the staging area**, counting the bytes actually decompressed rather than the sizes the archive declares. Exceeding either aborts with *"This backup expands to far more data than a settings backup ever contains and may have been tampered with."* Because that happens during staging, your live settings are still untouched; only the discarded staging copy was written.

Executables are never materialized. This matters because a plugin runtime installer trusts a file that is already on disk without re-verifying its checksum, so a crafted native library placed by a restore would run at the next launch. Executables found under the exported roots are skipped so that older archives still restore; anywhere else they are rejected.

## Timestamps and the dictionary threshold (v0.16.0)

Backups made before 0.16.0 stored file times in UTC in a field that only holds local time, so backup and restore each shifted file modification times by your UTC offset (no content was affected). Fixed; restoring an older backup still works. The dictionary file inside a backup now carries each term's acoustic threshold (`CtcMinSimilarity`); values outside 0.4–0.95 are reset to Auto on load.

## Where your data lives

Knowing where TypeWhisper keeps its files is useful both for backups and for understanding what a restore affects. TypeWhisper stores its Linux data under the user-local application data directory, with `settings.json` holding your configuration.

For the full list of paths — settings, database, logs, plugins, audio, and plugin data — see [[Data and file paths|Data-and-File-Paths]].

## Export All Data (v0.18.0)

**About → Settings Backup → All Data → Export All Data** writes one `.zip` with everything TypeWhisper keeps in its data folder, so you can keep or move your data. The **Include recordings** checkbox (on by default) adds the dictation recovery recordings. A progress line and **Cancel** are shown while it runs.

The archive contains:

- `data/`: your settings, history, dictionary, profiles, snippets, prompt actions, statistics, error log, plugin settings and collections, logs and GNOME shortcut backups, plus recordings if you chose them;
- `settings-backup.zip`: a settings backup that **Restore** accepts;
- `typewhisper-export.json` and `README.txt`: what was included, what was left out and why.

It never contains credentials. The protection key and every API key, bearer token and plugin secret are removed from each settings copy, including the backup copies the app keeps. A settings file that cannot be read is left out and reported, not copied. Models, runtimes, installed plugins and the CLI are left out because they can be downloaded again. Files in the data folder that TypeWhisper did not create are left out and listed by name. Links are never followed.

The archive is written owner-only (`0600`) and replaces an existing file only once it is complete, so a cancelled or failed export leaves the previous file as it was. You cannot save it inside the data folder. Files TypeWhisper keeps outside the data folder (the autostart entry, `environment.d` files, browser launcher copies, the API discovery file) are not included.

## Related pages

- [[Data and file paths|Data-and-File-Paths]] — where settings and data are stored on disk.
- [[Advanced settings|Advanced-Settings]] — retention and other configuration that backups capture.

---

## Changelog

| Date | Change |
| --- | --- |
| 2026-06-17 | Initial version. |
| 2026-06-17 | Added Settings Backup screenshot. |
| 2026-06-17 | Documented backup contents (included/excluded), the ZIP/manifest format, the Plugins restore asymmetry, the restart caveat, and that the buttons live on the About page. |
| 2026-07-27 | v0.13.0: restore no longer writes to `Plugins/` (correcting the documented asymmetry) and now validates every entry up front — added the Restore validation section and the executable exclusion. |
| 2026-09-07 | v0.13.1: documented that secrets travel encrypted while the key file never does (and what that means for restoring onto another machine), that export is refused while a secret cannot be decrypted, the expansion/entry-count guards enforced during staging, and the new staged restore that applies at the next start. |
| 2026-10-04 | v0.16.0: documented the timestamp fix and the dictionary threshold field. |
| 2026-10-19 | v0.18.0: documented Export All Data. |
