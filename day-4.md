#### Name: Rashi Balaji Kodgirwar
#### Student ID: STU-00060
#### Organization: GIR Technologies
#### Internship Domain: DevSecOps

# GIR-internship-month1

## Day 4 – GIT fundamentals

### stages of git
### Stage 1 — Working directory
The working directory is the project folder where files are created, edited, or deleted. Changes here are not automatically included in a commit.

```bash
git status
```
This command shows the current branch and the state of files.

### Stage 2 — Staging area
The staging area is where we select changes to include in the next commit.

```bash
git add filename
```
Stages one selected file.

```bash
git add .
```
Stages all changes in the current directory and its subdirectories.

```bash
git status
```
Checks which changes are staged.

### Stage 3 — Local repository (commit)
A commit records the staged changes in the local Git repository.

```bash
git commit -m "Add project files"
```

Use a meaningful message that describes the changes. To view commit history:

```bash
git log --oneline
```

### Stage 4 — Remote repository (push)
A remote repository is hosted elsewhere, for example on GitHub. In this practical, the remote was named `origin` and the branch was `main`.

```bash
git push origin main
```
This sends local commits on `main` to the remote named `origin`.

## 4. Practical — Creating and pushing `git-demo`

The following sequence documents the practical performed during the workshop. If you have already created this repository, use the commands as a record and do not repeat steps unnecessarily.

### Step 1 — Create a project folder

```bash
mkdir git-demo
cd git-demo
```

### Step 2 — Initialize Git

```bash
git init
```
This initializes a new local Git repository in the current folder.

### Step 3 — Create or add project files

For a simple example, create a README:

```bash
echo "# Git Demo" > README.md
```
During the workshop, we added project files to the `git-demo` repository.

### Step 4 — Check the working directory

```bash
git status
```
New files may appear as untracked.

### Step 5 — Stage the files

```bash
git add .
git status
```
The selected files should now appear under changes to be committed.

### Step 6 — Commit the changes

```bash
git commit -m "Initial commit"
```
This records the staged changes in the local repository.

### Step 7 — Connect the GitHub remote

Create the GitHub repository, copy its HTTPS or SSH URL, and connect it:

```bash
git remote add origin <YOUR-GITHUB-REPOSITORY-URL>
```
Replace the placeholder with your actual repository URL. Do not type the angle brackets. If `origin` is already configured, do not add it again.

Check the remote:

```bash
git remote -v
```

### Step 8 — Push to `origin main`

If your branch is already named `main`:

```bash
git push -u origin main
```

If your branch has another name and the workshop requires `main`, rename it first:

```bash
git branch -M main
git push -u origin main
```

The `-u` option sets the upstream tracking relationship for future pushes.

### Step 9 — Verify the result

```bash
git status
git log --oneline
git remote -v
```
Open your GitHub repository and confirm that the files and commit are visible.
