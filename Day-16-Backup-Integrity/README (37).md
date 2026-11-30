# Day 16 — Verify Backup Integrity with SHA-256

**Time** 30 minutes  
**Environment** Kali Linux with Bash, GNU tar, and sha256sum

## Scenario

After creating a backup, verify that the archive still matches its original checksum before restoring it. Then change a disposable copy and confirm the integrity check detects the change.

## 1. Create a sample backup

Run all blocks in the same terminal session. The lab creates a fresh directory each time.

```bash
lab_dir=$(mktemp -d "$HOME/day16-backup-integrity.XXXXXX")
cd "$lab_dir"
mkdir source
printf '%s\n' 'Day 16 backup test' > source/config.txt
tar -czf backup.tar.gz -C source config.txt
```

- `mktemp -d` creates a unique workspace. `$(...)` captures its path.
- `printf` writes known sample content so you can compare it with the restored file.
- `tar -czf` creates (`-c`) a gzip-compressed (`-z`) archive named by `-f`. `-C source` makes the archived file path relative to the source directory.

## 2. Record and verify the checksum

```bash
sha256sum backup.tar.gz > backup.tar.gz.sha256
sha256sum --check backup.tar.gz.sha256
```

The first command writes the archive's SHA-256 digest and filename to a manifest. The second recalculates the digest for the named file and compares it with the recorded value.

**Expected result** `backup.tar.gz: OK`, with exit status 0.

## 3. Test a corrupted copy

```bash
mkdir corrupt
cp backup.tar.gz backup.tar.gz.sha256 corrupt/
printf '%s' 'changed' >> corrupt/backup.tar.gz
(
    cd corrupt || exit 1
    sha256sum --check backup.tar.gz.sha256
)
check_status=$?
printf 'Corrupted archive check exit status: %s\n' "$check_status"
```

The copy uses the same basename as the original because the manifest names that file. `>>` appends bytes to the copied archive. The parentheses run the check in a subshell, so the parent shell stays in the main lab directory. `$?` captures the status of the subshell immediately after it ends.

**Expected result** `backup.tar.gz: FAILED`, with exit status 1.

## 4. Verify and restore the original

```bash
mkdir restore
if sha256sum --check backup.tar.gz.sha256 &&
   tar -xzf backup.tar.gz -C restore &&
   cmp source/config.txt restore/config.txt; then
    printf '%s\n' 'Verified backup restored successfully'
else
    printf '%s\n' 'Verification or restore failed' >&2
fi
```

`&&` runs each step only if the previous step succeeds. `tar -xzf` extracts the verified archive into the separate restore directory. `cmp` compares the original and restored files byte for byte. `>&2` sends the failure message to standard error.

**Expected result** `backup.tar.gz: OK` followed by `Verified backup restored successfully`.

## Verified results on Kali Linux

| Check | Observed result |
| --- | --- |
| Original archive checksum | `backup.tar.gz: OK` |
| Deliberately modified copy | `backup.tar.gz: FAILED` with exit status `1` |
| Restore and file comparison | `Verified backup restored successfully` |

The restore message appeared after the original archive passed the checksum check, extracted successfully, and `cmp` confirmed that the restored file matched the source byte for byte.

## Troubleshooting and interview Q&A

**Why record the checksum when the backup is created?**  
It gives you a reference digest to compare against later. Generating a new reference after corruption would record the corrupted file's digest.

**Why does the checksum check say the file is missing?**  
The manifest records a filename. Run the check from the directory containing the corresponding archive or restore its original filename.

**What should happen when verification fails?**  
Stop the restore and compare the archive against a known-good copy or retrieve another backup.

**Does a matching checksum prove who created the backup?**  
A match verifies integrity against the recorded digest. If someone can modify both the backup and manifest, use a trusted signature or store the manifest separately with restricted access.

**Why test a restore after checking the hash?**  
The hash checks whether the archive changed. A restore test also checks whether you can extract the archive and recover the expected content.
