# Fawry Internship - Week 1: Git Task


## 📌 Task Overview

This task demonstrates core Git concepts including:
- Branching
- Commits
- Reset (hard)
- Reflog
- Commit history view

---

## Steps Implementation

---

### 1. Initialize Repository

```bash
git init --initial-branch=alpha
````

* Initialize a new Git repository
* Set default branch to `alpha`

---

### 2. Create README and Initial Commit

```bash
git add README.md
git commit -m "initial-commit"
```

* Add README file to staging area
* Create the first commit in the repository

---

### 3. Create and Switch to `develop` Branch

```bash
git checkout -b develop
```

* Create a new branch called `develop`
* Switch working context to it
---

### 4. Create `file1.txt` and First Commit

```bash
git add file1.txt
git commit -m "first-commit"
```

* Add first file
* Commit changes as `first-commit`
---

### 5. Create `file2.txt` and Second Commit

```bash
git add file2.txt
git commit -m "second-commit"
```

* Add second file
* Commit changes as `second-commit`
---

### 6. View Commit History

```bash
git log --oneline
```

* Display commit history

Screenshot 1

<td><img src="Screenshots/Screenshot(1).png"  width="100%"/></td>

---

### 7. View Reflog History

```bash
git reflog
```

* Show all HEAD movements

Screenshot 2

<td><img src="Screenshots/Screenshot(2).png"  width="100%"/></td>

---

### 8. Undo Last Commit (Reset Hard) and view reflog.

```bash
git reset --hard HEAD~1

git reflog
```

* Move back to previous commit
* Remove latest commit from working history
* Display reflog

Screenshot 3

<td><img src="Screenshots/Screenshot(3).png"  width="100%"/></td>

---

### 9. Restore Lost Commit Using Reflog

```bash
git reset --hard HEAD@{1}

git reflog
```

* Recover the lost commit using reflog history
* Display reflog

Screenshot 4

<td><img src="Screenshots/Screenshot(4).png"  width="100%"/></td>

---


### 10. Switch to alpha branch

```bash
git switch alpha
```
---

### 11. Create `file3.txt` and third commit

```bash
git add file3.txt

git commit -m "third-commit"
```
---

### 12. Switch to develop branch and create file `file4.txt` and fourth commit

```bash
git switch develop

git add file4.txt 

git commit -m "fourth-commit"
```
---

### 13. Switch to alpha branch and display Commit history

```bash
git switch alpha

git log --oneline --decorate --all --graph
```

Screenshot 5

<td><img src="Screenshots/Screenshot(5).png"  width="100%"/></td>

---

### 14. Merge develop branch on alpha branch using rebase and view the commit history

```bash
git rebase develop

git log --oneline --decorate --all --graph
```

Screenshot 6

<td><img src="Screenshots/Screenshot(6).png"  width="100%"/></td>


---
