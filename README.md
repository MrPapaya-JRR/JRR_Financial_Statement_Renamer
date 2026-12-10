# JRR Financial Statement Renamer

**Automatically rename bank, credit card and brokerage statements to clean, consistent file names.**

Turn `document.pdf` or `20251021-Bank statement.pdf` into `CapitalOne360 Savings 1234 - 2025-10.pdf`: drag a file in, confirm, done.

<img width="1002" height="755" alt="KillerShot 1ed0b5d29e45423b9d7376eb7b24bc62" src="https://github.com/user-attachments/assets/e2c515b7-7878-46fb-aa28-afb98f91f0cb" />

## Contents

- [What it does](#what-it-does)
- [Requirements](#requirements)
- [Getting started](#getting-started)
- [Renaming files](#renaming-files)
- [Rules](#rules)
- [Placeholders, patterns and templates](#placeholders-patterns-and-templates)
- [Choosing a rule and a date](#choosing-a-rule-and-a-date)
- [How the date is found](#how-the-date-is-found)
- [Safety](#safety)
- [Color themes](#color-themes)
- [Configuration file](#configuration-file)
- [Log files](#log-files)
- [Troubleshooting](#troubleshooting)
- [Shortcuts](#shortcuts)
- [Uninstalling](#uninstalling)
- [Support](#support)
- [License](#license)
- [Version history](#version-history)

## What it does

Banks love names like `document.pdf`, `eStmt_20251031.pdf` or `STMTCMB100_20251031_7890_SMITH_X1.pdf`. You teach the program once per account with a simple **rule**:

| Part | Example |
|------|---------|
| Search Pattern (what arrives) | `YYYYMMDD-Bank statement.pdf` |
| Rename Template (what you want) | `CapitalOne360 Savings 1234 - YYYY-MM.pdf` |
| Description (friendly name) | `CapitalOne360 Savings acct 1234` |

After that, renaming is one drag-and-drop away.  


## Your statements BEFORE (Unorganized, Confusing names, missing or incomplete Account Names/Numbers/Dates)
<img width="624" height="269" alt="before" src="https://github.com/user-attachments/assets/02974352-e71a-4be0-be56-b498077e36b7" />


## Your statements AFTER (Accurate Account Names/Numbers/Dates)
<img width="746" height="272" alt="after" src="https://github.com/user-attachments/assets/97184642-101f-45b0-9c1f-62bde5e9ebf9" />  

#

Everything happens on your own computer. Nothing is uploaded. Nothing is renamed until you confirm it, and an existing file is never overwritten.

## Requirements

- Windows 10 or 11 (64-bit)
- No installer: put the program in a folder and run it
- The folder must be writable (settings, rules and logs are saved next to the program), so avoid `C:\Program Files`
- Uses the *Cascadia Mono* font (included with Windows 11); Windows substitutes another font if it is missing

## Getting started

1. Download the latest version from the **Releases** page (`[https://github.com/MrPapaya-JRR/JRR_Financial_Statement_Renamer/releases]`).
  
2. Put the `.exe` in its own folder and run it. **Do not rename the program file** (the settings file is named after it, see [Configuration file](#configuration-file)).
3. On first run the program creates its `.ini` file with **19 sample rules** for made-up accounts. Open the **Rules** tab and replace them with your own.
4. Drag a statement into the window.

The window has a **File** menu (Reload Configuration `F5`, Open Configuration File in Notepad, Exit), a **Color Theme** menu (`F6` = next theme), five tabs and an Activity Log at the bottom.

The **Activity Log** shows timestamped messages: green = success, red = error, orange = warning, gray = details, heading color = what is being processed. It keeps the last 2000 messages and is cleared with the **Clear Log** button (the permanent record is the [rename log file](#log-files)).

## Renaming files

### Single / Multiple Files tab

**Drag and drop:** drag one or more files anywhere into the window. Processing starts immediately. For each file the program shows the old and new name and asks you to confirm.

<!-- 📸 SCREENSHOT 3: The "Rename this file?" confirmation (Old name / New name) shown over the main window. Save as docs/images/03-confirm-rename.png -->

<img width="998" height="734" alt="JRR_Financial_Statement_Renamer_renamethis" src="https://github.com/user-attachments/assets/e2f10b21-fc95-407d-a69c-ccade1d963d8" />

**Buttons:** click **Browse...** (or paste a path), then **Process File**. **Force Rule Selection...** ignores automatic matching and lets you pick any rule by hand.

What happens to a file:

| Situation | What you see |
|-----------|--------------|
| One rule matches, date is in the name | New name is built, you confirm |
| One rule matches, no date in the name | A window asks for the date |
| Several rules match | A window lists them with a preview of each new name |
| No rule matches | A window lists all rules so you can pick one (or cancel) |

### Folder tab

Browse to a folder (or drag one onto the window) and click **Process Folder**. Every file in the folder is examined (sub-folders are not), and you confirm each rename. A summary line is logged at the end. The last folder is remembered, and files that already have the right name are left alone, so running a folder again is safe.

The check box **"Ask me to pick a rule for files that match no rule"** is ticked by default. Untick it if the folder contains non-statements, so they are skipped instead of opening a window each. (A folder dropped on the window always asks.)

<!-- 📸 SCREENSHOT 4: Folder tab after "Process Folder" has finished, with the "Folder finished: N file(s) examined, N renamed" line visible in the Activity Log. Save as docs/images/04-folder-tab.png -->
<img width="1002" height="755" alt="JRR_Financial_Statement_Renamer_folder" src="https://github.com/user-attachments/assets/6e9536af-da11-423c-99f6-f973a6729d0b" />


## Rules

A rule says: *"when a file named like THIS arrives, rename it to look like THAT."*

<!-- 📸 SCREENSHOT 5: Rules tab with a handful of your own (or sample) rules listed in the Description / Search Pattern / Rename Template columns, buttons visible at the bottom. Save as docs/images/05-rules-tab.png -->
<img width="1286" height="861" alt="JRR_Financial_Statement_Renamer_rules" src="https://github.com/user-attachments/assets/db79c979-bfd4-4dbd-a928-19cab461a0d9" />


| Button | What it does |
|--------|--------------|
| Add Rule | Opens the guided Add Rule window |
| Edit Rule | Edits the selected rule (double-click does the same) |
| Clone Rule | Copies the rule, appends ` CLONE` to the description (`CLONE 2`, ... if needed) and opens it for editing |
| Use External Editor | Opens the `.ini` file in Notepad |
| Reload Config | Re-reads the `.ini` file after hand edits (`F5`) |
| Delete Rule | Deletes the selected rule after confirmation (far right on purpose) |

Every change is saved immediately.

### The Add / Edit Rule window

Four numbered steps: **Description**, **Search Pattern**, **Rename Template**, and **Test your rule**: paste a real file name and instantly see whether it matches, which date was read, and the new name.

<!-- 📸 SCREENSHOT 6 (most important): Add/Edit Rule window filled in, with a real-looking sample file name in step 4 and the green "MATCH: yes ... New name:" result visible. Save as docs/images/06-add-rule.png -->
<img width="1283" height="837" alt="JRR_Financial_Statement_Renamer_editrule" src="https://github.com/user-attachments/assets/88d0c965-7e7f-4a9e-afe3-f164a3f1925f" />


- **Insert at cursor** buttons type a placeholder into the box you were last in.
- **Start from an example** fills the boxes with one of seven ready-made examples.
- **Full guide...** opens the complete explanation.
- A live checker explains mistakes in plain English:
  - **ERROR**: the rule cannot be saved (empty pattern/template, the `|` character, characters that cannot be in a Windows file name)
  - **WARNING**: probably a mistake; you are asked whether to save anyway (no file extension, pattern matches every file, template with no date, lower-case placeholders, `MM`/`DD`/`YY` inside a capitalized word such as `ADDRESS`, file type change)
  - **TIP**: just advice
- An empty description defaults to the new file name. `Esc` cancels.

<!-- 📸 SCREENSHOT 7 (optional): Same window showing the red/orange checker text, e.g. a template without a date placeholder. Save as docs/images/07-rule-checker.png -->
<img width="1348" height="885" alt="JRR_Financial_Statement_Renamer_badrule" src="https://github.com/user-attachments/assets/9a2a35c1-f191-4301-b03e-c38d9635c29a" />


## Placeholders, patterns and templates

Placeholders must be **CAPITAL LETTERS** and mean the same in patterns and templates.

| Placeholder | Meaning | Example |
|-------------|---------|---------|
| `YYYY` | 4-digit year | 2025 |
| `MM` | 2-digit month | 10 |
| `DD` | 2-digit day | 31 |
| `YY` | 2-digit year | 25 |
| `YYYYMMDD` | year+month+day together | 20251031 |
| `MMDDYYYY` | month+day+year together | 10312025 |
| `MMDDYY` | month+day+2-digit year | 103125 |
| `YYMMDD` | 2-digit year+month+day | 251031 |
| `MONTHNAME` | month spelled out | April |
| `*` | **pattern only**: any text | |
| `######` | **pattern only**: any 6 digits | |

Rules of thumb:

- A pattern must match the **whole** file name, extension included. Capital/small letters of the fixed text do not matter; spaces, dashes and punctuation must match exactly.
- Do not write `MM`, `DD` or `YY` inside ordinary capitalized words (`ADDRESS`, `COMMON`).
- Templates cannot contain `\ / : * ? " < > |`. The `|` character cannot be used anywhere in a rule.

**Pattern examples**

| Pattern | Matches |
|---------|---------|
| `YYYYMMDD-Bank statement.pdf` | `20251021-Bank statement.pdf` |
| `document*.pdf` | `document.pdf`, `document123.pdf` (no date: you are asked) |
| `ClientStatements_1234_MMDDYY.pdf` | `ClientStatements_1234_103125.pdf` |
| `STMTCMB100_YYYYMMDD_7890_SMITH_*.pdf` | `STMTCMB100_20251031_7890_SMITH_X1.pdf` |
| `Statement-2233 - YYYY-MM-DD.pdf` | `Statement-2233 - 2025-10-31.pdf` |
| `Statement-MONTHNAME-YYYY.pdf` | `Statement-April-2026.pdf` |

**Template examples**

| Template | Creates |
|----------|---------|
| `CapitalOne360 Bank stmt - YYYY-MM.pdf` | `CapitalOne360 Bank stmt - 2025-10.pdf` |
| `ETrade Bob IRA 1123 - YYYY-MM.pdf` | `ETrade Bob IRA 1123 - 2025-10.pdf` |
| `Marcus Bank CD - YYYY-MM-DD.pdf` | `Marcus Bank CD - 2025-10-31.pdf` |

**Several accounts, same file name?** Many banks call everything `document.pdf`. Make one rule per account with the *same* pattern but different templates and descriptions. The program shows all matching rules and lets you choose.

**Not only PDF:** the file picker defaults to PDF, but a rule can match any file type; just put the extension in the pattern and the template.

## Choosing a rule and a date

One window covers every situation where the program needs your input. Its title says why it opened: *More Than One Rule Matches*, *No Rule Matched - Choose One Manually*, *Date Needed* or *Force Rule Selection*.

<!-- 📸 SCREENSHOT 8: The "More Than One Rule Matches" window (e.g. several accounts using document.pdf) showing the quick date options, Year/Month/Day drop-downs and the Rule / New file name preview list. Save as docs/images/08-choose-rule.png -->
<img width="902" height="595" alt="JRR_Financial_Statement_Renamer_rnZD8zyPYe" src="https://github.com/user-attachments/assets/f58d8704-b939-47bc-8d80-813ca91055a1" />

- **Quick date selection**
  - **LAST MONTH**: statements usually arrive the month after the statement period. Uses the 1st of last month and handles January correctly.
  - **DATE IN FILE NAME**: the date found in the name. If none was found this option reads **THIS MONTH** and uses today's date.
- The window **starts on DATE IN FILE NAME** when a date was found in the name, and on **LAST MONTH** when no date was found (the usual case for names like `document.pdf`).
- **Or choose the date yourself** with the Year, Month and Day lists. The Day list only offers days that exist in the selected month (28, 29, 30 or 31, leap years included) and updates itself when you change the Year or Month.
- The rule list previews the new file name for the selected date and updates as you change it.

Select a rule and click **OK** (or double-click it). **Cancel** or `Esc` leaves the file unchanged. The window is resizable.

## How the date is found

If the pattern has date placeholders and no `*`, `MONTHNAME` or `######`, the date is read from exactly those positions. Otherwise the program searches the whole name, trying these formats in order:

1. `YYYY-MM-DD` (separator may also be `_` or `.`)
2. `MM-DD-YYYY` (month first; `_` and `.` also allowed)
3. `MONTHNAME YYYY` (space, `-`, `_` or `.` between)
4. `YYYYMMDD`
5. `YYYY-MM` (month only)
6. `YYYYMM` (month only)

Details:

- Impossible dates are ignored: month 1-12, year 1900-2100, and the day must exist in that month (`02-30-2026` and `04-31-2026` are not accepted; a bad day is left out like a missing day, while a good year and month are still used). Long digit strings such as account numbers are not mistaken for dates.
- Two-digit years are read as `20YY`.
- **US date order:** `03-04-2026` is read as March 4th. `DD-MM-YYYY` is not supported.
- If the template has `DD` but the name has no day, the day is dropped together with its dash (no more `statement-2025-11-.pdf`).
- If no date can be found, you are asked for one.

## Safety

- You confirm every rename (old and new name are shown).
- An existing file is **never overwritten**; the rename is skipped and logged.
- A file that already has the right name is left alone.
- If a rename fails (usually the file is open in another program) the Activity Log says so.
- Every attempt (success, cancelled, failed, skipped) is written to the rename log file.

## Color themes

Four themes (Classic Blue, High Contrast, Warm Sand, Forest Green) in the **Color Theme** menu; `F6` cycles through them. The choice is remembered.

<!-- 📸 SCREENSHOT 9: A side-by-side montage (2x2) of the same tab in all four themes. Save as docs/images/09-themes.png -->
<img width="1560" height="1040" alt="montage_tight_20261209_192808" src="https://github.com/user-attachments/assets/912c30ec-68fa-4dfe-881e-df3b56bda448" />


## Configuration file

Rules and settings live in an `.ini` file next to the program, named after the program file: `JRR_Financial_Statement_Renamer.exe` uses `JRR_Financial_Statement_Renamer.ini`. It is created on first run and starts with a comment header that explains the format.

> **Warning:** if you rename the program file (for example to add a version number), it will not find its old `.ini` and starts a new one with the sample rules. Rename the `.ini` to match.

```ini
; Settings
LASTFOLDER="D:\Statements\"
THEME=0
WINDOWWIDTH=1000
WINDOWHEIGHT=720

; Rules: Search Pattern|Rename Template|Description
YYYYMMDD-Bank statement.pdf|CapitalOne YYYY-MM Bank.pdf|Capital One Bank
```

| Setting | Meaning |
|---------|---------|
| `LASTFOLDER` | Last folder used in the Folder tab |
| `THEME` | 0-3 (Classic Blue, High Contrast, Warm Sand, Forest Green) |
| `WINDOWWIDTH`, `WINDOWHEIGHT` | Window size, saved on exit (not while maximized/minimized) |

If you edit the file by hand:

- Click **Reload Config** (`F5`) afterwards.
- **Reload before** you add, edit, clone or delete a rule in the program; those actions rewrite the rules block from memory, so unreloaded hand edits to the rules would be lost.
- Comments written *between* rules are removed when rules are saved. Keep your own comments above the first rule.
- Back the file up before big changes.

Versions before 1.45 also used `WindowSize.ini` and `ThemePreference.ini`. They are no longer used and can be deleted.

## Log files

| File | Purpose |
|------|---------|
| Activity Log (in the window) | Real-time, color-coded, not saved |
| `JRR_Financial_Statement_Renamer_LOG.txt` | One line per rename attempt, e.g. `2026-04-02 14:31:07 \| SUCCESS \| document.pdf -> Chime Checking 2026-03.pdf`. Status: `SUCCESS`, `CANCELLED`, `FAILED`, `SKIPPED-EXISTS`. File names only. Delete it any time. |
| `<program name>_error_log.txt` | Technical errors only by default; trimmed automatically at about 800 KB. Set the environment variable `JRR_logpath` to store it in another folder. |

> **Privacy:** statement file names (and your rules) often contain account numbers or names. These files stay on your computer; keep that in mind before attaching them to a bug report.

## Troubleshooting

| Problem | Solution |
|---------|----------|
| "Already running" | Only one copy can run. The program normally brings the running window to the front; otherwise look for a minimized window. |
| No rule matches my file | Edit the rule, paste the real file name into the test box and read the explanation. Spaces, dashes and the extension must match exactly. |
| Wrong date in the new name | See [How the date is found](#how-the-date-is-found). `03-04-2026` is read as March 4th (US order). |
| A window opens for every file | Untick "Ask me to pick a rule for files that match no rule" on the Folder tab. |
| "Failed to rename the file" | The file is probably open in another program. |
| "...already exists" | A file with the new name is already there. Rename/move it or adjust the rule. |
| Rules disappeared / samples came back | The `.ini` was not found (program file renamed or moved). Put the `.ini` next to the program with the matching name. |
| Drag and drop does nothing | Windows blocks drag and drop into a program running "as administrator". Start it normally. |
| SmartScreen / antivirus warning | The program is not digitally signed. Download only from the official GitHub page. |

## Shortcuts

| Key | Action |
|-----|--------|
| `F5` | Reload configuration |
| `F6` | Next color theme |
| `Esc` | Close the Add/Edit Rule and rule-selection windows without saving |
| Double-click a rule (Rules tab) | Edit it |
| Double-click a rule (selection window) | Choose it |
| Drag files/folder onto the window | Process them |

## Uninstalling

Delete the program file, plus (if you do not want to keep your rules and history) `JRR_Financial_Statement_Renamer.ini`, `JRR_Financial_Statement_Renamer_LOG.txt`, `JRR_Financial_Statement_Renamer_error_log.txt`, and `WindowSize.ini` / `ThemePreference.ini` if they exist from an old version. No registry entries.

## Support

- Open an [issue](https://github.com/MrPapaya-JRR) or leave a message on the release page
- RadioDJ.ro forums: **JackRabbit**
- If this saves you time, a tip is appreciated: <https://ko-fi.com/mrpapaya>

## License

Released as **freeware**. You may use it for personal or commercial purposes, share it as you like. You may not sell it or publicly distribute modified versions.

&copy; 2025-2026 JackRabbit Radio Software

## Version history

<details open>
<summary><strong>v1.46 (current): what's new</strong></summary>

- **Date window starts on LAST MONTH** when no date can be found in the file name (statements normally arrive the month after the statement period). When a date is found it still starts on *DATE IN FILE NAME*.
- **Only valid days are offered:** the Day list shows the days that exist in the chosen month (28/29/30/31, leap years included) and follows the Year and Month lists. An impossible day in a file name (such as `02-30-2026`) is ignored instead of being used.
- **Sample rule typo fixed:** the first sample rule had a double space before the dash. Existing `.ini` files are not changed; if your first rule has the double space, remove it by hand.

<summary><strong>v1.47 (current): what's new</strong></summary>
- **Add/Edit Rule window made clearer and safer:** A rule can no longer be saved while the test file name (step 4) does not match the Search Pattern.
</details>

<details>
<summary><strong>v1.45: what's new</strong></summary>

- **Color themes are back:** four themes in a *Color Theme* menu (`F6` = next), plus a rounded custom tab bar; Activity Log colors follow the theme.
- **Completely new Add/Edit Rule window:** numbered steps, plain-English hints, one-click placeholder buttons, examples drop-down, live "test your rule" box and a live checker. The Rules list has separate columns.
- **Date/pattern engine rewritten** around one placeholder scanner. Fixed: `YYYYMMDD` patterns never matched; more special characters are escaped; dates are validated; templates understand the same placeholders as patterns.
- **One "choose a rule" dialog** instead of two. Fixed: LAST MONTH picked the wrong year in January; the multiple-match dialog ignored the day from the file name.
- **Rename safety:** never overwrites an existing file; skips files that already have the right name.
- **Folder:** "ask me when no rule matches" option; files are listed before renaming.
- **One `.ini` for all settings** (last folder, theme, window size); window size saved on exit. `WindowSize.ini` is no longer used.
- **Fixed:** crash when the `.ini` was missing on first start; Help/About tab numbering; descriptions containing `|`.
- Help and About rewritten; logging defaults to errors only.

</details>

<details>
<summary><strong>Full history (v1.00 - v1.44)</strong></summary>

| Version | Change |
|---------|--------|
| v1.00 | Basic GUI layout with lots of placeholder elements |
| v1.10 | All functions made functional |
| v1.11 | Trailing backslash added automatically; dynamic GUI resizing; improved Help and About |
| v1.12 | Routines for generic file names such as `Document.pdf` |
| v1.13 | Date input fields for "mystery" files; improved window resizing |
| v1.14 | Drag a file into the Single File tab |
| v1.15 | Fixed a pattern matching bug |
| v1.16 | Drop-down lists for year/date in the multiple-match window; Folder tab remembers last folder |
| v1.17 | Uses shared include for path handling; Activity Log auto-scroll; enhanced month dialog |
| v1.18 | Window size persists between sessions |
| v1.19 | Color-coded logging that actually works |
| v1.20 | More color-coded logging fixes |
| v1.21 | Better single-instance check (brings running window to the front) |
| v1.22 | Color theme system integrated |
| v1.23 | Tab for choosing the color theme |
| v1.24 | Better file detection (same name, different size/date no longer mistaken for the same file) |
| v1.25 | More date formats: YYYYMMDD, YYYY-MM-DD, MMDDYY, YYMMDD, individual YYYY/MM/DD |
| v1.26 | Multiple-match preview shows new names with updated dates |
| v1.27 | `.ini` comments and formatting preserved; explanatory header added if missing |
| v1.28 | Fixed: selection window forgot the highlighted item after a date change |
| v1.29 | Clone Rule, Use External Editor; Delete Rule moved to the right for safety |
| v1.30 | Fixed a year matching logic issue |
| v1.31 | Removed selectable color themes (hard-coded colors for a while) |
| v1.32 | Stripped out unused theme code |
| v1.33 | Removed Settings tab; double-click to edit rules |
| v1.34 | Names with no parseable date (e.g. `eStatement for 0001233433_1-9.pdf`) now trigger the date dialog |
| v1.35 | When no rule matches, all rules are shown to choose from |
| v1.36 | Fixed stray dash (`statement-2025-11-.pdf`) and a January year edge case |
| v1.37 | Day (DD) selection in the multiple-match dialog |
| v1.38 | Easier-to-understand rule editing window; errors written to a log file |
| v1.39 | Tab renamed "Single / Multiple Files"; dropping files starts processing automatically |
| v1.40 | `MONTHNAME` placeholder and spelled-out month detection |
| v1.41 | No-match dialog pre-fills the date from the file name; Force Rule Selection button |
| v1.42 | `MM-DD-YYYY` (also `_` and `.`) detection; US date order assumed |
| v1.43 | Fixed month default in the selection dialogs |
| v1.44 | Work on making rename rules easier to understand |

</details>
