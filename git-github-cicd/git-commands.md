# Git Essential Commands Cheat Sheet

دستورات مهم و کاربردی Git برای استفاده روزمره و کار با Repositoryها.

---

## 1. Configuration

### مشاهده تنظیمات

```bash
git config --list
```

### تنظیم نام کاربر

```bash
git config --global user.name "Your Name"
```

### تنظیم Email

```bash
git config --global user.email "you@example.com"
```

### مشاهده یک مقدار خاص

```bash
git config user.name
git config user.email
```

### تنظیم Editor پیش‌فرض

```bash
git config --global core.editor "vim"
```

---

# 2. Repository

### ساخت Repository جدید

```bash
git init
```

### Clone کردن Repository

```bash
git clone <repository-url>
```

مثال:

```bash
git clone git@github.com:user/project.git
```

### Clone کردن Branch خاص

```bash
git clone --branch <branch-name> <repository-url>
```

---

# 3. Repository Status

### مشاهده وضعیت Repository

```bash
git status
```

نسخه کوتاه‌تر:

```bash
git status -s
```

---

# 4. Staging Area

### اضافه کردن یک فایل

```bash
git add file.txt
```

### اضافه کردن چند فایل

```bash
git add file1.txt file2.txt
```

### اضافه کردن تمام تغییرات

```bash
git add .
```

یا:

```bash
git add -A
```

### خارج کردن فایل از Staging

```bash
git restore --staged file.txt
```

---

# 5. Commit

### ساخت Commit

```bash
git commit -m "commit message"
```

### Stage + Commit فایل‌های Track شده

```bash
git commit -am "commit message"
```

> فایل‌های Untracked را شامل نمی‌شود.

### تغییر آخرین Commit

```bash
git commit --amend
```

تغییر Commit بدون تغییر Message:

```bash
git commit --amend --no-edit
```

---

# 6. Viewing Changes

### تغییرات Working Directory

```bash
git diff
```

### تغییرات Staged

```bash
git diff --staged
```

یا:

```bash
git diff --cached
```

### مقایسه دو Commit

```bash
git diff <commit1> <commit2>
```

### مقایسه دو Branch

```bash
git diff main feature
```

---

# 7. Commit History

### مشاهده History

```bash
git log
```

### نمایش خلاصه

```bash
git log --oneline
```

### نمایش Graph

```bash
git log --oneline --graph --all
```

نسخه خواناتر:

```bash
git log --graph --decorate --oneline --all
```

### مشاهده Commit خاص

```bash
git show <commit>
```

مثال:

```bash
git show a3f82c1
```

---

# 8. Branch

### مشاهده Branchها

```bash
git branch
```

### مشاهده Local و Remote Branchها

```bash
git branch -a
```

### ساخت Branch

```bash
git branch feature-login
```

### رفتن روی Branch

```bash
git switch feature-login
```

روش قدیمی:

```bash
git checkout feature-login
```

### ساخت Branch و Switch همزمان

```bash
git switch -c feature-login
```

روش قدیمی:

```bash
git checkout -b feature-login
```

### تغییر نام Branch

```bash
git branch -m old-name new-name
```

### حذف Branch

```bash
git branch -d feature-login
```

Force:

```bash
git branch -D feature-login
```

---

# 9. Merge

ابتدا وارد Branch مقصد شو:

```bash
git switch main
```

سپس:

```bash
git merge feature-login
```

### لغو Merge دارای Conflict

```bash
git merge --abort
```

---

# 10. Merge Conflict

فایل Conflict شده معمولاً شامل این ساختار است:

```text
<<<<<<< HEAD

current branch

=======

incoming branch

>>>>>>> feature
```

بعد از اصلاح فایل:

```bash
git add file.txt
git commit
```

برای مشاهده فایل‌های Conflict شده:

```bash
git status
```

---

# 11. Rebase

### Rebase روی Branch دیگر

```bash
git switch feature
git rebase main
```

### ادامه Rebase بعد از حل Conflict

```bash
git add file.txt
git rebase --continue
```

### لغو Rebase

```bash
git rebase --abort
```

