---
name: quiet-lzjin
description: Read, search, edit and organize the user's Quiet notes library (documents, Markdown notes, boards, databases — 数据库) with the `quiet-lzjin` command line tool. Use it whenever a task touches the user's notes or knowledge base — "my notes", "my library", "Quiet", 笔记, 笔记库, 文档库, 知识库, 周报, 会议纪要, 待办, 数据库 — to find or summarize something in them, write a new note, update or reorganize existing ones, collect todos, query or fill a data table, or draw a diagram on a board. Edit the library through `quiet-lzjin`, not by writing its files directly.
---

# Quiet: the user's notes library

Quiet keeps notes as plain files in the folders the user opened in it:
`.xml` documents, `.md` notes, `.excalidraw` boards and `.sqlite` 数据库. The
user edits them in the app; you work on the same files with `quiet-lzjin`, which
keeps them valid, rewrites links when a document moves, keeps every replaced
text as a version, and refuses to overwrite a change made since you read.

## First: is `quiet-lzjin` there?

Run `quiet-lzjin version`. If it is not found, it ships inside the Quiet app:

- **macOS**: ask the user to click Settings › Agent › Install Command (设置 › Agent › 安装命令行工具; Agent Connector in 0.2.0) in
  Quiet (it links `quiet-lzjin` into `~/.local/bin`), or do it yourself:
  `mkdir -p ~/.local/bin && ln -sf /Applications/quiet-lzjin.app/Contents/MacOS/quiet ~/.local/bin/quiet`
  (the app may be in `~/Applications` instead). If `~/.local/bin` is not on
  the PATH, add `export PATH="$HOME/.local/bin:$PATH"` to `~/.zshrc` (or the
  user's shell profile) and call `~/.local/bin/quiet` until a new shell.
- **Windows**: the installer puts `quiet.exe` on the user's PATH (open a new
  terminal); otherwise it is in the install folder beside `quiet_md.exe`,
  `%LOCALAPPDATA%\Programs\quiet.md\` by default.
- **Linux**: `bin/quiet` in the `.tar.gz` package; the AppImage runs it when
  called through a link named `quiet-lzjin` (`ln -sf /path/to/quiet-md-*.AppImage ~/.local/bin/quiet`).
- No Quiet, or an app without `quiet-lzjin` in it: ask the user to download
  the latest Quiet from https://quiet.md and open it once.

Then `quiet-lzjin ls` lists the folders the app has open: you are set.

## Commands

```
quiet-lzjin ls [FOLDER] [-r] [--kind doc|md|board|table]   what is there (no folder: the top folders)
quiet-lzjin find WORDS… [--in FOLDER]        documents holding every word, with matching blocks and refs
quiet-lzjin outline DOC                      headings with refs and sizes: read this before a long document
quiet-lzjin read DOC#REF --section           one section (refs look like #3~k7f2); the whole: quiet read DOC
quiet-lzjin blocks DOC --kind todo --undone  blocks by kind, text, state
quiet-lzjin new TITLE [--in FOLDER] --md '…' a new document from Markdown (--kind md|board|table)
quiet-lzjin insert DOC --end-of HEADING --md '…'   add to a section (or --after REF, --start, --end)
quiet-lzjin replace DOC#REF --section --md '…'     rewrite a block or a heading's section
quiet-lzjin set DOC#REF --text '…' | --done  change one block
quiet-lzjin run script.js                    a JavaScript script against `lib`: many steps, one transaction
quiet-lzjin folders add PATH                 put a folder in the app's sidebar (where it is); folders remove NAME
quiet-lzjin open DOC#REF                     show the user a document in the app, at that block
```

Paths start at a top folder's name (`Quiet.md/工作/周报`, extension optional);
a title only one document has works too. New content is Markdown;
`[[path or title]]` links another document. Reads print the document's
**rev**: pass it back with `--expect-rev REV` when you write. Every write
takes `--dry-run`. Use `quiet-lzjin run` instead of many commands when the steps
do not need your judgement in between.

**数据库.** Rows have ids (`r12`); values are text as the app shows them and
are written as if pasted.

```
quiet-lzjin table 书单                                      tables, views, fields and rows
quiet-lzjin table 书单 --view 在读 --where '评分 >= 8' --sort 评分:desc --fields 书名,评分
quiet-lzjin table 书单 --group 状态 --stats --as md         grouped, with each column's 统计
quiet-lzjin table add 书单 --set 书名=三体 --set 状态=在读
quiet-lzjin table update 书单 --where '状态 = 想读' --set 状态=在读 --dry-run
quiet-lzjin table delete 书单 r12
quiet-lzjin table field add 书单 评分 --type rating          fields, views, tables: quiet help table
```

For everything else (the script API, conditions and date ranges, boards,
history, imports) read `references/guide.md` next to this file, or run
`quiet-lzjin guide`; `quiet-lzjin help COMMAND` shows one command.

## Working in someone's library

These are the user's own notes; they may have the app open while you work.

- Read before you write: `outline`, then only the sections you need.
- Prefer adding over rewriting. Do not delete, move, rename, restore or
  rewrite whole sections of existing documents unless the user asked for it.
- For a change across several documents, or a large one, run it with
  `--dry-run` first and show the user the diff when it is not clearly what they asked.
- Put new documents where the user said; if they did not say, where related
  documents are, and tell them where.
- After writing, tell the user what changed: the paths, and what was added or changed.
- If you got it wrong, undo it: `quiet-lzjin history DOC`, then `quiet-lzjin restore DOC 1`.
- On `stale_ref`, `stale_rev` or `conflict` the document changed since you read
  it (the user may be typing in it): read it again and redo the edit; never force it.
- Never write the library's files directly, and leave its `.quiet/` folder alone.
