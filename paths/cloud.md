# Keep your brain in the cloud

Choose one option below to create your private folder.

## Cloud folder

The easiest choice if you already use cloud storage.

| Service | Where to create `brain` | Optional desktop sync |
|---|---|---|
| Google Drive | My Drive | Google Drive for desktop |
| iCloud | iCloud Drive | iCloud Drive |
| Dropbox | Your private Dropbox folder | Dropbox desktop app |
| OneDrive | Your private OneDrive folder | OneDrive sync app |

1. Open your storage service.
2. Choose **New** or **New folder** and name the folder `brain`.
3. Open its sharing settings and check that only you have access.

For example, in Google Drive, open **My Drive → New → New folder**, enter `brain` and click **Create**.

Desktop sync lets you edit the files through Finder or File Explorer. Make them available locally if a desktop AI tool will need them.

Continue to [Step 2. Add the template](../README.md#step-2-add-the-template).

## Cloud connections

Choose this if you'd like an AI to read files directly from cloud storage.

1. Create a private `brain` folder in your chosen service.
2. Open your AI's settings and look for apps, connectors or integrations.
3. Find your storage provider and review the requested permissions.
4. Connect your account and limit access to the relevant files or folder where possible.

If the connection requests more access than you'd like, use individual uploads or paste the text.

Another option is to sync the folder to your computer and open it in a desktop AI tool.

You'll test reading and editing in Step 4.

Continue to [Step 2. Add the template](../README.md#step-2-add-the-template).

## Private GitHub repo

Choose this if you're comfortable with Git and want version history.

You'll need Git installed and a GitHub account with authentication set up.

### Create and clone the repo

1. On GitHub, create a repository called `brain`.
2. Set visibility to **Private**.
3. Leave the README, license and `.gitignore` options unchecked.
4. Create the repository and double-check its visibility.

Replace `YOUR-USERNAME` with your GitHub username.

```bash
git clone https://github.com/YOUR-USERNAME/brain.git
cd brain
```

Use this checkout as your private folder. Keep it separate from the public guide.

Continue to [Step 2. Add the template](../README.md#step-2-add-the-template). Use the commands below once you've added your files.

### Save your first version

From inside the private repo, run:

```bash
git status
git add README.md ABOUT-ME.md GOALS.md PRINCIPLES.md OPEN.md personal/notes.md work/notes.md
git diff --cached
```

Review the staged changes before committing.

```bash
git commit -m "Add brain files"
git push -u origin HEAD
```

Git keeps a history of committed content. Keep credentials and raw exports out of the repo.

### Save future changes

Pull before editing.

```bash
git pull --ff-only
```

After editing, review and stage the files you changed. For example:

```bash
git status
git diff
git add OPEN.md GOALS.md
git diff --cached
git commit -m "Update priorities and goals"
git push
```

Push before switching computers and pull on the other computer before editing. If a pull fails, review both copies and resolve the differences first.
