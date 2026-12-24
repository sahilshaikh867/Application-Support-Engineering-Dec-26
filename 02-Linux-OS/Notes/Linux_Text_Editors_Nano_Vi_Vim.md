# Linux Text Editors — Nano, Vi and Vim

> Application Support Engineering | Linux Operating System  
> Platform: Amazon Linux 2023 (AWS EC2)  
> Level: Beginner to Intermediate | Duration: 60–90 minutes

## 1. Learning objectives

By the end of this module, students will be able to:

- Explain why terminal-based editors are important in Linux.
- Create, open, modify, save and close files using Nano, Vi and Vim.
- Understand Vim editing modes and navigation.
- Search, replace, copy, paste, delete, undo and redo text.
- Display and hide line numbers.
- Safely modify, compare and restore application configuration files.

## 2. Introduction

A text editor is a program used to create and modify plain-text files, including scripts, source code, configuration files and documentation.

In a traditional desktop environment, Notepad or VS Code may be used to edit files. However, Linux servers are often accessed remotely through SSH without a graphical desktop. Terminal-based editors allow engineers to modify files directly on the server.

### Real industry example

An Application Support Engineer receives an incident stating that an application is configured to listen on the wrong port. The engineer connects to the Linux server, checks the relevant configuration, creates a backup, edits and validates the change, and follows the approved deployment procedure.

```mermaid
flowchart LR
    A[Support Engineer] --> B[SSH connection]
    B --> C[Linux server]
    C --> D[Nano / Vi / Vim]
    D --> E[Configuration, scripts and code]
```

### Common industry files

| Technology | Example file |
|---|---|
| Linux | /etc/hosts |
| Nginx | /etc/nginx/nginx.conf |
| Apache HTTP Server | /etc/httpd/conf/httpd.conf |
| Docker | Dockerfile |
| Kubernetes | deployment.yaml |
| Terraform | main.tf |
| Jenkins | Jenkinsfile |
| Prometheus | prometheus.yml |
| Ansible | playbook.yml |
| Shell automation | backup.sh |

## 3. Comparison of editors

| Feature | Nano | Vi | Vim |
|---|---|---|---|
| Meaning | GNU nano | Visual editor | Vi Improved |
| Style | Direct text editing | Modal editing | Enhanced modal editing |
| Difficulty | Beginner | Intermediate | Intermediate to advanced |
| Shortcuts displayed | Yes | Usually no | Usually no |
| Search and replace | Yes | Yes | Yes |
| Syntax highlighting | Supported | Depends on implementation | Supported |
| Visual selection | Marking text | Depends on implementation | Yes |
| Typical use | Quick, accessible edits | Traditional Unix administration | Efficient editing of scripts and configurations |

On some Linux systems, the `vi` command launches a minimal Vim or a Vim-compatible implementation. Features may vary by editor build.

## 4. Prepare the lab

Connect to your Amazon Linux 2023 instance using your existing SSH method. Run the commands below in the EC2 terminal.

```bash
cat /etc/os-release
command -v nano vi vim
```

Install Nano and full Vim if needed:

```bash
sudo dnf install -y nano vim-enhanced
nano --version
vim --version
```

Create an isolated workspace:

```bash
mkdir -p ~/linux-editor-lab
cd ~/linux-editor-lab
pwd
```

Use a fresh lab directory if this directory already contains important files. All exercises use ordinary user privileges; administrative access is only needed for package installation.

---

# Part I — Nano

## 5. What is Nano?

Nano is a user-friendly terminal editor. Text can be entered directly after opening a file; students do not need to switch between editing modes.

### Create and edit a file

```bash
nano student.txt
```

Type:

```text
Student Name: Rahul
Course: AWS and DevOps
Operating System: Amazon Linux
Batch: Application Support Engineering
```

Save and exit:

1. Press Ctrl + O (Write Out).
2. Press Enter to confirm the filename.
3. Press Ctrl + X to close the editor.

Verify:

```bash
cat student.txt
```

If you exit with unsaved changes, Nano will prompt you to save or discard them. Follow the displayed prompt.

## 6. Essential Nano shortcuts

