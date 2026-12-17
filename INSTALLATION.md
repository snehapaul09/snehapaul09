# Installation Guide — Sneha's GitHub Profile README

This guide uses only the GitHub website and free features. No coding or paid services needed.

## What is in this package

```
README.md                      <- your profile page
INSTALLATION.md                <- this guide (optional to upload)
assets/
    header.svg                 <- hero banner (includes your photo)
    divider.svg
    tech-ecosystem.svg
    projects.svg
    achievements.svg
    profile-photo.png          <- your original photo, unchanged
.github/
    workflows/
        snake.yml              <- makes the contribution snake
```

**Important:** after unzipping, open the unzipped folder and upload the files *inside* it. Do not upload the outer folder itself, or GitHub will not find your README.

## 1. Create the profile repository (if it does not exist)

A repository named **snehapaul09/snehapaul09** already exists on your account, so you can skip this step. If it were missing:

1. Go to https://github.com/new
2. Repository name: `snehapaul09` (it must exactly match your username)
3. Choose **Public**
4. Tick **Add a README file**, then click **Create repository**

## 2. Upload the files

Your existing README is only GitHub's default placeholder ("Hi there 👋"), so replacing it is expected. If that repository also holds files you want to keep, do not delete them: just upload over `README.md` and leave everything else alone.

1. Open https://github.com/snehapaul09/snehapaul09
2. Click **Add file → Upload files**
3. Drag these items from the unzipped folder into the page: `README.md` and the `assets` folder
4. Scroll down and click **Commit changes**

Next, add the workflow. Folders that start with a dot (like `.github`) are often hidden on your computer, so the easiest way is to create it on GitHub:

1. Click **Add file → Create new file**
2. In the name box type exactly: `.github/workflows/snake.yml` (typing each `/` creates the folders)
3. Open `snake.yml` from the unzipped package in any text editor, copy everything, and paste it into GitHub
4. Click **Commit changes**

Check: the repository should now show `README.md`, `assets` and `.github` at the top level. There should be only one `README.md`.

## 3. Allow GitHub Actions to write

The snake workflow needs permission to publish its images.

1. In your repository click **Settings**
2. Left menu: **Actions → General**
3. Scroll to **Workflow permissions**
4. Select **Read and write permissions**
5. Click **Save**

## 4. Run the contribution snake

1. Click the **Actions** tab
2. If asked, click **I understand my workflows, go ahead and enable them**
3. Click **Generate Contribution Snake** in the left list
4. Click **Run workflow → Run workflow** (green button)
5. Wait 1–2 minutes until you see a green tick

The workflow also runs by itself every day, so the snake stays up to date.

## 5. Check that everything works

1. Open https://github.com/snehapaul09 (your profile page) and refresh. Your README should appear under your name.
2. In the repository, open the branch list: a branch named **output** should now exist containing two `.svg` files. That is the snake.
3. Refresh your profile: the snake appears in the "Contribution Snake" section. It can take a few minutes for GitHub to refresh cached images.

## Troubleshooting

- **Snake image is broken:** the workflow has not run yet, or step 3 was skipped. Do steps 3 and 4, then refresh.
- **Workflow fails with a permissions error:** repeat step 3 and click **Re-run all jobs** in the Actions tab.
- **A stats card is blank or says an error:** these cards come from free public services (github-readme-stats, streak-stats, trophies, LeetCode card) that are sometimes slow or rate-limited. Wait a few minutes and refresh.
- **LeetCode card is empty:** make sure your LeetCode profile is public and the username `sneha__470` is correct.
- **Trophies look empty:** trophies appear only as you earn them (stars, commits, followers and so on), so a new account will show few of them. That is normal.
- **Profile views counter shows 1:** it counts visits from now on, so it starts low.
