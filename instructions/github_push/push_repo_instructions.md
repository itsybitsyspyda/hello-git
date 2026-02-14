#Github Push Instructions

# GitHub Push Instructions

## 1. Ensure Git is configured
```bash
git config --global user.name "itsybitsyspyda"
git config --global user.email "kimathicodes@gmail.com"

##2. Make sure you have a commit
git add .
git commit -m "Initial commit"

##3. Set the main branch
git branch -M main

##4. Add the GitHub remote
git remote add origin git@github.com:itsybitsyspyda/hello-git.git

##5. Push your code
git push -u origin main