| Shortcut | Purpose |
|---|---|
| Ctrl + O | Write the current buffer to a file |
| Ctrl + X | Exit or close the buffer |
| Ctrl + W | Search forward on common Amazon Linux Nano versions |
| Ctrl + \\ | Search and replace on common Amazon Linux Nano versions |
| Ctrl + K | Cut current line |
| Ctrl + U | Paste from cut buffer |
| Alt + 6 | Copy current line |
| Alt + U | Undo last operation |
| Alt + E | Redo last operation |
| Ctrl + A | Move to beginning of line |
| Ctrl + E | Move to end of line |
| Ctrl + G | Open help |
| Ctrl + _ | Go to line and column on common versions |
| Alt + A | Mark text for selection on common versions |

In Nano menus, ^ means Ctrl and M- means Meta (usually Alt). Actual shortcuts can vary between releases; use Ctrl + G and the bottom menu to confirm.

### Search and replace exercise

```bash
nano student.txt
```

Press Ctrl + \\ (or use the replacement shortcut shown in help). Search for Rahul, enter Amit as the replacement, and confirm the change. Save and exit.

```bash
cat student.txt
```

### Display line numbers

Open a file with line numbers:

```bash
nano -l student.txt
```

On commonly used versions, Alt + N toggles line numbers. Confirm using the editor's help if necessary.

---

# Part II — Vi and Vim Fundamentals

## 7. What are Vi and Vim?

Vi is a traditional Unix text editor based on modes. Vim extends Vi with features such as visual selection, syntax highlighting, multiple undo levels and split windows.

### Vim editing modes

| Mode | Enter from Normal Mode | Use |
|---|---|---|
| Normal | Press Esc from another mode | Navigate and perform editing commands |
| Insert | i, a or o | Type and modify text |
| Command-line | : | Save, quit, replace and change settings |
| Visual | v, V or Ctrl + V | Select text |

```mermaid
flowchart TD
    N[Normal Mode]
    I[Insert Mode]
    C[Command-line Mode]
    V[Visual Mode - Vim]
    N -->|i / a / o| I
    I -->|Esc| N
    N -->|Colon| C
    C -->|Esc or execute command| N
    N -->|v / V| V
    V -->|Esc| N
```

A newly opened file normally starts in Normal Mode. Press Esc before entering a Normal Mode or colon command if unsure which mode is active.

## 8. Create a file using Vi

```bash
vi employee.txt
```

Press i and type:

```text
Employee ID: EMP101
Employee Name: Sahil
Department: DevOps
Designation: AWS Engineer
Location: Pune
```

Press Esc, type :wq and press Enter.

```bash
cat employee.txt
```

Colon commands are editor commands, not shell commands. Execute them inside Vi/Vim.

## 9. Save and exit commands

| Command | Purpose |
|---|---|
| :w | Save the file |
| :q | Quit if no unsaved changes exist |
| :wq | Save and quit |
| :x | Save if modified and quit |
| ZZ | Save if modified and exit (Normal Mode) |
| :q! | Discard unsaved changes and quit |
| :w copy.txt | Write the buffer to another filename |
| :w! | Attempt to force writing where permitted |

A force command does not bypass operating-system permissions.

## 10. Insert and replace commands (Normal Mode)

| Key | Purpose |
|---|---|
| i | Insert before cursor |
| I | Insert before the first nonblank character of the line |
| a | Append after cursor |
| A | Append at the end of line |
| o | Insert a new line below |
| O | Insert a new line above |
| r | Replace one character |
| R | Enter Replace Mode |

Press Esc to return to Normal Mode.

## 11. Navigation

```text
        k (up)
           |
h (left) --+-- l (right)
           |
        j (down)
```

| Key | Purpose |
|---|---|
| h, j, k, l | Left, down, up, right |
| w | Next word |
| b | Previous word |
| 0 | Start of line |
| ^ | First nonblank character |
| $ | End of line |
| gg | First line (Vim) |
| 1G | First line |
| G | Last line |
| 5G | Go to line 5 |
| :5 | Go to line 5 |
| Ctrl + F | Page forward |
| Ctrl + B | Page backward |

## 12. Editing, copying, deleting and undoing

| Key | Purpose |
|---|---|
| x | Delete character under cursor |
| dw | Delete to the next word |
| dd | Delete current line |
| 3dd | Delete three lines |
| D | Delete to end of line |
| yy | Yank (copy) current line |
| 3yy | Copy three lines |
| p | Put copied/deleted text after cursor or below line |
| P | Put before cursor or above line |
| u | Undo last change |
| Ctrl + R | Redo in Vim |

Practice in Vim:

```bash
vim employee.txt
```

Press Esc, then gg, yy, p to duplicate the first line. Use dd to delete the duplicated line, u to undo and Ctrl + R to redo. Save using :wq.

---

# Part III — Advanced Vim

