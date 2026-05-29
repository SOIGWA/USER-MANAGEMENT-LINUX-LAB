# USER-MANAGEMENT-LINUX-LAB
# 🐧 Linux User Management Challenge Lab
# Done by Andy Ombasa
> **Platform:** Cisco Networking Academy / NDG Linux Essentials  
> **Topic:** User & Group Management, File Permissions, Directory Structure  
> **Modules:** 8, 15, 16, 17, 18

---

## 📋 Table of Contents

1. [Overview](#overview)
2. [Case Scenario](#case-scenario)
3. [Lab Objectives](#lab-objectives)
4. [Prerequisites](#prerequisites)
5. [Lab Walkthrough](#lab-walkthrough)
   - [Step 1 – Create Department Directories](#step-1--create-department-directories)
   - [Step 2 – Create Department Groups](#step-2--create-department-groups)
   - [Step 3 – Create Administrative Users](#step-3--create-administrative-users)
   - [Step 4 – Create Standard Department Users](#step-4--create-standard-department-users)
   - [Step 5 – Set Directory Ownership & Permissions](#step-5--set-directory-ownership--permissions)
   - [Step 6 – Create Confidential Department Documents](#step-6--create-confidential-department-documents)
6. [Verification & Deliverables](#verification--deliverables)
7. [Summary of Commands Used](#summary-of-commands-used)
8. [Key Concepts](#key-concepts)

---

## Overview

This lab simulates a real-world Linux systems administration task. As the Linux Administrator for a fast-growing company, you are responsible for provisioning a Linux server for **three newly designed departments**: Engineering, Sales, and IS (Information Systems). The task covers the full lifecycle of user and group management — from directory creation to fine-grained permission control.

---

## Case Scenario

The company has hired **9 new employees** across 3 departments:

| Department | Admin User | Standard User 1 | Standard User 2 |
|------------|-----------|-----------------|-----------------|
| Engineering | `eng_admin` | `eng_user1` | `eng_user2` |
| Sales | `sales_admin` | `sales_user1` | `sales_user2` |
| IS | `is_admin` | `is_user1` | `is_user2` |

> **Note:** You may choose different usernames. The ones above are used as examples throughout this lab.

---

## Lab Objectives

- [x] Create a root-level directory for each department
- [x] Create a Linux group for each department
- [x] Create one administrative user per department (Bash shell, primary group set)
- [x] Create two standard users per department (Bash shell, primary group set)
- [x] Configure directory ownership and permissions per security requirements
- [x] Create a confidential document in each department directory with correct permissions

---

## Prerequisites

- Access to a Linux system (CentOS/RHEL/Ubuntu or equivalent)
- Root or `sudo` privileges
- Familiarity with the Linux command line

---

## Lab Walkthrough

---

### Step 1 – Create Department Directories

Create one directory per department at the **root of the filesystem** (`/`).

```bash
sudo mkdir /engineering
sudo mkdir /sales
sudo mkdir /is
```

**Verify:**

```bash
ls -ld /engineering /sales /is
```

<img width="645" height="548" alt="Screenshot 2026-05-29 131707" src="https://github.com/user-attachments/assets/0368c9ab-189f-4c5d-b5f1-875227c88136" />


---

### Step 2 – Create Department Groups

Each department needs its own Linux group. The group name should reflect the department.

```bash
sudo groupadd engineering
sudo groupadd sales
sudo groupadd is
```

**Verify groups were created:**

```bash
grep -E "engineering|sales|is" /etc/group
```

<img width="669" height="588" alt="Screenshot 2026-05-29 132308" src="https://github.com/user-attachments/assets/c9b91bca-f728-48a6-afdc-93f164ec3bcd" />


---

### Step 3 – Create Administrative Users

Each department requires one administrator. Requirements:
- Login shell: `/bin/bash`
- Primary group: the respective department group

#### Engineering Admin

```bash
sudo useradd -m -s /bin/bash -g engineering eng_admin
sudo passwd eng_admin
```

#### Sales Admin

```bash
sudo useradd -m -s /bin/bash -g sales sales_admin
sudo passwd sales_admin
```

#### IS Admin

```bash
sudo useradd -m -s /bin/bash -g is is_admin
sudo passwd is_admin
```

**Verify admin users and group assignments:**

```bash
id eng_admin
id sales_admin
id is_admin
```

<img width="806" height="513" alt="Screenshot 2026-05-29 132924" src="https://github.com/user-attachments/assets/cd8b3a3a-571a-4783-8c7b-81fa62396cdf" />


---

### Step 4 – Create Standard Department Users

Each department also requires two standard users with the same shell and primary group requirements.

#### Engineering Users

```bash
sudo useradd -m -s /bin/bash -g engineering eng_user1
sudo passwd eng_user1

sudo useradd -m -s /bin/bash -g engineering eng_user2
sudo passwd eng_user2
```

#### Sales Users

```bash
sudo useradd -m -s /bin/bash -g sales sales_user1
sudo passwd sales_user1

sudo useradd -m -s /bin/bash -g sales sales_user2
sudo passwd sales_user2
```

#### IS Users

```bash
sudo useradd -m -s /bin/bash -g is is_user1
sudo passwd is_user1

sudo useradd -m -s /bin/bash -g is is_user2
sudo passwd is_user2
```

**Verify all users and group memberships:**

```bash
id eng_user1 && id eng_user2
id sales_user1 && id sales_user2
id is_user1 && id is_user2
```

<img width="768" height="517" alt="image" src="https://github.com/user-attachments/assets/db15530c-f4a8-47c9-a8d6-08a4988a3f75" />


---

### Step 5 – Set Directory Ownership & Permissions

This is the most security-critical step. The requirements for each department directory are:

| Requirement | Permission Detail |
|-------------|-------------------|
| Owner = department admin | `chown` |
| Group = department group | `chown` |
| Admin has full access | `rwx` for owner |
| Users have full access | `rwx` for group |
| No outside access | `---` for others |
| Only file owner can delete files | Sticky bit (`+t`) |

#### Permission Breakdown

The permission string will be: `rwxrws--T` → but using octal with sticky bit:

- Owner: `rwx` = 7  
- Group: `rwx` = 7  
- Others: `---` = 0  
- Sticky bit: `1`  
- **Full octal: `1770`**

#### Engineering

```bash
sudo chown eng_admin:engineering /engineering
sudo chmod 1770 /engineering
```

#### Sales

```bash
sudo chown sales_admin:sales /sales
sudo chmod 1770 /sales
```

#### IS

```bash
sudo chown is_admin:is /is
sudo chmod 1770 /is
```

**Verify ownership and permissions:**

```bash
ls -ld /engineering /sales /is
```

Expected output format:
```
drwxrwx--T  2 eng_admin   engineering  6 Jan 01 00:00 /engineering
drwxrwx--T  2 sales_admin sales        6 Jan 01 00:00 /sales
drwxrwx--T  2 is_admin    is           6 Jan 01 00:00 /is
```

<img width="694" height="397" alt="image" src="https://github.com/user-attachments/assets/dd654e3f-2be5-4d74-b172-44161109a871" />

### Step 6 – Create Confidential Department Documents

Each department directory must contain a file with the following properties:

| Property | Requirement |
|----------|-------------|
| Content | `This file contains confidential information for the department.` |
| Owner | Department admin |
| Group | Department group |
| Admin permissions | Read + Write (`rw-`) |
| User permissions | Read only (`r--`) |
| Others | No access (`---`) |
| Octal | `640` |

#### Engineering

```bash
sudo bash -c 'echo "This file contains confidential information for the department." > Engineering/engineering_info.txt'
sudo chown eng_admin:Engineering Engineering/engineering_info.txt
sudo chmod 640 Engineering/engineering_info.txt
```

#### Sales

```bash
sudo bash -c 'echo "This file contains confidential information for the department." > Sales/sales_info.txt'
sudo chown sales_admin:sales Sales/sales_info.txt
sudo chmod 640 Sales/sales_info.txt
```

#### IS

```bash
sudo bash -c 'echo "This file contains confidential information for the department." > /is/is_info.txt'
sudo chown is_admin:is /is/is_info.txt
sudo chmod 640 /is/is_info.txt
```

**Verify file creation, content, ownership and permissions:**

```bash
ls -l Engineering/engineering_info.txt
cat Engineering/engineering_info.txt

ls -l Sales/sales_info.txt
cat Sales/sales_info.txt

ls -l /is/is_info.txt
cat /is/is_info.txt
```

<img width="839" height="550" alt="image" src="https://github.com/user-attachments/assets/59e57e7c-7dab-4548-9422-f460e6a66bbb" />

## Verification & Deliverables

The table below summarizes all required verification checks with the commands used:

| Deliverable | Command |
|-------------|---------|
| Verify users were created | `cat /etc/passwd \| grep -E "eng\|sales\|is_"` |
| Verify groups were created | `cat /etc/group \| grep -E "engineering\|sales\|is"` |
| Verify user group assignments | `id <username>` |
| Verify directory creation and permissions | `ls -ld /engineering /sales /is` |
| Verify files exist in directories | `ls -l /engineering/ /sales/ /is/` |
| Verify file content | `cat /engineering/engineering_info.txt` |

### Full Verification Block

Run all verification in one pass:

```bash
# --- Users ---
echo "=== /etc/passwd entries ==="
grep -E "eng_|sales_|is_" /etc/passwd

# --- Groups ---
echo "=== /etc/group entries ==="
grep -E "engineering|sales|^is:" /etc/group

# --- Group Memberships ---
echo "=== User ID Info ==="
for user in eng_admin eng_user1 eng_user2 sales_admin sales_user1 sales_user2 is_admin is_user1 is_user2; do
  id $user
done

# --- Directory Permissions ---
echo "=== Directory Permissions ==="
ls -ld /engineering /sales /is

# --- File Permissions & Content ---
echo "=== File Listings ==="
ls -l /engineering/ /sales/ /is/

echo "=== File Contents ==="
cat /engineering/engineering_info.txt
cat /sales/sales_info.txt
cat /is/is_info.txt
```

> 📸 **[SCREENSHOT HERE]** — Full terminal output of the verification block above, showing all users, groups, permissions, and file contents in one consolidated view.

---

## Summary of Commands Used

| Command | Purpose |
|---------|---------|
| `mkdir` | Create directories |
| `groupadd` | Create new groups |
| `useradd -m -s /bin/bash -g <group>` | Create user with home dir, bash shell, primary group |
| `passwd` | Set user password |
| `chown user:group <path>` | Change ownership of file/directory |
| `chmod 1770 <dir>` | Set rwxrwx--- + sticky bit on directory |
| `chmod 640 <file>` | Set rw-r----- on file |
| `ls -ld` | List directory details including permissions |
| `ls -l` | List file details including permissions |
| `id <user>` | Display user identity and group membership |
| `grep` | Search `/etc/passwd` and `/etc/group` for entries |
| `cat` | Display file content |

---

## Key Concepts

### Permission Octal Reference

```
Permission  Binary  Octal
  rwx        111      7
  rw-        110      6
  r--        100      4
  r-x        101      5
  ---        000      0
```

### Sticky Bit

The sticky bit (`+t` or leading `1` in octal) on a directory means **only the file owner** (or root) can delete or rename files within that directory — even if other users have write access. This is critical for shared department folders.

```bash
chmod 1770 /engineering   # sticky bit + rwxrwx---
```

### Special Permission Summary

| Special Bit | Octal | Effect on Directory |
|-------------|-------|---------------------|
| Sticky bit | 1xxx | Only owner can delete their own files |
| SGID | 2xxx | New files inherit directory's group |
| SUID | 4xxx | Not meaningful on directories |

---

*Lab completed as part of the NDG Linux Essentials course on Cisco Networking Academy.*
