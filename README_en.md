<p align="center">
  <img src="assets/SeekBar.png" width="96" height="96" alt="SeekBar icon" />
</p>

<h1 align="center">SeekBar（寻径）</h1>

<p align="center">
  <a href="README.md">简体中文</a> · <strong>English</strong>
</p>

<p align="center">
  A lightweight macOS quick launcher and instant folder switcher<br />
  Double-tap <code>⌘</code> to search apps &amp; files anywhere, and jump straight to folders inside Finder or Open/Save dialogs
</p>

<p align="center">
  <a href="https://github.com/juviaxxg/SeekBar/releases/latest"><strong>Download Latest (.pkg)</strong></a>
  ·
  <a href="#installation--setup">Installation</a>
  ·
  <a href="#usage--shortcuts">Usage &amp; Shortcuts</a>
  ·
  <a href="#faq">FAQ</a>
</p>

---

## Highlights

- **Instant Search with Double-Tap `⌘`**: Quickly press `Command` twice from anywhere to search apps, files, and folders. Supports fuzzy matching on localized app names, extension filtering (e.g., `report ext:pdf`), and direct path lookup.
- **Quick Folder Bar for Finder & Open/Save Dialogs**: Automatically attaches a compact search strip below Finder windows and app Open/Save dialogs. Type a folder name and press `Return` to jump immediately—no more clicking through nested directories. Select a file and press `⌘ Return` (or click **Parent Folder / 所在文件夹**) to jump directly to its containing folder.
- **Favorites & Recent Folders**: Remembers your last opened and recently used folders, plus your pinned favorites—accessible right from the strip before you even start typing.
- **Native Menu Bar Experience**: Lives quietly in the macOS menu bar with Quick Look preview (`⌘ P`), Reveal in Finder (`⌘ Return`), path copying, and one-click Launch at Login.

> [!NOTE]
> SeekBar's in-app UI is currently in Simplified Chinese. Corresponding Chinese button labels are included below for easy reference.

## Installation & Setup

> [!NOTE]
> **System Requirements**: Built for **Apple Silicon** Macs running **macOS 26.3 or later**.

### 1. Download and Install