## 13. Line numbers and display settings

| Command | Result |
|---|---|
| :set number | Show absolute line numbers |
| :set nu | Short form of number |
| :set nonumber | Hide absolute line numbers |
| :set nonu | Short form of nonumber |
| :set nu! | Toggle absolute line numbers |
| :set relativenumber | Show relative line numbers |
| :set norelativenumber | Turn off relative numbering |
| :set nonu nornu | Turn off both numbering options |
| :syntax on | Enable syntax highlighting |
| :syntax off | Disable syntax highlighting |
| :set hlsearch | Highlight search matches |
| :noh | Clear current search highlighting |
| :set paste | Turn on paste mode |
| :set nopaste | Turn off paste mode |

Line numbers help locate errors reported by compilers, shell interpreters and configuration validators. They are editor display settings and are not added to the file.

## 14. Search and replace

| Command | Meaning |
|---|---|
| /ERROR | Search forward for ERROR |
| ?ERROR | Search backward for ERROR |
| n | Next match in the search direction |
| N | Match in the opposite direction |
| :s/old/new/ | Replace first match on current line |
| :s/old/new/g | Replace all matches on current line |
| :%s/old/new/g | Replace all matches in the file |
| :%s/old/new/gc | Replace with confirmation |
| :2,5s/old/new/g | Replace matches on lines 2–5 |

Vim substitutions use patterns. Escape special regex characters when searching for literal text, for example `1\.0` matches the literal version string 1.0.

## 15. Visual mode

| Command | Purpose |
|---|---|
| v | Characterwise selection |
| V | Linewise selection |
| Ctrl + V | Blockwise selection |
| y | Copy selection |
| d | Delete selection |
| ggVG | Select the entire file linewise |
| Esc | Cancel selection |

## 16. Multiple windows and help

| Command | Purpose |
|---|---|
| :sp file.txt | Open horizontal split |
| :vsp file.txt | Open vertical split |
| Ctrl + W followed by w | Switch to next window |
| :q | Close current window when safe |
| :help | Open Vim help |
| :help substitute | Learn substitution syntax |

From the shell, run `vimtutor` if installed for the interactive Vim tutorial.

---

# Part IV — Industry Practical: Application Configuration Change

## 17. Scenario

You are an Application Support Engineer assigned to update a demonstration e-commerce application's configuration. The task is to create files, make a controlled change, validate it, and restore the original configuration.

This is a simulated application workflow, not a live production deployment.

### Step 1 — Prepare the project

```bash
cd ~/linux-editor-lab
mkdir -p ecommerce/{frontend,config,scripts,logs,backup}
cd ecommerce
pwd
```

### Step 2 — Create configuration using Nano

```bash
nano config/application.conf
```

Enter:

```ini
APP_NAME=Ecommerce
APP_VERSION=1.0
APP_ENV=development
APP_PORT=8080
DATABASE_HOST=localhost
LOG_LEVEL=INFO
```

Save using Ctrl + O, Enter, Ctrl + X.

```bash
cat config/application.conf
```

### Step 3 — Create a backup

```bash
cp -ai config/application.conf backup/application.conf.bak
diff -u backup/application.conf.bak config/application.conf
```

An empty diff means that the files have identical contents. If a backup already exists, do not overwrite it without checking.

### Step 4 — Modify configuration using Vim

```bash
vim config/application.conf
```

Press Esc, enter each command followed by Enter:

```vim
:set nu
:%s/development/production/g
:%s/8080/9090/g
:%s/1\.0/2.0/g
:wq
```

### Step 5 — Review changes

```bash
cat config/application.conf
diff -u backup/application.conf.bak config/application.conf
grep -E '^(APP_VERSION|APP_ENV|APP_PORT)=' config/application.conf
```

Expected configuration values:

```ini
APP_VERSION=2.0
APP_ENV=production
APP_PORT=9090
```

A diff exit status of 1 means the files differ, which is expected here.

### Step 6 — Create HTML using Vi

```bash
vi frontend/index.html
```

Press i, then enter:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Ecommerce Application</title>
</head>
<body>
  <h1>Welcome to our Online Store</h1>
  <p>Application version 2.0</p>
