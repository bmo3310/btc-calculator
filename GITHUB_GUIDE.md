# Step-by-Step Guide: Upload Bitcoin Calculator to GitHub

## Prerequisites
- A GitHub account (if you don't have one, create one at https://github.com)
- Git installed on your computer (check by opening terminal/command prompt and typing `git --version`)

---

## Step 1: Prepare Your Project Files

### 1.1 Create a project folder on your computer
```bash
mkdir btc-calculator
cd btc-calculator
```

### 1.2 Download and save the HTML file
- Save the `btc_calculator.html` file I created into this folder
- You can rename it to `index.html` (this makes it easier for GitHub Pages)

### 1.3 Create a README file
Create a file named `README.md` in the same folder with content like:
```markdown
# Bitcoin Investment Calculator

A simple web-based calculator to determine how much Bitcoin you need to buy at a specific price to reach your target average cost.

## Features
- Interactive price slider
- Real-time calculations
- Input validation
- Clean, responsive interface

## How to Use
1. Enter your current average cost and BTC amount
2. Adjust the current Bitcoin price using the slider
3. Set your target average cost
4. See instantly how much BTC you need to buy

## Live Demo
[View Live Calculator](https://your-username.github.io/btc-calculator/)

## License
MIT License
```

---

## Step 2: Initialize Git Repository

Open your terminal/command prompt in the project folder and run:

```bash
# Initialize a new Git repository
git init

# Check the status
git status
```

---

## Step 3: Configure Git (First Time Only)

If this is your first time using Git, set your identity:

```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

---

## Step 4: Add Files to Git

```bash
# Add all files to staging area
git add .

# Or add files individually
git add index.html
git add README.md

# Check what's staged
git status
```

---

## Step 5: Create Your First Commit

```bash
# Commit the files with a message
git commit -m "Initial commit: Bitcoin investment calculator"
```

---

## Step 6: Create a New Repository on GitHub

### 6.1 Go to GitHub
- Open your browser and go to https://github.com
- Log in to your account

### 6.2 Create New Repository
- Click the **"+"** icon in the top right corner
- Select **"New repository"**

### 6.3 Fill in Repository Details
- **Repository name**: `btc-calculator` (or any name you prefer)
- **Description**: "Bitcoin investment calculator to calculate DCA strategy"
- **Public** or **Private**: Choose Public if you want others to see it
- **Do NOT check** "Initialize this repository with a README" (we already have one)
- Click **"Create repository"**

---

## Step 7: Connect Local Repository to GitHub

After creating the repository, GitHub will show you commands. Copy the repository URL (it looks like: `https://github.com/your-username/btc-calculator.git`)

In your terminal, run:

```bash
# Add GitHub repository as remote
git remote add origin https://github.com/your-username/btc-calculator.git

# Verify the remote was added
git remote -v
```

---

## Step 8: Push Your Code to GitHub

```bash
# Push your code to GitHub (main branch)
git branch -M main
git push -u origin main
```

**Note**: You may be asked to authenticate. You have two options:

### Option A: Personal Access Token (Recommended)
1. Go to GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)
2. Generate new token with `repo` scope
3. Use the token as your password when prompted

### Option B: GitHub CLI or SSH
- Set up SSH keys (more advanced but more convenient long-term)

---

## Step 9: Enable GitHub Pages (Optional - Makes Your Calculator Live!)

### 9.1 Go to Repository Settings
- On your GitHub repository page, click **"Settings"**

### 9.2 Enable Pages
- Scroll down to **"Pages"** in the left sidebar
- Under "Source", select **"Deploy from a branch"**
- Choose branch: **main**
- Choose folder: **/ (root)**
- Click **"Save"**

### 9.3 Access Your Live Calculator
- Wait 1-2 minutes for GitHub to build your site
- Your calculator will be live at: `https://your-username.github.io/btc-calculator/`
- If you named your HTML file `index.html`, it will load automatically
- If you kept it as `btc_calculator.html`, access it at: `https://your-username.github.io/btc-calculator/btc_calculator.html`

---

## Step 10: Making Future Updates

When you want to update your calculator:

```bash
# 1. Make changes to your files

# 2. Check what changed
git status

# 3. Add the changed files
git add .

# 4. Commit the changes
git commit -m "Description of what you changed"

# 5. Push to GitHub
git push
```

GitHub Pages will automatically update your live site within a few minutes!

---

## Quick Command Reference

```bash
# Check status
git status

# Add all files
git add .

# Commit changes
git commit -m "Your message"

# Push to GitHub
git push

# Pull latest changes
git pull

# View commit history
git log

# Create new branch
git checkout -b feature-name

# Switch branches
git checkout main
```

---

## Troubleshooting

### Problem: "Permission denied" when pushing
**Solution**: Make sure you've set up authentication (Personal Access Token or SSH)

### Problem: "Repository not found"
**Solution**: Check that your remote URL is correct with `git remote -v`

### Problem: GitHub Pages not showing my site
**Solution**: 
- Make sure your HTML file is named `index.html` or access the full path
- Wait a few minutes for GitHub to build
- Check Settings → Pages to see if there are any errors

### Problem: Changes not showing on live site
**Solution**: 
- Clear your browser cache (Ctrl+F5 or Cmd+Shift+R)
- Wait a few minutes for GitHub Pages to rebuild

---

## Next Steps

1. ✅ Share your calculator link with others
2. ✅ Add more features and push updates
3. ✅ Learn about branching for experimenting with new features
4. ✅ Explore GitHub Issues for tracking ideas
5. ✅ Add a license file (MIT is popular for open source)

---

## Additional Resources

- [GitHub Guides](https://guides.github.com/)
- [Git Documentation](https://git-scm.com/doc)
- [GitHub Pages Documentation](https://docs.github.com/en/pages)
- [Markdown Guide](https://www.markdownguide.org/)

---

**Congratulations! 🎉 Your Bitcoin calculator is now on GitHub!**
