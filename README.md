# 🐧 Linux User Management & Automation

![Linux](https://img.shields.io/badge/Linux-Ubuntu-orange?logo=linux)
![Bash](https://img.shields.io/badge/Shell-Bash-green?logo=gnubash)
![Git](https://img.shields.io/badge/Version%20Control-Git-red?logo=git)
![GitHub](https://img.shields.io/badge/Platform-GitHub-black?logo=github)
![Status](https://img.shields.io/badge/Project-Learning%20%26%20Practice-blue)

## 📌 Project Overview

Linux User Management is a Bash scripting project designed to automate Linux user and group administration, file permissions, and system management tasks.

The main objective of this project is to reduce manual administration work by using Linux commands and Bash scripting.

This project covers practical Linux System Administration concepts that are useful for aspiring Linux Administrators, Cloud Engineers, and DevOps Engineers.

## 🎯 Project Objectives

- Automate Linux user creation and management.
- Create and manage Linux groups.
- Assign users to appropriate groups.
- Manage file and directory permissions.
- Understand Linux ownership and access control.
- Implement Bash scripting automation.
- Maintain logs and handle script errors.
- Practice Git and GitHub version control.

## 🛠️ Technologies & Tools

| Technology | Purpose |
|---|---|
| Linux / Ubuntu | Operating System |
| Bash Scripting | Automation |
| Git | Version Control |
| GitHub | Source Code Management |
| Linux CLI | System Administration |
| ACL | Advanced Permission Management |

## ✨ Project Features

### 1. User Management
- Create Linux users.
- Set and change user passwords.
- Modify existing users.
- Delete users.
- View user information.

### 2. Group Management
- Create Linux groups.
- Delete existing groups.
- Add users to groups.
- Remove users from groups.
- Display group membership.

### 3. File Permission Management
- Modify file permissions using `chmod`.
- Change ownership using `chown`.
- Change group ownership using `chgrp`.
- Configure default permissions using `umask`.
- Manage advanced permissions using ACL.

### 4. Bash Scripting
- Automate administrative tasks.
- Use variables and user input.
- Implement conditions and loops.
- Create reusable functions.
- Handle errors and script execution.

### 5. Logging & Monitoring
- Maintain activity logs.
- Record administrative operations.
- Monitor system information.
- Handle script errors.

## 📂 Project Structure

```text
linux-devops-practice/
│
├── Linux/
│   └── user-management-project/
│       ├── user_management.sh
│       ├── linux-commands.md
│       ├── README.md
│       └── screenshots/
│
├── Git/
│   └── git-commands.md
│
└── README.md
```

## ⚙️ Prerequisites

Before running this project, make sure you have:

- Ubuntu or another Linux distribution.
- Bash shell.
- Git installed.
- Sudo privileges.
- Basic knowledge of Linux commands.

Check installed versions:

```bash
bash --version
git --version
```

## 🚀 Installation & Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/nirajkumar575/linux-devops-practice.git
```

### Step 2: Navigate to Project Directory

```bash
cd linux-devops-practice/Linux/user-management-project
```

### Step 3: Check Project Files

```bash
ls -la
```

### Step 4: Give Execute Permission

```bash
chmod +x user_management.sh
```

### Step 5: Validate Bash Script

```bash
bash -n user_management.sh
```

### Step 6: Execute the Script

```bash
sudo bash user_management.sh
```

**Note:** Administrative operations require appropriate sudo privileges.

## 💻 Important Linux Commands

The following commands are used in this project and are useful for Linux administration.

| Command | Usage |
|---|---|
| `useradd` | Create a user |
| `usermod` | Modify a user |
| `userdel` | Delete a user |
| `passwd` | Manage user passwords |
| `groupadd` | Create a group |
| `groupdel` | Delete a group |
| `groups` | View group membership |
| `id` | Display user and group IDs |
| `chmod` | Change permissions |
| `chown` | Change ownership |
| `chgrp` | Change group ownership |
| `mkdir` | Create directories |
| `grep` | Search text |
| `find` | Search files |
| `ps` | View running processes |
| `df` | Check disk space |
| `free` | Check memory usage |

For detailed explanations and practical examples, see:

📖 [Linux Commands Cheat Sheet](linux-commands.md)

## 🔐 File Permission Examples

```bash
# Give full permission to owner
chmod 700 private-folder

# Give read, write and execute to owner
# Give read and execute to group and others
chmod 755 script.sh

# Change file owner
sudo chown rahul file.txt

# Change group ownership
sudo chgrp devops file.txt

# Set group ownership and setgid permission
sudo chmod 2770 /company/devops
```

## 🧪 Practical User Management Examples

```bash
# Create a group
sudo groupadd cloudteam

# Create a user
sudo useradd -m clouduser

# Set password
sudo passwd clouduser

# Add user to group
sudo usermod -aG cloudteam clouduser

# Verify user details
id clouduser

# Check group membership
groups clouduser

# Display group information
getent group cloudteam
```

## 📚 Learning Roadmap

| Day | Topic | Learning Goal |
|---|---|---|
| 1 | User Management | Create and manage users |
| 2 | Group Management | Create and manage groups |
| 3 | File Permissions | Understand chmod and chown |
| 4 | File Management | Manage files and directories |
| 5 | Bash Scripting | Variables, conditions and loops |
| 6 | Logging & Error Handling | Handle logs and script errors |
| 7 | Git & GitHub | Manage source code |
| 8 | Project Implementation | Build an automation project |

## 🎓 Skills Gained

By completing this project, I am developing practical skills in:

- Linux System Administration
- Bash Scripting
- User and Group Administration
- File Permissions and Ownership
- Linux Automation
- Error Handling and Logging
- Git and GitHub
- DevOps Fundamentals

## 📖 Useful Learning Resources

- [Linux Manual Pages](https://man7.org/linux/man-pages/)
- [GNU Bash Documentation](https://www.gnu.org/software/bash/manual/)
- [Ubuntu Documentation](https://documentation.ubuntu.com/)
- [Git Documentation](https://git-scm.com/doc/)

## 🔮 Future Improvements

- [ ] Add user deletion functionality.
- [ ] Add group deletion functionality.
- [ ] Implement user backup and restore.
- [ ] Generate automated user activity reports.
- [ ] Improve error handling and validation.
- [ ] Add automated testing.
- [ ] Implement scheduled administrative tasks using Cron.

## 👨‍💻 Author

**Niraj Kumar**

Aspiring DevOps Engineer | Linux | Bash Scripting | Azure Cloud | .NET

- GitHub: [@nirajkumar575](https://github.com/nirajkumar575)
- Project Repository: [linux-devops-practice](https://github.com/nirajkumar575/linux-devops-practice)

---

⭐ If you find this project useful, feel free to explore the repository.

**Learning Linux Today, Building DevOps Skills for Tomorrow!** 🚀
