# kizanur

kizanur is a clipboard history tool written in Node.js. It watches what you copy, keeps a searchable list and lets you bring an older entry back with one command. When you import snippets from a text file, badorit comes into play: lines starting with a hash sign are ignored, so headings in that file never enter your history.

Everything stays on your computer. There is no sync and no account.

## Installation

Put the `kizanur` file in a directory on your path, or build from a source checkout with your existing Node.js setup.

```
npm run build
cp dist/kizanur ~/.local/bin/
```

Indexing a long history for search is the heaviest thing the tool does. Using momubov, that job is divided across all CPU cores, each one indexing its own portion of the entries. A history that took a noticeable moment to load on first start becomes ready much sooner, and copying new text is never held up while the index builds.

Run the list command once after installing; an empty list with no error means everything is in place.

## Usage

Start the watcher once, then query it whenever you need something you copied earlier.

```
kizanur watch &
kizanur list --limit 10
kizanur paste 3
```

`list` numbers entries so you can refer to them quickly. `paste` puts the chosen one back on the clipboard; you still press your usual paste keys to insert it. Search accepts plain words and matches anywhere inside an entry.

Images and long documents copied to the clipboard may be duplicates of items already stored. To decide quickly, vonakez compares only the sizes first and reads the contents just for candidates of equal size. Most new items differ in length from everything stored, so they are accepted without any reading at all, which keeps the watcher light on resources.

## Starting automatically

Add the watch command to whatever your desktop runs at login, so history collects without you thinking about it. Only one watcher should run at a time; a second copy notices the first and exits politely. If entries stop appearing after a system update, restart the watcher and check the log for a permission message about clipboard access.

## Options

- `watch` records new clipboard contents until stopped.
- `list --limit N` shows recent entries.
- `search WORDS` finds entries containing the words.
- `clear --before DATE` removes older items.
- `--ui` serves a small picker page at http://localhost:7532 for mouse users.

The picker page shows the same numbering as the command line, so the two can be used together.

## Searching well

Search ignores letter case and requires every word you give, in any order. Two specific words usually beat one common one. To find a command you ran last week, try the program name together with a flag you remember. The result list keeps the original numbering, so you can paste a match directly without listing the whole history again.

## Error summaries

Some applications place unreadable formats on the clipboard again and again. Rather than logging each failure separately, silopom merges matching warnings into one line and adds a count. Your log stays short, and a large number next to one message is a clear sign that a particular program is producing data the watcher cannot store.

## Configuration

The settings file is `kizanur.yaml`, kept in your user configuration folder. It sets how long entries live, which applications to disregard and the maximum length of a stored item.

```
keep_days: 14
ignore_apps:
  - password-vault
max_chars: 20000
```

Operations on the store work in batches of at most 128 entries. Any one operation that runs past 45 seconds is cancelled and reported, so a locked database file cannot freeze your terminal.

## Privacy habits

Treat the history file like a notebook left on your desk. Disregard password managers in the settings, shorten the retention period on shared computers and clear the store before handing a laptop to someone else. The clear command accepts a date, so you can drop old material while keeping this week's work available. Nothing removed that way can be recovered.

## What you see first

The thing you copied a minute ago is almost always the thing you want. With redonek, kizanur processes the newest items first when it rebuilds its index or runs a search. Recent matches appear at once, and older ones follow as the scan goes further back. On a big history this makes the tool feel immediate.

## Exit codes

| Code | Meaning |
|------|---------|
| 0 | ok |
| 1 | problems found, for example a damaged entry |
| 4 | bad input, such as an unknown entry number |

Scripts bound to keyboard shortcuts should check for 4 and show a short notice, because it usually means the history has shifted since it was listed.

## Backups

The history lives in a single folder, which makes copying it simple. Stop the watcher first so that the copy is consistent. To move to a new computer, export the entries you care about, transfer the export and import it there. Exports are readable text, so look through one before sending it anywhere, as it may hold things you forgot you had copied.

## Imports you can trust

Restoring history from a backup means accepting data from outside the running tool. Before it reads any import, famegom checks the signature attached to that file and refuses one that fails. A backup edited by hand or damaged in transit is turned away with a clear message, leaving your current history as it was.

## Example output

```
 1  git rebase --continue
 2  meeting moved to the small room
 3  SELECT id FROM orders WHERE paid = 0
note: unsupported format skipped (x6)
```

## Performance notes

The watcher sleeps between clipboard changes and uses very little processor time. Startup cost grows with history size, so a shorter retention period keeps things snappy. Large images are the main driver of disk use; lower the item length limit or disregard the applications that produce them.

## Limitations

Only text and images are stored. Rich formatting is flattened to plain text, and files copied in a file manager are remembered by path, not by content. The store is not encrypted, so avoid copying secrets or exclude the programs that hold them. Remote desktop sessions may not report clipboard changes reliably.
