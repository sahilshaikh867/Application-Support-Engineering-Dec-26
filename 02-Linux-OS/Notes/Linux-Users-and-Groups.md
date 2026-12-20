# Linux users and groups | Amazon Linux 2023 on EC2

**Hands-on lab · 60–90 minutes · Beginner to intermediate**

Work through sections 1–26 in order. Section 27 is an independent assignment. Run commands one at a time, not as a script. Stop on unexpected errors. Commands run as root unless a step switches users. Outputs are examples, not results from your instance.

> Use a fresh disposable instance, not production. Keep your original SSH session open. Never modify `ec2-user` or `root`. Do not put passwords, private keys or `/etc/shadow` contents in GitHub.

## 1. Plan the accounts

A UID identifies a user; a GID identifies a group. A user has one primary group and may have many supplementary groups. A home directory stores personal files. The login shell starts the user's command session. UID 0 is privileged; services often run as dedicated system users.

| Department | Initial members | Later change |
|---|---|---|
| developers | rahul, priya | Renamed engineering |
| testers | amit, neha | Amit tests denied access |
| support | rohan, sneha | Vikas joins too |
| devops | rahul, vikas | Custom GID 3000 |

## 2. Connect and check prerequisites

From a local Linux terminal, replace the key path and host with your own. Allow SSH only from your address and use a reachable instance.

```bash
chmod 400 MyKey.pem
ssh -i MyKey.pem ec2-user@PUBLIC_IP
```

On EC2, confirm Amazon Linux 2023 and `ec2-user`, then become root.

```bash
cat /etc/os-release
whoami
sudo -i
whoami
```

Expect `root` last. Check tools:

```bash
for c in useradd usermod userdel groupadd groupmod groupdel gpasswd passwd chage sudo pgrep; do command -v "$c" || echo "Missing: $c"; done
```

Only if tools are missing, install the corresponding packages and repeat the check. DNF requires repository access.

```bash
dnf install -y shadow-utils passwd sudo procps-ng
```

## 3. Inspect account files and check for conflicts

| File | Purpose |
|---|---|
| `/etc/passwd` | Local account records |
| `/etc/shadow` | Protected password hashes and aging |
| `/etc/group` | Local groups and explicit members |
| `/etc/gshadow` | Protected group administration records |
| `/etc/login.defs` | Account policy defaults |
| `/etc/default/useradd` | User creation defaults |
| `/etc/skel` | Starter files copied into new homes |

```bash
cat /etc/passwd
cat /etc/group
cut -d: -f1 /etc/passwd
cut -d: -f1 /etc/group
useradd -D
ls -la /etc/skel
```

Run this preflight **before creating anything**. Expect no output. If any record or path appears, stop and use a fresh lab instance. Never delete existing resources to make room.

```bash
for n in rahul rahuldev priya amit neha rohan sneha vikas appservice tempuser tempuser2 trainee developers testers support devops engineering temporary training; do
  getent passwd "$n"
  getent group "$n"
  if [ -e "/home/$n" ] || [ -L "/home/$n" ]; then echo "Existing home: $n"; fi
done
for u in 2500 2600; do getent passwd "$u"; done
for g in 3000 3500; do getent group "$g"; done
for p in /projects /home/vikas-devops /tmp/linux-user-practice.txt; do
  if [ -e "$p" ] || [ -L "$p" ]; then echo "Existing path: $p"; fi
done
```

## 4. Create users and set passwords

`-m` creates the home, `-U` creates a matching private group, and `-s` sets the shell. Type a unique practice password twice. No characters appear while typing. This does not enable SSH password authentication.

```bash
useradd -m -U -s /bin/bash rahul
passwd rahul
id rahul
getent passwd rahul
ls -ld /home/rahul
```

Example: `uid=1001(rahul) gid=1001(rahul) groups=1001(rahul)`. Automatically assigned numbers vary.

```bash
useradd -m -U -s /bin/bash priya
useradd -m -U -s /bin/bash amit
useradd -m -U -s /bin/bash neha
useradd -m -U -s /bin/bash rohan
useradd -m -U -s /bin/bash sneha
passwd priya
passwd amit
passwd neha
passwd rohan
passwd sneha
ls -l /home
tail -n 6 /etc/passwd
```

## 5. Read a user record

```bash
getent passwd rahul
```

Example: `rahul:x:1001:1001::/home/rahul:/bin/bash`. Read the seven colon-separated fields as login, password placeholder, UID, primary GID, comment, home and shell. The empty comment explains the double colon. `getent` queries configured identity sources, not just local files.

