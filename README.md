# Register of inconsistencies in the laws of Bangladesh

A register of 603 inconsistencies found across the acts in force on [bdlaws.minlaw.gov.bd](http://bdlaws.minlaw.gov.bd) and the Constitution of Bangladesh: conflicting definitions, contradictory rules, dead references, broken section references, citation errors, Bangla and English mismatches and constitutional conflicts.

**Status: draft for lawyer review. This is a research compilation, not legal advice.**

## How the site is organised

- **Home**: the Constitution first, with its entries counted by Part, then every other law with a link to its official text.
- **The Constitution**: all entries that touch it, grouped by Part and Article.
- **A law's page**: the entries that involve that law, the other laws they are set against (each linked), and a link to the official text.
- **All entries**: the whole register in one searchable list.

## About the entries

- Entries marked *Read by Claude* were checked in full against the text.
- Entries marked *Found by regex, reviewed by Sonnet* were flagged by pattern searches over every act (wrong act numbers or years in citations, references to sub-sections or clauses that do not exist, differing ages on the same question) and then read against the full text by a separate model reviewer, which kept only the ones it confirmed.
- Entries marked *Machine-screened, confirmed by Sonnet* were flagged by a language model and then read in full by a separate model reviewer, which confirmed them and tagged each as a conflict, a disparity between two nationwide laws, an outdated reference or a constitutional issue.
- Entries marked *Machine-screened, unsure after Sonnet review* could not be settled from the text alone and are all rated Needs legal review.
- Differences between separate laws for separate places or bodies (two cities' police acts or development authorities, two universities, two state banks) are not counted as inconsistencies, because each city or institution may lawfully have its own rules. They are listed apart, on the site's Separate bodies page and in the spreadsheet's "Separate bodies (not counted)" sheet.
- Flags the reviewer rejected, or found to repeat another entry, are not on the site. They are listed with reasons in the spreadsheet's "Rejected on review" sheet.
- Every entry quotes both provisions it compares, so each one can be checked against the official source.
- Each entry's laws were matched to the bdlaws index by title, so a law page can occasionally miss an entry whose law is named in an unusual way.

## Files

`index.html` is a single static page with no build step. It reads `entries.json` (the entries, each tagged with the ids of the laws it involves), `laws.json` (every law in the bdlaws index with its year, status and entry counts) and `separate.json` (the differences between separate laws for separate places or bodies, which are not counted as inconsistencies).
