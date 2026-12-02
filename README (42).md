# Linux Day 17 - Troubleshoot a Failed systemd Service

Diagnose a systemd startup failure with systemctl and journalctl, repair the ExecStart path, and verify successful execution on Kali Linux.

## Environment

- Kali Linux with systemd and sudo access
- Unit: day16-demo.service
- The unit name and description below match the original terminal evidence.
- Unit file: /etc/systemd/system/day16-demo.service

## Reproduce the failure

Create the following unit with sudoedit /etc/systemd/system/day16-demo.service in your lab VM. Use a fresh lab unit name if that file already exists.

```ini
[Unit]
Description=Day 16 systemd troubleshooting lab

[Service]
Type=oneshot
ExecStart=/usr/bin/day16-missing-command
RemainAfterExit=yes
```

```bash
sudo systemctl daemon-reload
sudo systemctl start day16-demo.service
```

The start is expected to fail because the executable path is deliberately invalid.

## Diagnose the failure

```bash
systemctl status day16-demo.service --no-pager -l
sudo journalctl -u day16-demo.service -b -n 15 --no-pager
systemctl cat day16-demo.service
```

The status showed 203/EXEC. The journal identified the missing executable, and the unit definition showed where that path was configured. The -u option filters by unit and -b limits the journal to the current boot.

## Repair and verify

Run command -v date to find the executable. Open the unit with sudoedit /etc/systemd/system/day16-demo.service and change ExecStart to the path returned. In this lab the corrected line was:

```ini
ExecStart=/usr/bin/date
```

```bash
sudo systemctl daemon-reload
sudo systemctl start day16-demo.service
systemctl status day16-demo.service --no-pager -l
sudo journalctl -u day16-demo.service -b -n 10 --no-pager
```

| Observed time (CST) | Evidence |
| --- | --- |
| 09:56:50 | Startup failed with 203/EXEC and No such file or directory. |
| 10:00:53 | The date command printed a timestamp and systemd logged Finished. |
| After recovery | systemctl status showed active (exited) and status=0/SUCCESS. |

## Interview Q&A

**What does 203/EXEC mean?**
systemd could not execute the configured program. Check the journal for the specific error and verify the executable path, permissions, and interpreter if applicable.

**Why run daemon-reload after editing the unit?**
It makes systemd reread unit definitions so the next start uses the updated ExecStart.

**Why did the unit show active (exited)?**
Type=oneshot runs the command to completion. RemainAfterExit=yes keeps the unit marked active after the command exits successfully.

## Cleanup

After capturing evidence, remove the unit you created for the exercise.

```bash
sudo systemctl stop day16-demo.service
sudo rm /etc/systemd/system/day16-demo.service
sudo systemctl daemon-reload
```
