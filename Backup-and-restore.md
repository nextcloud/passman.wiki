# OCC Backup and Restore

Admin-level disaster recovery and instance migration via `occ` commands.

This is **not** the user's usual in-vault UI export/import.
See [Exporting a user's credentials](Exporting:a-single-users-credentials) and [Importing credentials](Import-credentials) for that.

Key differences from UI export/import:


|                                          | OCC backup/restore                     | UI export/import    |
| ---------------------------------------- | -------------------------------------- | ------------------- |
| Needs vault password                     | No                                     | Yes                 |
| Decrypts the e2e encrypted vault content | No                                     | Yes                 |
| Covers all users                         | Yes (instance scope)                   | One vault at a time |
| Preserves server-side encryption         | Optional (`raw`) / strips (`portable`) | Always strips       |
| File attachments                         | Yes (instance/user scope)              | Yes                 |
| Requires admin/OCC access                | Yes                                    | No                  |


---

**Even if this is tested, treat it as an experimental feature and do always, always, always have a backup of your data (especially the nextcloud database / passman tables) before using the restore functionality!**

If you want to rely on the backup functionality as a disaster recovery, test restore with a fresh instance repeatedly, like every year or so.

---



## `occ passman:backup`

```bash
occ passman:backup [options]

# run with --help to get the latest information:
occ passman:backup --help
```


| Option         | Default    | Description                                                                                                                                                                                                                    |
| -------------- | ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `--scope`      | `instance` | What to export: `instance` (all users), `user` (one user), `vault` (one vault). See [Scopes](#scopes) below.                                                                                                                   |
| `--encryption` | `portable` | `portable` strips server-side encryption so the artifact is restorable on any instance; `raw` keeps ciphertext verbatim (this instance with the current config.php state only). See [Portable vs raw](#portable-vs-raw) below. |
| `--user`       | -          | User id; required with `--scope=user`                                                                                                                                                                                          |
| `--vault`      | -          | Vault GUID; required with `--scope=vault`                                                                                                                                                                                      |
| `--output`     | stdout     | Write artifact to a file instead of stdout                                                                                                                                                                                     |
| `--no-summary` | -          | Suppress the row-count summary on stderr                                                                                                                                                                                       |




### stdout/stderr piping

Without `--output`, the artifact goes to **stdout** and all messages (summary, caveats) go to **stderr**. This keeps piping safe:

```bash
occ passman:backup --scope=instance > backup.json
occ passman:backup --scope=instance | gzip > backup.json.gz
```



### Cron example

```bash
occ passman:backup --scope=instance \
  --output=/var/backups/passman/$(date +%Y%m%d).json \
  --no-summary
```

---



## `occ passman:restore`

```bash
occ passman:restore  [options]

# run with --help to get the latest information:
occ passman:restore --help
```


| Option      | Default  | Description                                                                                                    |
| ----------- | -------- | -------------------------------------------------------------------------------------------------------------- |
| `--input`   | required | Path to the backup artifact                                                                                    |
| `--mode`    | `merge`  | `merge`: upsert by GUID, keep untouched rows; `replace`: delete everything in scope first, then insert         |
| `--force`   | -        | Allow restoring a `raw` artifact from a foreign instance (server-encrypted columns could (will) be unreadable) |
| `--dry-run` | -        | Full simulation that runs lookups, remapping and encryption, reports counts without writing anything.          |




### Replace confirmation

`--mode=replace` on an interactive terminal asks for confirmation before deleting. Skip it with `-n` / `--no-interaction` for scripted use (only do this if you are sure; or an adrenaline junkie).

### Dry run

`--dry-run` skips the replace confirmation and prints `Would restore ...` instead of `Restored ...`, ending with `Dry run; no changes were written`.
Encryption is still applied, so a portable artifact that cannot be re-encrypted on this instance fails before a real restore would.

---



## Scopes


| Scope      | Covers                               | File attachments     |
| ---------- | ------------------------------------ | -------------------- |
| `instance` | Every user on the Nextcloud instance | ✓                    |
| `user`     | All vaults + credentials of one user | ✓ (owner files only) |
| `vault`    | One vault and its credentials        | ✗                    |


`replace` on `user` scope only deletes that user's data; other users are untouched.

---



## Portable vs raw

`portable`: server-side encryption is stripped on export and re-applied on restore. The artifact can be restored on any Nextcloud instance with Passman. This is the recommended default.

`raw`: server-side encrypted columns are written verbatim. The artifact is only restorable on the **same** instance (same `secret` and `passwordsalt` in `config.php`). Restoring a `raw` artifact from a different instance requires `--force`; the server-encrypted fields will be unreadable.

> The e2e (vault password) layer is never touched by either mode.
> Encrypted vault contents remain opaque to the server regardless.

---



## Checksum

Every artifact includes a SHA-256 checksum over the manifest fields and all section data. It is verified automatically on restore. This detects truncation or accidental edits.
It is **not** a cryptographic signature and does not prove origin.

---



## IDs after restore

- **GUIDs** are preserved.
- **Integer database IDs** are regenerated. **Clients must re-sync to pick up the new ids.**
- Sharing rows (`sharing_acl`, `share_request`) that reference users or vaults **outside** the restored scope are skipped with a warning.

