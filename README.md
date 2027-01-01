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
  The fastest archiver we have ever measured.<br>Your friends can still open it with 7-Zip or WinRAR.<br>
  <a href="https://github.com/aywalh/3301-yup/releases/latest/download/3301-yup-win64.exe">⬇️ Download 3301-yup-win64.exe</a>  ·  <a href="https://3301-yup.vercel.app">🌐 Website</a>  ·  <a href="https://3301-yup.vercel.app/story.html">📖 Our story</a>
</h3>

# 🤝 No compromise

**You get the speed. Your friends keep their 7-Zip or WinRAR and still unpack your `.yup`, with or without a password. Nobody has to install anything new.**

| | 3301-Yup | 7-Zip | WinRAR |
|---|:---:|:---:|:---:|
| Unpack a `.yup` | ✅ | ✅ | ✅ |
| Unpack a `.yup` with a password | ✅ | ✅ | ✅ |
| All eight levels, Store to Extreme | ✅ | ✅ | ✅ |

Tested with 7-Zip 26.02 and WinRAR 7.30. In those programs, open the `.yup` from inside the program: Windows only knows the file ending once 3301-Yup is installed. Files made by versions before 0.8.0 still need 3301-Yup.

---

## ⚡ How fast is it?

Version 0.9.0 has its own engine. zstd and LZ4 are famous for speed, and 0.9.0 was faster than both in every folder we tested.

<p align="center"><img src="assets/speed.svg" alt="Bar chart: seconds to pack and unpack 212 MB of mixed files with 3301-Yup 0.9.0, 3301-Yup 0.8.0, zstd and LZ4. The numbers are in the table below." width="90%"></p>

| 212 MB of mixed files | Pack | Unpack | Archive |
|---|---:|---:|---:|
| **3301-Yup 0.9.0 Fastest** | **<!--n:mix.new.pack-->0.14<!--/n--> s** | **<!--n:mix.new.unpack-->0.10<!--/n--> s** | **<!--n:mix.new.size-->73.6<!--/n--> MB** |
| 3301-Yup 0.8.0 Fastest | <!--n:mix.old.pack-->1.04<!--/n--> s | <!--n:mix.old.unpack-->0.36<!--/n--> s | <!--n:mix.old.size-->62.4<!--/n--> MB |
| zstd level 1 | <!--n:mix.zstd.pack-->0.20<!--/n--> s | <!--n:mix.zstd.unpack-->0.41<!--/n--> s | <!--n:mix.zstd.size-->73.3<!--/n--> MB |
| LZ4 | <!--n:mix.lz4.pack-->0.17<!--/n--> s | <!--n:mix.lz4.unpack-->0.19<!--/n--> s | <!--n:mix.lz4.size-->101.1<!--/n--> MB |
| **3301-Yup 0.9.0 Normal** | **<!--n:mix.newN.pack-->0.90<!--/n--> s** | **<!--n:mix.newN.unpack-->0.38<!--/n--> s** | **<!--n:mix.newN.size-->59.1<!--/n--> MB** |
| **3301-Yup 0.9.0 Ultra** | **<!--n:mix.newU.pack-->4.79<!--/n--> s** | **<!--n:mix.newU.unpack-->0.61<!--/n--> s** | **<!--n:mix.newU.size-->49.5<!--/n--> MB** |
| 7-Zip fastest | <!--n:mix.7z1.pack-->1.91<!--/n--> s | <!--n:mix.7z1.unpack-->0.36<!--/n--> s | <!--n:mix.7z1.size-->59.1<!--/n--> MB |
| 7-Zip normal | <!--n:mix.7z5.pack-->36.3<!--/n--> s | <!--n:mix.7z5.unpack-->1.38<!--/n--> s | <!--n:mix.7z5.size-->49.6<!--/n--> MB |
| WinRAR normal | <!--n:mix.rar.pack-->5.09<!--/n--> s | <!--n:mix.rar.unpack-->0.70<!--/n--> s | <!--n:mix.rar.size-->54.2<!--/n--> MB |

**How many times as fast is 0.9.0 Fastest?**

| Folder | Pack, vs 0.8.0 | Pack, vs zstd | Pack, vs LZ4 | Unpack, vs 0.8.0 | Unpack, vs zstd | Unpack, vs LZ4 |
|---|---:|---:|---:|---:|---:|---:|
| Mixed files (212 MB) | <!--n:x.mix.pack.old-->7.3<!--/n-->× | <!--n:x.mix.pack.zstd-->1.4<!--/n-->× | <!--n:x.mix.pack.lz4-->1.2<!--/n-->× | <!--n:x.mix.unpack.old-->3.5<!--/n-->× | <!--n:x.mix.unpack.zstd-->3.9<!--/n-->× | <!--n:x.mix.unpack.lz4-->1.8<!--/n-->× |
| Windows programs | <!--n:x.win.pack.old-->10.5<!--/n-->× | <!--n:x.win.pack.zstd-->1.4<!--/n-->× | <!--n:x.win.pack.lz4-->1.2<!--/n-->× | <!--n:x.win.unpack.old-->2.2<!--/n-->× | <!--n:x.win.unpack.zstd-->1.4<!--/n-->× | <!--n:x.win.unpack.lz4-->1.1<!--/n-->× |
| Big developer programs | <!--n:x.big.pack.old-->1.7<!--/n-->× | <!--n:x.big.pack.zstd-->1.8<!--/n-->× | <!--n:x.big.pack.lz4-->1.7<!--/n-->× | <!--n:x.big.unpack.old-->0.9<!--/n-->× | <!--n:x.big.unpack.zstd-->2.1<!--/n-->× | <!--n:x.big.unpack.lz4-->1.4<!--/n-->× |
| 6,009 small source files | <!--n:x.src.pack.old-->1.1<!--/n-->× | <!--n:x.src.pack.zstd-->2.2<!--/n-->× | <!--n:x.src.pack.lz4-->2.1<!--/n-->× | <!--n:x.src.unpack.old-->1.0<!--/n-->× | <!--n:x.src.unpack.zstd-->1.0<!--/n-->× | <!--n:x.src.unpack.lz4-->1.1<!--/n-->× |

