# Module 6: Ship It — Deploy Your App to a Live URL

## Outcome artifact
By the end of this module your finished app will be live at a real public URL — something like `your-app.netlify.app` — accessible from any device and shareable with anyone.

<!-- ASSET: diagram | Two-step flow: GitHub box (your code is stored here) with arrow to Netlify box (serves your app to the world), with a URL badge at the end showing "your-app.netlify.app" -->

## The core idea

"Deployed" means your app is running on a server somewhere in the world, not just on your computer. When you open `index.html` in your browser right now, it only works because you are on the machine where the file lives. Nobody else can see it. Deploying takes that file and puts it somewhere with a public address — a real URL anyone can visit on any device.

You have two tasks: push your project to GitHub, then connect GitHub to Netlify. GitHub stores your code. Netlify takes that code, serves it as a website, and gives you a URL. Every time you push new code to GitHub, Netlify automatically updates the live site. The entire setup takes about 10 minutes. Both services are free.

**GitHub** is where developers store code. Think of it as a cloud backup for your project — but better, because it also tracks every version. Once your project is on GitHub, you have a permanent off-computer copy. If your laptop dies, your code is safe.

**Netlify** is a hosting service — it takes your HTML, CSS, and JavaScript files and serves them as a live website. The free tier is generous: up to 100 sites, 100 GB bandwidth per month, automatic HTTPS. You will not hit any of these limits with a personal project.

The connection between GitHub and Netlify means you never have to manually re-upload files. You make changes locally, commit, push to GitHub, and Netlify automatically detects the change and updates the live site within a minute.

## Step-by-step walkthrough

### Create a GitHub account and repository

**1.** Go to `https://github.com`. If you created an account in Module 4 for the GitHub plugin, sign in. If not, click **Sign up** and create a free account.

**2.** Once signed in, click the **+** icon in the top-right corner → **New repository**.

