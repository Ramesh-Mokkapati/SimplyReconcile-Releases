# Simply Reconcile

**Two-way and three-way comparison and merging of files and folders for Windows.** Simply Reconcile shows
files side by side, tints the changed blocks, highlights the characters that changed inside them,
and joins each block to its counterpart with a curved link, so no blank padding lines are needed.
Merge by clicking the arrow on a block, by running an automatic three-way merge, by asking the
**Auto-Merge assistant** (a chat that merges with the engine and resolves the conflicts with an AI
model: Simply AI on this PC, GitHub Copilot, Claude, ChatGPT and others), or by editing in place. It also compares folders and archives, binary files, images, and Word, Excel, PowerPoint,
OpenDocument and RTF documents. Reports, printing and single-file comparison archives cover review
and audit.

Native Windows x64 application (C++ and MFC), with a command-line tool built on the same engine.

![Two-way comparison](https://raw.githubusercontent.com/Ramesh-Mokkapati/SimplyReconcile-Releases/main/images/two-way.png)

## Contents

- [Download](#download)
- [What gets installed](#what-gets-installed)
- [Installing](#installing)
- [Features](#features)
- [Using it](#using-it)
- [Command-line tool](#command-line-tool)
- [Known limitations](#known-limitations)

## Download

**[Download Simply Reconcile setup for Windows (64-bit)](https://github.com/Ramesh-Mokkapati/SimplyReconcile-Releases/releases/latest/download/SimplyReconcile-setup-x64.exe)**, or the
[portable zip](https://github.com/Ramesh-Mokkapati/SimplyReconcile-Releases/releases/latest/download/SimplyReconcile-win-x64.zip).

Latest version: **1.0.1**. No account is needed to download.
[All versions and release notes](https://github.com/Ramesh-Mokkapati/SimplyReconcile-Releases/releases).

**Needs:** Windows 10 or 11, 64-bit. The portable zip also needs the
[Microsoft Visual C++ 2015-2022 Redistributable (x64)](https://aka.ms/vs/17/release/vc_redist.x64.exe).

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

1. Run [the setup](https://github.com/Ramesh-Mokkapati/SimplyReconcile-Releases/releases/latest/download/SimplyReconcile-setup-x64.exe). It needs administrator rights, installs Simply
   Reconcile, and, if Simply AI is not installed yet, downloads and installs its latest version. Without a network,
   Simply Reconcile still installs. (Or unzip the portable zip anywhere; it does not install Simply AI.)
2. Start **Simply Reconcile**. Press **F1** for help.
3. Windows may show *Windows protected your PC*, because the program is not code-signed yet. Click **More info**,
   then **Run anyway**.

**Checking the download:** every file on the releases page has a `.sha256` file next to it. In PowerShell,
`Get-FileHash SimplyReconcile-setup-x64.exe` should show the same value.

## Features

### Comparing and merging text

| Area | What you get |
| --- | --- |
| Comparison | Two-way and three-way line comparison (Myers O(ND) diff in linear space), changes inside lines highlighted by token, and lines inside a changed block paired by similarity |
| Three-way merge | Left, common ancestor (middle) and right. **Automatic merge** (Ctrl+M) applies every non-conflicting change to the middle file as one undoable step. Conflicts stay flagged in red until you resolve them. |
| Point-and-click merging | An arrow on each block copies it to the other side (into the middle file when comparing three). Alt+Right / Alt+Left do the same for the current change; *Replace File* copies a whole file. |
| Editing | Edit in place, with clipboard, auto-indent, block indent (Tab / Shift+Tab), drag and drop of text between panes, IME input, and one undo/redo history for the whole comparison. The comparison updates as you type. |
| Navigation | Next/previous change (Alt+Down/Up, F8), conflict (Ctrl+Alt+Down/Up), bookmark (F2), Go To Line (Ctrl+G), clickable overview strips, and synchronized scrolling that keeps corresponding lines level |
| Rules | Ignore whitespace, case, line endings and blank lines. **Line expressions** leave text out (for example `//.*$`); **block expressions** ignore everything between begin and end patterns; a **numeric tolerance** (absolute or relative) treats close numbers as equal; a **line-pairing rule** pairs lines by a key. Ignored differences are shown in grey and not counted. |
| Synchronization links | Force chosen lines to correspond (Ctrl+L) when the automatic alignment pairs the wrong lines |
| Bookmarks and comments | Bookmarks (Ctrl+F2) and **comments** (Ctrl+Shift+F2) shown as notes beside their lines. Comments move with their lines as you edit, and appear in reports, printouts and archives. |
| Display | Syntax highlighting (C/C++, C#, Java, JavaScript/TypeScript/JSON, Python, XML/HTML, INI, SQL, PowerShell, batch), line numbers, word wrap, optional padding lines, a line-detail panel, visible whitespace and line endings, and configurable font and colours |
| Encodings | Detects and keeps UTF-8 and UTF-16 LE/BE (with or without a BOM) and ANSI/MBCS. Files round-trip byte for byte. You can save in another encoding, reload as Shift-JIS or EUC-JP, and convert line endings. |

![Three-way comparison after an automatic merge](https://raw.githubusercontent.com/Ramesh-Mokkapati/SimplyReconcile-Releases/main/images/three-way.png)

### Auto-Merge assistant (AI)

The **Auto-Merge assistant** is a chat docked at the right of the window (View > *Auto-Merge
Assistant*, Ctrl+Shift+A). The comparison engine merges everything it can by itself; an AI model is
asked only for what the engine cannot decide, and for your questions.

#### Merging a three-way conflict

1. Open left (mine), the common ancestor and right (theirs).
2. Click **Auto-Merge** in the assistant, or use Merge > *Auto-Merge with AI* (Ctrl+Shift+M).
3. The engine merges every one-sided change into the middle file. A model then resolves the
   conflicts that are left.
4. The assistant says how many conflicts were resolved and which model answered. Review the middle
   file, then **Save**, or **Undo** to take the answer back.

The model's answer goes in as **one undoable edit**, and is refused if you changed the file while the
model was working. Nothing is written to disk until you save. A model can choose the wrong side or
invent a line, so always review a resolved conflict.

#### What you can type

| Request | What it does |
| --- | --- |
| `auto-merge` | merge, then let a model resolve the conflicts (`auto-merge without ai`: the engine only) |
| `resolve` | ask a model to resolve the remaining conflicts |
| `keep mine`, `keep theirs` | take one side for all conflicts, without a model; add `for this conflict` for the one at the caret |
| `combine` | two-way, experimental: a model combines both versions. The result opens in a read-only review tab, lines that only one file has but the result lost are listed, and nothing changes until you pick the file it replaces. For files over 100 lines a cloud model is offered. |
| `next`, `previous` | go to the next or previous conflict |
| `status`, `refresh`, `reload` | summarize the comparison; compare again and look for models again; read the files from disk again |
| `save`, `undo` | save the merge result; undo the last change |
| `open "a" "b" "c"` | open two or three files |
| a question | for example *what is in conflict?* The answer can offer actions as links; nothing runs until you click one. |

In a three-way folder comparison, `auto-merge` runs the folder merge (it asks first) and lists the
files left in conflict; click one to open it and resolve it.

#### AI models

Models are found at start-up, with no key typed in when the PC is already signed in. They are tried
in this order, unless you choose a preferred one:

| Provider | Runs | Used when |
| --- | --- | --- |
| **Simply AI** | on this PC | it is installed; it picks a model that suits the job and the PC |
| **Ollama**, **LM Studio** | on this PC | they are running |
| **GitHub Copilot** | cloud | the Copilot runtime is signed in (`copilot login`; github.com or a GHE.com host) |
| **Claude** | cloud | `ANTHROPIC_API_KEY` is set, or Anthropic's CLI is signed in (`ant auth login`) |
| **ChatGPT** | cloud | the Codex app or CLI is signed in with a ChatGPT account (`codex login`) |
| **OpenAI**, **Gemini** | cloud | `OPENAI_API_KEY`, or `GEMINI_API_KEY` / `GOOGLE_API_KEY`, is set, or a key is added in the app |
| Simply AI Chat's providers | cloud | they are set up in Simply AI Chat |

Options > *AI Models* lists them with their status. There you can switch providers off, pick a model,
choose the preferred one, type an API key (kept in Windows Credential Manager) and test it. The
settings are in `%LOCALAPPDATA%\SimplyReconcile\ai.json`.

**Simply AI** is installed by the Simply Reconcile setup (the latest version from
[Simply AI's downloads](https://github.com/Ramesh-Mokkapati/SimplyAI-Releases/releases/latest)), not by the portable
zip. Models are separate: download one in Simply AI Manager. For merging, **Qwen2.5-Coder 7B** (about 4.7 GB) is
what Simply AI suggests on a capable PC; check what it changes.

#### Privacy

**Cloud models are off until you allow them.** When a cloud service is found signed in, the app asks once whether
it may send files to it; change the answer in Options > *AI Models*. That window also has a **Sign In** button for
an installed client that is not signed in (GitHub Copilot, Anthropic's `ant`, Codex); the client does the sign-in
itself. Once cloud models are allowed, they receive the text being merged or asked about, and one can be tried
when a local model fails.

### Folders and archives

| Area | What you get |
| --- | --- |
| Folder comparison | Two or three folder trees in one view. Files show as identical, different, or on one side only; in three-way, as changed left, changed right, the same on both, or conflict. Runs in the background and can be stopped. |
| Compare modes | **Quick** (size and time), **byte by byte**, or **thorough** (text compared with the comparison rules; documents compared by their text) |
| Filters | Include and exclude wildcards (`.git\;.svn\;.hg\;.vs\` excluded by default), show/hide by status, and select files by pattern and status |
| Synchronize | Copy selected items left or right, and delete to the Recycle Bin. **Automatic folder merge** (three-way) applies one-sided changes to the ancestor folder and merges files changed on both sides line by line where there is no conflict. |
| File view | The selected file's comparison appears below the tree; images, binary files and nested archives open in their own tab |
| Archives | `.zip`, `.jar`, `.war`, `.ear`, `.nupkg`, `.vsix`, `.tar`, `.tgz` and `.tar.gz` can be used wherever a folder can: two archives, or an archive and a folder. They are read-only, and copying out of one extracts the files. The DEFLATE, gzip, zip (including ZIP64 and UTF-8 names) and tar (GNU and PAX) readers are built in. |

![Folder comparison](https://raw.githubusercontent.com/Ramesh-Mokkapati/SimplyReconcile-Releases/main/images/folders.png)

### Other kinds of files

| Area | What you get |
| --- | --- |
| Documents | Word (`.docx`), Excel (`.xlsx`), PowerPoint (`.pptx`), OpenDocument (`.odt`, `.ods`, `.odp`) and RTF files compare by their text, read-only. Each paragraph or table row is one line (cells separated by tabs), with `[Sheet: name]` and `[Slide n]` headings. |
| Binary files | Hex panes side by side with differing bytes highlighted. Files up to 1 MB are aligned, so inserted bytes don't make the rest of the file differ. |
| Images | Left, right and a difference panel showing changed pixels in red. Differing areas are outlined, with zoom, pan and a colour tolerance. |
| Patches | Open a unified diff (git, svn, `diff -u`), review its hunks, and apply the ones you tick (with offsets) or reverse them. Each patched file opens as a comparison to review before saving. |
| XML | Compare as formatted XML (one element per line) |

![Image comparison](https://raw.githubusercontent.com/Ramesh-Mokkapati/SimplyReconcile-Releases/main/images/images.png)

### Reports, archives and printing

| Area | What you get |
| --- | --- |
| Reports | File > Create Report (Ctrl+E): **HTML** side by side in the comparison's colours, an **HTML slideshow** (one difference per slide), **XML**, or a **unified diff**. Whole files or differences with N lines of context. A folder report can include a report of each different file. |
| Comparison archives | Save a whole comparison as one `.srcmp` file to send for review: the text of every file, encodings, rules, bookmarks, comments, resolved lines and links. A folder comparison archive keeps the results, and Start compares the folders again. |
| Printing | Print and print preview of file and folder comparisons in colour, side by side, with headers and footers (`{title}`, `{files}`, `{date}`, `{page}`, `{pages}`), orientation, font size, and *print only pages with changes* |
| Help | F1 opens the help at the topic for the current tab or dialog |

## Using it

```powershell
SimplyReconcile.exe                                   # then File > New (Ctrl+N), or drop files on the window
SimplyReconcile.exe left.cpp right.cpp                # two-way
SimplyReconcile.exe left.cpp ancestor.cpp right.cpp   # three-way, merging into the middle file
SimplyReconcile.exe C:\src\v1 C:\src\v2               # folders
SimplyReconcile.exe release1.zip release2.tar.gz      # archives, compared as folders
SimplyReconcile.exe v1.docx v2.docx                   # documents, compared by their text
SimplyReconcile.exe before.png after.png              # images
SimplyReconcile.exe fix.patch                         # review and apply a patch
SimplyReconcile.exe review.srcmp                      # a saved comparison archive
```

In a three-way comparison the **middle file is the merge target**: automatic merge and the arrow
buttons change it, and Ctrl+S saves the file in the current pane.

Common keys:

| Keys | Command |
| --- | --- |
| Alt+Down / Alt+Up | next / previous change |
| Alt+Right / Alt+Left | copy the current change right / left |
| Ctrl+M | automatic merge |
| Ctrl+R / Ctrl+Shift+R | mark / unmark lines as resolved |
| Ctrl+S, Ctrl+Shift+S | save the current pane, save all |
| Ctrl+F, Ctrl+H, F3 | find, replace, find next |
| Ctrl+F2, F2, Ctrl+Shift+F2 | toggle bookmark, next bookmark, bookmark comment |
| Ctrl+E, Ctrl+P | create report, print |
| F5 | compare again (folders: start) |
| F1 | help |

The full list is in the help (F1).

## Command-line tool

`SimplyReconcileCli.exe` runs the same engine from scripts and build pipelines. Exit codes: 0 means
the inputs are the same (or the merge was clean), 1 means they differ (or there are conflicts), and
2 means an error.

```text
SimplyReconcileCli diff  <file1> <file2> [options]              unified diff
SimplyReconcileCli diff3 <left> <ancestor> <right> [options]    three-way chunk list
SimplyReconcileCli merge <left> <ancestor> <right> [-o <out>] [--markers] [options]
SimplyReconcileCli automerge <left> <ancestor> <right> [-o <out>]  merge, then an AI model resolves the conflicts
SimplyReconcileCli ai-detect                                    the AI models found on this PC
SimplyReconcileCli ai-ask [--use <provider>] <question>         one question to a model
SimplyReconcileCli dircmp  <left> <right> [folder options]      folder (or archive) comparison
SimplyReconcileCli dircmp3 <left> <ancestor> <right> [...]      three-way folder comparison
SimplyReconcileCli dirmerge <left> <ancestor> <right> [--dry-run] [--no-recycle-bin] [...]
SimplyReconcileCli bincmp <file1> <file2>                       differing byte ranges
SimplyReconcileCli imgcmp <image1> <image2> [--tolerance N] [--diff-image <out.png>]
SimplyReconcileCli patch <patch-file> <folder> [-p N] [--dry-run] [--reverse]
SimplyReconcileCli xmlfmt <file> [-o <out>]                     one XML element per line
SimplyReconcileCli report <left> <right> [<third>] [--format html|slideshow|xml|diff] [--context N] [-o <out>]
SimplyReconcileCli dirreport <left> <right> [<third>] [--xml] [--files] [--all] [-o <out>]
SimplyReconcileCli doctext <document> [-o <out>]                text of a Word/Excel/PowerPoint/OpenDocument/RTF file
SimplyReconcileCli info <file>...                               encoding, line endings, line count
SimplyReconcileCli roundtrip <file>...                          does decoding and re-encoding reproduce every byte?

Options: --ignore-whitespace  --ignore-all-whitespace  --ignore-case  --strict-eol
         --ignore-blank-lines  --line-expr <regex>  --block <begin> <end>  --tolerance <n>  --rel-tolerance <%>
Folder options: --mode quick|binary|thorough  --include <patterns>  --exclude <patterns>  --all
```

`diff`, `diff3` and `merge` read documents as text; `dircmp`, `dircmp3` and `dirreport` accept
archives in place of folders.

## Known limitations

- **AI answers** can be wrong, especially from small local models. Check what the assistant says
  against the panes.
- **Not yet built:** PDF text extraction. The installer and programs are not code-signed.
- **Documents** are compared as text and read-only. Formatting, images and formulas are not
  compared. Old binary Office files (`.doc`, `.xls`, `.ppt`) are not read.
- **Archives** are read-only:
  - Each entry is read whole into memory (up to 2 GB), and `.tar.gz` files are decompressed into
    memory when opened.
  - Encrypted entries, and compression methods other than stored and deflate, cannot be read.
- **Folder synchronization:** overwritten files cannot be restored (deleted ones go to the Recycle
  Bin). After an automatic folder merge, a file merged line by line still shows *Conflict*; its
  note says it was merged.
- **Folder comparison archives** keep the results, not the files: opening a file from one shows the
  file as it is now.
- **Printing** was checked in the print preview, not on paper.
- **Binary and image comparisons** are two-way and read-only. Patches that delete files list the
  deletion but leave it to you.
- **Encodings:** files without a BOM in Shift-JIS or another multi-byte code page open with the system
  code page; use *Current Pane > Reload As*. IME input has not been tried with a real
  Asian-language IME.
- **Very large files:** syntax highlighting is re-computed from the top of the file after each edit,
  which slows down on files with hundreds of thousands of lines.