### Interactive Rebase

```bash
git rebase -i HEAD~3
```

کاربردهای مهم:

* squash
* reword
* edit
* drop

> روی Commitهایی که دیگران بر اساس آن‌ها کار می‌کنند Rebase نکن.

---

# 12. Remote

### مشاهده Remoteها

```bash
git remote
```

جزئیات:

```bash
git remote -v
```

### اضافه کردن Remote

```bash
git remote add origin <repository-url>
```

### مشاهده اطلاعات Remote

```bash
git remote show origin
```

### تغییر URL

```bash
git remote set-url origin <new-url>
```

### حذف Remote

```bash
git remote remove origin
```

---

# 13. Fetch / Pull / Push

### دریافت اطلاعات Remote بدون Merge

```bash
git fetch
```

Remote خاص:

```bash
git fetch origin
```

### دریافت تغییرات و ادغام

```bash
git pull
```

عملاً چیزی شبیه:

```text
fetch
  +
merge/rebase
```

### Push

```bash
git push origin main
```

### اولین Push یک Branch

```bash
git push -u origin feature-login
```

بعد از تنظیم Upstream:

```bash
git push
git pull
```

### حذف Remote Branch

```bash
git push origin --delete feature-login
```

---

# 14. Upstream

مشاهده Tracking Branchها:

```bash
git branch -vv
```

تنظیم Upstream:

```bash
git branch --set-upstream-to=origin/main main
```

معمولاً اولین Push ساده‌تر است:

```bash
git push -u origin feature-login
```

---

# 15. Undo Changes

## حذف تغییرات یک فایل از Working Directory

```bash
git restore file.txt
```

⚠️ تغییرات ذخیره‌نشده از بین می‌روند.

---

## Unstage

```bash
git restore --staged file.txt
```

تغییرات فایل باقی می‌مانند.

---

# 16. Reset

### Soft

```bash
git reset --soft HEAD~1
```

Commit حذف می‌شود ولی تغییرات Staged باقی می‌مانند.

### Mixed

```bash
git reset HEAD~1
```

یا:

```bash
git reset --mixed HEAD~1
```

Commit حذف می‌شود و تغییرات Unstaged باقی می‌مانند.

### Hard

```bash
git reset --hard HEAD~1
```

Commit و تغییرات حذف می‌شوند.

⚠️ با `--hard` با شعور و احتیاط رفتار کن. Git معمولاً اشتباهات انسان را تحمل می‌کند، ولی انسان‌ها اصرار عجیبی دارند `--hard` را بدون فکر اجرا کنند.

---

# 17. Revert

برگرداندن یک Commit با ساخت Commit جدید:

```bash
git revert <commit>
```

مثال:

```bash
git revert a3f82c1
```

برای History عمومی معمولاً امن‌تر از:

```bash
git reset
```

است.

---

# 18. Reset vs Revert

```text
reset
│
├── History را جابه‌جا می‌کند
├── مناسب Local History
└── ممکن است History را Rewrite کند


revert
│
├── Commit جدید می‌سازد
├── History را حفظ می‌کند
└── مناسب Shared/Public Branch
```

---

# 19. Stash

### ذخیره موقت تغییرات

```bash
git stash
```

### همراه Message

```bash
git stash push -m "work in progress"
```

### مشاهده Stashها

```bash
git stash list
```

### برگرداندن آخرین Stash

```bash
git stash pop
```

### Apply بدون حذف Stash

```bash
git stash apply
```

### Apply یک Stash خاص

```bash
git stash apply stash@{1}
```

### حذف Stash

```bash
git stash drop stash@{0}
```

---

# 20. Cherry-pick

آوردن یک Commit مشخص روی Branch فعلی:

```bash
git cherry-pick <commit>
```

مثال:

```bash
git cherry-pick a3f82c1
```

لغو:

```bash
git cherry-pick --abort
```

---

# 21. Tags

### مشاهده Tagها

```bash
git tag
```

### Lightweight Tag

```bash
git tag v1.0.0
```

### Annotated Tag