**3.** Fill in the repository form:
- **Repository name:** `my-first-app` (or whatever you want to call it)
- **Description:** "My first vibe-coded app"
- **Visibility:** Public (Netlify's free tier works with public repos)
- Leave all other options as defaults
- Click **Create repository**

**4.** GitHub shows you a page with setup commands. You want the section labelled **"…or push an existing repository from the command line"**. It shows three commands like:
```
git remote add origin https://github.com/YourUsername/my-first-app.git
git branch -M main
git push -u origin main
```

Copy these — you will use them in the next step.

### Push your project to GitHub

**5.** Open VS Code. Press `` Ctrl+` `` to open the terminal. Navigate to your project folder if you are not already there:
```
cd my-first-app
```

**6.** Run the three commands from GitHub one at a time. Paste the first command and press Enter:
```
git remote add origin https://github.com/YourUsername/my-first-app.git
```

Then the second:
```
git branch -M main
```

Then the third:
```
git push -u origin main
```

When you run `git push`, GitHub may ask for your username and password. Enter your GitHub username, and for the password, use a personal access token (the one you created in Module 4). GitHub no longer accepts plain passwords for command-line pushes.

If you did not create a token in Module 4, create one now: GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic) → Generate new token. Tick `repo` scope. Copy and use the token as your password.

**7.** After the push completes, refresh your GitHub repository page in the browser. You should see your `index.html`, `styles.css`, `script.js`, `CLAUDE.md`, `feature-log.md`, and `fix-log.md` files listed. Your code is now on GitHub.

### Deploy to Netlify

**8.** Go to `https://netlify.com`. Click **Sign up** → choose **Sign up with GitHub**. Authorise Netlify to access your GitHub account. This is what allows Netlify to pull your code automatically.

**9.** After signing in, you will see the Netlify dashboard. Click **Add new site** → **Import an existing project**.

**10.** Click **GitHub** as your source. Netlify will show you a list of your repositories. Find `my-first-app` and click it.

**11.** Netlify shows a deployment configuration screen:
- **Branch to deploy:** `main` — leave as is
- **Build command:** leave this empty (your project has no build step — it is plain HTML/CSS/JS)
- **Publish directory:** leave as `.` or leave empty — Netlify will find `index.html` automatically

Click **Deploy site**.

**12.** Netlify deploys your site. This takes 10–30 seconds. You will see a progress indicator, then a green **Published** status.

**13.** Netlify generates a random URL for your site — something like `peaceful-hamilton-3f2a1b.netlify.app`. Click the URL to open your site in a new tab.

Your app is live. Open it on your phone. Share the link with someone. It works for everyone.

### Get a better URL

**14.** The random URL works fine but is hard to share. Give it a cleaner name:
- In the Netlify dashboard, click **Site configuration** → **Change site name**
- Type a name — e.g., `alexs-landing-page`
- Click **Save** — your site is now at `alexs-landing-page.netlify.app`

### Test the auto-deploy pipeline

**15.** Make a small change to your project locally — change one word in the bio text in `index.html`. Save it.

**16.** In VS Code terminal:
```
git add .
git commit -m "test: update bio text"
git push
```

**17.** Go back to Netlify dashboard. Within 60 seconds you will see a new "Deploy in progress" and then "Published" status. Refresh your live URL — the change is live.

This is the deploy loop: `edit → commit → push → Netlify auto-deploys`. You never need to touch Netlify manually again.

<!-- ASSET: diagram | Auto-deploy pipeline: local file change → git commit → git push → GitHub → Netlify auto-deploy trigger → live URL updated, with timeline showing ~60 seconds end-to-end -->

## Practical workflow

1. Create GitHub account (github.com) → create a new repository
2. Copy the 3 setup commands from GitHub's "push existing repository" section
3. Run all 3 commands in your project terminal
4. Go to netlify.com → sign up with GitHub → Add new site → Import from GitHub
5. Select your repository → leave Build command empty → click Deploy site
6. Wait 30 seconds → click the generated URL → confirm app is live
7. Rename site: Site configuration → Change site name → type new name → save
8. Future deploys: `git add . && git commit -m "message" && git push` → Netlify auto-deploys

## Common mistakes

**Mistake 1: Leaving the Netlify build command filled in.**
Netlify sometimes pre-fills a build command based on what it detects. For a plain HTML/CSS/JS project with no package.json, any build command will fail because there is nothing to build. Fix: delete everything from the "Build command" field before deploying. Leave it empty. Netlify will serve `index.html` directly without running any build process.

**Mistake 2: The deployed site looks broken but local looks fine.**
The most common cause: a file path that works on your computer but not on a server. For example, `<img src="C:\Users\YourName\Desktop\photo.jpg">` works locally but is invisible to anyone else. Fix: all file references must be relative paths (`./photo.jpg` or just `photo.jpg`). Claude Code only creates relative paths, so this usually happens when you manually add something. Check your `index.html` for any absolute paths (starting with `C:\` or `/Users/`).

**Mistake 3: Forgetting to push after committing.**
You commit locally (`git commit`) and check the Netlify dashboard wondering why nothing updated. Commits are local — they don't reach GitHub until you push. Fix: after committing, always run `git push`. Make it a habit: commit and push are one action, not two. The shortcut: `git add . && git commit -m "message" && git push`.

## Your turn

Go to your live Netlify URL on your phone. Your app should load — the full dark design, the buttons, the toggle, everything — exactly as it looks on your desktop browser.

If it loads correctly: you have shipped something real. The URL is yours to keep. You can share it now.

If the page loads but looks broken (layout issues on mobile), open Claude Code and ask:
```
My app looks broken on mobile — [describe the specific problem, e.g., "the buttons overflow the screen"]. 
Fix the responsive layout so it looks correct on small screens without changing the desktop design.
```

Then commit and push the fix — Netlify will auto-deploy.

## Prompt / Template / Checklist pack

### Pre-Launch Checklist

Run through this before sharing your URL with anyone.

**App behaviour:**
- [ ] Page loads at the live URL without errors
- [ ] All three buttons from Module 1 are visible and respond to hover
- [ ] Dark/light mode toggle works and saves preference
- [ ] Footer is visible with correct text
- [ ] Back to top button appears when scrolling down, disappears when scrolling up
- [ ] No placeholder text left in the bio (replace "Alex" with your real name or intended name)

**Cross-device testing:**
- [ ] Tested on desktop browser (Chrome or Firefox)
- [ ] Tested on mobile phone (open the URL on your phone)
- [ ] No obvious layout breakage on small screens

**Technical checks:**
- [ ] No console errors: press F12 → Console → no red text
- [ ] No hardcoded local file paths: no `C:\Users\...` or `/Users/...` in the HTML
- [ ] CLAUDE.md and fix-log.md are NOT linked or visible in the app (they are internal files)

**GitHub:**
- [ ] Latest version pushed to GitHub: `git push` completed successfully
- [ ] Netlify shows "Published" for the most recent deploy

**URL:**
- [ ] Site has been renamed to something readable (not the random Netlify default)
- [ ] URL copied and ready to share

---

### Deploy Troubleshooting Guide

**Problem: Netlify deploy shows "Failed" status**
Click the failed deploy → read the error log. Most common causes:
- Build command is set (and failing) — fix: clear the build command field in Site configuration → Build settings
- Missing file: `index.html` is expected in the root — confirm your root folder contains `index.html` directly (not inside a subfolder)

**Problem: Site loads but shows only a folder listing, not the app**
Netlify couldn't find `index.html`. Fix: go to Site configuration → Build settings → set Publish directory to the folder that contains `index.html`. For a flat project with no subfolders, leave it as `.` (dot).

**Problem: Site loads blank (white page)**
Press F12 → Console → look for errors. Most common: a JavaScript file failed to load because its path is wrong in the HTML. Confirm `<script src="script.js">` uses a relative path (no leading slash, no `C:\`).

**Problem: git push asks for password and rejects it**
GitHub no longer accepts account passwords for `git push`. Fix: create a personal access token (GitHub → Settings → Developer settings → Personal access tokens → Generate new token, tick `repo`) and use the token as your password when prompted.

**Problem: Changes not showing on live site after push**
1. Confirm the push succeeded: run `git push` and check for errors
2. Check Netlify dashboard: is a new deploy in progress or published?
3. Hard refresh the browser: `Ctrl+Shift+R` (Windows/Linux) or `Cmd+Shift+R` (Mac) to bypass the browser cache