## 6. Create groups

```bash
groupadd developers
groupadd testers
groupadd support
getent group developers testers support
getent group 3000
```

Only if the last lookup returns nothing:

```bash
groupadd -g 3000 devops
getent group devops
```

Expect `devops:x:3000:`. The final field lists explicit members, not necessarily primary group users.

## 7. Add supplementary groups

```bash
usermod -aG developers rahul
usermod -aG developers priya
usermod -aG testers amit
usermod -aG testers neha
usermod -aG support rohan
usermod -aG support sneha
for u in rahul priya amit neha rohan sneha; do groups "$u"; done
getent group developers testers support
usermod -aG testers,devops rahul
id rahul
```

Rahul should belong to his private group plus developers, testers and devops. `-g` changes the primary group. `-G` alone **replaces** supplementary memberships; `-aG` appends. Use commas without spaces. Existing sessions need a fresh login.

## 8. Change the primary group

```bash
id rahul
usermod -g developers rahul
id -gn rahul
id rahul
```

Expect `developers` from `id -gn`. The old private group may still exist.

## 9. Remove and restore membership

```bash
gpasswd -d rahul testers
groups rahul
gpasswd -a rahul testers
getent group testers
gpasswd -d rahul testers
id rahul
```

Rahul should retain developers and devops but not testers. To leave a primary group, assign another primary group first.

## 10. Rename a user and move the home

```bash
pgrep -a -u rahul
```

Expect no processes. If any appear, sign out that user and recheck. Do not force a rename during an active session.

```bash
usermod -l rahuldev rahul
getent passwd rahuldev
usermod -d /home/rahuldev -m rahuldev
ls -ld /home/rahuldev
getent passwd rahuldev
id rahuldev
getent passwd rahul
```

The old login should return nothing. `-l` changes only the login; `-d` sets the new home and `-m` moves its contents. The old private group is not renamed. Confirm devops membership remains.

## 11. Change the UID safely

Record the old UID and check that 2500 is free and the account is idle.

```bash
old_uid=$(id -u rahuldev)
echo "$old_uid"
getent passwd 2500
pgrep -a -u rahuldev
```

Only if the last two checks are silent:

```bash
usermod -u 2500 rahuldev
id -u rahuldev
ls -ldn /home/rahuldev
find /home /var /tmp -xdev -uid "$old_uid" -ls
```

Expect UID 2500. Review any files still owned by the old number outside the home. The search covers only the listed locations and skips nested mounts. Do not blindly change ownership across the server.

## 12. Create a fully configured employee

```bash
getent passwd 2600
```

If unused, create Vikas with a custom UID, primary group, two supplementary groups, home, shell and job title. Paste this multiline command as one block.

```bash
useradd -m -u 2600 -g developers -G devops,support \
  -d /home/vikas -s /bin/bash -c 'DevOps Engineer' vikas
passwd vikas
id vikas
getent passwd vikas
groups vikas
```

Expect UID 2600, primary developers, supplementary devops and support.

## 13. Change profile, shell, home and password

```bash
usermod -c 'Senior DevOps Engineer' vikas
getent passwd vikas
cat /etc/shells
usermod -s /bin/sh vikas
getent passwd vikas
usermod -s /bin/bash vikas
usermod -d /home/vikas-devops -m vikas
ls -ld /home/vikas-devops
getent passwd vikas
passwd vikas
```

Verify the final record ends in `/home/vikas-devops:/bin/bash`.

## 14. Rename a group

```bash
getent group developers
groupmod -n engineering developers
getent group engineering
id rahuldev
id priya
id vikas
```

The name changes but the numeric GID stays the same. Priya is a supplementary member; Rahuldev and Vikas have engineering as their primary group.

## 15. Change the GID and repair affected lab files

```bash
old_gid=$(getent group engineering | cut -d: -f3)
echo "$old_gid"
getent group 3500
```

Continue only if the old GID printed a number and 3500 returned nothing. Stay in the same root shell.

```bash
groupmod -g 3500 engineering
getent group engineering
id rahuldev
id vikas
find /home/rahuldev /home/vikas-devops -gid "$old_gid" -ls
```

Expect primary GID 3500 for both. Review the listing, then change only entries still carrying the old GID inside these lab homes. `-h` avoids following symlink targets.

