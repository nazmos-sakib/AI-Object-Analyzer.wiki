
You will have **3 repos on GitHub**:

1. `android-app` → Android project
2. `flask-server` → backend
3. `AI-Object-Analyzer` → combined repo (with submodules)

---

# ✅ Step-by-Step (Correct Workflow)

## 🟢 STEP 1 — Push your existing projects FIRST

On each PC:

### Android PC:

```bash
cd your-android-project
git init   # if not already
git remote add origin https://github.com/your/android-app.git
git add .
git commit -m "Initial Android project"
git push -u origin main
```

---

### Flask PC:

```bash
cd your-flask-project
git init
git remote add origin https://github.com/your/flask-server.git
git add .
git commit -m "Initial Flask project"
git push -u origin main
```

---

## 🟢 STEP 2 — Create the MAIN repo

On either PC:

```bash
mkdir AI-Object-Analyzer
cd AI-Object-Analyzer
git init
git remote add origin https://github.com/your/my-project.git
```

---

## 🟢 STEP 3 — Add submodules (THIS IS THE KEY STEP)

```bash
git submodule add https://github.com/your/android-app.git android-app
git submodule add https://github.com/your/flask-server.git flask-server
```

👉 This clones both repos into folders

---

## 🟢 STEP 4 — Commit main repo

```bash
git add .
git commit -m "Added android and flask as submodules"
git push -u origin main
```

---

# 💻 How You Work After This

## 🔵 On a new machine:

```bash
git clone https://github.com/your/my-project.git
cd my-project
git submodule update --init --recursive
```

---

## 🟢 Working on Android:

```bash
cd android-app
git pull
# do work
git add .
git commit -m "update android"
git push
```

---

## 🔵 Working on Flask:

```bash
cd flask-server
git pull
# do work
git add .
git commit -m "update backend"
git push
```

---

## 🟡 IMPORTANT (Most People Forget This)

After updating a submodule, go back to main repo:

```bash
cd ..
git add android-app
git commit -m "Update android submodule pointer"
git push
```

👉 Otherwise main repo won’t reflect latest version

---

# ⚠️ Common Mistakes

❌ Adding submodule before pushing original repos
❌ Forgetting `git submodule update --init`
❌ Not committing submodule changes in main repo
❌ Editing files from main repo root instead of inside submodule

---
# 🔄 If You Want Latest Submodule Automatically

Instead of locking to a commit:

```bash
git submodule update --remote
```

👉 This pulls latest from submodule repo

---

# ⚠️ Common Mistake

❌ You update submodule
❌ You push submodule
❌ BUT you forget:

```bash
git add android-app
git commit
```

👉 Result: other machines don’t see update

---

# 🔁 Full Workflow Summary

## On Android PC:

```bash
cd android-app
git pull
# work
git commit -m "update"
git push

cd ..
git add android-app
git commit -m "update submodule pointer"
git push
```

---

## On Flask PC:

```bash
git pull
git submodule update --init --recursive
```

---

# 🧠 Mental Model

Think of submodule like:

> “main repo stores a *bookmark* to a specific version of android-app”

You must update the bookmark manually.

---

# 🔥 Pro Tip (Less Friction)

If this feels annoying…

👉 That’s why many developers avoid submodules unless necessary 😅

---

# ✅ Final Answer

To update/pull submodule:

✔ After updating → commit it in main repo
✔ On other machine → run:

```bash
git submodule update --init --recursive
```
