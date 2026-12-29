# File Permissions & File Operations

Environment: Ubuntu 24.04 on AWS EC2
Goal: create and read files, understand `rwx` permissions, and change them with `chmod`.

<!-- Replace every <...> placeholder with your real output, then delete these comments. -->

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
<paste output>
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
<paste cat, head and tail output>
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
<paste output, expect -rwxrwxr-x and "Hello DevOps">
```

**2. Make `devops.txt` read-only for everyone**
```
chmod a-w devops.txt
ls -l devops.txt
```
```
<paste output, expect -r--r--r-->
```

**3. Set `notes.txt` to 640**
```
chmod 640 notes.txt
ls -l notes.txt
```
```
<paste output, expect -rw-r----->
```
- 640 = owner `rw-` (6), group `r--` (4), others `---` (0).

**4. Create `project/` with 755**
```
mkdir project
chmod 755 project
ls -ld project
```
```
<paste output, expect drwxr-xr-x>
```
- 755 = owner `rwx`, group and others `r-x`. Others can enter and list the folder but not change it.

## Task 5: Test permissions

**1. Write to a read-only file**
```
echo "test" > devops.txt
```
```
<paste error, expect: bash: devops.txt: Permission denied>
```

**2. Execute a file without execute permission**
```
chmod -x script.sh
./script.sh
```
```
<paste error, expect: bash: ./script.sh: Permission denied>
```
(Then restore it with `chmod +x script.sh`.)

**Error messages documented:**
- Writing without `w`: `Permission denied`
- Running without `x`: `Permission denied`
- Both errors look the same, so I check `ls -l` to see which bit is missing.

## Challenges Faced
<!-- Write what actually happened, in your own words. -->
- 

## What I Learned
- Permissions are three groups (owner, group, others) of three bits (`r`, `w`, `x`). Octal numbers are just those bits added up.
- A new file isn't executable by default, so scripts need `chmod +x` before `./script.sh` works.
- `chmod a-w` removes write for everyone, and `chmod 640` sets exact permissions in one go.
- "Permission denied" means a permission bit is missing, so `ls -l` is the first thing to check.
- <!-- add one learning in your own words -->

## Why This Matters for DevOps
- **Scripts and deployments** fail with "Permission denied" until they're executable.
- **Secrets and keys** need tight permissions (SSH refuses a `.pem` key unless it is `400`).
- **Least privilege** means giving each file only the access it needs.
