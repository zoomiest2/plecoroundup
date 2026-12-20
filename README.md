# plecoroundup
This is a tool that will allow Mandarin students to quickly save phrases into pleco flashcard format, and export to a file.

## Pleco Phrase Catcher

There are two versions of the same tool.

| | Public version | claude.ai version |
|---|---|---|
| File | `index.html` | `claude/pleco-capture.html` |
| Address | https://zoomiest2.github.io/plecoroundup/ (once GitHub Pages is on) | https://claude.ai/artifact/KqCEQ3ZENgwUqwmWYAVeSW (private) |
| Who can use it | Anyone, no login | The owner, and anyone it's shared with on claude.ai |
| Where cards are kept | That browser only | Synced to your Claude account |
| Missing Chinese or English | **Translate ↗** link opens Google Translate | **Fill with Claude** fills it in |
| Export | Downloads a .txt file | Saves a .txt file |

### What it does
- **Capture:** paste many phrases at once. The parser accepts one phrase per line (fields split by `|`, tab, ` - ` or `=`), lines with no separator (`谢谢 xièxie thank you`), or blocks of 2–3 lines separated by a blank line. Latin words inside Chinese (`你现在正在使用VPN吗？`) stay with the characters.
- **Fill gaps:** pinyin is generated from the characters (pinyin-pro).
- **Export:** writes a Pleco plain-text import file: a `//Category` line, then one card per line as `characters<TAB>pinyin<TAB>English`. In Pleco: Flashcards → Import / Export → Import Cards.
- **Clear:** after importing, delete exported cards to start a fresh batch.

### Turning on the public site
In this repository on GitHub: **Settings → Pages → Build and deployment**, set Source to **Deploy from a branch**, Branch to **main** and folder **/ (root)**, then Save. The site appears at https://zoomiest2.github.io/plecoroundup/ within a few minutes.

### Making changes
The parser and layout are shared, so a fix usually belongs in both files. The claude.ai version is republished to its address from a Claude Code session (Artifact publish with `url` set to the address above).
