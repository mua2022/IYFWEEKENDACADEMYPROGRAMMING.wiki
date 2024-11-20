# Stepwise Guide to Using GitHub in Development

## 1. **Set Up Git and GitHub**
- Install [Git](https://git-scm.com/).
- Create a GitHub account at [GitHub](https://github.com/).

### Configure Git (Run these in the terminal):

git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"

***

## 2. **Create a Repository**

### On GitHub:
1. Log in and click the **"New Repository"** button.
2. Name the repository (e.g., `my-project`).
3. Choose visibility: **Public** or **Private**.
4. Click **Create Repository**.

***

## 3. **Clone the Repository**

### In Your Terminal:

git clone https://github.com/username/my-project.git <br>
This creates a local copy of the repository.

***

## 4. **Add Files and Code**

### Navigate to your project folder:

cd my-project <br>
Add or modify files in the folder (e.g., create index.html)<br>
touch index.html

***

## 5. Track Changes with Git

### Add files to staging:
git add .

*.* above stages all files to the repo<br>
Use git add filename for specific files.<br>
Commit changes:<br>
git commit -m "Add index.html"

***

## 6. Push Changes to GitHub

### Send local commits to GitHub:

git push origin main<br>
Replace main with the branch name if it's different.

***

## 7. Pull Updates

### Get updates from the remote repository:
git pull origin main <br>
This syncs your local repository with the latest changes.

***

## 8. Create a New Branch (Optional)

### For feature development:
git branch feature-name<br>
git checkout feature-name<br>
Work in the new branch and commit changes.

***

## 9. Merge Branches

### Switch to the main branch:

git checkout main<br>
Merge changes:<br>
git merge feature-name

***

## 10. Collaborate on GitHub

### Fork a Repository:
- Go to the original repo and click Fork.
- Clone the forked repo to your local machine.

### Submit Changes (Pull Request):
- Push your branch.
- Go to GitHub and click Pull Request.
- Add a description and submit for review.

***

## 11. Resolve Conflicts

- If conflicts occur during a merge, edit conflicting files.
- After resolving, stage changes:
git add .<br>
git commit -m "Resolve merge conflict"

***

## 12. Keep Your Fork Updated

### Sync your fork with the original repository:
git remote add upstream https://github.com/original-owner/repo-name.git<br>
git fetch upstream<br>
git merge upstream/main
## Useful Commands Summary

| Command                                    | Purpose                      |
|--------------------------------------------|------------------------------|
| `git status`                               | Check repo status           |
| `git log`                                  | View commit history         |
| `git branch`                               | List branches               |
| `git checkout branch-name`                 | Switch branches              |
| `git reset HEAD filename`                  | Unstage a file              |

## Conclusion

With this workflow, GitHub becomes a powerful tool for collaboration and version control!
