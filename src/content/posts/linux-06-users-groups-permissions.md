---
title: "Users, groups and permissions"
date: 2026-11-24
category: "Linux Course"
tags: ["linux", "course", "security"]
excerpt: "Who may do what: accounts, groups, rwx, chmod, umask, sudo, and a shared project folder built step by step."
series: "Linux from zero to your own tiny OS"
part: 6
draft: true
---
Linux was built for many people sharing one machine. Every file and every process belongs to someone, and the kernel checks that someone on every access.

## Users and groups

Each user has a numeric **UID**. Each group has a numeric **GID**. Names are for humans. The kernel only uses the numbers.

```text
$ id
uid=1000(alice) gid=1000(alice) groups=1000(alice),27(sudo)
```

UID 0 is **root**, the account that bypasses nearly every check. Normal users start at 1000 on most distributions. Accounts below that are for system services.

Accounts live in plain text files:

```text
$ grep alice /etc/passwd
alice:x:1000:1000:Alice,,,:/home/alice:/bin/bash
```

The fields, separated by colons: name, a password placeholder (`x`), UID, primary GID, a comment, home directory, login shell. The real password hash is in `/etc/shadow`, which only root can read. Groups are in `/etc/group`.

## Reading permissions

Part 4 showed this and promised an explanation:

```text
-rwxr-xr--  1 alice devs  220 Nov 24 10:05 deploy.sh
```

The first character is the type: `-` file, `d` directory, `l` symbolic link. The next nine characters are three groups of three: what the **owner** may do, what the **group** may do, what **others** may do. In each group, `r` is read, `w` is write, `x` is execute, and `-` means not allowed.

So `rwxr-xr--` means: owner reads, writes and runs. The group reads and runs. Everyone else only reads.

### Numbers

Part 1 promised this. Each of `r`, `w`, `x` is one bit, and three bits make one octal digit: read is 4, write is 2, execute is 1. Add the ones you want.

| Symbols | Math | Digit |
|---|---|---|
| `rwx` | 4+2+1 | 7 |
| `r-x` | 4+0+1 | 5 |
| `r--` | 4+0+0 | 4 |

So `rwxr-xr--` is **754**. Click the cubes below. Each cube is one bit. Watch the symbols and the number change together, and use the presets to see why `644` and `755` are everywhere.

```viz3d
permissions
```

### What the bits mean on a directory

On a file, `x` means you may run it as a program. On a directory the meaning changes:

- `r`: you may list the names inside.
- `w`: you may create, delete and rename entries inside (it needs `x` as well).
- `x`: you may enter the directory and reach things inside by name.

Try it. You will see that read and execute are separate abilities.

```text
$ mkdir demo
$ echo hi > demo/f.txt
$ chmod -r demo
$ ls demo
ls: cannot open directory 'demo': Permission denied
$ cat demo/f.txt
hi
$ chmod +r demo
$ chmod -x demo
$ ls demo
f.txt
$ cat demo/f.txt
cat: demo/f.txt: Permission denied
$ chmod 755 demo
```

Without `r` you cannot list the names, but you can still reach a file if you know its name. Without `x` you can list the names but cannot touch anything inside.

## Changing permissions and owners

```text
$ chmod 755 deploy.sh        numeric form
$ chmod u+x deploy.sh        add execute for the owner
$ chmod g-w,o-r file.txt     remove write from group, read from others
$ chmod a=r file.txt         everyone: read only
$ sudo chown bob file.txt    change the owner
$ sudo chown bob:devs file.txt    change owner and group
$ sudo chgrp devs file.txt   change only the group
```

In symbolic form, `u` is the owner, `g` the group, `o` others and `a` all three. `+` adds, `-` removes, `=` sets exactly. Add `-R` to change a whole tree. Only the owner or root can change permissions, and only root can give a file to another user.

## umask: where default permissions come from

