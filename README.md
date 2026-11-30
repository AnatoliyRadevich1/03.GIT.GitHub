## Task1
## Task 1
> Created repository https://github.com/AnatoliyRadevich1/03.GIT.GitHub
```bash
cd /home/user/
sudo mkdir 03.Git.GitHub
cd 03.Git.GitHub
sudo touch hello.js
```
> Write code console.log("Hello, GitHub Actions!");

```bash
sudo mkdir -p .github/workflows/
cd .github/workflows/
sudo touch hello.yml
sudo nano hello.yml
```
> Write code to hello.yml
> Used https://github.com/actions/upload-artifact/tree/main for building yaml-code

```yaml
name: Run Hello Script

on:
  push:
    branches:
      - main

jobs:
  run-script:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository code
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: Run hello.js
        run: node hello.js
```
> hello.yml was filled in info

```bash
cd /home/user/03.Git.GitHub
sudo git init
sudo chown -R $USER:$USER ~/03.Git.GitHub
git branch -M main
git add .
git commit -m "Added script-file hello.js and GitHub Actions workflow"
git remote add origin https://github.com/AnatoliyRadevich1/03.GIT.GitHub
git pull origin main --allow-unrelated-histories --no-rebase
```
> *Ctrl+O* and *Ctrl+X*
```bash
git push -u origin main
``` 
> Opened https://github.com/AnatoliyRadevich1/03.GIT.GitHub
> Tab "Actions" (on the top of repository)
> I don't see my 
> Work on mistakes ()
```bash
cd ~/03.Git.GitHub
mkdir -p .github/workflows
mv .github.workflows/hello.yml .github/workflows/hello.yml
rmdir .github.workflows
git add -A
git commit -m "Move hello.yml to .github/workflows"
git push origin main
```
> End of work on mistakes

> Opened https://github.com/AnatoliyRadevich1/03.GIT.GitHub
> Tab "Actions" (on the top of repository)
> Select my commit ("Move hello.yml to .github/workflows") run-script -> Run hello.js -> visible text "Hello, GitHub Actions!"


