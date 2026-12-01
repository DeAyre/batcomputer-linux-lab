# Lesson 8: The Surveillance Grid (Monitoring & Logging)

**Goal:** Learn to read the Batcomputer's vital signs, search its logs, keep those logs from filling the disk, and build a report that flags problems on its own.

**Files added:** `scripts/watch-report.sh`, `config/logrotate-batcave`

---

## 1. Vitals baseline

Before I can spot "abnormal," I need to know what normal looks like.

```bash
uptime
nproc
free -h
df -h /
vmstat 1 5
```

- Load average was **0.00** on **2 cores**, so the server was idle.
- Memory: 4.7Gi available out of 5.2Gi. There is no swap configured.
- Disk: root is 39% used (3.6G of 9.8G).
- `vmstat` showed 100% idle and zero swapping (`si` and `so` both 0).

![vitals](../scripts/images/lesson8-vitals.png)

**Real world:** These are the first checks on any slow or suspect server. A load of 2.0 on 2 cores means fully busy, and anything well above that means work is queuing.

---

## 2. Live monitoring with htop and iostat

I installed `htop` and `sysstat`:

```bash
sudo apt update && sudo apt install -y htop sysstat
htop
iostat -x 1 3
```

`htop` showed an idle machine: 34 tasks, load 0.00, and 361M of 5.23G memory in use.

![htop](../scripts/images/lesson8-htop.png)

`iostat -x` showed the CPU 97% idle with 0% iowait, and the disk (`sda`) doing about 2 writes per second with a 0.5 ms write wait and 0.10% utilization.

![iostat](../scripts/images/lesson8-iostat.png)

**Real world:** `htop` is the first thing an admin opens when someone says "the server is slow." `iostat` answers the next question: is it the CPU or the disk?

---

## 3. Searching the logs with journalctl

I wrote my own entries into the journal with `logger`, one normal and one at error priority, then searched for them:

```bash
logger -t batcave "Test entry: Batcomputer monitoring online"
logger -p user.err -t batcave "ALERT: simulated intruder in the Batcave"
journalctl -t batcave --since "2 min ago" --no-pager
journalctl -t batcave -p err --since "2 min ago" --no-pager
```

Before I ran `logger`, both searches returned `-- No entries --`. After, the first search showed both lines, and the `-p err` search showed only the ALERT. That's priority filtering.

![journal](../scripts/images/lesson8-journal.png)

**Real world:** Nobody reads a whole journal. Admins filter by service (`-u`), time (`--since`), priority (`-p`), and tag (`-t`) to answer "what happened at 3 AM?"

---

## 4. Creating load and watching it

I started two `yes > /dev/null &` processes, one per core, and watched:

```bash
yes > /dev/null &
yes > /dev/null &
sleep 45
uptime
top -b -n 1 | head -12
kill %1 %2
```

- Both `yes` processes sat at about **94% CPU**.
- The CPU was **91% system time**, because `yes` spends its time making write calls to the kernel.
- The load average **lags**. After 45 seconds, the 1-minute figure was only 1.49, with the 5-minute at 0.46 and the 15-minute at 0.16. A rising 1-minute number with lower 5- and 15-minute numbers means load is climbing.
- `kill %1 %2` ended both (`Terminated`), and `jobs` came back empty.

![load test](../scripts/images/lesson8-load-test.png)

**Real world:** Stress testing shows you what overload looks like before production shows you. It also reuses job control and signals from Lesson 6.

---

## 5. Log rotation with logrotate

Logs that never rotate eventually fill the disk. I wrote a policy for the Batcave logs:

```
/var/log/batcave/*.log {
    weekly
    rotate 4
    compress
    delaycompress
    missingok
    notifempty
    create 0640 batsvc batfamily
    su batsvc batfamily
}
```

- `weekly` and `rotate 4` keep four weeks of history.
- `compress` and `delaycompress` gzip old logs one cycle late.
- `missingok` and `notifempty` avoid errors on missing or empty logs.
- `create` and `su` keep the files owned by `batsvc:batfamily`. The `su` line shows up in the output as `switching euid from 999 to 0 and egid from 1001 to 0`.

I tested with a dry run (`logrotate -d`, which changes nothing), then forced a real rotation (`logrotate -f`). Afterward, `ls -l /var/log/batcave` showed fresh empty logs (`batcave-access.log`, `missions.log`) and the old content moved to `batcave-access.log.1` and `missions.log.1`.

![logrotate](../scripts/images/lesson8-logrotate.png)

**Real world:** An unrotated log filling `/var` is a classic 2 AM outage. Every long-running service needs a rotation policy.

---

## 6. The Surveillance Grid report

I wrote `watch-report.sh`, which measures the system and flags anything past a threshold:

- Load above the number of CPU cores
- Memory used at 85% or more
- Disk used at 80% or more
- Any failed systemd unit

**To test the alarm,** I started four CPU hogs on my two cores, waited 75 seconds, and ran the report. Load hit **2.86 on 2 cores -> WARN**, and each `yes` process was getting about 50% of a core.

![watch report warn](../scripts/images/lesson8-watch-report-warn.png)

**A real alert.** The report also flagged something I didn't plan for: `Failed units: 1 -> WARN`, showing `fwupd-refresh.service`. That service refreshes firmware-update information. A VM has no real firmware to update, so a failure there is harmless. Unlike `ssh` or `ufw`, nothing depends on it. I disabled its timer so it wouldn't keep re-failing, and cleared the failed state. My first attempt had a typo (`fwudp` instead of `fwupd`), and systemd said the unit didn't exist. After the fix, the report ended with **ALL SYSTEMS NOMINAL**.

![watch report](../scripts/images/lesson8-watch-report.png)

**Real world:** This is how real monitoring works: measure, compare to a threshold, alert. A failed-unit alert makes you look. Whether to fix it or ignore it depends on what the unit does and what depends on it.

---

## What went wrong (and what I learned)

1. **The report got stuck in a pager.** `systemctl --failed` opened `less` (`lines 1-1/1 (END)`) inside my script. Fixed by adding `--no-pager`.
2. **The logrotate file didn't exist.** `logrotate -f` said `cannot stat /etc/logrotate.d/batcave`. A multi-line `sudo tee` paste got interrupted by the sudo password prompt. Now I run `sudo -v` first and check the file with `ls -l`.
3. **Unit-name typo.** `fwudp-refresh` vs `fwupd-refresh`. Tab-completion would have caught it.
4. **`scp` failed with "Permission denied (publickey)."** I ran it from inside the VM, which has no private key. `scp` has to run from the machine that should receive the file.
5. **Load average lags.** Don't judge it from the first few seconds of a load spike.

---

## Skills demonstrated

- System health checks (`uptime`, `free`, `df`, `vmstat`, `iostat`) and process monitoring (`htop`, `top`)
- Journal searching by tag, priority, and time
- Log rotation policy with `logrotate` (dry run, forced test, ownership)
- Reading load average against core count
- Scripting threshold-based health checks
- Triaging a failed unit instead of ignoring or blindly disabling it