A new file starts from 666 and a new directory from 777. The **umask** removes bits from that starting point. The common umask is 022, which removes write from group and others.

| | Start | Remove 022 | Result |
|---|---|---|---|
| New file | 666 | `----w--w-` | 644 |
| New directory | 777 | `----w--w-` | 755 |

With umask 002 you get 664 and 775. Run `umask` to see yours. A umask set in a terminal lasts only for that shell. Put it in `~/.bashrc` to keep it.

## Special bits

| Bit | On | Effect |
|---|---|---|
| setuid (4000) | a program | It runs as the file's owner. `/usr/bin/passwd` is `-rwsr-xr-x` so any user can change their own password in a root-owned file |
| setgid (2000) | a directory | New files inherit the directory's group |
| sticky (1000) | a directory | Only a file's owner can delete it. `/tmp` is `drwxrwxrwt` for this reason |

## root and sudo

Working as root all the time is dangerous, because a typo can destroy the system. `sudo` runs one command as root after you type your own password. Who may use it is defined in `/etc/sudoers`. Edit that file only with `visudo`, which checks the syntax before saving. On Ubuntu, members of the `sudo` group may use it. `sudo -l` lists what you are allowed to run.

## Lab: a shared project folder

The goal: two users, `alice` and `bob`, share `/srv/project`. Anything one creates must be editable by the other. You will hit a real problem on the way.

```text
$ sudo groupadd devs
$ sudo useradd -m -s /bin/bash bob
$ sudo passwd bob
$ sudo usermod -aG devs alice
$ sudo usermod -aG devs bob
$ sudo mkdir /srv/project
$ sudo chown root:devs /srv/project
$ sudo chmod 2775 /srv/project
$ ls -ld /srv/project
drwxrwsr-x 2 root devs 4096 Nov 24 11:00 /srv/project
```

The `s` in the group position is setgid. `-aG` appends to the group list. Group changes apply to new logins, so run `newgrp devs` or log out and back in. Now create a file as alice:

```text
$ touch /srv/project/plan.txt
$ ls -l /srv/project
-rw-r--r-- 1 alice devs 0 Nov 24 11:02 plan.txt
```

The group is `devs`, thanks to setgid. Now switch to bob and try to write:

```text
$ su - bob
$ echo "bob was here" >> /srv/project/plan.txt
-bash: /srv/project/plan.txt: Permission denied
```

It fails because the file is `644`: the group may read but not write. The umask 022 caused this. There are two fixes. For one file, run `chmod g+w plan.txt` as alice. For every future file, put `umask 002` in alice's and bob's `~/.bashrc`. Apply the second fix, create `plan2.txt`, and confirm the permissions are `664`. Finally remove the lab user: `sudo userdel -r bob`.

## Common mistakes

- Using `chmod 777` to "make it work". It removes every protection. Find the real cause with `ls -l` and `id`.
- Forgetting that new group membership needs a new login.
- Changing a directory's permissions and forgetting the bits above it. To reach `/a/b/c` you need `x` on `/a` and `/a/b`.
- Running everything with `sudo` and then wondering why files belong to root.

## Checkpoint

1. Decode `-rw-r-----` and give its number.
2. Write one `chmod` command that gives the owner read and write, the group read, and others nothing.
3. A directory has `r--` for you and no `x`. What can you do inside it?
4. With umask 027, what permissions does a new file get?
5. Why is `/tmp` `drwxrwxrwt`?

<details>
<summary>Answers</summary>

1. A regular file. Owner read and write, group read, others nothing. 640.
2. `chmod 640 file` or `chmod u=rw,g=r,o= file`.
3. You can list the names, but you cannot open or reach anything inside.
4. 666 with 027 removed: 640.
5. Everyone can create files there, and the sticky bit stops users from deleting each other's files.

</details>

## What comes next

Permissions apply to processes acting for a user. Part 7 looks at processes: how they start, what they use and how to stop them.
