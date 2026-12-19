<img width="1235" height="1047" alt="reghive-currentversion" src="https://github.com/user-attachments/assets/1388e9fe-8d83-48a9-bef7-b1828b24c506" />


# RegHive

Total Commander Lister plugin (WLX) for **raw Windows registry hive files**:
`SOFTWARE`, `SYSTEM`, `SAM`, `SECURITY`, `DEFAULT`, `NTUSER.DAT`,
`UsrClass.dat`, `COMPONENTS`, `*.hiv`. Press <kbd>F3</kbd> on such a file and
you see its keys and values as in Regedit.

Version 0.2.0 · 32 and 64 bit · English, German, Russian, Ukrainian · MIT License

## Why RegHive?

A hive file is the registry as it is stored on disk. Windows keeps the live
ones locked, but copies of them turn up in places where Regedit can't help:

| Situation | Without RegHive | With RegHive |
|---|---|---|
| Backup, old drive, mounted image, shadow-copy snapshot (e.g. via VSCopy) | `reg load` as administrator, look around, don't forget `reg unload` | <kbd>F3</kbd> – no admin rights, nothing is mounted |
| "What did this setup change?" | export twice, compare text files | open the newer hive, right-click → *Compare with file…* |
| A PC that no longer boots | rescue system, load the hive into a foreign registry | open the file from the rescue system or the disk |
| Send one key to someone | load the hive, export in Regedit, unload | right-click → *Export key as .reg…* |

RegHive is **read-only**. It never writes to the file it shows and never
mounts anything into the running registry.

## Installation

Open the plugin archive in Total Commander and confirm; `pluginst.inf` does
the rest. Manually: copy `RegHive.wlx64` (64-bit TC), `RegHive.wlx` (32-bit TC)
and `reghive.lng` into one folder and add the plugin under
*Configuration → Options → Plugins → Lister plugins*.

**Updating from 0.1:** version 0.1 did not recognise hives without an
extension (`SOFTWARE`, `SYSTEM`, …). Total Commander keeps the old detect
string in `wincmd.ini`, so remove the plugin and add it again – or set
`[ListerPlugins]` → `n_detect=` to `[0]="r" & [1]="e" & [2]="g" & [3]="f"`.
RegHive now recognises a hive by its content (signature `regf`), not by its
name, so transaction logs such as `.LOG1` or `.regtrans-ms` are left alone.

## What you see

- **Left** the key tree, **right** the values with name, type, data and a hint.
- **Status line:** the full key path (`HKLM\SOFTWARE\Microsoft\…`), time of the
  last change, number of values and subkeys.
- **Lister title:** where the hive belongs (`HKLM\SOFTWARE`) and when it was
  last written. Helpful because Total Commander often opens a temporary copy
  (`…\Temp\_tc\SOFTWARE`) whose name tells you nothing.
- **Data:** strings, numbers (decimal and hex), multi-strings, a hex preview
  for binary data. Binary values that are really text (for example
  `StoreFormatVersion` = `"0.0.0.6"` in `COMPONENTS`) are shown as text too.
  Names with umlauts, Cyrillic and other non-Latin characters are shown correctly.
- **Hint** – what to keep in mind before copying a value to another PC:

  | Hint | Meaning |
  |---|---|
  | SID | contains a user or group ID (`S-1-5-…`) that only exists on that machine or domain |
  | Path | contains a fixed drive path (`C:\…`) |
  | Env var | `REG_EXPAND_SZ`: the path depends on environment variables |
  | Text | binary value that contains UTF-16 text |

- **Warnings** at the end of the status line:
  - *Hive not closed cleanly* – the file was copied while Windows was writing
    to it. The newest changes are then still in `.LOG1`/`.LOG2` next to it;
    you see the state before them.
  - *Header checksum wrong* – the header of the file is damaged.
  - *n unreadable entries skipped* – damaged parts are left out, everything
    else is shown. (0.1 gave up at the first damaged spot.)

<img width="1306" height="1047" alt="reghive-mounteddevices" src="https://github.com/user-attachments/assets/40b66cc5-914b-400b-8f0c-67c0e10607ca" />


*`SYSTEM\MountedDevices`: USB stick and DVD drive appear as readable text (hint *Text*), the disks `C:` and `E:` as hex. Regedit shows all of them as hex.*

## Working with it

| Action | How |
|---|---|
| Search key names, value names and text values | Lister search (<kbd>F7</kbd>), then *Find next* |
| Next / previous file | Lister's next/previous file – the same window is reused |
| Copy | <kbd>Ctrl</kbd>+<kbd>C</kbd> or *Edit → Copy*: tree = key path, list = selected lines as `name = data` |
| Select all values | <kbd>Ctrl</kbd>+<kbd>A</kbd> in the list or *Edit → Select all* |
| Context menu | right mouse button or <kbd>Shift</kbd>+<kbd>F10</kbd> |
| Hex view of a value | right-click a value → *Hex view* (close with <kbd>Esc</kbd>) |
| Resize tree and list | drag the bar between them – the width is remembered |

