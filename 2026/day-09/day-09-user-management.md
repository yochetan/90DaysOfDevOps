# Linux User & Group Management

Environment: Ubuntu 24.04 on AWS EC2
Goal: create users and groups, assign memberships, and set up shared directories with group permissions.

<!-- Replace every <...> placeholder with your real output, then delete these comments. Never paste real passwords or /etc/shadow contents. -->

## Task 1: Create users

```
sudo useradd -m tokyo
sudo useradd -m berlin
sudo useradd -m professor
sudo passwd tokyo
sudo passwd berlin
sudo passwd professor
```
- `-m` creates the home directory. Without it, `useradd` creates the account but no `/home/<user>`.
- `passwd` sets the password. It prompts for it twice, and the password is not shown as I type.

Verify:
```
$ cat /etc/passwd
tokyo:x:1001:1001::/home/tokyo:/bin/sh
berlin:x:1002:1002::/home/berlin:/bin/sh
professor:x:1003:1003::/home/professor:/bin/sh

$ ls /home/
berlin  professor  tokyo  ubuntu
```
- UIDs start at 1001 because `ubuntu` already has 1000.
- The `x` in the password field means the password hash is stored in `/etc/shadow`.
- The default shell is `/bin/sh`. `useradd` uses minimal defaults (add `-s /bin/bash` for a bash shell).

Password set confirmation:
```
"passwd: password updated successfully" for berlin
"passwd: password updated successfully" for professor
"passwd: password updated successfully" for tokyo
```

## Task 2: Create groups

```
sudo groupadd developers
sudo groupadd admins
```
Verify:
```
$ getent group developers admins
developers:x:1004:
admins:x:1005:
```

## Task 3: Assign users to groups

```
sudo gpasswd -a tokyo developers
sudo gpasswd -a berlin developers
sudo gpasswd -a berlin admins
sudo gpasswd -a professor admins
```
- `-a` adds a user to a group without removing them from others. (`sudo usermod -aG <group> <user>` does the same.)

Verify:
```
$ cat /etc/group
developers:x:1004:tokyo,berlin
admins:x:1005:berlin,professor

$ id berlin
uid=1002(berlin) gid=1002(berlin) groups=1002(berlin),1004(developers),1005(admins)
```

## Task 4: Shared directory

```
sudo mkdir /opt/dev-project
sudo chgrp developers /opt/dev-project
sudo chmod 775 /opt/dev-project
ls -ld /opt/dev-project
```
```
drwxrwxr-x 2 root developers 4096 Dec 29 08:40 /opt/dev-project
```
- `775` = owner `rwx`, group `rwx`, others `r-x`. Members of `developers` can create files, and everyone else can only read.

Test by creating files as each user:
```
sudo -u tokyo touch /opt/dev-project/tokyo.txt
sudo -u berlin touch /opt/dev-project/berlin.txt
ls -l /opt/dev-project
```
```
total 0
-rw-r--r-- 1 berlin berlin 0 Dec 29 08:41 berlin.txt
-rw-r--r-- 1 tokyo  tokyo  0 Dec 29 08:41 tokyo.txt
```

Negative test (`professor` is not in `developers`, so this should fail):
```
sudo -u professor touch /opt/dev-project/professor.txt
```
```
touch: cannot touch '/opt/dev-project/professor.txt': Permission denied
```
- `sudo touch ...` would run as root and prove nothing, because root ignores permissions. `sudo -u <user>` runs the command as that user.

## Task 5: Team workspace

```
sudo useradd -m nairobi
sudo groupadd project-team
sudo gpasswd -a nairobi project-team
sudo gpasswd -a tokyo project-team
sudo mkdir /opt/team-workspace
sudo chgrp project-team /opt/team-workspace
sudo chmod 775 /opt/team-workspace
ls -ld /opt/team-workspace
```
```
drwxrwxr-x 2 root project-team 4096 Dec 29 08:44 /opt/team-workspace
```

Test as `nairobi`:
```
sudo -u nairobi touch /opt/team-workspace/nairobi.txt
ls -l /opt/team-workspace
```
```
total 0
-rw-r--r-- 1 nairobi nairobi 0 Dec 29 08:45 nairobi.txt
```

Verify membership:
```
$ getent group project-team
project-team:x:1007:nairobi,tokyo
```

## Challenges Faced
- Testing as another user: plain `sudo touch` creates files as root, so it doesn't test group permissions. `sudo -u <user>` does.

## What I Learned
- Every user has a UID and a primary group. Extra memberships come from `/etc/group`.
- `gpasswd -a` (or `usermod -aG`) adds a user to a group. Plain `usermod -G` would replace their groups, so the `-a` matters.
- Directory permissions are three sets: owner, group, others. `775` gives the group write access.
- A new file takes the creator's primary group, not the directory's group, unless the directory has the setgid bit (`chmod g+s`). <!-- confirm this with ls -l on your test files -->

## Why This Matters for DevOps
- **Access control:** giving teams only the access they need.
- **Shared resources:** deploy directories, log folders and project workspaces.
- **Security:** least privilege, and auditing who belongs to which group.
