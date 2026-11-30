---
title: "Creating, moving, reading and finding files"
date: 2026-11-24
category: "Linux Course"
tags: ["linux", "course", "files"]
excerpt: "Every everyday file command, how wildcards really work, editors, links and archives."
series: "Linux from zero to your own tiny OS"
part: 5
draft: true
---
You have a map of the tree from part 4. This part is about putting things in it.

## Create, copy, move, remove

| Command | What it does |
|---|---|
| `mkdir -p a/b/c` | Create directories, parents included |
| `touch f.txt` | Create an empty file, or update the time of an existing one |
| `cp src dst` | Copy a file |
| `cp -r dir dst` | Copy a directory and everything in it |
| `cp -a dir dst` | Copy a directory and keep permissions and times |
| `cp -i src dst` | Ask before overwriting |
| `mv a b` | Rename, or move if `b` is a directory |
| `rm f.txt` | Delete a file |
| `rm -r dir` | Delete a directory and everything in it |
| `rmdir dir` | Delete a directory only if it is empty |

There is no trash can on the command line. `rm` is final. `rm -rf` deletes without asking and ignores errors. Build one habit: before any `rm` with a wildcard, run `ls` with exactly the same arguments and read the list first.

## Wildcards: the shell does the work

`*` matches any characters, `?` matches exactly one, `[abc]` matches one of a, b or c, and `[0-9]` matches one digit.

```text
$ cd ~/lab/docs
$ touch a.txt b.txt c.log
$ echo *.txt
a.txt b.txt
$ echo "*.txt"
*.txt
$ echo file{1,2,3}.md
file1.md file2.md file3.md
```

This is the key idea. When you type `rm *.txt`, the command never sees the star. The shell replaces `*.txt` with the matching names, then runs `rm a.txt b.txt`. Quotes switch that off. The braces in the last example are different: they generate words and do not look at any files.

Three kinds of quoting:

- Single quotes keep everything literal.
- Double quotes keep everything literal except `$variable`.
- A backslash escapes the one character after it.

```text
$ name=alice
$ echo '$name'
$name
$ echo "$name"
alice
```

`name=alice` stores a value, with no spaces around the `=`. `$name` reads it back. Part 9 covers variables properly.

## Reading files

| Command | What it does |
|---|---|
| `cat f` | Print the whole file |
| `less f` | Page through it. Space forward, `b` back, `/word` search, `q` quit |
| `head -n 5 f` | First 5 lines |
| `tail -n 5 f` | Last 5 lines |
| `tail -f f` | Keep showing new lines as they are added. Stop with Ctrl+C |
| `wc f` | Count lines, words and bytes |
| `file f` | Say what kind of data a file holds |

```text
$ echo "hello world" > hello.txt
$ wc hello.txt
 1  2 12 hello.txt
```

One line, two words, 12 bytes: eleven characters plus the newline.

## Editing

Two editors are on almost every server.

**nano** is simple. Type to edit. Ctrl+O writes the file, Enter confirms the name, Ctrl+X exits.

**vim** has modes, and that is why people get stuck in it. Learn this survival set:

| Keys | Meaning |
|---|---|
| `i` | Insert mode: now you can type |
| `Esc` | Back to normal mode |
| `:w` then Enter | Save |
| `:wq` | Save and quit |
| `:q!` | Quit without saving |
| `dd`, `yy`, `p` | Delete a line, copy a line, paste |
| `u` | Undo |
| `/text` then `n` | Search, next match |

## Finding files

`find WHERE TESTS ACTION` walks a tree and tests every entry.

```text
$ find ~/lab -name "*.txt"
$ find ~/lab -type f -size +1M
$ find ~/lab -type d
$ find ~ -mtime -1
$ find ~/lab -name "*.log" -exec ls -l {} \;
```

`-type f` means regular files and `-type d` means directories. `-size +1M` means larger than 1 MiB. `-mtime -1` means modified within the last day. `-exec ... {} \;` runs the command once per match, with `{}` replaced by the file name and `\;` marking the end. Notice that the pattern is quoted: `"*.txt"`. Without quotes the shell would expand the star first, and `find` would receive something else.

## Links: two names, one file

Back in part 4 you saw `Links: 1` in `stat`. Make it 2.

```text
$ echo data > a.txt
$ ln a.txt hard.txt
$ ln -s a.txt soft.txt
$ ls -li
1234 -rw-r--r-- 2 alice alice 5 Nov 24 10:20 a.txt
1234 -rw-r--r-- 2 alice alice 5 Nov 24 10:20 hard.txt
1240 lrwxrwxrwx 1 alice alice 5 Nov 24 10:20 soft.txt -> a.txt
```

`a.txt` and `hard.txt` share inode 1234 and the link count is 2. They are two names for one file. `soft.txt` has its own inode: it is a tiny file that contains the text `a.txt`, a path. Now delete the original name and read both:

```text
$ rm a.txt
$ cat hard.txt
data
$ cat soft.txt
cat: soft.txt: No such file or directory
```

The data survived because the inode still had one name. The symbolic link broke because the path it holds points to nothing. A hard link cannot cross filesystems and cannot point to a directory. A symbolic link can do both.

## Archives

`tar` packs many files into one. `gzip` compresses it.

```text
$ tar -czf lab.tar.gz -C ~ lab
$ tar -tzf lab.tar.gz
$ mkdir /tmp/restore
$ tar -xzf lab.tar.gz -C /tmp/restore
```

The flags: `c` create, `x` extract, `t` list, `z` use gzip, `f` the archive name comes next, `-C` change to that directory first. Check a restore with `diff -r ~/lab /tmp/restore/lab`. It prints nothing when both trees are identical.

## Lab: a small notes system

1. Create `~/notes/work` and `~/notes/personal`. Put five files with different extensions in them, including a few `.md` files.
2. With one `find` command, list every `.md` file modified in the last day.
3. Copy `~/notes` to `~/notes_backup` with `cp -a`. Delete one file from `~/notes`. Restore it from the backup.
4. Pack `~/notes` into a compressed archive, list its contents, extract it into `/tmp`, and prove with `diff -r` that nothing changed.
5. Make a hard link and a symbolic link to one of your notes. Delete the original and describe what happens to each.

## Common mistakes

- Running `rm` with a wildcard without looking at the match first.
- Forgetting `-r` when copying or deleting a directory.
- Expecting `find -name *.txt` to work unquoted.
- Thinking a symbolic link keeps data safe. It only holds a path.
- Typing `tar -czf` and then the files in the wrong order. The archive name goes right after the `f`.

## Checkpoint

1. What does the command receive when you type `rm *.txt`?
2. What is the difference between `cp -r` and `cp -a`?
3. Two names point to one inode. What does `stat` show in Links, and what happens to the data if one name is removed?
4. Write a `find` command for files larger than 10 MiB under `/var`.
5. How do you leave vim without saving?

<details>
<summary>Answers</summary>

1. The list of names the shell found, for example `rm a.txt b.txt`. The star is gone before `rm` runs.
2. `-a` also preserves permissions, ownership and timestamps.
3. Links: 2. The data stays until the last name is removed.
4. `find /var -type f -size +10M`
5. Press Esc, then type `:q!` and Enter.

</details>

## What comes next

Files have owners and permissions, and you saw them in `ls -l` without decoding them. Part 6 does that.