1. Download the latest `SeekBar-*-arm64.pkg` from the [Releases page](https://github.com/juviaxxg/SeekBar/releases/latest).
2. Double-click the `.pkg` installer to install **SeekBar** into `/Applications`.

> [!TIP]
> The installer is not notarized by Apple. If macOS Gatekeeper blocks it, **right-click the `.pkg` file → click Open**, or go to **System Settings → Privacy & Security** and click **Open Anyway**.

### 2. Grant Permissions

Launch **SeekBar（寻径）** from Applications. On first launch, a permissions guide opens automatically (you can reopen it anytime from the menu bar via **权限设置…**):

| Permission | Purpose | How to Enable |
| --- | --- | --- |
| **Files & Folders** | Search files inside Desktop, Documents, and Downloads | Click **桌面** / **文稿** / **下载** in the setup window and approve access |
| **Accessibility** | Show the quick folder bar below Finder & Open/Save dialogs and jump to folders | Click **辅助功能…** and allow SeekBar in System Settings |
| **Input Monitoring** | Enable the global double-tap `⌘` shortcut | Click **输入监控设置…**, allow SeekBar, and relaunch when prompted |
| **Full Disk Access** *(optional)* | Search other protected folders | Open from the setup window if needed |

### 3. Enable Launch at Login *(optional)*

Click **开启自启动** (Enable Launch at Login) in the bottom-right corner of the search window—or toggle **开机自启动** from the menu bar—to start SeekBar automatically when you log in.

## Usage & Shortcuts

### Global Search

Double-tap `⌘` (or click the menu bar icon) to open the search window:

| Shortcut / Action | Description |
| --- | --- |
| `⌘` `⌘` (double-tap) | Open search; double-tap again while focused to switch to Files scope |
| `↑` / `↓` or `Ctrl+P` / `Ctrl+N` | Move selection |
| `Return` or double-click | Open the selected app, file, or folder |
| `⌘ Return` | Reveal the selected item in Finder |
| `⌘ P` | Quick Look preview |
| `⌘ G` | Apply the selected folder to the previous Finder or Open/Save window |
| `⌘ C` | Copy path (when list is focused) or copy text (in the search box) |
| `Esc` | Close the search window |
| Right-click or **操作…** | Copy path, add/remove Favorites, and more |

**Search Tips:**
- **Filter by type**: Switch tabs at the top between All (`全部`), Apps (`应用`), Folders (`文件夹`), and Files (`文件`).
- **Filter by extension**: Use `keyword ext:type`, e.g., `report ext:pdf` or `cover ext:png`.
- **Direct path**: Type a path starting with `/` or `~/`, e.g., `~/Downloads`.
- **Custom search scope**: Limit searches to a specific folder from the menu bar (**设置搜索范围…**), and reset back to Spotlight anytime.

### Quick Folder Switching in Finder & File Dialogs

Whenever Finder or an Open/Save dialog is active, SeekBar displays a floating search bar beneath the window (or above it when screen space is tight):

- **Jump to a folder**: Type a folder name, select with `↑` / `↓`, and press `Return` to switch the active window to that directory immediately.
- **Jump via file**: Select a matching file and click **所在文件夹** (Parent Folder) or press `⌘ Return` to navigate the active window straight to that file's directory.
- **Instant recent & favorite folders**: In All or Folders mode with an empty query, the strip shows your last opened folder, and the dropdown lists recent and favorite folders.
- **Broad compatibility**: Works with standard macOS Open/Save dialogs (including Column View), custom file pickers with recognizable file lists, and WPS Office local paths.
- **Toggle anytime**: Turn off Finder integration (**也在 Finder 窗口下显示**) or the entire folder bar from the menu bar.

## Community

Thanks to the [LINUX DO](https://linux.do/) community for giving developers a place to share their work and exchange ideas.

## FAQ

<details>
<summary><strong>Double-tapping Command (⌘) does not open SeekBar?</strong></summary>

The global shortcut requires **Input Monitoring** permission. Click **启用 ⌘ ⌘…** in the search window, or enable SeekBar under **System Settings → Privacy & Security → Input Monitoring**, then quit and reopen SeekBar.

</details>

<details>
<summary><strong>Files in Desktop, Documents, or Downloads are missing from results?</strong></summary>

Click the SeekBar icon in the menu bar → **权限设置…**, click **桌面** (Desktop), **文稿** (Documents), or **下载** (Downloads) to check access, and approve SeekBar under **System Settings → Privacy & Security → Files and Folders**.

</details>

<details>
<summary><strong>How do I hide the floating bar under Finder or file dialogs?</strong></summary>

Open the SeekBar menu bar menu and uncheck **也在 Finder 窗口下显示** (to hide it in Finder only) or **在打开／存储窗口下显示文件夹栏** (to disable the strip completely).

</details>

---

<details>
<summary><strong>Developers: Build from Source & Testing</strong></summary>

### Prerequisites

- macOS (Apple Silicon or Intel; builds match the host architecture)
- Python 3.12+
- Xcode Command Line Tools

### Build the Installer Locally

Initialize a local signing identity on the first run, then run the build script:

```bash
./setup-local-signing.sh   # First time only
./build-macos.sh           # Outputs dist/SeekBar-<version>-<arch>.pkg
```

- The local signing identity is stored in `~/Library/Application Support/SeekBar Signing`. Keep this directory so future builds preserve the same code signature and macOS permission grants.
- The generated `.pkg` always installs to `/Applications/SeekBar.app`. The minimum supported macOS version depends on the Python runtime bundled during build.

### Run Tests

```bash
# Unit tests (hotkey state machine & search logic)
python3 -m unittest discover -s tests -v

# Packaged runtime & native UI self-tests (after installation)
/Applications/SeekBar.app/Contents/MacOS/SeekBar --self-test
/Applications/SeekBar.app/Contents/MacOS/SeekBar --ui-self-test
```

</details>