About 1.0× means a tie: with thousands of small files, every program mostly waits for Windows to create them.

**The honest part:** Fastest archives got bigger than in 0.8.0. LZ4 needs a little less CPU time for packing, and zstd and LZ4 need less CPU time for unpacking. The next level, Fast, makes smaller archives.

**New in 0.9.2: other formats unpack faster too.** Big archives on an SSD, compared with 0.9.1: ZIP 4 times, tar.gz 2.8 times and RAR 1.9 times as fast. It also fixes a crash with RAR archives split into several parts.

**New in 0.9.1: faster on hard disks (HDD).** Folders full of small files pack about twice as fast as in 0.9.0, and big Fastest archives unpack 4 to 8 times as fast. On SSDs the speed stays the same.

How does the engine work? That stays our secret. All numbers and all levels are on the [benchmark page](https://bestfastestarchiver.vercel.app).

<details>
<summary>How we measured</summary>

One Windows 11 PC with a Ryzen 7 5800X (8 cores, 16 threads), in normal use during the test. All programs took turns, and the best of several runs counts. zstd 1.5.7 (level 1) and LZ4 (through lz4_flex) ran as libraries on all cores inside our own small test program, not as the official command line tools. 7-Zip 26.02 and WinRAR 7.30 are the official programs. Your PC will give different numbers.

</details>

## 🖥️ Looks like this

<p align="center"><img src="assets/main.png" alt="3301-Yup main window" width="80%"></p>

Open any archive and walk through it like a folder in Explorer: sortable columns, real icons, double-click to open a file. Then click **Extract here** or **Extract to…**. Drop files in, pick a level, and click **Create .yup**. That's the whole app.

## 📊 Live progress

<p align="center"><img src="assets/progress.png" alt="progress window" width="70%"></p>

You see the time left, the speed, the files, the sizes and the ratio in real time. **Pause** it, **Cancel** it, or send it to the **Background** so your PC stays snappy while it works.

## 🎚️ You choose: speed or size

<p align="center"><img src="assets/levels.svg" alt="Bar chart: seconds to pack and unpack 212 MB of mixed files at each level, 3301-Yup 0.9.0 against 0.8.0" width="90%"></p>

**Normal** is the default. In a hurry? Take **Fastest**. Need it small? **Ultra** and **Extreme** take more time and make smaller archives. The right-click menu uses your choice too.

## 🔁 No more "this file already exists" chaos

<p align="center"><img src="assets/replace.png" alt="confirm file replace dialog" width="70%"></p>

You see both files with their real icons, sizes and dates, then pick **Yes**, **No**, **Auto Rename** or **… to All**.

## 🧰 Everything it does

| | |
|---|---|
| 📦 **Packs** | into `.yup`, with all CPU cores, and doesn't waste time on photos and videos |
| 🤝 **Works with others** | 7-Zip and WinRAR unpack `.yup` too, passwords included |
| 📂 **Opens** | `.yup` `.zip` `.7z` `.rar` `.tar` `.tar.gz` `.tar.xz` `.tar.zst` `.tar.bz2` `.tar.lz4` `.gz` `.xz` `.zst` `.bz2` `.lz4`, password zip/7z included |
| 🖱️ **Right-click menu** | Extract here · Extract to folder · Extract to… · Add to *name*.yup · Add to archive… · Fastest · Smallest · several archives at once |
| 💣 **Zip bomb shield** | refuses archives that would blow up to over 1000× their size, and checks free disk space first |
| 🛡️ **Safe paths** | no archive can write outside the folder you picked |
| 🗂️ **Real icons** | `.yup` files get the zipped-folder icon in Explorer |
| 🔄 **Self-updating** | a new release shows an **Update now** banner, and one click installs it |
| 🪶 **One file** | a single exe: no installer, nothing else to set up |

## 🚀 Install in 10 seconds

1. **[Download 3301-yup-win64.exe](https://github.com/aywalh/3301-yup/releases/latest/download/3301-yup-win64.exe)**
2. Open it. That's it, it's the whole app.
3. Optional: click **Add to right-click menu**. Windows asks for admin once.

> **Windows says "unknown publisher"?** 3301-Yup isn't code-signed (yet). Click **More info → Run anyway**.

**Updating:** click **⬆ Update now** in the app, or just open a newer `3301-yup-win64.exe`. It replaces the old one, right-click menu included.

## 🔒 Privacy

3301-Yup runs **100 % offline**. The only network request it ever makes is the update check: *"GitHub, what's the newest release?"*

There are no accounts, no telemetry and no tracking, and nothing about your files ever leaves your PC.

## ⚖️ License

Free to use, forever. **Not open source**, all rights reserved. Please don't redistribute modified copies.

<p align="center"><sub>made with too much ☕ · <a href="https://3301-yup.vercel.app">3301-yup.vercel.app</a></sub></p>
