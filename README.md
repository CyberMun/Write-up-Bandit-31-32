# Write-up-Bandit-31-32
# Bandit Level 31 → 32 Write-up

---

## 1. Metadata
* **Challenge:** Bandit Level 31
* **Platform:** [OverTheWire](https://overthewire.org/wargames/bandit/)
* **Category:** Git Internals / Repository Manipulation
* **Difficulty:** Medium
* **Tools Used:** `git`, `ssh`, `mktemp`

---

## 2. Executive Summary (TL;DR)
The objective of this level is to push a specific file to a remote **Git repository** hosted on the Bandit server. The main obstacle is a `.gitignore` rule that prevents the required file, `key.txt`, from being tracked. By using the **force flag** (`-f`) in Git, we can bypass this local restriction and successfully push the file to receive the password for Level 32.

---

## 3. Enumeration & Reconnaissance

### Initial Access
First, log in to the server using the credentials from the previous level:
```bash
ssh bandit31@bandit.labs.overthewire.org -p 2220
## Cloning the Repository

Since we cannot work directly in the home directory, we create a temporary workspace and clone the repository:
```bash
mkdir /tmp/ares_workspace
cd /tmp/ares_workspace
git clone ssh://bandit31-git@localhost:2220/home/bandit31-git/repo
```

---

## Analyzing the Environment

Upon entering the `repo` directory, we find a `README.md` file that gives us the instructions:
```bash
cat README.md
```

**Objective:** *"Push a file `key.txt` with the content `May I come in?` to the repository."*

However, checking for hidden configuration files reveals the restriction:
```bash
ls -a
cat .gitignore
```

- The `.gitignore` file contains the entry `*.txt`.
- This means Git will **ignore** any file ending in `.txt` by default.

---

## Exploitation (The Solution)

### Step 1: Create the target file

Create the file with the exact content requested by the challenge:
```bash
echo "May I come in?" > key.txt
```

### Step 2: Bypassing the `.gitignore`

Attempting to add the file normally (`git add key.txt`) will fail. To bypass the rule, we use the **Force** flag:
```bash
git add -f key.txt
```

### Step 3: Committing and Pushing

Now we commit the change and push it back to the origin:
```bash
git commit -m "Added key.txt with required content"
git push origin master
```

### Step 4: Retrieving the Flag

Once the push is processed, the remote server triggers a script that outputs the password for the next level:

> **Password Found:** `[PASTE_LEVEL_32_PASSWORD_HERE]`

---

## Mitigation & Security Recommendations

As a cybersecurity student, this challenge highlights a critical concept:

- **Git is not a security tool:** `.gitignore` only prevents files from being added *accidentally*. It does **not** stop an attacker or a knowledgeable developer from forcing a commit.
- **Server-Side Verification:** Always implement server-side hooks to reject commits that contain sensitive files or forbidden extensions.
- **Exposure Risk:** If a developer forces a push of a `.env` or `config.php` file, that data becomes part of the **Git History forever** unless specifically purged.

---