```bash
find /home/rahuldev /home/vikas-devops -gid "$old_gid" -exec chgrp -h engineering {} +
find /home/rahuldev /home/vikas-devops -gid "$old_gid" -ls
ls -ldn /home/rahuldev /home/vikas-devops
```

The second search should be empty. Group changes do not rewrite all filesystem ownership; review other storage separately if used.

## 16. Switch users and create a file

```bash
su - rahuldev
whoami
pwd
id
touch practice.txt
ls -l practice.txt
exit
whoami
```

Expect `rahuldev`, `/home/rahuldev`, then `root` after `exit`. The hyphen requests a login environment. Root switching users does not prove the user's password works.

## 17. Lock a password and expire an account

```bash
passwd -S vikas
usermod -L vikas
passwd -S vikas
usermod -U vikas
passwd -S vikas
```

Compare the status before, during and after locking. Password locking alone does not revoke SSH keys or end sessions. Test account expiration separately:

```bash
chage -E 0 vikas
chage -l vikas
chage -E -1 vikas
chage -l vikas
```

Verify the account expiration returns to `never`. Existing sessions are not terminated by this change.

## 18. Manage password aging

```bash
chage -l vikas
chage -M 90 vikas
chage -m 7 vikas
chage -W 10 vikas
chage -I 15 vikas
chage -l vikas
```

`-M` sets maximum age, `-m` minimum age, `-W` warning days and `-I` inactivity days **after password expiry**. To require a password change at next login, inspect the result, then undo that requirement for this lab:

```bash
chage -d 0 vikas
chage -l vikas
chage -d "$(date +%F)" vikas
chage -l vikas
```

The final command sequence records today as the last password change; it does not change the password itself.

## 19. Grant, test and revoke sudo

Only use a trusted lab account. Verify the wheel group exists and sudo policy is valid. If wheel is missing or `visudo` reports errors, skip this exercise rather than editing sudoers.

```bash
getent group wheel
visudo -c
usermod -aG wheel priya
groups priya
sudo -l -U priya
```

If policy permits, test in a fresh session. Enter Priya's password if asked.

```bash
su - priya
sudo whoami
sudo -k
exit
```

Expect `root` from `sudo whoami` when authorized. Back as root, revoke access even if the test failed:

```bash
gpasswd -d priya wheel
groups priya
sudo -l -U priya
```

Verify wheel is absent. Other sudo rules may still grant access; check the policy output.

## 20. Build and test a shared engineering directory

Create a traversable parent and a restricted child. `2770` means setgid plus full owner/group access and no access for others. Setgid makes new entries inherit the directory group; it does not guarantee group write access.

```bash
mkdir -m 755 /projects
mkdir /projects/engineering
chown root:engineering /projects/engineering
chmod 2770 /projects/engineering
ls -ld /projects /projects/engineering
```

Expect `drwxrws---` for the child. First test as Rahuldev. The session's `umask 0002` allows group write on the new regular file.

```bash
su - rahuldev
cd /projects/engineering
umask 0002
echo 'Engineering Project' > project.txt
ls -l project.txt
exit
```

Expect `-rw-rw-r--` and group `engineering` on a standard filesystem without default ACLs. Priya should be able to append:

```bash
su - priya
cd /projects/engineering
cat project.txt
echo 'Updated by Priya' >> project.txt
cat project.txt
exit
```

Expect both lines. Now test a nonmember:

```bash
su - amit
id
cd /projects/engineering
```

**Expected failure:** `Permission denied`. Return to root:

```bash
exit
whoami
```

## 21. Change file ownership and permissions

Use a new file only. Confirm the path did not already exist in section 3.

```bash
touch /tmp/linux-user-practice.txt
chown rahuldev /tmp/linux-user-practice.txt
ls -l /tmp/linux-user-practice.txt
chgrp engineering /tmp/linux-user-practice.txt
chown vikas:devops /tmp/linux-user-practice.txt
chmod 640 /tmp/linux-user-practice.txt
stat -c '%A %a %U:%G %n' /tmp/linux-user-practice.txt
```

Expect `-rw-r----- 640 vikas:devops`. Add read (4), write (2) and execute (1) separately for owner, group and others. On a directory, execute means traversal.

| Mode | Owner | Group | Others |
|---|---|---|---|
| 600 | rw- | --- | --- |
| 640 | rw- | r-- | --- |
| 664 | rw- | rw- | r-- |
| 750 | rwx | r-x | --- |
| 770 | rwx | rwx | --- |

