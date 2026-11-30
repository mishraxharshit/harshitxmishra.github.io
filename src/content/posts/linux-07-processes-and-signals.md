---
title: "Processes, signals and job control"
date: 2026-11-24
category: "Linux Course"
tags: ["linux", "course", "processes"]
excerpt: "How programs become processes, how to watch and stop them, and what fork, exec, zombies and orphans mean."
series: "Linux from zero to your own tiny OS"
part: 7
draft: true
---
In part 1 a program became a process when it was loaded into RAM and executed. In part 2 you saw that a process asks the kernel for everything. In part 6 you saw that a process acts as a user. This part puts those together.

## What a process is

A process has a **PID** (process ID), a **PPID** (its parent's PID), an owner, its own memory, and a set of open file descriptors: 0, 1 and 2 plus whatever else it opened. The first process, PID 1, is `systemd` on most distributions. Every other process has a parent.

## How a process starts: fork and exec

When you type `ls` in the shell, this happens:

1. The shell calls `fork()` (on modern Linux the system call is `clone`). The kernel makes a copy of the shell: a child with a new PID.
2. In the child, the shell calls `exec()`, which replaces the copy's program with `ls`. The PID stays the same.
3. The parent waits. When `ls` exits, the parent collects its exit status.

Use the diagram. Select `bash`, press **fork()**, then **exec a program**. Then select a parent that has children and press **exit()**.

```viz3d
processes
```

If a parent exits first, its children are **orphans** and PID 1 adopts them. If a child exits and the parent has not yet collected the exit status, the child stays in the process table as a **zombie**. A zombie uses no CPU and no memory, only a table slot. It disappears when the parent collects the status or the parent dies.

## Watching processes

```text
$ ps aux
USER   PID %CPU %MEM    VSZ   RSS TTY   STAT START  TIME COMMAND
root     1  0.0  0.3 167936 11844 ?     Ss   09:12  0:02 /sbin/init
alice 2201  0.0  0.1  10456  5120 pts/0 Ss   10:01  0:00 -bash
alice 2415  0.0  0.1  11492  4608 pts/0 R+   10:30  0:00 ps aux
```

`RSS` is the RAM the process uses now, in KiB. `STAT` is the state: `R` running, `S` sleeping, `D` waiting on disk, `T` stopped, `Z` zombie. A `+` means foreground, `s` means session leader. To see the tree: `ps -eo pid,ppid,stat,cmd --forest`.

`top` shows the same live. Inside it: `q` quits, `P` sorts by CPU, `M` by memory, `1` shows each core. The top lines matter:

```text
top - 10:31:02 up  1:19,  1 user,  load average: 0.15, 0.08, 0.03
```

The **load average** counts processes that are running or waiting to run, averaged over 1, 5 and 15 minutes. Compare it with your core count, which `nproc` prints. A load of 4 on 4 cores means the CPU is fully used. A load of 4 on 1 core means three processes are always waiting.

```text
$ free -h
               total        used        free      shared  buff/cache   available
Mem:           3.8Gi       412Mi       2.9Gi       1.0Mi       520Mi       3.2Gi
```

`buff/cache` is the file cache from part 1: file data kept in RAM because RAM is faster than the disk. The kernel gives it back when programs need memory. That is why **`available`** is the number to read, not `free`.

## Running things in the background

```text
$ sleep 300 &
[1] 2456
$ jobs
[1]+  Running                 sleep 300 &
$ fg %1
```

`&` starts a command in the background. `jobs` lists them. `fg %1` brings job 1 back. If a command is running in the foreground, Ctrl+Z pauses it, `bg` resumes it in the background, and Ctrl+C stops it. When you close the terminal, the shell sends its jobs a hangup signal and they usually die. `nohup command &` makes a command ignore that signal. Its output goes to `nohup.out`.

## Signals

A signal is a small message the kernel delivers to a process. Ctrl+C sends one. `kill` sends one.

| Number | Name | Meaning |
|---|---|---|
| 1 | SIGHUP | Terminal closed. Many daemons reload their config on it |
| 2 | SIGINT | Interrupt, what Ctrl+C sends |
| 15 | SIGTERM | Please stop. The default for `kill`. The process can clean up |
| 9 | SIGKILL | Stop now. Cannot be caught or ignored |
| 19 | SIGSTOP | Pause. Cannot be caught |
| 18 | SIGCONT | Continue after a pause |

```text
$ kill 2456           send SIGTERM to PID 2456
$ kill -9 2456        send SIGKILL
$ pkill sleep         signal every process named sleep
$ pgrep -a sleep      list matching processes
```

Always try SIGTERM first and give the process a few seconds. SIGKILL gives it no chance to save data or remove its temporary files. You may only signal your own processes. Root may signal any.

## Priority

A **nice** value from -20 to 19 sets how willing a process is to give way. Higher means nicer, so lower priority. `nice -n 10 command` starts at 10. `renice -n 5 -p PID` changes a running process. Only root can set a negative value.

## The /proc view

Every process has a directory under `/proc`. In the shell, `$$` is its own PID and `$?` is the exit status of the last command: 0 means success.

```text
$ echo $$
2201
$ ls -l /proc/$$/fd
lrwx------ 1 alice alice 64 ... 0 -> /dev/pts/0
lrwx------ 1 alice alice 64 ... 1 -> /dev/pts/0
lrwx------ 1 alice alice 64 ... 2 -> /dev/pts/0
$ cat /proc/$$/status
```

There are descriptors 0, 1 and 2 from part 2, all pointing at your terminal.

## Lab

**1. Find and stop a runaway process.**

```text
$ yes > /dev/null &
$ top
```

`yes` prints "y" forever and `> /dev/null` discards it, so it uses a full core. Watch it at the top of `top` with about 100% CPU, then press `q`. Stop it with `pkill yes`, then run `jobs` to confirm.

**2. Watch the tree.**

```text
$ sleep 600 &
$ ps -eo pid,ppid,stat,cmd --forest
```

Find your `bash` and the `sleep` under it. The `sleep` has your shell's PID as its PPID.

**3. Make a zombie.**

```text
$ ( sleep 1 & exec sleep 60 ) &
$ sleep 3
$ ps -eo pid,ppid,stat,cmd
```

The subshell starts a short `sleep` in the background and then replaces itself with `sleep 60`. That process never collects the short one's exit status. Look for a line with `Z` in STAT and `<defunct>` in the command. Its PPID is the `sleep 60`. Clean up with `pkill sleep`.

## Common mistakes

- Reading `free` instead of `available`.
- Using `kill -9` first. It skips cleanup.
- Believing a high load is always a CPU problem. It also counts processes waiting for disk.
- Expecting `nohup` to restart a crashed program. It only ignores the hangup.
- Thinking a zombie can be killed. It is already dead. Fix its parent.

## Checkpoint

1. In your own words, what do `fork` and `exec` each do?
2. A server has 8 cores and a load average of 2. Is the CPU the problem?
3. What is the difference between SIGTERM and SIGKILL?
4. A process shows `Z` in `ps`. What does that mean, and who has to act?
5. What does `$?` hold, and what value means success?

<details>
<summary>Answers</summary>

1. `fork` makes a copy of the calling process with a new PID. `exec` replaces the program inside a process with another program and keeps the PID.
2. No. Two runnable processes on eight cores leaves most of the CPU idle.
3. SIGTERM asks the process to stop and lets it clean up. SIGKILL ends it immediately and cannot be caught.
4. It is a zombie: finished, but its parent has not collected its exit status. The parent has to wait for it, or be ended.
5. The exit status of the last command. 0 means success.

</details>

## What comes next

Parts 8 to 16 continue the course: streams, pipes and text tools, shell scripting, packages, storage, networking, services and boot, security, troubleshooting, and the final project.
