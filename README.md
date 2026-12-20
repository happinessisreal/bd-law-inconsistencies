# Register of inconsistencies in the laws of Bangladesh

A register of 1,279 inconsistencies found across the acts in force on [bdlaws.minlaw.gov.bd](http://bdlaws.minlaw.gov.bd) and the Constitution of Bangladesh: conflicting definitions, contradictory rules, dead references, broken section references, citation errors, Bangla and English mismatches and constitutional conflicts.

**Status: draft for lawyer review. This is a research compilation, not legal advice.**

## How the site is organised

- **Home**: the Constitution first, with its entries counted by Part, then every other law with a link to its official text.
- **The Constitution**: all entries that touch it, grouped by Part and Article.
- **A law's page**: the entries that involve that law, the other laws they are set against (each linked), and a link to the official text.
- **All entries**: the whole register in one searchable list.

## About the entries

- Entries marked *Read by Claude* were checked in full against the text.
- Entries marked *Found by regex, reviewed by Sonnet* were flagged by pattern searches over every act (wrong act numbers or years in citations, references to sub-sections or clauses that do not exist, differing ages on the same question) and then read against the full text by a separate model reviewer, which kept only the ones it confirmed.
- Entries marked *Machine-screened* were flagged by a language model and have their quotes checked against the official text, but nobody has read each pair in full yet. Many of them are probably intended differences.
- Every entry quotes both provisions it compares, so each one can be checked against the official source.
- Each entry's laws were matched to the bdlaws index by title, so a law page can occasionally miss an entry whose law is named in an unusual way.

## Files

`index.html` is a single static page with no build step. It reads `entries.json` (the entries, each tagged with the ids of the laws it involves) and `laws.json` (every law in the bdlaws index with its year, status and entry count).