### Jump to the live registry

Right-click a key or a value:

- **Open in Registry plugin** – opens the same key in a new Total Commander
  tab in your registry file system plugin and puts the cursor on the value.
  The Lister closes (can be switched off). Which plugin: *Settings → Jump
  target*. *Automatic* finds *Registry* (Knyazev) or *RegistryExtreme*; the
  list shows every file system plugin of your Total Commander under the name
  it has there; *Own address…* takes any address as in the path line, e.g.
  `\\\RegistryExtreme\`. RegHive appends the key path.
- **Open in Regedit** – Regedit opens at the key, even if it is already
  running. From 32-bit Total Commander, too, the 64-bit Regedit opens – Windows
  would otherwise quietly start the 32-bit one
  ([File System Redirector](https://learn.microsoft.com/en-us/windows/win32/winprog64/file-system-redirector)).

RegHive finds out where a hive belongs from the name stored *inside* the file, not
from the file name: `SOFTWARE` → `HKLM\SOFTWARE`, `SYSTEM` → `HKLM\SYSTEM`,
`SAM` and `SECURITY` → `HKLM\…`, `DEFAULT` → `HKU\.DEFAULT`,
`NTUSER.DAT`/`UsrClass.dat` → `HKCU` – **only if it is your own profile**.
For hives that are not mounted in the running system (`COMPONENTS`, other
users' profiles) both entries are greyed out, because the jump would land
in the wrong place.

Keep in mind: the live key shows *today's* state. The file may be older –
that difference is often exactly what you are looking for.

### Export key as .reg

Writes the key with all subkeys in Regedit format (UTF-16), ready for Regedit,
`reg import` or RegistryExtreme. `\` and `"` in names are escaped;
`REG_EXPAND_SZ`, `REG_MULTI_SZ` and `REG_QWORD` are written as `hex(2)`,
`hex(7)` and `hex(b)`, and strings that contain line breaks or data after
the end as `hex(1)` – so an import restores the exact bytes. Hives that are
not mounted live are exported below `HKEY_LOCAL_MACHINE\<hive name>`, the
place `reg load HKLM\<name>` would use. **Check the root key in the file
before you import it.**

### Compare two hives

Right-click the tree → *Compare with file…*. Keys and values are marked
`[+]` only in file B, `[-]` missing in file B, `[~]` changed somewhere below.
Names are matched regardless of case, as Windows does. Typical use: a
snapshot before and after installing a program.

## Settings

Right-click → **Settings**. Each click is saved at once to `reghive.ini`
next to the plugin and takes effect immediately. The menu reads the file
every time it opens, so changes made by hand show up too.

| Menu | `[Settings]` key | Values |
|---|---|---|
| Windows colors (tick) | `TcColors` | `0` = ticked, `1` = colors from Total Commander |
| Light/dark like Total Commander / always light / always dark | `ColorMode` | `0` / `1` / `2` |
| Close Lister after jump to Registry plugin | `CloseLister` | `1` / `0` |
| Language | `Language` | `auto`, `eng`, `deu`, `rus`, `ukr`, … |
| Reset splitter | `TreeWidth` | tree width in ‰ of the window (default `350`) |
| Jump target | `JumpTarget` | address such as `\\\Registry\`; empty = automatic |

Without the tick at *Windows colors* RegHive uses `BackColor`/`ForeColor` from `[Colors]`
or `[ColorsDark]` in your `wincmd.ini` – including your own colours and a
section redirected by ThemeStage – so the Lister matches your file panels.

## Translations

`reghive.lng` contains one section per language (`[eng]`, `[deu]`, …). The
section is chosen from the name of Total Commander's language file
(`WCMD_DEU.LNG` → `[deu]`). To add a language, copy `[eng]`, rename it and
translate it – or put a single file `Lang\<code>.lng` next to the plugin (the
section header is optional there); it then also appears under
*Settings → Language*. UTF-16 and UTF-8 are both accepted. Missing texts fall
back to English. Translations are welcome.

## Limits

- The whole hive is read into memory when it is opened (a 110 MB `SOFTWARE`
  in under a second); the tree only fills a branch when you expand it. In
  32-bit Total Commander a large hive still needs a lot of memory.
- Changes that exist only in `.LOG1`/`.LOG2` are not applied (you get a warning).
- Deleted keys in free space are not recovered.
- In compare mode a renamed key appears as removed + added; search and hex
  view are not available there.

## What RegHive writes

Only `reghive.ini` next to the plugin, the `.reg` files you export, and –
when you use *Open in Regedit* – Regedit's own value `LastKey` in
`HKCU\Software\Microsoft\Windows\CurrentVersion\Applets\Regedit`. That is
the place where Regedit remembers which key to show on start.

## See also

- **VSCopy** – shadow copies in Total Commander; <kbd>F3</kbd> on a hive inside a snapshot opens it in RegHive.
- **StartupLens** – startup entries and services; jumps into the same Registry plugin.
- **Registry** (file system plugin) – browse and edit the live registry; target of the jump.

## License

MIT
