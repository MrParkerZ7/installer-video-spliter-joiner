# VideoSplitJoiner — Downloads

**Lossless video splitter, joiner & bulk trimmer for Windows.** Cuts, joins, and batch-trims video by
**stream-copy** (`-c copy`, keyframe-snapped) — so it never re-encodes and never loses quality, and it
finishes in seconds rather than minutes.

> This repo is the **download landing page**. The binaries live in
> **[Releases](../../releases/latest)** — not in this git tree.

## ⬇ Download

**[→ Get the latest release](../../releases/latest)**

| Build | File | Best for |
|---|---|---|
| **Installer** *(recommended)* | `VideoSplitJoiner-v<version>-setup.exe` | Normal use — Start-menu entry, optional desktop shortcut, clean uninstall. Installs per-user (**no admin needed**). |
| **Portable** | `VideoSplitJoiner-v<version>-win-x64.zip` | No install / USB stick / locked-down machines. Unzip anywhere and run. |

Both builds are **self-contained** — no .NET runtime to install — and **bundle FFmpeg**, so nothing else
is required. Windows 10/11, 64-bit.

### Install (installer)
1. Download `VideoSplitJoiner-v<version>-setup.exe`.
2. Run it. Windows SmartScreen will warn (see below) → **More info → Run anyway**.
3. Accept the licence, pick a folder, finish. Launch from the Start menu.

### Install (portable)
1. Download `VideoSplitJoiner-v<version>-win-x64.zip`.
2. Unzip it **keeping the folder structure** — `VideoSplitJoiner.App.exe` must stay next to the
   `ffmpeg\` folder, which is what powers the preview and the cutting.
3. Run `VideoSplitJoiner.App.exe`.

## ⚠ SmartScreen warning (expected)

These builds are **not code-signed** (a signing certificate is a paid, identity-verified product).
Windows therefore shows *"Windows protected your PC"* on first run. To proceed:
**More info → Run anyway**. Verify the download with the checksum below if you want certainty.

## 🔐 Verify your download

Every release ships `SHA256SUMS.txt`. In PowerShell:

```powershell
Get-FileHash .\VideoSplitJoiner-v1.3.0-setup.exe -Algorithm SHA256
```

Compare the result against the matching line in `SHA256SUMS.txt`.

## 📦 What's inside

- The app itself (self-contained .NET 8 / WPF, no runtime install).
- A bundled **FFmpeg** shared build — the DLLs the in-app preview decodes through, plus
  `ffmpeg.exe` / `ffprobe.exe` that the split/join engine shells out to.
- `LICENSE` (MIT, for the app's own code) and `THIRD-PARTY-NOTICES.md` (FFmpeg's terms).

## 🔗 Links

- **Source code:** [project-video-spliter-joiner](https://github.com/MrParkerZ7/project-video-spliter-joiner)
- **Feature guide:** [SPEC.md](SPEC.md)
- **Report a problem:** [open an issue](https://github.com/MrParkerZ7/project-video-spliter-joiner/issues)

---

## For maintainers — how a release is cut

Two supported paths:

- **Local (no CI needed):** `release-local` builds the artifacts on the maintainer's machine and
  publishes them straight to this repo's Releases via the `gh` CLI. This is how every release so far
  (`v1.0.0`, `v1.1.0`, `v1.3.0`) has been cut.
- **CI (tag-driven):** pushing a `v*.*.*` tag on the source repo fires its `.github/workflows/release.yml`,
  which builds on a `windows-latest` runner and publishes here.

The CI path needs a **one-time `RELEASE_PAT` secret** on the *source* repo (the local path does not):

1. Create a fine-grained PAT with **Contents: Read and write** scoped to
   `MrParkerZ7/installer-video-spliter-joiner`.
2. Add it to the source repo:
   ```bash
   gh secret set RELEASE_PAT -R MrParkerZ7/project-video-spliter-joiner
   ```

Binaries are published to **Releases** (2 GB/file limit) rather than committed, which is why this
tree stays a landing page.
