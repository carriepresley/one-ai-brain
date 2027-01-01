# Keep your brain on your computer

Choose one option below. Include your folder in a regular private backup.

## Local folder

A good starting point if you prefer working with ordinary files.

1. Open File Explorer on Windows or Finder on Mac.
2. Open a location you'll remember, such as Documents.
3. Create a new folder called `brain`.

Your folder might look like this.

```text
Documents/
  brain/
```

If you want everything stored locally, check whether your chosen location already syncs with OneDrive, iCloud or another cloud service.

Continue to [Step 2. Add the template](../README.md#step-2-add-the-template).

## Local AI tools

Choose this if you'd like a desktop or command-line AI tool to work with your files directly.

1. Create a private folder called `brain` on your computer.
2. Choose a tool from the [AI-specific instructions](../CONNECTIONS.md#choose-your-ai).
3. Follow the tool's official installation instructions.
4. Open `brain` as the working folder or workspace.
5. Check which folders the tool can read and which changes require approval.

For a command-line tool, open a terminal in your folder before starting it.

On macOS or Linux, for example:

```bash
cd ~/Documents/brain
```

In Windows PowerShell:

```powershell
Set-Location "$HOME\Documents\brain"
```

Adjust the location to match your setup.

Opening a folder doesn't automatically restrict a tool's permissions to that folder. Check its access settings too.

### Optional MCP access

A [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) filesystem server can connect compatible AI apps to selected local files.

Use a trusted implementation, limit access to the folders you need and start with read-only access when possible.

Continue to [Step 2. Add the template](../README.md#step-2-add-the-template).

## Always-on home computer

Useful if you want to reach your notes while away from home or when your laptop is closed.

One approach is to use a private VPN together with a remote desktop tool.

### Set it up

1. Choose a home computer you can leave running, updated and backed up.
2. Create a private `brain` folder on that computer.
3. Install a private remote-access tool on the home computer and the device you'll use remotely.
4. Connect both devices to your private network.
5. Set up a remote desktop tool compatible with the home computer.
6. Restrict remote access to your private network and authorized accounts.

Use strong authentication and enable multifactor authentication where available. Keep remote desktop ports closed to the public internet.

### Check your access

From another device, connect through your private network and open the home computer's desktop.

Create a temporary text file inside `brain`. Check that it appears on the home computer, then remove it.

You can run your AI tools on that computer or copy relevant notes into a chat. Keep the home computer's folder as your main copy.

Continue to [Step 2. Add the template](../README.md#step-2-add-the-template).
