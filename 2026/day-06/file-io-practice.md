# File I/O Practice: Read and Write Text Files

Environment: Ubuntu on AWS EC2
Goal: create, write, append and read a text file using only fundamental commands.

## 1. Create the file

### `touch notes.txt`
Creates an empty file named `notes.txt` (no output).

## 2. Write and append

### `echo "Line 1" > notes.txt`
```
$ echo "Line 1" > notes.txt
$ cat notes.txt
Line 1
```
`>` redirects output into the file and **overwrites** anything already in it.

### `echo "Line 2" >> notes.txt`
```
$ echo "Line 2" >> notes.txt
$ cat notes.txt
Line 1
Line 2
```
`>>` **appends** to the end of the file and keeps the existing lines.

### `echo "Line 3" | tee -a notes.txt`
```
$ echo "Line 3" | tee -a notes.txt
Line 3
```
`tee` writes to the file **and** prints to the screen at the same time. `-a` makes it append. Without `-a`, `tee` would overwrite the file.

## 3. Read the file back

### `cat notes.txt`
```
$ cat notes.txt
Line 1
Line 2
Line 3
```
`cat` prints the whole file.

### `head -n 2 notes.txt`
```
$ head -n 2 notes.txt
Line 1
Line 2
```
`head -n 2` shows the first 2 lines.

### `tail -n 2 notes.txt`
```
$ tail -n 2 notes.txt
Line 2
Line 3
```
`tail -n 2` shows the last 2 lines. It overlaps with `head` on "Line 2" because the file has only 3 lines.

## Quick reference
| Symbol / command | What it does |
|------------------|--------------|
| `>` | write to a file, overwriting it |
| `>>` | append to a file |
| `tee` | write to a file and show on screen |
| `tee -a` | same, but append |
| `cat` | read the whole file |
| `head -n N` | first N lines |
| `tail -n N` | last N lines |

## What I learned
- One character separates "add a line" (`>>`) from "wipe the file" (`>`).
- `tee` is useful when I want to see output and save it at the same time.
- `head` and `tail` let me check a long file without opening all of it. `tail -f` follows a log live, which I used on Day 2.
