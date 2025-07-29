# 📚 Contributors Wiki

Welcome to EduHeaven! This is your complete guide to contributing to open source projects. Everything you need to know is on this single page.

---

## 🆕 New to GitHub? Start Here!

### What You Need First
1. **Create a GitHub account** at [[github.com](https://github.com/)](https://github.com)
2. **Install Git** on your computer:
   - Windows: Download from [[git-scm.com](https://git-scm.com/)](https://git-scm.com/)
   - Mac/Linux: Usually pre-installed
3. **Set up Git** (run these commands once):
   ```bash
   git config --global user.name "Your Name"
   git config --global user.email "your.email@example.com"
   ```

### Key Terms You Should Know
- **Repository**: A project folder with code
- **Fork**: Your personal copy of someone else's project
- **Clone**: Download a project to your computer
- **Issue**: A task or bug to fix
- **Pull Request (PR)**: Asking to include your changes
- **Commit**: Saving changes with a description
- **Branch**: A separate workspace for your changes

---

## 🚀 Step-by-Step: Making Your First Contribution

### 1. Find a Project and Issue
- Browse projects shared in Discord
- Look for issues labeled `good first issue` or `beginner friendly`
- **Always read the README file first!**

### 2. Fork the Repository
- Go to the project's GitHub page
- Click the "Fork" button (top-right)
- This creates your own copy

### 3. Clone Your Fork
```bash
# Replace with your username and project name
git clone https://github.com/YOUR-USERNAME/PROJECT-NAME.git
cd PROJECT-NAME
```

### 4. Set Up the Project
- Follow setup instructions in the README
- Install dependencies
- Test that everything works

### 5. Claim an Issue
**⚠️ IMPORTANT RULES:**
- Only comment if NO ONE is already assigned
- You can only work on ONE issue at a time
- Comment: "Hi! I'd like to work on this issue. Please assign it to me."
- Wait for assignment before starting work

### 6. Create a Branch and Make Changes
```bash
# Create a new branch
git checkout -b fix-issue-description

# Make your changes in your code editor
# Test your changes thoroughly

# Save your changes
git add .
git commit -m "Fix: Brief description of what you fixed"

# Upload to GitHub
git push origin fix-issue-description
```

## 7. Create a Pull Request

**What is a Pull Request?**  
It’s your way of saying “Hey, I made some improvements. Can you include them in the main project?”

### How to Create One
1. Go to your forked repository on GitHub  
2. You should see a yellow banner saying **Compare & pull request** – click it  
3. If you don’t see that, click the **Pull requests** tab, then **New pull request**

### Writing a Good Pull Request

**Title**  
- Good: Fix navigation menu bug on mobile  
- Bad: Fixed stuff

**Description**  
- **What I did**  
  - Fixed the navigation menu that wasn’t working on mobile devices  
  - Updated the CSS to make buttons more responsive  
- **How to test**  
  1. Open the website on a phone or make your browser window very small  
  2. Try clicking the menu button  
  3. The menu should now open properly  
- **Fixes** #123  

> **Important:** Always include “Fixes #issue-number” to link your PR to the issue!

---

## 🐛 What If You Can’t Find an Issue?

You can create your own issue if you find problems or have ideas!

### When to Create an Issue
- You found a bug (something that doesn’t work)  
- You have an idea for improvement  
- You noticed missing or confusing documentation  
- You want to add a new feature  

### How to Write a Good Issue

#### For Bugs  
- **What happened:** The login button doesn’t work when I click it  
- **What I expected:** The login form should appear  
- **How to reproduce:**  
  1. Go to the homepage  
  2. Click the “Login” button  
  3. Nothing happens  
- **Screenshots:** [Add a screenshot if helpful]

#### For New Features  
- **What I want to add:** A dark mode toggle button  
- **Why it would be helpful:** Many users prefer dark themes, especially when coding at night  
- **How it might work:** Add a button in the header that switches between light and dark themes  

## 📋 Contribution Rules & Guidelines

### Assignment Policy
- ✅ **DO**: Wait for assignment before starting work
- ✅ **DO**: Work on one issue at a time
- ✅ **DO**: Comment only on unassigned issues
- ❌ **DON'T**: Take multiple issues simultaneously
- ❌ **DON'T**: Start work without assignment
- ❌ **DON'T**: Comment on already assigned issues

### Code of Conduct
- Be respectful and inclusive
- Help newcomers learn
- Give constructive feedback
- Be patient with reviews
- Ask questions when stuck

### Quality Standards
- **Test your changes** before submitting
- **Follow the project's coding style**
- **Write clear commit messages**
- **Update documentation** if needed
- **Include screenshots** for UI changes

---

## ✅ Writing Great Pull Requests

### PR Title Examples
- ✅ Good: "Fix navigation menu on mobile devices"
- ✅ Good: "Add dark mode toggle to header"
- ❌ Bad: "Fixed stuff"
- ❌ Bad: "Updates"

### PR Description Template
```markdown
## What I Changed
- Brief description of your changes
- Why these changes were needed

## How to Test
1. Step-by-step instructions
2. What should happen
3. Any special setup needed

## Screenshots (if applicable)
[Add before/after images for UI changes]

## Checklist
- [ ] I tested my changes
- [ ] I updated documentation
- [ ] I followed the coding style
- [ ] My commit messages are clear

Fixes #123
```

### Good Commit Messages
```bash
# Format: Type: Brief description
git commit -m "Fix: Navigation menu not working on mobile"
git commit -m "Add: Dark mode toggle button"
git commit -m "Update: Improve README installation steps"
git commit -m "Remove: Unused CSS styles"
```

---

## 🐛 Creating New Issues

### When to Create Issues
- You found a bug
- You have a feature idea
- Documentation is missing/confusing
- You want to improve something

### Bug Report Template
```markdown
## Bug Description
Clear description of what's wrong

## Steps to Reproduce
1. Go to...
2. Click on...
3. See error

## Expected Behavior
What should happen instead

## Screenshots
[Add if helpful]

## System Info
- OS: Windows/Mac/Linux
- Browser: Chrome/Firefox/Safari
- Version: [if applicable]
```

### Feature Request Template
```markdown
## Feature Description
What you want to add

## Why It's Useful
How it helps users

## Possible Implementation
Ideas for how it could work

## Examples
Similar features in other projects
```

---

## 🔧 Essential Git Commands

### Basic Workflow
```bash
# Check status of your files
git status

# Add files to commit
git add .                 # Add all files
git add filename.txt      # Add specific file

# Commit changes
git commit -m "Your message here"

# Push to GitHub
git push origin branch-name

# Pull latest changes
git pull origin main
```

### Branch Management
```bash
# Create and switch to new branch
git checkout -b new-branch-name

# Switch between branches
git checkout main
git checkout feature-branch

# See all branches
git branch

# Delete a branch
git branch -d branch-name
```

### Keeping Your Fork Updated
```bash
# Add original repository as upstream
git remote add upstream https://github.com/ORIGINAL-OWNER/PROJECT.git

# Get latest changes
git fetch upstream

# Update your main branch
git checkout main
git merge upstream/main
git push origin main
```

---

## 🆘 Common Problems & Solutions

### "I Made a Mistake in My Commit"
```bash
# Change the last commit message
git commit --amend -m "New commit message"

# Add more files to the last commit
git add forgotten-file.txt
git commit --amend --no-edit
```

### "My Branch is Behind Main"
```bash
# Update your branch with latest main
git checkout main
git pull upstream main
git checkout your-branch
git merge main
```

### "I Have Merge Conflicts"
1. Git will mark conflicted files
2. Open the files and look for `<<<<<<<`, `=======`, `>>>>>>>`
3. Choose which code to keep
4. Remove the conflict markers
5. Save the file
6. `git add .` and `git commit`

### "I Accidentally Committed to Main"
```bash
# Create a new branch with your changes
git checkout -b fix-branch

# Go back to main and reset
git checkout main
git reset --hard HEAD~1

# Your changes are now on fix-branch
```

---

## 🏆 GSSoC'25 Program Details

### Point System
- **Beginner Issues**: 4 points
- **Intermediate Issues**: 7 points
- **Advanced Issues**: 10 points
- **Bonus**: Documentation, testing, mentoring

---

## 💬 Getting Help

### Before Asking Questions
1. ✅ Read the project's README
2. ✅ Search Discord for similar questions
3. ✅ Try googling the error message
4. ✅ Check if it's already answered in this wiki

### How to Ask for Help
- **Be specific**: Share exact error messages
- **Include context**: What were you trying to do?
- **Share details**: Your OS, the command you ran
- **Be patient**: Maintainers are volunteers

### Where to Get Help
- **Project Discord channel**: [Ask on our discord](https://discord.gg/YGeXSuTE)

- **#beginner-friendly**: For newcomers
- **Issue comments**: For questions about specific issues

---

## 🎯 Tips for Success

### For Beginners
- Start with documentation fixes or simple bugs
- Don't be afraid to ask questions
- Focus on learning, not just completing tasks
- Read other people's code and PRs
- Be patient with yourself

### For Everyone
- **Quality over quantity**: Make meaningful contributions
- **Communicate clearly**: Keep maintainers updated
- **Be respectful**: Remember everyone is learning
- **Stay organized**: Don't take on too much at once
- **Have fun**: Enjoy building cool things!

---


### Useful Commands Cheat Sheet
```bash
# Basic Git workflow
git status                    # Check file status
git add .                     # Stage all changes
git commit -m "message"       # Commit with message
git push origin branch-name   # Push to GitHub

# Branch operations
git checkout -b new-branch    # Create new branch
git checkout main             # Switch to main
git branch                    # List branches

# Keep fork updated
git remote add upstream URL   # Add upstream
git fetch upstream           # Get latest changes
git merge upstream/main      # Merge into your branch

---

## ❓ Frequently Asked Questions

**Q: Can I work on multiple issues at once?**
A: No, you can only be assigned one issue at a time. Finish your current work before taking on more.

**Q: What if I can't finish an issue?**
A: Comment on the issue explaining your situation. The maintainer can reassign it to someone else.

**Q: How long do I have to complete an issue?**
A: Usually 7-10 days, but check with the maintainer. Communicate if you need more time.

**Q: Can I contribute if I'm a complete beginner?**
A: Absolutely! Start with documentation or simple bug fixes. Everyone was a beginner once.

**Q: What if my PR gets rejected?**
A: This is normal! Read the feedback, make improvements, and resubmit. It's part of learning.

**Q: How do I find projects in my preferred language?**
A: Check the project list in Discord, or look for language-specific labels on GitHub.

---

**🎉 Ready to start contributing? Jump in and make your first contribution today!**

*Remember: Every expert was once a beginner. Don't be afraid to start small and learn as you go. The open source community is here to help you succeed!*

---

**📞 Need Help?** 
- Discord: [Join our server for real-time support](https://discord.gg/YGeXSuTE)

- GitHub: Open an issue in the program repository

