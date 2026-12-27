# SheetExtentBerth

[配布ZIPをダウンロード](./SheetExtentBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Offline, monotone repair of stale existing SpreadsheetML worksheet dimension metadata in a narrowly supported passive XLSX package. When an explicitly present cell falls outside the declared used range, expand only the existing dimension ref to the union of the declared rectangle and all explicit cell coordinates. Never shrink, infer a missing declaration, fill empty cells, edit formulas/styles/values, or recalculate anything.

A preliminary synthetic worksheet had four existing values in A1:H10 but declared A1:A1. openpyxl 3.1.5 read-only iteration returned just one value; normal mode returned all four, and LibreOffice Calc's re-save also recovered the expected dimensions. openpyxl documents reset_dimensions() as a reader-specific workaround. This tool writes a separate repaired package for dimension-dependent consumers, while checking and preserving every non-target part payload and every non-target byte in modified worksheets.

日本語（配布ZIP内: README.ja.md） · Diagram（配布ZIP内: docs/extent.svg） · Verification（配布ZIP内: docs/verification.md）

## Use

Python 3.10+ standard library only. No network, spreadsheet application or extra dependency for the converter.

~~~sh
python3 sheet_extent_berth.py check examples/native/stale-all/source.xlsxdata
python3 sheet_extent_berth.py fix examples/native/stale-all/source.xlsxdata fixed
python3 sheet_extent_berth.py restore fixed/candidate.xlsx fixed/receipt.json restored.xlsxdata
~~~

Fresh output directory and absent restore destination required. READY = one or more dimensions expand; NOOP = all explicit cells already enclosed; HOLD (exit 2) = unsupported or inconsistent. Successful fix writes candidate.xlsx, receipt.json and report.json. Original is not overwritten. Restore status RESTORED_PARTS means every original uncompressed OPC part byte matches its recorded digest. **ZIP container compression bytes are not promised identical**; report explicitly says whether the original full ZIP hash matches. Keep original separately. Receipt stores original/new range tokens and both package/part digests; it is not an independent backup or signature.

## Supported profile

Plain ZIP/OPC with standard transitional SpreadsheetML, bounded members and exact ordinary local/central ZIP layout; no extra fields, archive/member comments, data descriptors, ZIP64, encrypted, signed, external or active parts. Explicit internal workbook relationships and content type coverage. Canonical worksheets under xl/worksheets/sheetN.xml, no orphan sheets, only standard workbook/styles/theme/sharedStrings/core and app properties as supported ancillary parts. 1–64 sheets, 32 MiB compressed, 64 MiB expanded total, 16 MiB per part, 80 entries; each worksheet at most 100,000 explicit cells, range area at most 4,000,000 cells. UTF-8 XML without DTD/entity declarations. Existing unique self-closing dimension ref in A1 spelling, explicit sorted unique row/cell coordinates within Excel bounds. Simple static numbers, booleans, inline text, simple shared strings and styled blank cells. All existing c elements count, including blanks with styles. Root/layout profile is limited to standard passive sheet properties/views/data/margins, simple rows; no merge, column styles, formulas, tables, hyperlinks, drawings, sheet protection, defined names, external references, custom extension structures or unknown properties.

HOLD if declared range missing, reversed, unparseable, oversized, or outside profile, if package or relationship ambiguous, or if resulting bounding rectangle exceeds the limit. The tool does not try to determine the true minimum used range when the declared rectangle is already broad; it only repairs underdeclaration relative to explicit c cells. This is not a universal XLSX validator or security scanner.

## Evidence and replay

Independent oracle 960 workbooks (786 READY, 174 NOOP), 1,885 worksheets, 1,212 expansions and 14,832 previously out-of-range explicit cells, total 22,362 explicit cells including 4,534 styled blanks, 6,433 unchanged parts; 4,966,251 original uncompressed part bytes exactly recovered. 33 input and 10 receipt HOLD checks. One separate compression-level control proves that container byte identity may differ while original part payloads remain exact.

Native release suite opens **only checked candidate and independently authored canonical reference** workbooks: 12 pairs, openpyxl normal and read-only 48 loads, 15 sheets, 30 values and four styled blanks. Four selected candidate/reference pairs: eight actual Calc re-saves and 16 readback loads, six sheets, 13 values and two styled blanks per variant set, all matched. See verification（配布ZIP内: docs/verification.md） for exact counts, scope, preliminary original reading and native limits.

~~~sh
sh tests/verify_release.sh replay
~~~

Requires openpyxl and LibreOffice for extra verification, not core use. All examples are original static synthetic workbooks; no external assets, actual account data, personal information or active formulas. Source/restored files use .xlsxdata so converter inputs are distinguished from candidate.xlsx. MIT original code and synthetic data. Full replay compares all recorded artifacts byte-for-byte; Calc's own binary outputs are not distributed because they contain runtime-dependent metadata.
