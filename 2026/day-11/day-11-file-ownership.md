# File Ownership: chown & chgrp

Environment: Ubuntu 24.04 on AWS EC2
Goal: understand file ownership (user and group) and change it with `chown` and `chgrp`, including recursively.

## Task 1: Understanding ownership

```
$ ls -l
total 16
-rwxrw-r-- 1 ubuntu ubuntu   50 Apr  2 20:08 backup.sh
-r--r--r-- 1 ubuntu ubuntu    0 Apr  5 19:56 devops.txt
-rw-r----- 1 ubuntu ubuntu   47 Apr  5 20:02 notes.txt
drwxr-xr-x 2 ubuntu ubuntu 4096 Apr  5 20:30 project
-rwxrw-r-- 1 ubuntu ubuntu   33 Apr  5 20:07 script.sh
```

Reading one line:
```
-rwxrw-r-- 1  ubuntu  ubuntu  33    Apr 5 20:07  script.sh
permissions   links  owner   group  size  date     filename
```
- Owner: `ubuntu`. Group: `ubuntu`. All my files belong to `ubuntu`.
- **Owner vs group:** the owner is the one user who owns the file. The group is a set of users who share one set of permissions on it. Permissions are set separately for owner, group and others.

## Task 2: Basic chown

```
touch devops-file.txt
ls -l devops-file.txt
sudo chown tokyo devops-file.txt
ls -l devops-file.txt
sudo chown berlin devops-file.txt
ls -l devops-file.txt
```
```
-rw-rw-r-- 1 ubuntu ubuntu 0 Apr  5 20:44 devops-file.txt   (before)
-rw-rw-r-- 1 tokyo  ubuntu 0 Apr  5 20:44 devops-file.txt   (after chown tokyo)
-rw-rw-r-- 1 berlin ubuntu 0 Apr  5 20:44 devops-file.txt   (after chown berlin)
```
- `chown <user>` changes only the owner. The group stayed `ubuntu`.
- It needs `sudo`, because only root can give a file to another user.

## Task 3: Basic chgrp

```
touch team-notes.txt
sudo groupadd heist-team
sudo chgrp heist-team team-notes.txt
ls -l team-notes.txt
```
```
-rw-rw-r-- 1 ubuntu ubuntu     0 Apr  5 20:53 team-notes.txt   (before)
-rw-rw-r-- 1 ubuntu heist-team 0 Apr  5 20:53 team-notes.txt   (after)
```
- `chgrp` changes only the group, and the owner stayed `ubuntu`.

## Task 4: Combined owner and group

```
touch project-config.yaml
sudo chown professor:heist-team project-config.yaml
mkdir app-log/
sudo chown berlin:heist-team app-log/
ls -l project-config.yaml
ls -ld app-log/
```
```
<paste ls output, expect: professor heist-team / berlin heist-team>
```
- `chown owner:group` changes both in one command. (The task names the directory `app-logs/`. I typed `app-log/`.)

## Task 5: Recursive ownership

```
mkdir -p heist-project/vault
mkdir -p heist-project/plans
touch heist-project/vault/gold.txt
touch heist-project/plans/strategy.conf
sudo groupadd planners
sudo chown -R professor:planners heist-project/
ls -lR heist-project/
```
```
heist-project/:
total 8
drwxrwxr-x 2 professor planners 4096 Apr  5 21:11 plans
drwxrwxr-x 2 professor planners 4096 Apr  5 21:11 vault

heist-project/plans:
total 0
-rw-rw-r-- 1 professor planners 0 Apr  5 21:11 strategy.conf

heist-project/vault:
total 0
-rw-rw-r-- 1 professor planners 0 Apr  5 21:11 gold.txt
```
- `-R` applied the change to the directory and everything inside it.

## Task 6: Practice challenge

```
sudo useradd -m tokyo
sudo useradd -m berlin
sudo useradd -m nairobi
sudo groupadd vault-team
sudo groupadd tech-team
mkdir bank-heist/
touch bank-heist/access-codes.txt bank-heist/blueprints.pdf bank-heist/escape-plan.txt
sudo chown tokyo:vault-team bank-heist/access-codes.txt
sudo chown berlin:tech-team bank-heist/blueprints.pdf
sudo chown nairobi:vault-team bank-heist/escape-plan.txt
ls -l bank-heist/
```
```
-rw-rw-r-- 1 tokyo   vault-team 0 Apr  5 22:23 access-codes.txt
-rw-rw-r-- 1 berlin  tech-team  0 Apr  5 22:23 blueprints.pdf
-rw-rw-r-- 1 nairobi vault-team 0 Apr  5 22:24 escape-plan.txt
```

## Challenges Faced
- I typed `app-log/` instead of `app-logs/` for the directory name in Task 4. Linux doesn't complain about a "wrong" name, so I only noticed by checking the task text. Typos in paths are easy to miss, so I check with `ls` before running `chown`.
- Remembering to use the right path: running `chown` on `access-codes.txt` only works from inside `bank-heist/`, otherwise I need `bank-heist/access-codes.txt`.

## What I Learned
- Every file has one owner and one group, shown in columns 3 and 4 of `ls -l`.
- `chown user file` changes the owner, `chgrp group file` changes the group, and `chown user:group file` changes both.
- Only root (`sudo`) can give a file to another user.
- `-R` applies the change to a whole directory tree. It is powerful, so I double-check the path before running it.
- Changing the owner doesn't change the group: after `chown tokyo`, the group stayed `ubuntu`.

## Why This Matters for DevOps
- **Web servers and services** run as their own users and need to own or read their files.
- **Deploys** often leave files owned by the wrong user, and `chown` fixes "permission denied" at runtime.
- **Least privilege** means owner and group decide who can read or change a file.
