---
title: "The filesystem: where everything lives"
date: 2026-11-24
category: "Linux Course"
tags: ["linux", "course", "filesystem"]
excerpt: "One tree, absolute and relative paths, the standard directories, inodes, and why /proc and /dev are files."
series: "Linux from zero to your own tiny OS"
part: 4
draft: true
---
Part 3 gave you a prompt. Now you need a map of what is behind it.

## One tree

Windows has drive letters. Linux has one tree that starts at `/`, the root directory. A second disk does not get a letter. It is attached at some directory in the tree (part 11). This layout is shared by almost every distribution:

| Directory | What lives there | Example |
|---|---|---|
| `/home` | One folder per user | `/home/alice` |
| `/root` | Home folder of the root user | |
| `/etc` | System-wide configuration, mostly text files | `/etc/ssh/sshd_config` |
| `/bin`, `/usr/bin` | Commands for everyone. `/bin` is usually a link to `/usr/bin` | `/usr/bin/ls` |
| `/sbin`, `/usr/sbin` | Administration commands | `/usr/sbin/useradd` |
| `/usr` | Installed programs, libraries, shared data | |
| `/var` | Data that changes while running: logs, caches, queues | `/var/log/syslog` |
| `/tmp` | Scratch space, cleaned now and then | |
| `/dev` | Device files | `/dev/sda`, `/dev/null` |
| `/proc` | Live view of processes and the kernel | `/proc/uptime` |
| `/boot` | Kernel and bootloader files | |
| `/srv`, `/opt`, `/mnt`, `/media` | Service data, optional software, temporary mounts | |

Open the diagram. Click a directory to see its purpose, its absolute path, and its path relative to your current directory. Then move the green current directory to another place and watch the relative paths change.

```viz3d
filetree
```

## Absolute and relative paths

An absolute path starts with `/` and means the same thing from anywhere: `/home/alice/lab`. A relative path does not start with `/` and is read from your current directory. Four shortcuts:

- `.` is the current directory
- `..` is the parent directory
- `~` is your home directory
- `cd -` goes back to the previous directory

If you are in `/home/alice`, then `lab` means `/home/alice/lab`, `..` means `/home`, and `../../etc` means `/etc`.

## Moving around and looking

```text
$ pwd
/home/alice
$ cd /etc
$ pwd
/etc
$ cd ..
$ cd ~
$ cd -
/
```

`cd ..` took you to `/`, `cd ~` took you home, and `cd -` returned to `/` and printed it. These `ls` options are worth knowing:

| Option | Meaning |
|---|---|
| `-l` | Long listing |
| `-a` | Include hidden entries, the names that start with a dot |
| `-h` | Human-readable sizes, together with `-l` |
| `-t` | Newest first |
| `-S` | Largest first |
| `-R` | Recurse into directories |
| `-d` | Show the directory itself, not its contents |
| `-i` | Show inode numbers |

A long listing looks like this:

```text
$ ls -l ~/lab
total 8
drwxr-xr-x 2 alice alice 4096 Nov 24 10:02 docs
-rw-r--r-- 1 alice alice   12 Nov 24 10:05 notes.txt
```

The columns are: type and permissions, link count, owner, group, size in bytes, modification time, name. The first character is `d` for a directory and `-` for a regular file. Part 6 decodes the permission letters.

Names that start with `.` are hidden from plain `ls`. Your home holds several, such as `.bashrc`, which the shell reads at startup. They are ordinary files.

## Names, spaces and case

Names are case sensitive. A name may contain almost any character except `/`, including spaces. Spaces are legal but awkward, because the shell splits words at spaces: `cp my file.txt x` is three arguments. Quote the name (`"my file.txt"`) or avoid spaces and use `_` or `-`.

## Inodes: what a file really is

A directory is a table that maps names to inode numbers. An inode is a record on disk that stores everything about a file except its name: owner, permissions, size, timestamps and where its data blocks are. The name belongs to the directory. The file belongs to the inode.

```text
$ stat ~/lab/notes.txt
  File: /home/alice/lab/notes.txt
  Size: 12          Blocks: 8          IO Block: 4096   regular file
Device: 8,1         Inode: 131075      Links: 1
Access: (0644/-rw-r--r--)  Uid: ( 1000/   alice)   Gid: ( 1000/   alice)
Modify: 2026-11-24 10:05:12.000000000 +0000
```

`Links: 1` means one name points to this inode. In part 5 you will create a second name and watch that number change.

## Everything is a file, in practice

```text
$ cat /proc/loadavg
0.08 0.03 0.01 1/412 3921
$ cat /proc/uptime
5321.17 10458.92
$ echo "gone" > /dev/null
```

`/proc/loadavg` is not stored on disk. The kernel produces the text at the moment you read it. `/dev/null` is a device that accepts anything and throws it away. Same tools, different sources.

## Lab: build a practice tree

```text
$ mkdir -p ~/lab/{docs,logs,scripts}
$ cd ~/lab
$ touch docs/a.txt docs/b.txt logs/app.log
$ ls -R
```

`mkdir -p` creates parents as needed and does not complain if a directory exists. `{docs,logs,scripts}` is brace expansion: the shell turns it into three words before `mkdir` runs. Install `tree` with `sudo apt install -y tree`, then run `tree ~/lab` to see the shape.

Now do these using relative paths only, and check each result with `pwd`:

1. From `~/lab/docs`, go to `~/lab/logs` using `..`.
2. From anywhere, get to `/etc/ssh` with one command.
3. From `/var/log`, list `~/lab/scripts` using a path that starts with `~`.

## Common mistakes

- Using `cd` on a name with spaces without quotes.
- Thinking `/home` is where you work. Your space is `/home/yourname`.
- Confusing `/` (the root directory) with `/root` (the home of the root user).
- Editing files under `/proc` as if they were stored data.

## Checkpoint

1. You are in `/var/log`. Write the relative path to `/etc/ssh`.
2. What does `cd -` do?
3. What does an inode store, and what does it not store?
4. Which directory do you check first for a program's log files?
5. Where does a second disk appear in the tree?

<details>
<summary>Answers</summary>

1. `../../etc/ssh`
2. It returns to the previous directory and prints its path.
3. It stores owner, permissions, size, timestamps and the location of the data blocks. It does not store the name.
4. `/var/log`.
5. Not as a new letter. It is attached, "mounted", at a directory of your choice (part 11).

</details>

## What comes next

Part 5 puts files into this tree, moves them around and finds them again. The link count in `stat` will start to make sense.