```bash
git tag -a v1.0.0 -m "Release v1.0.0"
```

### Push Tag

```bash
git push origin v1.0.0
```

### Push تمام Tagها

```bash
git push origin --tags
```

### حذف Local Tag

```bash
git tag -d v1.0.0
```

### حذف Remote Tag

```bash
git push origin --delete v1.0.0
```

---

# 22. Reflog

مشاهده تغییرات HEAD:

```bash
git reflog
```

مثلاً اگر اشتباهی:

```bash
git reset --hard HEAD~3
```

زدی، ممکن است Commit قبلی را در `reflog` پیدا کنی:

```bash
git reflog
```

سپس:

```bash
git reset --hard <commit>
```

`reflog` یکی از مهم‌ترین ابزارهای Recovery در Git است.

---

# 23. Blame

مشاهده اینکه هر Line توسط چه Commitی تغییر کرده:

```bash
git blame file.txt
```

برای Debugging و پیدا کردن دلیل یک تغییر مفید است، نه برای پیدا کردن انسانی که باید جلوی جمع محاکمه شود.

---

# 24. Clean

مشاهده فایل‌هایی که قرار است حذف شوند:

```bash
git clean -n
```

حذف Untracked Files:

```bash
git clean -f
```

حذف Directoryهای Untracked:

```bash
git clean -fd
```

⚠️ همیشه قبلش:

```bash
git clean -n
```

را اجرا کن.

---

# 25. .gitignore

مثال:

```gitignore
.env
*.log
node_modules/
build/
dist/
.idea/
.vscode/
```

اگر فایل قبلاً Track شده باشد، اضافه کردن آن به `.gitignore` کافی نیست:

```bash
git rm --cached file.txt
```

برای Directory:

```bash
git rm -r --cached directory/
```

---

# 26. Searching

### جستجو داخل فایل‌های Repository

```bash
git grep "password"
```

### جستجو در Commit Messageها

```bash
git log --grep="fix"
```

### پیدا کردن Commitی که یک String را اضافه/حذف کرده

```bash
git log -S "some_function"
```

---

# 27. Useful Inspection Commands

### اطلاعات Repository

```bash
git status
```

### Branch فعلی

```bash
git branch --show-current
```

### Commit فعلی

```bash
git rev-parse HEAD
```

### Root Directory پروژه

```bash
git rev-parse --show-toplevel
```

### فایل‌های Track شده

```bash
git ls-files
```

---

# 28. Daily Workflow

یک Workflow معمول:

```bash
git switch main

git pull

git switch -c feature/new-feature

# change files

git status
git diff

git add .

git diff --staged

git commit -m "feat: add new feature"

git push -u origin feature/new-feature
```

سپس:

```text
Pull Request / Merge Request
        ↓
Code Review
        ↓
CI Pipeline
        ↓
Merge
```

بعد از Merge:

```bash
git switch main
git pull
git branch -d feature/new-feature
```

---

# 29. Commands Worth Memorizing

این‌ها واقعاً ارزش حفظ کردن دارند:

```bash
git status

git add .
git commit -m "message"

git log --oneline --graph --all
git diff
git diff --staged

git switch <branch>
git switch -c <branch>

git merge <branch>
git rebase <branch>

git fetch
git pull
git push

git remote -v

git restore <file>
git restore --staged <file>

git reset
git revert <commit>

git stash
git stash pop

git cherry-pick <commit>

git tag

git reflog
```

---

# 30. Mental Model

مهم‌تر از حفظ Commandها، این Flow را بفهم:

```text
Working Directory
       │
       │ git add
       ▼
Staging Area / Index
       │
       │ git commit
       ▼
Local Repository
       │
       │ git push
       ▼
Remote Repository
```

و جهت برعکس:

```text
Remote Repository
       │
       │ git fetch
       ▼
Remote Tracking Branch
       │
       │ merge / rebase
       ▼
Local Branch
       │
       ▼
Working Directory
```

اگر این مدل را بفهمی، بخش بزرگی از رفتار Git دیگر مجموعه‌ای از Commandهای تصادفی به نظر نمی‌رسد.
