# File Permissions & File Operations

Environment: Ubuntu 24.04 on AWS EC2
Goal: create and read files, understand `rwx` permissions, and change them with `chmod`.


Work in a practice folder:
```
mkdir ~/perm-practice && cd ~/perm-practice
```
Note: don't test permissions with `sudo`. Root ignores them, so the test proves nothing.

## Task 1: Create files

```
touch devops.txt
echo "DevOps notes" > notes.txt
vim script.sh
```
In vim: press `i`, type `echo "Hello DevOps"`, press `Esc`, then type `:wq` and Enter.

Verify:
```
$ ls -l devops.txt notes.txt script.sh
-rw-rw-r-- 1 ubuntu ubuntu  0 Dec 29 09:32 devops.txt
-rw-rw-r-- 1 ubuntu ubuntu 13 Dec 29 09:34 notes.txt
-rw-rw-r-- 1 ubuntu ubuntu 20 Dec 29 09:34 script.sh
```

## Task 2: Read files

```
cat notes.txt
vim -R script.sh
head -n 5 /etc/passwd
tail -n 5 /etc/passwd
```
- `vim -R` opens vim read-only. Leave with `:q`.
- `head -n 5` shows the first 5 lines and `tail -n 5` the last 5.

```
DevOps notes

root:x:0:0:root:/root:/bin/bash
daemon:x:1:1:daemon:/usr/sbin:/usr/sbin/nologin
bin:x:2:2:bin:/bin:/usr/sbin/nologin
sys:x:3:3:sys:/dev:/usr/sbin/nologin
sync:x:4:65534:sync:/bin:/bin/sync

ubuntu:x:1000:1000:Ubuntu:/home/ubuntu:/bin/bash
tokyo:x:1001:1001::/home/tokyo:/bin/sh
berlin:x:1002:1002::/home/berlin:/bin/sh
professor:x:1003:1003::/home/professor:/bin/sh
nairobi:x:1004:1006::/home/nairobi:/bin/sh

```

## Task 3: Understand permissions

Format: `-rwxrwxrwx` = type, owner, group, others.
`r` = read (4), `w` = write (2), `x` = execute (1). Add the numbers per class: `rwx` = 7, `r-x` = 5, `r--` = 4.

**Current permissions of my new files:** <!-- confirm with your ls -l; on this server new files came out as -rw-rw-r-- -->
```
-rw-rw-r-- 1 ubuntu ubuntu ... devops.txt
-rw-rw-r-- 1 ubuntu ubuntu ... notes.txt
-rw-rw-r-- 1 ubuntu ubuntu ... script.sh
```
- Owner (`ubuntu`): read and write. Group: read and write. Others: read only.
- Nobody can execute any of them, because no `x` is set.

## Task 4: Modify permissions

**1. Make `script.sh` executable and run it**
```
chmod +x script.sh
ls -l script.sh
./script.sh
```
```
-rwxrwxr-x 1 ubuntu ubuntu 20 Dec 29 09:34 script.sh

Hello DevOps
```

**2. Make `devops.txt` read-only for everyone**
```
chmod a-w devops.txt
ls -l devops.txt
```
```
-r--r--r-- 1 ubuntu ubuntu 0 Dec 29 09:32 devops.txt
```

**3. Set `notes.txt` to 640**
```
chmod 640 notes.txt
ls -l notes.txt
```
```
-rw-r----- 1 ubuntu ubuntu 13 Dec 29 09:34 notes.txt
```
- 640 = owner `rw-` (6), group `r--` (4), others `---` (0).

**4. Create `project/` with 755**
```
mkdir project
chmod 755 project
ls -ld project
```
```
drwxr-xr-x 2 ubuntu ubuntu 4096 Dec 29 09:40 project
```
- 755 = owner `rwx`, group and others `r-x`. Others can enter and list the folder but not change it.

## Task 5: Test permissions

**1. Write to a read-only file**
```
echo "test" > devops.txt
```
```
-bash: devops.txt: Permission denied
```

**2. Execute a file without execute permission**
```
chmod -x script.sh
./script.sh
```
```
-bash: ./script.sh: Permission denied
```
(Then restore it with `chmod +x script.sh`.)

**Error messages documented:**
- Writing without `w`: `Permission denied`
- Running without `x`: `Permission denied`
- Both errors look the same, so I check `ls -l` to see which bit is missing.

## Challenges Faced
- Both failures show the same message. Writing to a read-only file
  and running a file without execute permission both print
  "Permission denied", so the error alone doesn't say which bit is
  missing. I had to run ls -l to see whether w or x was absent.
- Remembering that root ignores permissions. If I had tested with
  sudo, every command would have worked and proved nothing, so I ran
  the tests as my normal user.
- A new file isn't executable. script.sh failed with "Permission
  denied" the first time because files are created without the x bit.
  chmod +x fixed it.

## What I Learned
- Permissions are three classes (owner, group, others) with three
  bits each (r, w, x). The octal number is just those bits added up:
  r=4, w=2, x=1, so 640 means rw- r-- ---.
- New files aren't executable by default, so scripts need chmod +x
  before ./script.sh works.
- "Permission denied" only tells me something is missing. ls -l
  tells me what.
- chmod a-w makes a file read-only for everyone, and chmod with a
  number sets all the permissions in one step.
- Directories use the same bits differently: x lets me enter the
  folder, so 755 lets others look inside but not change anything.

## Why This Matters for DevOps
- **Scripts and deployments** fail with "Permission denied" until they're executable.
- **Secrets and keys** need tight permissions (SSH refuses a `.pem` key unless it is `400`).
- **Least privilege** means giving each file only the access it needs.
