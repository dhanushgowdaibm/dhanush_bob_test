# Git Workflow Guide for PYTHON Project

## 🎉 Repository Setup Complete!

Your PYTHON folder is now connected to GitHub at:
**https://github.com/dhanushgowdaibm/dhanush_bob_test.git**

---

## 📋 Common Git Commands

### Checking Status
```bash
git status                    # Check current status of your repository
git log --oneline            # View commit history (compact)
git log                      # View detailed commit history
```

### Making Changes
```bash
# 1. Make your code changes in files
# 2. Stage the changes
git add .                    # Stage all changes
git add filename.py          # Stage specific file

# 3. Commit the changes
git commit -m "Your commit message here"

# 4. Push to GitHub
git push                     # Push to remote repository
```

### Working with Branches
```bash
git branch                   # List all branches
git branch feature-name      # Create new branch
git checkout feature-name    # Switch to branch
git checkout -b feature-name # Create and switch to new branch
git merge feature-name       # Merge branch into current branch
git branch -d feature-name   # Delete branch (after merging)
```

### Pulling Updates
```bash
git pull                     # Fetch and merge changes from remote
git fetch                    # Fetch changes without merging
```

### Undoing Changes
```bash
git restore filename.py      # Discard changes in working directory
git restore --staged file.py # Unstage file (keep changes)
git reset HEAD~1             # Undo last commit (keep changes)
git reset --hard HEAD~1      # Undo last commit (discard changes)
```

### Viewing Differences
```bash
git diff                     # Show unstaged changes
git diff --staged            # Show staged changes
git diff branch1 branch2     # Compare branches
```

---

## 🔄 Typical Daily Workflow

1. **Start your work session:**
   ```bash
   cd C:/Users/DhanushGowdaRL/Desktop/PYTHON
   git pull                  # Get latest changes
   ```

2. **Make your changes:**
   - Edit files, write code, test

3. **Save your work:**
   ```bash
   git status                # See what changed
   git add .                 # Stage all changes
   git commit -m "Description of what you did"
   git push                  # Upload to GitHub
   ```

---

## 🎯 Best Practices

### Commit Messages
- **Good:** "Add data validation function to trial.py"
- **Good:** "Fix CSV parsing bug in GTN comparison"
- **Bad:** "updates"
- **Bad:** "fixed stuff"

### When to Commit
- After completing a logical unit of work
- Before switching tasks
- At the end of your work session
- When tests pass

### Branch Naming
- `feature/add-new-analysis` - For new features
- `bugfix/fix-csv-parsing` - For bug fixes
- `hotfix/critical-error` - For urgent fixes

---

## 🆘 Troubleshooting

### Merge Conflicts
If you see merge conflicts:
```bash
git status                   # See conflicted files
# Edit files to resolve conflicts
git add .                    # Mark as resolved
git commit                   # Complete the merge
```

### Accidentally Committed Wrong Files
```bash
git reset HEAD~1             # Undo last commit, keep changes
# Fix the files
git add correct-files.py
git commit -m "Correct commit message"
```

### Need to Sync with Remote
```bash
git fetch origin
git reset --hard origin/master  # WARNING: Discards local changes
```

---

## 📊 Current Repository Info

- **Local Path:** `C:/Users/DhanushGowdaRL/Desktop/PYTHON`
- **Remote URL:** `https://github.com/dhanushgowdaibm/dhanush_bob_test.git`
- **Default Branch:** `master`
- **Git User:** dhanush (gowdad01@heiway.net)

### Files Currently Tracked:
- `files_comparision/GTN_base_2025_07_04.xlsx`
- `files_comparision/GTN_compare_results.csv`
- `files_comparision/GTN_compare_results.xlsx`
- `files_comparision/Pilot_GtN_Waterfall_Metadata_V0.1.xlsx`
- `practice/trial.py`
- `.gitignore` (Python-specific ignore patterns)

---

## 🔗 Useful Resources

- [Git Documentation](https://git-scm.com/doc)
- [GitHub Guides](https://guides.github.com/)
- [Git Cheat Sheet](https://education.github.com/git-cheat-sheet-education.pdf)

---

## 💡 Quick Tips

1. **Commit often** - Small, frequent commits are better than large ones
2. **Pull before push** - Always pull latest changes before pushing
3. **Use branches** - Keep master stable, experiment in branches
4. **Write clear messages** - Future you will thank present you
5. **Review before commit** - Use `git status` and `git diff` before committing

---

*Generated on: 2026-05-11*
*Repository initialized and connected successfully!*