# Linux for hackers

When you first open a Linux terminal, everything is just folders, text, and small commands. Once you know where files live, how permissions work, how to control running programs, and how to chain commands together with pipes, most beginner CTF and lab tasks stop feeling intimidating.

I ran every command below on Ubuntu (WSL2) and kept the actual outputs from my terminal.

## 1. Linux filesystem tour

Unlike Windows, Linux does not have `C:\` or `D:\`. Everything starts at one root folder called `/`.

If you run `ls /`, you see the main folders sitting right under root:

```bash
ls /
```

On my machine that printed `Docker`, `bin`, `boot`, `dev`, `etc`, `home`, `init`, `lib`, `lib64`, `lost+found`, `media`, `mnt`, `opt`, `proc`, `root`, `run`, `sbin`, `snap`, `srv`, `sys`, `tmp`, `usr`, and `var`. You do not need to memorize all of them on day one. The ones I actually touch most are:

- `/home` for normal user folders like `/home/adii`
- `/root` for the admin (`root`) home folder
- `/etc` for config files (including `/etc/passwd`)
- `/bin` and `/usr/bin` for everyday command binaries
- `/tmp` for scratch files that anyone can write to (and that can get wiped on restart)
- `/var` for logs and data that changes over time
- `/proc` for live system and process info exposed as files

Moving around and checking where you are takes two commands:

```bash
cd /etc && pwd
# /etc
```

One trick that tripped me up early is that file extensions do not matter much on Linux. You can ask `file` what something really is:

```bash
file /bin/ls
# /bin/ls: symbolic link to ../lib/cargo/bin/coreutils/ls
```

And if you want to check hidden files (anything starting with a dot `.`), pass `-a` to `ls`:

```bash
ls -la /etc | head -n 6
```

To make a scratch area for testing, use `mkdir -p` (the `-p` creates parent folders too) and `touch` for an empty file, then check details with `stat`:

```bash
mkdir -p /tmp/linux-lab/logs && touch /tmp/linux-lab/logs/app.log
stat -c '%n | %s bytes | %A | owner:%U' /tmp/linux-lab/logs/app.log
# /tmp/linux-lab/logs/app.log | 0 bytes | -rw-r--r-- | owner:adii
```

## 2. Users and permissions

Linux is built for multiple users, so every file has an owner, a group, and three sets of permissions: owner, group, and everyone else.

Check who you are and which groups you belong to:

```bash
whoami
# adii

id
# uid=1000(adii) gid=1000(adii) groups=1000(adii),4(adm),24(cdrom),27(sudo),30(dip),46(plugdev),100(users),1001(docker)
```

Normal users have a UID starting around `1000`. `root` is always UID `0` and has full control. You can peek at the account list in `/etc/passwd` (passwords are not actually stored there anymore, the `x` points to `/etc/shadow`):

```bash
head -n 5 /etc/passwd
# root:x:0:0:root:/root:/bin/bash
# daemon:x:1:1:daemon:/usr/sbin:/usr/sbin/nologin
# bin:x:2:2:bin:/bin:/usr/sbin/nologin
# sys:x:3:3:sys:/dev:/usr/sbin/nologin
# sync:x:4:65534:sync:/bin:/bin/sync
```

When you run `ls -l`, the 10-character string on the left tells you the file type and permissions:

```
-rw-r--r--
│└┬┘└┬┘└┬┘
│ │  │  └─ others (r--)
│ │  └──── group  (r--)
│ └─────── owner  (rw-)
└───────── type: - for file, d for directory, l for symlink
```

The letters mean read (`r` = 4), write (`w` = 2), and execute (`x` = 1). If you add those up per slot, you get the octal numbers people pass to `chmod`:

- `600` means owner can read and write (`rw-------`), nobody else can touch it
- `644` means owner read/write, everyone else read only (`-rw-r--r--`)
- `755` means owner full access, everyone else read and execute (`-rwxr-xr-x`)

I tested this with a small script:

```bash
printf '#!/bin/bash\necho hello from linux-lab\n' > /tmp/linux-lab/hi.sh
ls -l /tmp/linux-lab/hi.sh
# -rw-r--r-- 1 adii adii 38 Dec 25 04:28 /tmp/linux-lab/hi.sh

/tmp/linux-lab/hi.sh
# bash: line 1: /tmp/linux-lab/hi.sh: Permission denied

