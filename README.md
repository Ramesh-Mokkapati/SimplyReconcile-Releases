# Simply Reconcile

**Two-way and three-way comparison and merging of files and folders for Windows.** Files are shown side by side,
changed blocks are tinted, the characters that changed are highlighted, and each block is joined to its counterpart
with a curved link. Merge with one click, with an automatic three-way merge, with the AI-assisted Auto-Merge chat, or
by editing in place.

## Download

**The first release is not published yet.** Downloads will appear here and on the
[releases page](https://github.com/Ramesh-Mokkapati/SimplyReconcile-Releases/releases).

**Needs:** Windows 10 or 11, 64-bit. The portable zip also needs the
[Microsoft Visual C++ 2015-2022 Redistributable (x64)](https://aka.ms/vs/17/release/vc_redist.x64.exe).

## What it does

- **Text:** two-way and three-way comparison, automatic merge, editing with undo/redo, comparison rules, syntax
  highlighting, bookmarks and comments.
- **Auto-Merge assistant (AI):** a chat that merges every change the engine can, then asks an AI model to resolve
  only the conflicts, as one edit you can undo. Ask it questions about the differences, or tell it to keep one side.
- **Your choice of model:** Simply AI, Ollama or LM Studio on your PC; or GitHub Copilot, Claude, ChatGPT, OpenAI and
  Gemini. Cloud models receive the text being merged or asked about. Always review what a model changed.
- **Simply AI:** the setup installs it for models on your PC. Then download a model in Simply AI Manager; for
  merging, **Qwen2.5-Coder 7B** (about 4.7 GB) is a good one if your PC can run it.
- **Cloud models are off until you allow them.** Simply Reconcile asks once when it finds a signed-in service, and
  Options > AI Models has a *Sign In* button for installed clients.
- **Folders and archives:** compare two or three folder trees, or zip and tar archives, and synchronize folders.
- **Other files:** Word, Excel, PowerPoint, OpenDocument and RTF by their text, binary files, images and patches.
- **Review:** HTML, XML and unified diff reports, printing, and single-file comparison archives.
- **Command line:** `SimplyReconcileCli.exe` runs the same engine from scripts and build pipelines.

## What gets installed

| | Simply Reconcile | Simply AI |
| --- | --- | --- |
| What it is | The compare and merge application, with its command-line tool and help | A separate application that runs AI models on your PC (Chat, Manager and a local service) |
| Where | `C:\Program Files\Simply Reconcile` | `C:\Program Files\Simply AI` |
| Shortcuts | Start menu | Start menu, and Simply AI Chat on the desktop |
| Comes with | The setup and the portable zip | The setup only, downloaded from [SimplyAI-Releases](https://github.com/Ramesh-Mokkapati/SimplyAI-Releases/releases/latest) while it runs |
| Removing it | Windows Settings > Apps. Your settings are kept. | Separately, in Windows Settings > Apps. It stays when you remove Simply Reconcile. |

The setup always adds Simply AI if it is missing; there is no option to leave it out. AI models are **not** included:
you choose and download them yourself, and they can be several gigabytes. Neither program is code-signed yet.

## Installing

Once the first release is out: run the setup (it needs administrator rights and an internet connection for Simply
AI), then start **Simply Reconcile** and press **F1** for help. Windows may show *Windows protected your PC*; click
**More info**, then **Run anyway**.
