<p align="center">
  <img src="assets/banner.png" alt="3301-Yup: pack faster, unpack anything" width="100%">
</p>

<p align="center">
  <a href="https://github.com/aywalh/3301-yup/releases/latest"><img src="https://img.shields.io/github/v/release/aywalh/3301-yup?style=for-the-badge&color=f2b134&label=latest" alt="latest release"></a>
  <a href="https://github.com/aywalh/3301-yup/releases"><img src="https://img.shields.io/github/downloads/aywalh/3301-yup/total?style=for-the-badge&color=2f9e5f" alt="downloads"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0e4f33?style=for-the-badge&logo=windows" alt="Windows 10 / 11">
  <img src="https://img.shields.io/badge/price-free-2f9e5f?style=for-the-badge" alt="free">
</p>

<h3 align="center">
  🗜️ The archiver that uses <i>all</i> of your PC, not just one core.<br>
  <a href="https://github.com/aywalh/3301-yup/releases/latest/download/3301-yup-win64.exe">⬇️ Download 3301-yup-win64.exe</a>  ·  <a href="https://3301-yup.vercel.app">🌐 Website</a>
</h3>

> 🛠️ **We keep working on 3301-Yup:** faster, lighter on your PC, smaller archives. Every update gets better.

---

# 🤝 Your friends can open it too

**You use 3301-Yup, your friends still have 7-Zip or WinRAR? No problem. Send them your `.yup` and they unpack it like any other archive, even with a password. Nobody has to install anything new.**

| | 3301-Yup | 7-Zip | WinRAR |
|---|:---:|:---:|:---:|
| Unpack a `.yup` | ✅ | ✅ | ✅ |
| Unpack a `.yup` with a password | ✅ | ✅ | ✅ |
| All eight levels, Store to Extreme | ✅ | ✅ | ✅ |

New in 0.8.0, tested with 7-Zip 26.02 and WinRAR 7.30. In those programs, open the `.yup` from inside the program: Windows only knows the file ending once 3301-Yup is installed. Archives from older 3301-Yup versions still need 3301-Yup.

---

## ⚡ Why 3301-Yup?

