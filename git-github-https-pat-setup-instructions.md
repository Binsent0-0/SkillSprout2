# Setting up GitHub HTTPS Authentication using Personal Access Token (PAT)

## Step 1: Generate a Personal Access Token (PAT) on GitHub

1. Log in to your GitHub account.
2. Navigate to **Settings** by clicking your profile avatar on the top right.
3. On the left menu, select **Developer settings**.
4. Click on **Personal access tokens**.
5. Click **Tokens (classic)**, then **Generate new token**.
6. Select **Generate new token (classic)**.
7. Give a descriptive name for the token (e.g., "SkillSprout2 Git Push").
8. Set an expiration for the token or keep the default.
9. Under **Scopes**, enable the following:
   - **repo** (Full control of private repositories)
   - Any other scopes as needed (e.g., workflow)
10. Click **Generate token** at the bottom.
11. Copy the generated token immediately. You won’t see it again.

## Step 2: Configure git to use the PAT

When you push next time, use the following as your credentials:

- Username: your GitHub username
- Password: the generated Personal Access Token instead of your GitHub password

To cache the credentials so you don’t need to enter them every time:

Run this command in your terminal:

```
git config --global credential.helper manager-core
```

Then do a `git push` and enter your username and PAT when prompted.

## Step 3: Push your changes using PAT

1. Open terminal in your project directory.
2. Run:

```
git push
```

3. When prompted for credentials, type your GitHub username and use the PAT as password.

---

With these steps, your git push should work securely with HTTPS authentication.

If you want, I can guide you through this interactively or help with any issues that come up.