## 22. Create a service account

```bash
command -v nologin
```

If the command prints a path, use it below. `-r` requests a system account and `-M` skips home creation.

```bash
useradd -r -M -s "$(command -v nologin)" appservice
id appservice
getent passwd appservice
su - appservice
whoami
```

Expect an unavailable-account message and possibly a missing-home warning. You should still be root. A service can run under this identity without a normal login shell.

## 23. Delete users with and without their homes

Only delete the temporary users created here. Removing an account while retaining its files can leave orphaned ownership. Inspect and remove the empty test home before creating a new account that might reuse the UID.

```bash
useradd -m -U tempuser
userdel tempuser
id tempuser
ls -ldn /home/tempuser
ls -la /home/tempuser
```

Expect `no such user` but an existing directory. Only if it contains solely the disposable starter files from this exercise, remove it with interactive confirmation:

```bash
rm -rI -- /home/tempuser
```

Now compare `-r`, which removes the home and mail spool, not arbitrary files elsewhere:

```bash
useradd -m -U tempuser2
userdel -r tempuser2
id tempuser2
ls -ld /home/tempuser2
```

Both lookups should fail. A missing mail spool warning can occur; verify the account and home separately.

## 24. Delete a group and resolve a primary-group conflict

```bash
groupadd temporary
getent group temporary
groupdel temporary
getent group temporary
```

The final lookup should return nothing. Next, deliberately trigger a protected operation:

```bash
groupadd training
useradd -m -g training trainee
groupdel training
```

Expect refusal because training is the primary group of trainee. Reassign first:

```bash
usermod -g support trainee
id -gn trainee
groupdel training
id trainee
getent group training
```

Expect `support` and no remaining training record.

## 25. Monitor accounts and validate the database

```bash
whoami
who
w
id rahuldev
groups rahuldev
getent passwd
getent group
passwd -S vikas
chage -l vikas
pgrep -a -u vikas
sudo -l -U vikas
pwck -r
grpck -r
```

`who` and `w` show recorded sessions, `pgrep` lists matching processes, and the last two commands run read-only checks. Review warnings such as missing homes for service users; do not automatically repair or remove accounts. Login history utilities vary by image:

```bash
if command -v last >/dev/null; then last -n 10; fi
if command -v lastlog >/dev/null; then lastlog -u vikas; fi
```

## 26. Troubleshoot common failures

| Symptom | Check and next action |
|---|---|
| User or group exists | Use `getent passwd NAME` or `getent group NAME`. Do not overwrite existing accounts. |
| UID or GID taken | Query `getent passwd NUMBER` or `getent group NUMBER`; choose a free ID and update later steps. |
| User has processes | Run `pgrep -a -u NAME`, close that user's lab sessions and retry. |
| New membership missing | Compare `id NAME` as root with `id` in the session. Sign out and back in. |
| Directory permission denied | Check `id`, `ls -ld /projects /projects/engineering` and `ls -l` on the file. Check ACLs and SELinux if modes look correct. |
| Password rejected | Check `passwd -S NAME` and `chage -l NAME`. Do not enable SSH password login for this lab. |
| Sudo denied | Inspect `sudo -l -U NAME` and `visudo -c` as root. Wheel is policy-dependent. |
| Cannot delete primary group | Reassign every affected user's primary group first. |
| Unknown command | Run `command -v NAME`, then `dnf provides '*/NAME'` with the actual command name. |
| User missing from group listing | `getent group` need not list primary members. Use `id NAME`. |

## 27. Independent assignment: employee onboarding

Use a fresh practice instance or verify the new names, home paths, directory and IDs are unused. Repeat section 2. Check each ID immediately before use, including GID 6000. Use unique passwords. An extra supplementary group is not required where the table says none.

| User | UID | Primary | Supplementary |
|---|---:|---|---|
| employee1 | 5001 | backend | cloudteam |
| employee2 | 5002 | frontend | cloudteam |
| employee3 | 5003 | cloudteam | backend |
| employee4 | 5004 | frontend | None |
| employee5 | 5005 | backend | None |

