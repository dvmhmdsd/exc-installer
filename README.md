# Sheet Search (باحث الجداول) installers

Offline search across large collections of Excel/CSV files, with an Arabic interface.

## Download

Sign in to GitHub on the device first: this repository is private, so the links only work for accounts with access.

| System | Download |
|---|---|
| Windows 10 or 11 (64-bit) | [Sheet-Search-Setup-Windows.exe](https://github.com/dvmhmdsd/exc-installer/releases/latest/download/Sheet-Search-Setup-Windows.exe) |
| macOS 13 or newer (Intel and Apple Silicon) | [Sheet-Search-Mac.dmg](https://github.com/dvmhmdsd/exc-installer/releases/latest/download/Sheet-Search-Mac.dmg) |

All versions are on the [Releases page](https://github.com/dvmhmdsd/exc-installer/releases).

The app needs no internet, no account and no Excel licence for searching. Excel, or any app that opens .xlsx files, is only needed for the "فتح الملف" (Open file) button.

The installers aren't signed with a certificate, so Windows and macOS warn you the first time; files downloaded from GitHub always get that warning. The steps below say exactly what to click. Button names are given in English with the Arabic wording in brackets; the Arabic can differ slightly between Windows and macOS versions.

---

## Before you start

1. **Find the spreadsheets.** Know which folder on that computer (or which network drive) holds the Excel files. Subfolders are included automatically.
2. **Disk space.** Allow about 0.5 GB of free space per million spreadsheet rows for the search index, plus about 450 MB (Windows) or 600 MB (Mac) for the app.
3. **Network drives.** If the files are on a shared drive, make sure it's connected (and on Windows, mapped to a drive letter) and set to reconnect when the computer starts.

---

## Windows

### Install

1. Download `Sheet-Search-Setup-Windows.exe`.
   - If the browser says the file "isn't commonly downloaded", open the downloads list, choose **Keep** (the browser may first hide it under a ⋯ menu), then confirm.
2. Double-click the downloaded file.
3. If a blue window says **"Windows protected your PC"** (Arabic: **"حمى Windows الكمبيوتر الخاص بك"**):
   - click **More info** (**مزيد من المعلومات**)
   - then click **Run anyway** (**تشغيل على أي حال**).
4. The installer runs on its own, with no questions and no administrator password. It takes a few seconds, then opens the app.
   - It installs for the current Windows user only, in `C:\Users\<name>\AppData\Local\Programs\Sheet Search`.
   - It adds a desktop icon and a Start menu entry called **باحث الجداول**.
5. You can delete the installer file afterwards.

### Make it easy to find

- While the app is open, right-click its icon on the taskbar and choose **Pin to taskbar**.

If the computer has several Windows users, run the installer while signed in as the person who will use it.

---

## Mac

### Install

1. Download `Sheet-Search-Mac.dmg`.
2. Double-click it. A window opens showing **Sheet Search** and an **Applications** folder.
3. Drag **Sheet Search** onto **Applications**.
4. Close that window, then eject the "Sheet Search" disk from the Finder sidebar (the ⏏ button). You can delete the .dmg file afterwards.

### First launch (only needed once)

1. Open **Applications** and double-click **Sheet Search**.
2. If macOS says **"Sheet Search" Not Opened** / *Apple could not verify "Sheet Search" is free of malware*, click **Done**. Don't click "Move to Trash".
3. Open **System Settings** → **Privacy & Security** (Arabic: **إعدادات النظام** → **الخصوصية والأمن**).
4. Scroll down to the **Security** section. You'll see *"Sheet Search" was blocked to protect your Mac*. Click **Open Anyway** (**فتح على أي حال**).
5. Enter the Mac's password, then click **Open Anyway** once more.

From then on it opens normally with a double-click.

**Faster alternative (Terminal):** after step 3 of *Install*, run this once and the warning never appears:

```bash
xattr -dr com.apple.quarantine "/Applications/Sheet Search.app"
```

### Make it easy to find

- While the app is open, right-click its icon in the Dock → **Options** → **Keep in Dock**.

### Allow access to the files

When the app first reads the files, macOS may ask whether **Sheet Search** can access files in the Documents folder, Desktop, Downloads, a network volume or a removable drive. Click **Allow**. If someone clicked "Don't Allow", go to **System Settings** → **Privacy & Security** → **Files & Folders** → **Sheet Search**, switch the right folders on, and then reopen the app.

---

## Connect the spreadsheets (both systems)

1. On the first screen, click **اختيار المجلد** (Choose folder).
2. Select the folder that holds the Excel files and click **اختيار هذا المجلد** (Choose this folder). If they're spread over several folders, add the others later with **إضافة مجلد** (Add folder) on the right.
3. Wait for the progress bar to finish. Expect roughly a minute per 2 million rows on a recent computer; older or slower machines take longer. This full read happens only once.
4. When the right-hand side says **كل الملفات جاهزة للبحث** (All files are ready to search), you're done.

### Check it works

1. Type a name or number that you know is in one of the files. Matching rows appear with the match highlighted.
2. Click a row: its details open on the left. Click **فتح الملف** (Open file) and check the right spreadsheet opens.
3. If **ملفات تحتاج مراجعة** (Files that need review) appears on the right, click it:
   - **Couldn't be read:** the file is damaged, password-protected or not really an Excel file. Fix or replace it; the app re-reads it automatically.
   - **Has columns not found in other files:** its header row is spelled differently from the rest. Its rows are still searchable, but it's worth making the column names match.

---

## Show the user (two minutes)

- **Search:** type anything in the big box: a name, a phone number, part of an invoice number. Arabic spelling is forgiving: احمد finds أحمد, and Arabic or Western digits both work.
- **Search inside one column:** **+ بحث في عمود محدد** → pick the column → type the value. For numbers and dates, it asks *from* and *to* instead.
- **Clear:** the × at the end of the search box clears everything.
- **Open the original file:** click a row → **فتح الملف**.
- **Save results:** **حفظ النتائج في ملف Excel** saves everything that matched into a new Excel file.
- **New files:** new or changed files in the folder are added automatically while the app is open, and every time it starts. Nothing to do.

---

## Later

- **Install a new version:** run the new installer over the old one (Mac: drag the new app into Applications and choose Replace). The folder choice is kept. When a version changes how files are read (0.2.0 does), the app re-reads all files once on its first launch, with the same progress screen as the first time.
- **Something looks wrong or out of date:** **إعادة قراءة كل الملفات** (Re-read all files), at the bottom right, rebuilds the index from scratch.
- **Where the index lives** (safe to delete; the app rebuilds it):
  - Windows: `%APPDATA%\Sheet Search\`
  - Mac: `~/Library/Application Support/Sheet Search/`
- **Uninstall:**
  - Windows: **Settings → Apps → Installed apps → Sheet Search → Uninstall**
  - Mac: drag **Sheet Search** from Applications to the Trash
  - Then delete the index folder above to free the disk space.

## Good to know

- The app only reads the spreadsheets. It never changes, moves or deletes them.
- It never connects to the internet; all searching happens on that computer.
- Only one copy runs at a time. Opening it again just brings the window forward.
- Password-protected Excel files can't be read; save them without a password if they need to be searchable.
- Files on network drives work. If changes made by other people on the network don't show up, close and reopen the app; it checks every file on start.

## Checksums (SHA-256, version 0.2.0)

```
c3ab4e41f9ef4586a7ab3a1e5d4eb73a185ac96db336ff663af8e336e240445c  Sheet-Search-Setup-Windows.exe
cfe56293b4784c00a529432c10b1df21c2eda8640ec42144e64f9b459c98822f  Sheet-Search-Mac.dmg
```
