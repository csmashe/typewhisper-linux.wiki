# Backup & Restore

TypeWhisper supports backing up and restoring your settings, so you can save your configuration and bring it back later or move it to another machine.

## What it does

Settings backup and restore is a built-in feature of the Linux branch. It lets you capture your TypeWhisper configuration and restore it when needed.

![The Settings Backup card on the About page, with Back Up and Restore buttons](images/backup-restore.png)

## Where your data lives

Knowing where TypeWhisper keeps its files is useful both for backups and for understanding what a restore affects. TypeWhisper stores its Linux data under the user-local application data directory, with `settings.json` holding your configuration.

For the full list of paths — settings, database, logs, plugins, audio, and plugin data — see [[Data and file paths|Data-and-File-Paths]].

## Related pages

- [[Data and file paths|Data-and-File-Paths]] — where settings and data are stored on disk.
- [[Advanced settings|Advanced-Settings]] — retention and other configuration that backups capture.

---

## Changelog

| Date | Change |
| --- | --- |
| 2026-06-17 | Initial version. |
| 2026-06-17 | Added Settings Backup screenshot. |
