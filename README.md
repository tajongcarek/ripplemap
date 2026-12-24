# 🗺️ ripplemap - See Every Repo Your Change Touches

[![Download ripplemap](https://img.shields.io/badge/Download%20ripplemap-Get%20the%20Latest%20Release-7B3FE4?style=for-the-badge&logo=github&logoColor=white)](https://github.com/tajongcarek/ripplemap/releases)

ripplemap is a small, friendly tool that answers one question: when you change something in one project, which other projects are going to feel it?

It reads the files your team already has — Dockerfiles, Terraform files, GitHub Actions workflows, npm package files, and Docker Compose files — and draws a map of how everything connects. There is nothing to configure. No setup files, no accounts, no servers, no cloud bills. You point it at a folder and it tells you what it found.

This guide is written for everyone, not just programmers. If you can download a file and double-click it, you can use ripplemap.

---

## 📦 What ripplemap Does

Most organizations have dozens or hundreds of separate pieces of software stored in the same place. A shared helper library. A service that talks to a database. A deployment script. An infrastructure folder that defines cloud resources. All of these can quietly depend on each other.

That is fine until the day someone edits one small file and three unrelated systems break a week later.

ripplemap builds a picture of those hidden connections. It looks at the files that already describe your projects and works out which projects reference which others. Then, when you want to know the blast radius of a change, you ask ripplemap and it shows you the full ripple — hence the name.

Think of it like a family tree for your projects, except it is automatically generated and always accurate.

---

## ✨ Why You Will Like It

**Zero configuration.** There is no long setup process. ripplemap reads the files that are already in your projects, using the same information your build systems and deployment pipelines rely on. You do not need to write a description of your architecture by hand.

**It speaks your existing language.** If your team uses containers, ripplemap understands them. If your team uses cloud infrastructure definitions, ripplemap understands those too. If your automation lives in GitHub Actions, ripplemap follows those paths. You do not need to adopt a new tool or change how you work.

**It works on one laptop, offline.** No data ever leaves your machine. Nothing is uploaded anywhere. You can run it on a plane.

**It scales from small to large.** A folder with three projects is fine. A folder with three hundred projects is also fine. The same command works either way.

**It is fast.** Because it only reads descriptive files and never builds or runs anything, a scan of a typical collection of projects finishes in seconds.

---

## 🚀 Getting Started

Getting ripplemap onto your Windows computer takes a minute.

**Step 1 — Open the download page.**

Visit this link to download the application:

**➡️ [https://github.com/tajongcarek/ripplemap/releases](https://github.com/tajongcarek/ripplemap/releases)**

**Step 2 — Pick the newest release.**

The page you land on lists releases in date order, newest at the top. Look for the item at the very top of the list. Its heading will show a version number, something like `v1.2.0`. That is the one you want.

**Step 3 — Choose the file for Windows.**

Under the newest release heading you will see a section called **Assets**. It contains the downloadable files. Click the one whose name ends in `.zip` and mentions Windows. Your browser will begin downloading immediately.

**Step 4 — Save the file somewhere you can find it.**

By default, downloads land in your **Downloads** folder. Remember where you saved it.

**Step 5 — Continue to the setup section below.**

The next section walks you through extracting and running what you just downloaded.

---

## 🖥️ First Run Walkthrough

This section continues directly from the download steps above. Follow along and you will have your first map in about two minutes.

**Extract the archive.** Open your **Downloads** folder and find the `.zip` file you just saved. Right-click it and choose **Extract All…**, then confirm the destination. Windows will create a new folder next to the archive with the extracted contents inside. Open that new folder.

**Look at what is inside.** You will see an application file and a few supporting documents. You do not need to open any of the supporting documents to get started, though the file named `README` is worth a read later.

**Open a terminal window in the right place.** While you are inside the extracted folder, click the address bar at the top of the File Explorer window, type `powershell`, and press Enter. A dark window will appear that is already pointed at the correct folder. This window is where you type the short commands that tell ripplemap what to do.

**Ask ripplemap to scan a folder.** Type the name of the application followed by the word `scan` and then the path to the folder you want to inspect. For example, if your projects live in a folder called `Projects` in your user directory, type:

```
ripplemap scan "%USERPROFILE%\Projects"
```

**Press Enter.** ripplemap will read the files it recognises and print a summary of what it found. The first run is the slowest, because it has nothing cached, but even that usually takes only a few seconds.

**Review the output.** The summary lists each project it discovered, the files it used as evidence, and the links it drew between them. If a project appears that you did not expect, that is normal — ripplemap finds things people forgot were connected.

**Save the map for later.** To keep the results, add `--save` to the end of the command and ripplemap will write the map to a file in the current folder so you can open it again without rescanning.

---

## 🔍 What It Looks At

ripplemap does not need you to tell it anything, because it relies on files that already describe relationships between projects. It understands these sources out of the box:

**🐳 Dockerfiles.** Which base images are used, which folders are copied into the image, and which build steps reach outside the project to borrow something from a neighbour.

**🌩️ Terraform files.** Which modules are referenced, where the module sources point, and which reusable pieces of infrastructure get pulled into which deployment.

**⚙️ GitHub Actions workflows.** Which reusable workflows are called, which composite actions are shared, and which repository paths a pipeline depends on.

**📦 npm package files.** Which internal packages are listed as dependencies, including workspace references and version file links.

**🧩 Docker Compose files.** Which services are described together, which images are built locally, and which shared configuration files are loaded.

If a project uses none of these, ripplemap simply skips it. Nothing breaks and nothing is reported as an error.

---

## 📊 Reading the Map

After a scan you get a plain-language list of connections. Each line shows where the relationship starts and where it points. Read it as a sentence: **this project depends on that one**.

There are two directions you can ask about:

**What does this project need?** — useful when you are about to change something and want to know if it can safely be altered. If nobody points at it, you can move freely.

**Who depends on this project?** — useful when you are about to change something and want to know who will be affected. This is the ripple effect, and it is the reason ripplemap exists.

Most people run the second question before merging a change into a shared component. If the answer is one item, the conversation is short. If the answer is forty items, you have just saved your team a very bad week.

---

## 🧰 Everyday Use Cases

**Before touching a shared library.** Ask who depends on it. Line up the right reviewers and the right tests.

**Planning a large refactor.** Scan once at the start and once at the end. If the map did not change, nobody accidentally introduced a new coupling.

**Onboarding a new team member.** A single scan produces a readable overview of how the pieces fit together, which is far more useful than a stale diagram from three years ago.

**Reviewing an automation change.** Because pipelines are one of the sources ripplemap reads, changes to shared workflow files surface their full reach.

**Checking for surprises after a merger.** Combine two folders, scan, and see what now points where.

---

## ⚙️ Optional Settings

The defaults are designed to be right, so you can ignore all of this until you want it.

**Ignore folders.** If your scan picks up a folder you do not care about, you can exclude it so the map stays focused.

**Limit how deep it looks.** On very large collections you can restrict the scan to a set number of folder levels.

**Write results to a file.** Saved maps are plain text and easy to attach to a ticket, paste into a chat message, or diff against an older map.

---

## 🩺 Common Questions

**Do I need to install anything else first?** No. Everything you need is inside the download.

**Do I need an account?** No. There is no sign-up, no login, and no licence key.

**Does it send anything over the internet?** No. ripplemap works entirely on your own computer.

**What if my scan finds nothing?** That usually means the folder you pointed at does not contain any of the recognised file types. Try pointing at a parent folder that holds several projects together.

**Can it change my files?** No. It only reads. The only thing it ever writes is a map file, and only when you ask it to.

---

## 🔄 Keeping It Up To Date

New versions appear on the same download page linked above. To update, visit the page again, download the newest release, and repeat the extraction and first-run steps. Nothing is stored in the old folder that you need to preserve, so replacing it is safe.

---

## 🤝 Getting Help and Sharing Feedback

If something does not work as expected, the download page is the place to start — each release lists what changed. If you still need help, open an issue on the repository and describe what you ran and what you saw. Clear, specific reports get answered fastest.

Ideas for new file types or new ways to read the map are always welcome. The project is built for the people who use it.

---

## 📜 License and Credits

ripplemap is open source. The terms are included in the repository. It exists because understanding how projects connect should not require a consultant, a spreadsheet, or a three-hour meeting.

---

Keywords: cli, dependency-graph, developer-tools, devops, docker, github-actions, monorepo, platform-engineering, terraform, typescript