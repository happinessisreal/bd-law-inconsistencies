# Register of inconsistencies in the laws of Bangladesh

A register of 603 inconsistencies found across the acts in force on [bdlaws.minlaw.gov.bd](http://bdlaws.minlaw.gov.bd) and the Constitution of Bangladesh: conflicting definitions, contradictory rules, dead references, broken section references, citation errors, Bangla and English mismatches and constitutional conflicts.

**Status: draft for lawyer review. This is a research compilation, not legal advice.**

## How the site is organised

The site is plain HTML: no CSS, no JavaScript, only the browser's own styling. There is no search box, so use your browser's find (Ctrl+F).

- **Home**: where to start, the kinds of entry and how to read them.
- **The Constitution**: all entries that touch it, grouped by Part and Article.
- **Laws**: every law that appears in an entry, most entries first. Each law's page lists its entries, the other laws they are set against (each linked) and a link to the official text. A second page lists every law in the bdlaws index.
- **Kinds of entry**: one page per kind (dead reference, contradictory rule and so on), each with a contents list.
- **Separate bodies**: the differences that are not counted as inconsistencies.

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

The pages (`index.html`, `constitution.html`, `laws.html`, `laws-all.html`, `separate.html`, `kind-*.html` and one `law-<id>.html` per law) are generated from the three data files by a script, so they are not meant to be edited by hand.

- `entries.json`: the entries, each tagged with the ids of the laws it involves.
- `laws.json`: every law in the bdlaws index with its year, status and entry counts.
- `separate.json`: the differences between separate laws for separate places or bodies, which are not counted as inconsistencies.

An earlier version of the site, styled in the Swiss manner and driven by JavaScript, is in the git history (commit 07a0436).