chmod u+x /tmp/linux-lab/hi.sh && /tmp/linux-lab/hi.sh
# hello from linux-lab
```

And locking down a private file looks like this:

```bash
echo 'just a dummy line' > /tmp/linux-lab/secret.txt
chmod 600 /tmp/linux-lab/secret.txt && ls -l /tmp/linux-lab/secret.txt
# -rw------- 1 adii adii 18 Dec 25 04:28 /tmp/linux-lab/secret.txt
```

## 3. Processes

Every running program on Linux is a process with a number called a PID (process ID). It also has a PPID (the parent process that started it).

To test without messing with real apps, add `&` at the end of a command so it runs in the background:

```bash
sleep 120 &
# [1] 720
```

Then inspect it with `ps`:

```bash
ps -p 720 -o pid,ppid,user,stat,cmd
#   PID  PPID USER     STAT CMD
#   720   718 adii     S+   sleep 120
```

When you want to stop a process politely, pass its PID to `kill` (it sends `SIGTERM` by default so the program can clean up). Check again with `ps` to confirm it exited:

```bash
kill 720 && ps -p 720 -o pid,cmd
#   PID CMD
```

## 4. Pipes

The pipe symbol `|` sends the stdout (normal output) of one command straight into the stdin (input) of the next command. That lets you build quick one-liners out of small tools instead of opening giant files in an editor.

Listing the first 8 usernames from `/etc/passwd` in alphabetical order:

```bash
cat /etc/passwd | cut -d: -f1 | sort | head -n 8
# _apt
# _chrony
# adii
# backup
# bin
# daemon
# dhcpcd
# games
```

Counting how many entries sit inside `/etc`:

```bash
ls -1 /etc | wc -l
# 170
```

And filtering only the accounts that get a real `bash` login shell:

```bash
grep bash /etc/passwd
# root:x:0:0:root:/root:/bin/bash
# adii:x:1000:1000::/home/adii:/bin/bash
```

That last one is handy in security labs too because it quickly shows which users can actually log in interactively instead of system accounts set to `nologin`.

## Practical exercises

Try these in your own terminal before opening the answers.

1. List everything in `/` and jump into `/etc`, then print your current full path.
2. Print just the first 5 lines of `/etc/passwd` without opening the whole file.
3. Check what `/bin/ls` actually points to using `file`.
4. Create `/tmp/linux-lab/logs/app.log` in one line and inspect its size, permissions, and owner with `stat`.
5. Print your current username, UID, GID, and group memberships.
6. Create `/tmp/linux-lab/hi.sh` with a simple `echo`, try running it before changing permissions, then make it executable for yourself and run it.
7. Create `/tmp/linux-lab/secret.txt` and lock its permissions so only the owner can read or write it.
8. Start `sleep 120` in the background and print its PID, parent PID, user, state, and command.
9. Stop that `sleep 120` process using its PID and verify it is no longer running.
10. Using pipes, list the first 8 usernames from `/etc/passwd` alphabetically, count entries in `/etc`, and find every user in `/etc/passwd` using `/bin/bash`.

<details>
<summary>Show answers</summary>

1.
```bash
ls /
cd /etc && pwd
```

2.
```bash
head -n 5 /etc/passwd
```

3.
```bash
file /bin/ls
```
On my Ubuntu setup it prints `/bin/ls: symbolic link to ../lib/cargo/bin/coreutils/ls`.

4.
```bash
mkdir -p /tmp/linux-lab/logs && touch /tmp/linux-lab/logs/app.log
stat -c '%n | %s bytes | %A | owner:%U' /tmp/linux-lab/logs/app.log
```

5.
```bash
whoami
id
```

6.
```bash
printf '#!/bin/bash\necho hello from linux-lab\n' > /tmp/linux-lab/hi.sh
/tmp/linux-lab/hi.sh
# Permission denied
chmod u+x /tmp/linux-lab/hi.sh && /tmp/linux-lab/hi.sh
```

7.
```bash
echo 'just a dummy line' > /tmp/linux-lab/secret.txt
chmod 600 /tmp/linux-lab/secret.txt && ls -l /tmp/linux-lab/secret.txt
```
Expected permission string: `-rw-------`.

8.
```bash
sleep 120 &
SPID=$!
ps -p "$SPID" -o pid,ppid,user,stat,cmd
```

9.
```bash
kill "$SPID" && ps -p "$SPID" -o pid,cmd
```
If the table comes back with only the `PID CMD` header, the process is stopped.

10.
```bash
cat /etc/passwd | cut -d: -f1 | sort | head -n 8
ls -1 /etc | wc -l
grep bash /etc/passwd
```
On my machine `/etc` had `170` entries, and only `root` and `adii` used `/bin/bash`.

</details>

## Terminal screenshots

Real runs captured from my Ubuntu WSL terminal:

1. Filesystem tour (exercises 1 to 4): `lesson-1-filesystem.png` *(attach in PR description)*
2. Users and permissions (exercises 5 to 7): `lesson-2-permissions.png` *(attach in PR description)*
3. Processes and pipes (exercises 8 to 10): `lesson-3-processes-pipes.png` *(attach in PR description)*

## Mistakes I made

- I tried running `/tmp/linux-lab/hi.sh` right after writing it and got `Permission denied`. New files default to `-rw-r--r--` with no execute bit, so running `chmod u+x /tmp/linux-lab/hi.sh` fixed it.
- Saving a `.sh` script from Windows left `\r\n` line endings, which gave weird errors in WSL like `m: command not found` and `sot: command not found`. Stripping carriage returns with `sed "s/\x0d$//"` fixed it.
- When WSL restarted between test runs, `/tmp/linux-lab` vanished and I got `No such file or directory` on `hi.sh` and `secret.txt`. Running `mkdir -p /tmp/linux-lab` before creating files inside it solved that.
- I accidentally typed `use` instead of `user` in `ps -o pid,ppid,use,stat,cmd`, which threw `unknown user-defined format specifier`. Changing `use` to `user` gave the right table.

## PR questions

1. **Best Lays flavour according to you?**
   Blue Lays (India's Magic Masala), easily.

2. **If you were invisible for 10 minutes, what would be the first thing you would do?**
   Probably mess with my friends by tapping their shoulders and moving their phone across the table just to see them panic.
