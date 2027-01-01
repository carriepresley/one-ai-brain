# Connecting your AI tools

Haven't made your folder yet? [Start with Step 1](README.md#step-1-create-your-folder).

You can use different methods for different AIs. Claude might read your folder directly while you paste notes into Grok.

Available connections and editing permissions vary by app, account, plan and region. The options below are things to check in your own setup.

## The manual method

This is the easiest place to start with any AI.

1. Open `OPEN.md` and any other notes relevant to today's conversation.
2. Copy the text into your chat or attach the files using the attachment button.
3. Paste your [brain instructions](PROMPTS.md#give-an-ai-your-brain-instructions).
4. At the end, ask for [suggested updates](PROMPTS.md#end-of-chat-update).
5. Review the suggestions and save them in your original folder.

An uploaded file is a snapshot. Share a fresh copy after changing the original.

## Choose your AI

Use the manual method above or explore the options for your AI below.

## ChatGPT

- **Gather notes** — Check saved memories, custom instructions, projects and useful chats.
- **Projects** — Look for project instructions and file uploads. Add the notes you use regularly.
- **Cloud storage** — Check the available apps or storage connections for your provider.
- **Local files** — In Codex, open your `brain` folder or private repo checkout and review file permissions.

Access you grant to Codex may differ from what a regular ChatGPT conversation can use.

## Claude

- **Gather notes** — Check project instructions, project files, memory settings and older chats.
- **Projects** — Add relevant files and save your brain instructions in the project's instructions.
- **Cloud storage** — Look for your storage provider among the available connectors.
- **Local files** — Start Claude Code in your `brain` folder. In Claude desktop, check available extensions and local file connections.

## Grok

- **Gather notes** — Check personalization settings, saved preferences and useful conversations.
- **Start a chat** — Paste `OPEN.md` and ask Grok to summarize your current priorities. Add other notes as needed.
- **Files** — Look for an attachment button and try uploading a Markdown file.
- **Direct access** — Check settings for storage connections. Use the tests below before relying on one.

For a simple routine, ask Grok for a revised `OPEN.md` at the end of each session and save it yourself.

## Gemini

- **Gather notes** — Check saved information, instructions, Gems and useful chats.
- **Google Drive** — Look for a Google Drive connection. Ask Gemini to find `OPEN.md` and quote a line from it.
- **Local files** — Start Gemini CLI in your `brain` folder or private repo checkout and review its approval settings.

If Gemini finds the file but can't read the Markdown, paste the contents into the chat.

## Copilot

First, check which Copilot you're using.

### Microsoft Copilot

Look for personalization settings, saved instructions and useful chats.

Check the attachment menu and available OneDrive or Microsoft storage connections. Use approved accounts and storage for workplace notes.

### GitHub Copilot in VS Code

1. Choose **File → Open Folder** and select `brain`.
2. Open Copilot Chat.
3. Add `OPEN.md` as file context using the chat's context controls.
4. Review proposed edits before accepting them.

If you're using Git, remember to [commit and push approved changes](paths/cloud.md#save-future-changes).

## Test your connection

Run these tests for each AI with direct file access. A tool may be able to read a file without being able to edit it.

### Read test

Add a temporary line to `OPEN.md` yourself.

```markdown
Connection test: green notebook 482
```

Save the file and let any cloud sync or Git update finish.

Ask the AI:

```text
Read OPEN.md from my brain folder.

What does the connection test line say?

If you can't access the file, tell me.
```

Check the answer against your original file.

Change the test line and ask again without uploading another copy. This tells you whether the AI can see updates.

### Write test

Ask the AI:

```text
Add this line to the bottom of OPEN.md:

Write-back test: successful

Make only that change. Tell me whether you saved it
or whether I need to save it myself.
```

Open the original file yourself and look for the new line.

If it's there, the AI can save changes through that connection. If you received text to paste, you'll handle updates manually.

For Git, check whether the change is still local or has been committed and pushed.

Remove both test lines when you're done.

## Troubleshooting

| Problem | What to check |
|---|---|
| Can't find the folder | Folder location and permissions |
| Finds the file but can't read it | Markdown support and read access |
| Reads an old version | Attachments, cloud sync, indexing or Git pulls |
| Can't save changes | Write permissions or manual updates |
| Creates a second copy | File location and which copy is current |
| Two AIs changed the same file | Compare and merge their edits |

When several AIs can edit a file, let one finish saving before another starts.

Continue to [Step 5. Keep it current](README.md#step-5-keep-it-current).
