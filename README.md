<p align="center">
  <img src="docs/repoark.jpg" alt="Repoark: the private server for your code and AI models" width="900">
</p>

<h1 align="center">Repoark</h1>

<p align="center">
  <b>The private server for your code and AI models.</b><br>
  It runs on your own network, works with no internet, opens only with a physical security key,<br>
  and uses post-quantum security at NIST Level 5.
</p>

<p align="center">
  <a href="https://github.com/aiprojects2060/Repoark/releases/latest"><b>Download Repoark for Windows</b></a> · <a href="https://repoark-website.vercel.app"><b>Website</b></a>
</p>

---

## What Repoark is

Repoark is one program that gives a team its own Git server, its own AI model library and its own AI assistant. Everything runs on a computer that you control. Repoark has no cloud server, no account with us and no subscription.

All data is in one folder, the vault: the repositories, the mirrors, the AI models, the database and the search index. You can keep the vault on an internal disk or an external drive, and you can move it to another drive at any time.

## Features

### Code
- **Git hosting.** Push, pull, branches, merge requests, issues, releases and file edit in the browser.
- **Signed commits.** Repoark signs its own commits and checks the signature of each commit. The commit list shows Verified, Signed by another person, Bad signature and Unknown key.
- **Mirrors that work offline.** Repoark copies GitHub accounts, releases, issues and package lists into the vault. When the internet is off, the team keeps working. When it comes back, the mirrors catch up by themselves.
- **Connect GitHub.** Connect a GitHub account with one click. Repoark mirrors each account and can copy repositories, issues, merge requests and releases back to GitHub when an Owner approves it.

### AI
- **AI model library.** Keep open models from Hugging Face, Ollama, ModelScope, Kaggle, GitHub releases, a direct link or a USB drive.
- **Hugging Face as complete sets.** Search all of Hugging Face live, or a saved catalogue with no internet. Repoark marks the size that fits this computer and downloads every file that the size needs, with a SHA-256 check of each file.
- **Model scanner.** An offline scanner checks each download, upload and USB import for code that runs on load, bad headers and unsafe paths. A warning never blocks your work.
- **AI chat and code review.** Models run on your own server. Each answer and each merge-request review shows its sources and its reasoning. A memory check stops a model that is too large for the computer, so the computer never freezes.
- **Search.** The AI assistant uses a Qdrant index of your code and documents.

### AI apps, with a person in charge
Connect your AI coding apps to Repoark: **iMcode**, Claude Code, Claude desktop, Cursor, VS Code (Copilot), OpenAI Codex, Gemini CLI, Windsurf, Cline, Zed, LM Studio and any MCP app. Each app gets the same tools and skills: search, read, commit, merge requests and copy to GitHub.

An Owner chooses for each tool: ask each time, allow, or off. A commit to the default branch, a merge, a deleted branch, a commit with a possible secret and each copy to GitHub always wait for a person, who approves with a touch of the security key.

**Add Repoark to Claude:**

1. In Claude, open **Customize** › **Plugins** › **Add** › **Add marketplace** and type `aiprojects2060/repoark-plugin`.
2. Press **Install** next to Repoark.
3. Start Repoark, then press **Connect** in Claude. Repoark opens in your browser.
4. Choose what Claude can do and press **Authorise**.

The [plugin](https://github.com/aiprojects2060/repoark-plugin) holds settings and skills only, with no program and no key. Each person makes their own connection to their own Repoark. Connect needs Repoark 1.1.0 or later.

### Devices
- **Every computer on the network** uses Repoark in the browser, or with the desktop app in client mode through a sealed post-quantum tunnel.
- **Android phones** use Repoark on the network, or keep a synced copy.

## Security

Repoark uses the strongest methods that are available today. Each method is a name in a signed crypto policy that an Owner can see and change.

| Job | Methods |
| --- | --- |
| Sign-in | Physical FIDO2 security keys only. No passwords and no recovery codes exist. |
| Vault unlock | The Owner security key unlocks the vault key. A restart locks the vault. |
| Data at rest | AES-256-GCM. File keys come from the 256-bit vault key with HKDF-SHA3-512. |
| Network | A sealed tunnel on one port: Classic McEliece, ML-KEM-1024 and FrodoKEM-1344 keys, AES-256-GCM. No TLS, no SSH. |
| Signatures | ML-DSA-87 and SLH-DSA-SHAKE-256s together. Both must verify. |
| Integrity | A SHA3-512 trust log of every action, append-only, with signed checkpoints. |

All methods are post-quantum at NIST Level 5, the highest level. Repoark uses no elliptic curves. The only curve is inside the FIDO2 security key itself, which is a limit of the hardware.

## Download and start

1. Download `Repoark-Portable-1.1.0.exe` from the [latest release](https://github.com/aiprojects2060/Repoark/releases/latest).
2. Start the file and choose a folder. An external drive works too.
3. The file unpacks and checks each file, then starts Repoark in your browser.
4. Add your security key, or choose "Start without a key, add it later".
5. Make join links for your team. Each person signs in with their own key.

The portable version writes nothing to Windows. The app settings, the window data and the temporary files stay in the folder that you chose. Git, the AI runner and the search index are inside, so you install nothing else.

## Requirements

- Windows 10 or 11, 64-bit, for the server computer.
- A FIDO2 security key for each person (for example a YubiKey). You can start without one and add it later.
- For AI models: memory for the model that you want to run. Repoark tells you before the load if a model fits.

## Verify the download

Each release lists the SHA-256 of the file. In PowerShell:

```powershell
Get-FileHash .\Repoark-Portable-1.1.0.exe -Algorithm SHA256
```

The result must be the same as the value in the release notes.

## Source code

Repoark is proprietary software. This repository holds the releases and the documentation. The source code is not public.

© 2026 Repoark. All rights reserved.
