# Adding Additional GitHub Accounts

## Quick Guide: Adding a Third (or More) GitHub Account

You already have personal and work accounts set up. Here's how to add another account (let's call it "freelance" as an example).

---

## Step 1: Generate New SSH Key

```bash
# Generate key for the new account
ssh-keygen -t ed25519 -C "your-new-email@example.com" -f ~/.ssh/id_ed25519_freelance

# Press Enter twice to skip passphrase (or set one if you prefer)
```

**Replace:**
- `your-new-email@example.com` with the actual email
- `freelance` with whatever name you want (e.g., `client`, `sideproject`, etc.)

---

## Step 2: Add Key to SSH Agent

```bash
# Start SSH agent (if not already running)
eval "$(ssh-agent -s)"

# Add the new key
ssh-add ~/.ssh/id_ed25519_freelance

# Verify all keys are loaded
ssh-add -l
```

You should now see three keys listed.

---

## Step 3: Update SSH Config File

```bash
# Edit the config file
notepad ~/.ssh/config
```

**Add this new section** at the end:

```
# Freelance GitHub account
Host github.com-freelance
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_freelance
    IdentitiesOnly yes
```

Your complete config file should now look like:

```
# Personal GitHub account
Host github.com-personal
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_personal
    IdentitiesOnly yes

# Work GitHub account
Host github.com-work
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_work
    IdentitiesOnly yes

# Freelance GitHub account
Host github.com-freelance
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_freelance
    IdentitiesOnly yes
```

---

## Step 4: Upload Public Key to GitHub

```bash
# Copy the public key
cat ~/.ssh/id_ed25519_freelance.pub
```

Then:
1. Log into the **new GitHub account**
2. Go to: https://github.com/settings/keys
3. Click **"New SSH key"**
4. Title: `Windows PC - Freelance`
5. Paste the public key
6. Click **"Add SSH key"**

---

## Step 5: Test the Connection

```bash
ssh -T git@github.com-freelance
```

Expected output:
```
Hi [username]! You've successfully authenticated, but GitHub does not provide shell access.
```

---

## Step 6: Create Project Folder

```bash
# Create a new folder for this account's projects
mkdir -p C:/Users/durga/Desktop/freelance-projects
```

---

## Step 7: Update Git Config

### Option A: Automatic Config per Folder (Recommended)

Edit your main `.gitconfig`:

```bash
notepad ~/.gitconfig
```

Add a new `includeIf` section:

```ini
[filter "lfs"]
    process = git-lfs filter-process
    required = true
    clean = git-lfs clean -- %f
    smudge = git-lfs smudge -- %f

[user]
    name = siva-betha-signitives
    email = siva.betha@signitives.net

[includeIf "gitdir:C:/Users/durga/Desktop/personal-projects/"]
    path = ~/.gitconfig-personal

[includeIf "gitdir:C:/Users/durga/Desktop/work-projects/"]
    path = ~/.gitconfig-work

[includeIf "gitdir:C:/Users/durga/Desktop/freelance-projects/"]
    path = ~/.gitconfig-freelance
```

Create the new config file:

```bash
notepad ~/.gitconfig-freelance
```

Add:

```ini
[user]
    name = your-freelance-username
    email = your-new-email@example.com
```

### Option B: Manual Config per Repository

If you don't want automatic config, set it manually in each repo:

```bash
cd /path/to/repo
git config user.name "your-freelance-username"
git config user.email "your-new-email@example.com"
```

---

## Step 8: Using the New Account

### Clone a Repository

```bash
cd C:/Users/durga/Desktop/freelance-projects/
git clone git@github.com-freelance:username/repo-name.git
```

### Update Existing Repository

If you have an existing repo that should use this account:

```bash
cd /path/to/existing/repo
git remote set-url origin git@github.com-freelance:username/repo-name.git
```

---

## Verify It's Working

```bash
# Navigate to a project in the freelance folder
cd C:/Users/durga/Desktop/freelance-projects/some-repo

# Check which account is configured
git config user.name
git config user.email

# Make a test commit
git add .
git commit -m "Test commit"
git push
```

Check on GitHub - the commit should show under the correct account.

---

## Quick Reference Table

| Account | SSH Host | Clone URL Format | Project Folder | Email |
|---------|----------|------------------|----------------|-------|
| Personal | `github.com-personal` | `git@github.com-personal:user/repo.git` | `personal-projects/` | durgasivakumar.betha@gmail.com |
| Work | `github.com-work` | `git@github.com-work:org/repo.git` | `work-projects/` | siva.betha@signitives.net |
| Freelance | `github.com-freelance` | `git@github.com-freelance:user/repo.git` | `freelance-projects/` | your-new-email@example.com |

---

## Testing All Accounts

Test all three connections:

```bash
ssh -T git@github.com-personal
ssh -T git@github.com-work
ssh -T git@github.com-freelance
```

All should return success messages.

---

## Pattern for Future Accounts

To add a 4th, 5th, etc. account, just repeat this pattern:

1. Generate key: `ssh-keygen -t ed25519 -C "email" -f ~/.ssh/id_ed25519_ACCOUNTNAME`
2. Add to agent: `ssh-add ~/.ssh/id_ed25519_ACCOUNTNAME`
3. Update SSH config with new Host entry
4. Upload public key to GitHub
5. Create project folder
6. Add `includeIf` entry in `.gitconfig`
7. Create `.gitconfig-ACCOUNTNAME` file
8. Test connection
9. Clone repos using `git@github.com-ACCOUNTNAME:user/repo.git`

---

## Troubleshooting

### Wrong account being used?

```bash
# Check your remote URL
git remote -v

# Should show the correct Host (e.g., github.com-freelance)
# If not, update it:
git remote set-url origin git@github.com-freelance:user/repo.git
```

### Commits showing wrong name?

```bash
# Check current config
git config user.name
git config user.email

# If wrong, either:
# 1. Move repo to correct folder (for automatic config)
# 2. Set manually:
git config user.name "correct-name"
git config user.email "correct-email"
```

### Key not working?

```bash
# Verify key is loaded
ssh-add -l

# If missing, add it:
ssh-add ~/.ssh/id_ed25519_ACCOUNTNAME

# Test connection
ssh -T git@github.com-ACCOUNTNAME
```

---

**That's it!** You can repeat this process for as many GitHub accounts as you need.