</body>
</html>
```

Save with Esc, :wq, Enter.

```bash
cat frontend/index.html
```

### Step 7 — Create a shell script using Vim

```bash
vim scripts/deploy.sh
```

Press i and enter:

```bash
#!/bin/bash
echo "Starting deployment simulation..."
echo "Checking application configuration..."
echo "Application version: 2.0"
echo "Simulation completed."
```

Save and exit. Check Bash syntax and run:

```bash
bash -n scripts/deploy.sh && bash scripts/deploy.sh
```

The script prints a simulation only; it does not deploy an application. Bash syntax checking is not a substitute for application-specific testing.

### Step 8 — Create logs using Nano

```bash
nano logs/application.log
```

Add:

```text
INFO: Application started
INFO: Configuration loaded
ERROR: Database connection failed
INFO: Database connection recovered
INFO: Application running
```

Save and exit. Open using Vim:

```bash
vim logs/application.log
```

Practice `:set nu`, `/ERROR`, `n`, `:set nonu` and `:q`.

### Step 9 — Restore the backup

```bash
cp -ai backup/application.conf.bak config/application.conf
cat config/application.conf
diff -u backup/application.conf.bak config/application.conf
```

Confirm the overwrite only after checking the paths. The final diff should again be empty.

### Final project structure

```text
ecommerce/
├── backup/
│   └── application.conf.bak
├── config/
│   └── application.conf
├── frontend/
│   └── index.html
├── logs/
│   └── application.log
└── scripts/
    └── deploy.sh
```

```mermaid
flowchart LR
    A[Back up] --> B[Edit]
    B --> C[Compare and validate]
    C --> D{Validation passed?}
    D -->|Yes| E[Approved change]
    D -->|No| F[Restore backup]
```

---

## 18. Troubleshooting

| Problem | Action |
|---|---|
| Command not found | Check command -v; install the required package |
| Unable to type in Vim | Press i to enter Insert Mode |
| Cannot exit Vim | Press Esc, then :q if unchanged or :q! to discard changes |
| Permission denied | Check ls -l and ownership; request authorized access |
| Accidentally deleted text | Use u or the editor's undo shortcut |
| Search highlighting remains | Use :noh in Vim |
| Vim swap warning | Inspect whether another session is editing the file before recovery; do not blindly delete the swap file |
| File is read-only | Check intended permissions; do not force changes to unapproved files |

## 19. Industry best practices

- Never modify a production configuration without authorized change procedures.
- Take backups and verify the target file before editing.
- Compare the original and modified files using diff.
- Validate syntax using the correct application-specific validator before deployment.
- Do not insert real API keys, passwords or tokens into shared notes or source repositories.
- Have a rollback plan.
- Avoid using sudo for ordinary practice files.
- Understand the difference between saving a configuration and applying it to a running service.

## 20. Student assignment — Banking Application

Create the following structure in a new directory under ~/linux-editor-lab:

```text
banking-app/
├── frontend/index.html
├── config/bank.conf
├── scripts/healthcheck.sh
├── logs/application.log
└── backup/
```

Complete these tasks without a solution:

- [ ] Create all directories and files.
- [ ] Create HTML content using Nano.
- [ ] Create configuration using Vi with application name, version, environment and port.
- [ ] Back up the configuration.
- [ ] Update the port from 8080 to 9000 with Vim.
- [ ] Replace development with production.
- [ ] Show and hide line numbers.
- [ ] Copy, paste, delete, undo and redo lines.
- [ ] Create a shell script and check its syntax.
- [ ] Add sample log messages and search for ERROR.
- [ ] Compare configurations using diff and restore the backup.
- [ ] Demonstrate safe saving and exiting.

## 21. Interview questions

| Question | Answer |
|---|---|
| Why are terminal text editors used? | To edit text files on systems accessed through a terminal, including remote servers. |
| What is Vim? | Vi Improved, an enhanced modal editor. |
| What mode does Vim normally start in? | Normal Mode. |
| How do you insert text? | Press i in Normal Mode. |
| How do you save and exit? | Esc, :wq, Enter. |
| How do you discard unsaved edits? | Esc, :q!, Enter. |
| How do you delete a line? | dd in Normal Mode. |
| How do you copy and paste lines? | yy and p. |
| How do you replace words throughout a file? | :%s/old/new/g. |
| How do you show and hide line numbers? | :set nu and :set nonu. |
| Why back up a configuration? | To restore a known previous state if the change fails. |

## 22. Further reading

- GNU Nano: https://www.nano-editor.org/
- GNU Nano shortcut reference (check your installed version): https://www.nano-editor.org/dist/v3/cheatsheet.html
- Vim documentation: https://vimhelp.org/

**Learning outcome:** Students can independently perform routine text editing and safe configuration changes in a Linux terminal.