- [ ] Create backend, frontend and cloudteam.
- [ ] Create all five employees with custom UIDs.
- [ ] Set passwords for all five.
- [ ] Verify primary and supplementary memberships.
- [ ] Rename employee1 to backendlead.
- [ ] Move the home to `/home/backendlead`.
- [ ] Change employee2 UID to 5502.
- [ ] Rename frontend to webteam.
- [ ] Change cloudteam GID to 6000 and review old file ownership.
- [ ] Grant employee3 wheel membership and verify policy.
- [ ] Revoke wheel membership and verify removal.
- [ ] Create `/projects/backend` with group ownership and mode 2770.
- [ ] Test access as backendlead and denial as employee4.
- [ ] Lock employee4's password and expire the account.
- [ ] Unlock and restore employee4's account.
- [ ] Set employee5 maximum password age to 60 days and verify.
- [ ] Delete employee5 with the home directory.
- [ ] Verify all remaining accounts and groups.

Final checks:

```bash
for u in backendlead employee2 employee3 employee4; do id "$u"; done
getent group backend webteam cloudteam
getent passwd backendlead
ls -ld /projects/backend
id employee5
```

Expect employee2 UID 5502, employee3 primary GID 6000, no wheel membership for employee3 and no employee5 record.

## 28. Interview revision

| Question | Answer |
|---|---|
| What is root's UID? | 0. |
| What is a UID? | The numeric user identity used for ownership and access. |
| What is a GID? | A numeric group identity. |
| Where are local users recorded? | `/etc/passwd`. |
| Where are password hashes stored? | `/etc/shadow`. |
| Where are local groups recorded? | `/etc/group`. |
| Can a user belong to multiple groups? | Yes, one primary and multiple supplementary groups. |
| Can an account have two primary groups? | No. |
| How do you rename a login? | `usermod -l NEW OLD`. |
| How do you change a UID? | `usermod -u NUMBER USER`. |
| How do you change a group's GID? | `groupmod -g NUMBER GROUP`. |
| How do you remove a supplementary member? | `gpasswd -d USER GROUP`. |
| How do you lock a password? | `usermod -L USER`. |
| How do you unlock it? | `usermod -U USER`. |
| What does directory setgid do? | New entries inherit the directory group. |
| How do su and sudo differ? | `su` switches identity; `sudo` runs commands under policy. |
| How do you delete a user and home? | `userdel -r USER`. |
| Which group commonly grants sudo on AL2023? | `wheel`, subject to sudoers policy. |

## 29. Command cheat sheet

Reference only. Substitute real names and unused numeric IDs. Do not run this block as a script.

```text
useradd -m -U USER                    Create user and private group
passwd USER                           Set password
id USER                               Show UID, primary GID and groups
groups USER                           Show group names
usermod -l NEW OLD                    Rename login
usermod -u NUMBER USER                Change UID
usermod -c 'Job title' USER           Update comment
usermod -d /home/NEW -m USER          Move home
usermod -s /bin/bash USER             Change shell
groupadd GROUP                        Create group
groupadd -g NUMBER GROUP              Create with custom GID
groupmod -n NEW OLD                   Rename group
groupmod -g NUMBER GROUP              Change GID
usermod -g GROUP USER                 Change primary group
usermod -aG GROUP1,GROUP2 USER        Append memberships
gpasswd -a USER GROUP                 Add member
gpasswd -d USER GROUP                 Remove member
usermod -L USER                       Lock password
usermod -U USER                       Unlock password
chage -E 0 USER                       Expire account
chage -E -1 USER                      Clear account expiration
chage -l USER                         Inspect aging
chage -M 90 USER                      Set maximum age
chage -d 0 USER                       Require password change
usermod -aG wheel USER                Add wheel membership
gpasswd -d USER wheel                 Remove wheel membership
sudo -l -U USER                       Check sudo policy
su - USER                             Start login shell
whoami                                Show effective username
exit                                  Leave current shell
chown USER FILE                       Change owner
chgrp GROUP FILE                      Change group
chown USER:GROUP FILE                 Change both
chmod 640 FILE                        Owner rw, group r
chmod 2770 DIRECTORY                  Shared group directory
userdel USER                          Remove account only
userdel -r USER                       Remove account and home
groupdel GROUP                        Delete group
getent passwd USER                    Query account
getent group GROUP                    Query group
pwck -r                               Check user records
grpck -r                              Check group records
```

## Finish the lab

Confirm temporary privileges were removed with `sudo -l -U priya` and, if applicable, `sudo -l -U employee3`. Run `exit` to leave the root shell, then `exit` again to disconnect. This does not remove accounts or stop EC2 billing. If the instance was created only for this lab, save any wanted work and terminate that disposable instance through EC2. Check for retained volumes and other chargeable resources. Do not terminate a shared server.
