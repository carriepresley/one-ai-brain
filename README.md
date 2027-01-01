# One AI Brain

Keep the things your AI tools know about you in one private folder of plain-text files. Answer these three questions to choose your setup.

**Which AIs do you use?** ChatGPT, Claude, Grok, Gemini, Copilot, or several of them? There's a [connection guide for each one](CONNECTIONS.md#choose-your-ai) for when your folder is ready.


**Where would you like to keep your notes?**

- [In the cloud](paths/cloud.md): Google Drive, iCloud, Dropbox, OneDrive or a private GitHub repo.
- [On your computer](paths/local.md): a laptop, desktop or always-on home computer.

**How technical are you?** Would you prefer basic files and folders, connecting apps, or using Git and the command line? [Match your comfort level to a setup](#step-1-create-your-folder).

## How would you like to get started?

- **[Guide me with AI](PROMPTS.md#guided-setup)** — Copy this prompt into your favorite AI. It'll ask you one question at a time.
- **[I'll follow the steps myself](#step-1-create-your-folder)** — Pick your setup and follow five steps.
- **[I've got five minutes](#the-five-minute-version)** — Start with one file.

## Why I did this

I'd tell ChatGPT something, then go tell Claude, then go tell Grok. I kept reintroducing myself like a bad first date.

Now I keep my goals, preferences, projects and loose ends in one private folder called `brain`. The files are mine. I share the relevant notes with whichever AI I'm using.

The files are Markdown (`.md`), which is plain text with simple formatting like headings and lists. You can edit them without knowing how to code.

**Before collecting anything**, leave out passwords, API keys, account numbers and ID numbers. Review each AI's answers before sharing them elsewhere. Check your workplace rules before including work information.

## The five-minute version

1. Create a private folder called `brain`.
2. Open an AI chat you've found useful.
3. Paste this prompt.

   > Summarize my current priorities, unfinished tasks, decisions and next steps from this conversation. Use Markdown. Stick to confirmed information. Leave out passwords, API keys, account numbers and ID numbers.

4. Review the answer and save it as `OPEN.md` in your folder. See [how to edit the files](#how-to-edit-the-files).
5. Paste the contents into your next chat and ask, “Given these notes, what should I work on next?”

That's enough to start. You can add the other files whenever you need them.

### A quick example

Say you use ChatGPT and Claude, keep your files in Google Drive and have never written a line of code.

Create `brain` in Google Drive. Run the prompt above in ChatGPT and save the reviewed answer as `OPEN.md`.

It might look like this.

```markdown
# What's open right now

## Priorities
- [ ] Finish the outline for a gardening video.

## Waiting on
- A decision about which plants to feature.

## Next step
- Draft three possible opening scenes.
```

Paste that into Claude and ask for help with the opening scenes. When you've picked one, update `OPEN.md` in Drive. Share the updated version with ChatGPT next time.

## Step 1. Create your folder

Pick one home for your files. If you're new to this, start with a cloud folder in a service you already use or a regular folder on your computer. Follow the matching instructions, then continue to Step 2.

| Where you'd like to keep it | Comfort level | Instructions |
|---|---|---|
| Google Drive, iCloud, Dropbox or OneDrive | Beginner | [Cloud folder](paths/cloud.md#cloud-folder) |
| Cloud storage with direct AI access | Connecting apps | [Cloud connections](paths/cloud.md#cloud-connections) |
| Private GitHub repo | Git | [Private GitHub repo](paths/cloud.md#private-github-repo) |
| Laptop or desktop | Beginner | [Local folder](paths/local.md#local-folder) |
| Computer with direct AI access | Desktop tools or terminal | [Local AI tools](paths/local.md#local-ai-tools) |
| Always-on home computer | Remote access | [Home computer](paths/local.md#always-on-home-computer) |

## Step 2. Add the template

1. On this repo's GitHub page, click the green **Code** button, then **Download ZIP**.
2. Unzip the download and open `brain-template`.
3. Copy everything inside it into your private `brain` folder, including the `personal` and `work` folders.

If you're storing your files on GitHub, [save your first version](paths/cloud.md#save-your-first-version) and push updates when your files change.

Already have an `OPEN.md`? Keep yours when copying the template.

### How to edit the files

- **Windows** — Open them in Notepad. When creating a file, choose **All files** under **Save as type** so it doesn't end in `.md.txt`.
- **Mac** — Open TextEdit and choose **Format → Make Plain Text** before creating a file. Keep the `.md` extension when saving.
- **Linux** — Use a text editor like GNOME Text Editor.

Some cloud drives preview Markdown in a browser without letting you edit it. Use a synced folder or download the file, edit it and upload the updated version.

## Step 3. Collect and organize your notes

Run the [export prompt](PROMPTS.md#export-what-an-ai-knows-about-you) in each AI you use.

You can also use this shorter version:

> Write down everything you know about me that would help another AI understand my goals, preferences and current projects. Use Markdown. Separate confirmed information from guesses, and leave out passwords and account numbers.

| AI | Where to look for saved context |
|---|---|
| ChatGPT | Memory, custom instructions, projects and saved chats |
| Claude | Memory, projects and saved chats |
| Grok | Memory, personalization settings and saved chats |
| Gemini | Saved information, Gems and saved chats |
| Copilot | Memory, personalization settings and saved chats |

Those features depend on the app and account. An AI may only see the current chat and some saved context. Open important older conversations and run the prompt there too.

Save the answers separately in a private `exports` folder outside `brain`. Review them, then give your chosen AI the cleaned-up exports and the [merge prompt](PROMPTS.md#merge-your-exports).

Here's where everything goes.

| File | What to put in it |
|---|---|
| [ABOUT-ME.md](brain-template/ABOUT-ME.md) | Background and preferences |
| [GOALS.md](brain-template/GOALS.md) | What you're working toward |
| [PRINCIPLES.md](brain-template/PRINCIPLES.md) | How you make decisions |
| [OPEN.md](brain-template/OPEN.md) | Current priorities and loose ends |
| [personal/notes.md](brain-template/personal/notes.md) | Personal plans and notes |
| [work/notes.md](brain-template/work/notes.md) | Approved work information |

Check the results, resolve any disagreements and save each section in its matching file. Leave anything you don't need blank.

For help with goals and principles, see [AI Goals and Systems](https://github.com/carriepresley/ai-goals-and-systems).

## Step 4. Use your notes with each AI

Follow [Connecting your AI tools](CONNECTIONS.md) to choose how each AI gets your notes and test its access.

Give each AI the [brain instructions](PROMPTS.md#give-an-ai-your-brain-instructions). You can paste them into a chat or save them as standing instructions in apps that offer that option.

At the end of a conversation, ask for an [update](PROMPTS.md#end-of-chat-update) and save any changes you approve.

- Update the matching file when you finish a task, make a decision or change a goal.
- Ask the AI to read the latest version before editing. If it can't edit files, have it give you text to save yourself.

**On your phone?** Open `OPEN.md` in your cloud storage app and copy the relevant text into your AI chat.

### Keep it private

- Keep your filled-in folder out of public repos.
- Check cloud sharing permissions and limit each AI's access.
- Keep work and personal notes separate. Use approved storage and AI tools for work.
- Remember that a cloud-based AI processes whatever you send it, even when the original file lives on your laptop.

## Step 5. Keep it current

**Once a week**, open `OPEN.md`. Cross off finished tasks, add new ones and check what you're waiting on.

**Once a month**, review your goals, clear out old notes, check access permissions and make sure you have a backup.

Check in on your AI tools and subscriptions too.

- Am I still using this?
- Is there a free or open-source alternative?
- Does a tool I already have do this now?
- Is there a better fit?

The [monthly tidy-up prompt](PROMPTS.md#monthly-tidy-up) can help with both reviews.