> 📏 The numbers below were measured with **0.7.2**. Version 0.8.0 packs differently so that 7-Zip and WinRAR can open it, and we are measuring it again. Until then, see the [release notes](https://github.com/aywalh/3301-yup/releases/latest) for what got better and what got worse.

**At the same archive size, 3301-Yup packs and unpacks faster than 7-Zip, WinRAR, Bandizip, NanaZip, PeaZip's codecs, zstd, xz and lz4.** We put every rival setting next to the fastest 3301-Yup level whose archive is at most 0.3 % bigger. Out of 158 comparisons on five test sets, 3301-Yup packs faster in **143** and unpacks faster in **156**. The rival wins 2 packing comparisons, the rest are too close to call.

### Against 7-Zip

| | 67,168 small files (1.7 GB) | Text and code (800 MB) | Programs (800 MB) |
|---|---|---|---|
| **3301-Yup Normal** · pack | **4.1 s** | **0.78 s** | **1.1 s** |
| 7-Zip Fastest · pack | 12 s | 1.8 s | 2.7 s |
| **3301-Yup Normal** · size | **161 MB** | **82 MB** | **183 MB** |
| 7-Zip Fastest · size | 198 MB | 121 MB | 185 MB |
| **3301-Yup Normal** · unpack | **53 s** | **0.16 s** | **0.27 s** |
| 7-Zip Fastest · unpack | 80 s | 0.49 s | 0.60 s |
| **3301-Yup Ultra** · pack | **39 s** | **10 s** | **12 s** |
| 7-Zip Normal · pack | 41 s | 23 s | 33 s |
| **3301-Yup Ultra** · size | **122 MB** | **61.7 MB** | **136 MB** |
| 7-Zip Normal · size | 124 MB | 61.9 MB | 142 MB |
| **3301-Yup Ultra** · unpack | **52 s** | **0.65 s** | **0.82 s** |
| 7-Zip Normal · unpack | 80 s | 0.73 s | 1.32 s |

With many small files, most of the unpacking time is Windows creating the files.

### Where the others still win

- **The very smallest archive:** 7-Zip Ultra is 3 % smaller on a big set of programs (29.0 MB against 30.0 MB for Extreme), and PeaZip's fast-lzma2 at level 9 on the 67,168 small files (109 MB against 113 MB, but it takes 93 s against 84 s).
- **Two speed points on a small 212 MB set:** lz4 packs in 0.12 s against 0.13 s for Fastest (3301-Yup's archive is 27 % smaller), xz -1 in 1.53 s against 1.71 s for Maximum (11 % smaller).
- **Memory:** at the same size, 3301-Yup often needs more RAM than the rival. Normal packs the 67,168 small files with 1.0 GB, 7-Zip Fastest with 0.14 GB. This is what we work on next.
- **CPU time:** 3301-Yup finishes sooner because it uses more cores at once. Its total CPU time is higher in about half of the unpacking comparisons.

Photos and videos barely shrink in any program. Your files will give different numbers.

<details>
<summary>How this was measured</summary>

One PC: Ryzen 7 5800X, 16 threads, 64 GB, Windows 11, Microsoft Defender on, nothing else running. 3301-Yup 0.7.2 against 7-Zip 26.06, WinRAR 7.23, Bandizip 7.47, NanaZip 7.0, 7-Zip-zstd codecs from PeaZip 11.4, zstd 1.5.7, xz 5.8.4 and lz4 1.11.1 (the last three with tar). Every point is the median of 5 runs, each in a fresh process, after one warm-up run. Every archive was unpacked and compared byte for byte, outside the timed part.

- **67,168 small files:** the source code of Rust crates, 1.7 GB
- **Text and code:** source code and documentation joined into one 800 MB file
- **Programs:** program files joined into one 800 MB file
- **Silesia:** the standard Silesia compression test set, 212 MB
- **Programs (held out):** a big set of programs that was never used for tuning

</details>

## 🖥️ Looks like this

<p align="center"><img src="assets/main.png" alt="3301-Yup main window" width="80%"></p>

Open any archive and walk through it like a folder in Explorer: sortable columns, real icons, double-click to open a file. Then click **Extract here** or **Extract to…**. Drop files in, pick a level, and click **Create .yup**. That's the whole app.

## 📊 Live progress

<p align="center"><img src="assets/progress.png" alt="progress window" width="70%"></p>

You see the time left, the speed, the files, the sizes and the ratio in real time. **Pause** it, **Cancel** it, or send it to the **Background** so your PC stays snappy while it works.

## 🎚️ You choose: speed or size

<p align="center"><img src="assets/levels.png" alt="compression levels" width="80%"></p>

**Normal** is the sweet spot and the default. Need it tiny? **Ultra** and **Extreme** squeeze out every byte, they just take their time. The right-click menu uses your choice too.

## 🔁 No more "this file already exists" chaos

<p align="center"><img src="assets/replace.png" alt="confirm file replace dialog" width="70%"></p>

You see both files with their real icons, sizes and dates, then pick **Yes**, **No**, **Auto Rename** or **… to All**.

## 🧰 Everything it does

| | |
|---|---|
| 📦 **Packs** | into `.yup`: LZMA2 and zstd on every CPU core, small files packed together, media stored as-is |
| 🤝 **Works with others** | 7-Zip and WinRAR unpack `.yup` too, passwords included |
| 📂 **Opens** | `.yup` `.zip` `.7z` `.rar` `.tar` `.tar.gz` `.tar.xz` `.tar.zst` `.tar.bz2` `.tar.lz4` `.gz` `.xz` `.zst` `.bz2` `.lz4`, password zip/7z included |
| 🖱️ **Right-click menu** | Extract here · Extract to folder · Add to *name*.yup |
| 💣 **Zip bomb shield** | refuses archives that would blow up to over 1000× their size, and checks free disk space first |
| 🛡️ **Safe paths** | no archive can write outside the folder you picked |
| 🗂️ **Real icons** | `.yup` files get the zipped-folder icon in Explorer |
| 🔄 **Self-updating** | a new release shows an **Update** button, and one click installs it |
| 🪶 **One file** | a single ~12 MB exe: no installer, no runtime, no bloat |

## 🚀 Install in 10 seconds

1. **[Download 3301-yup-win64.exe](https://github.com/aywalh/3301-yup/releases/latest/download/3301-yup-win64.exe)**
2. Open it. That's it, it's the whole app.
3. Optional: click **Add to right-click menu**. Windows asks for admin once.

> **Windows says "unknown publisher"?** 3301-Yup isn't code-signed (yet). Click **More info → Run anyway**.

**Updating:** click **⬆ Update** in the app, or just open a newer `3301-yup-win64.exe`. It replaces the old one, right-click menu included.

## 🔒 Privacy

3301-Yup runs **100 % offline**. The only network request it ever makes is the update check: *"GitHub, what's the newest release?"*

There are no accounts, no telemetry and no tracking, and nothing about your files ever leaves your PC.

## ⚖️ License

Free to use, forever. **Not open source**, all rights reserved. Please don't redistribute modified copies.

<p align="center"><sub>made with too much ☕ · <a href="https://3301-yup.vercel.app">3301-yup.vercel.app</a></sub></p>
