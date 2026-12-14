In this file, the agents must maintain the change history, record the decisions made, keep an up-to-date map of all repository files explaining their purpose, explain the directives to be followed, and document how new decisions translate into new or updated directives and files. This documentation file can grow as much as convenience requires. At the same time, information about old decisions, functionalities, or actions that are no longer applicable and whose interest has become only historic may be erased.

# Hello Needle project record

Created and directed by **Alfredo Llaquet-Alsina**. Implemented by **ChatGPT**. Leopold Luley and the Clapgrep contributors wrote the application from which this project derives. Keep both credits specific to their work. [Attribution](NOTICE.md)

[Decisions and ancestry](#decisions-and-ancestry) · [Decisions and the files they govern](#decisions-and-the-files-they-govern) · [Desktop controls](#using-the-desktop) · [Document readers](#search-preview-and-supported-formats) · [Worker protocol](#desktop-to-worker-protocol) · [Building and packaging](#build-install-and-package) · [Verification](#verification-including-native-appearance) · [Repository file map](#repository-file-map)

## How to maintain this record

This file is the living manual for decisions, development notes, controls, source responsibilities, build procedures, and verification. Update the affected sections **in the same change as the program**. Replace superseded instructions and date substantive decisions. Report tested systems and evidence precisely. The README describes the application for someone installing or using it. The license texts, fixtures, and automated tests are the authoritative artifacts for their respective subjects.

This practice comes from Crumb Writer’s rule to keep its detailed manual synchronized with the program. Hello Needle’s root `AGENTS.md` directs contributors here. Read this manual in full before working on the project. A new contributor should be able to trace a result from the keyboard to the matching text, find the responsible module, and reproduce the test. [Crumb Writer maintenance rule](https://github.com/AlfredoLlaquet/crumbwriter/blob/ec92c550babbb52d34b7c4872b3fecc4c1b91d48/AGENTS.md) · [Crumb Writer manual](https://github.com/AlfredoLlaquet/crumbwriter/blob/ec92c550babbb52d34b7c4872b3fecc4c1b91d48/CrumbWriter.txt)

When a decision changes how the project works, add a dated history entry with the decision, the directive it creates or revises, and the files affected. Update the relevant instructions and record what was verified. When a file is added, moved, repurposed, or removed, update its entry and links in the file map. Compare the map with `git ls-files` to catch omissions. Keep the opening paragraph of this manual and the one-line instruction in `AGENTS.md` verbatim.

## Decisions and ancestry

| Date | Decision |
| --- | --- |
| November 23, 2026 | Renamed the existing FreeBSD fork to `AlfredoLlaquet/helloneedle`, kept its history, and published the initial layout. The product is **Hello Needle**, the executable is `helloneedle`. Its package, window, and settings have their own identities. |
| November 23, 2026 | Authorized the complete desktop application across FreeBSD, Windows, Linux, and macOS. Alfredo selected **1.0.0** as the first Hello Needle version. Use the same three-part version for the desktop, Rust worker and native packages. The build inventory records the exact Git revision separately. The inherited GTK executable remains available under its original name, `clapgrep`. Historical Clapgrep tags identify the original project. |
| November 23, 2026 | Selected Qt 6 Widgets with C++ for the desktop. The search worker is a separate Rust executable. One worker serves one request. This preserves Clapgrep’s approach to matching/traversal, isolates PDF and document decoding, and lets the desktop stop obsolete work without blocking its event loop. |
| November 23, 2026 | Limited the application interface to **English and Spanish**. English supplies original and fallback text. Spanish regional locales select Spanish. The desktop Language menu can override the system selection. Neither language choice filters document content. |
| November 23, 2026 | Adopted Alfredo’s icon design, the face of an astonished cow. The transparent master is `desktop/qt/helloneedle.png`. Use it for the running window, Linux and FreeBSD application menus, Windows Explorer, and the macOS Finder and Dock. Keep its ears, horns and open mouth inside the frame. |
| November 23, 2026 | Required a native GUI appearance audit on all four platforms. A clean first launch receives particular attention because Crumb Writer exhibited platform-specific problems with icons, dark menus, and input fields. Inspect actual images in addition to contrast and geometry measurements. |
| November 23, 2026 | Alfredo requested standalone installers with Crumb Writer’s GitHub build provenance. The Windows product is an Inno Setup executable for the current account. The Mac product is a universal drag-to-Applications disk image. Both include the document runtime and source companions. |
| November 24, 2026 | Enabled release immutability. Alfredo approved publishing the verified 1.0.0 packages for all four platforms. Follow Crumb Writer’s README structure. Put direct release downloads first, name the exact files, then explain installation and ordinary use. Give each operating system a complete source-build section covering dependencies, compiling, installing, launching, and updating a checkout. Keep build logs and component inventories in this manual. |
| November 24, 2026 | Alfredo approved the HTML reader for large pages with embedded pictures, live document and error counts, revised search and preview controls, bundled Lucide button icons, and a centered link to TheCrumbs.org. The project manual moved from `AGENTS.md` to `Hello Needle.txt`. Alfredo requested updated installers for Windows and macOS, the Ubuntu package, and separate amd64 packages for FreeBSD 14.x and 15.x. These features ship together as Hello Needle 1.1.0. [1.1.0 release and corresponding source](https://github.com/AlfredoLlaquet/helloneedle/releases/tag/v1.1.0) |
| November 25, 2026 | Alfredo approved Project MT on the permanent `development` branch for testing before a merge to `main`. The development desktop and worker use 1.2.0. Each tested build produces a versioned FreeBSD 15.x amd64 package through Actions. The immutable release at the start of this project was 1.1.0. Promotion to `main` and publication of another release each require Alfredo’s approval. |
| November 25, 2026 | Alfredo approved Project MT2 on `development`. It adds concurrent file searches with remembered limits, keyboard and icon navigation, centered previews, spacing at the splitter, and legacy-encoding support. Test packages continue the 1.2.0 development series for FreeBSD 15.x amd64. |
| November 25, 2026 | Alfredo approved Project NR on `development`. Search to the end of the requested folder, retain every match and diagnostic, and let the reader choose the result view and whether to include subdirectories. Generate the FreeBSD 15.x amd64 development package. |
| November 26, 2026 | Alfredo approved Project MER. Merge `development` into `main`, preserve the BSD first logo and statement above the README title, and build the five Hello Needle 1.2.0 installers and packages from the merged source. Publish the verified files with their matching sources and checksums in an immutable GitHub release tagged `v1.2.0`. |
| November 26, 2026 | The 1.2.0 release build incorporated the compact-window fixes in `desktop/qt/mainwindow.cpp`, `previewpane.cpp`, and their GUI tests. Keep long directories scrollable in a stacked preview and fit a PDF to the actual viewport when the panes sit side by side. The native verification record identifies the build revision, systems, and evidence. [1.2.0 verification](#native-verification-for-120) |
| November 27, 2026 | Alfredo updated the public README credit to “Created and directed by Alfredo Llaquet-Alsina. Implemented by ChatGPT.” The credit above follows that wording. [README revision](https://github.com/AlfredoLlaquet/helloneedle/commit/c687ee6656f6a1d52041812dd40c7257eb3c477e) |
| November 30, 2026 | Fast-forwarded `development` from `a717cc8` to the `main` revision `c687ee6` before the documentation change. Integrated the former `Hello Needle.txt` manual into `BETTER_AGENTS.md`, added a file-by-file map, and retired the old path. `AGENTS.md` now points here. The contributor guide and attribution notice link to this record. |
| December 14, 2026 | Hello Needle is no longer maintained. Development continues in [Pretty Finder™](https://github.com/AlfredoLlaquet/prettyfinderapp), an independent project. Its [first release](https://github.com/AlfredoLlaquet/prettyfinderapp/releases/tag/v0.5.0) is version 0.5.0. Keep the notice at the beginning of both copies of README.md. Preserve the rest of the guide, the original code, its licenses, and all Hello Needle releases. |

Development, issues, and packages belong in Alfredo’s repository. The fork points back to Clapgrep. Review any adopted changes individually and preserve their authorship. Contacting an upstream maintainer or submitting a patch upstream requires a separate instruction from Alfredo. Discussion-only messages and messages introduced with “Question:” ask for an answer without repository changes.

## Decisions and the files they govern

| Decision | Directive for later changes | Implementation or evidence |
| --- | --- | --- |
| A Qt desktop talks to a separate Rust worker. | Put interaction and display in Qt, matching and document decoding in Rust. Keep search and preview compatible across their JSON boundary. | [Qt client](desktop/qt/workerclient.cpp) · [Worker protocol](bridge/src/protocol.rs) · [Worker protocol tests](tests/desktop/worker_suite.py) |
| English and Spanish share the same native interface. | Pair new strings with their translations, preserve placeholders and plural forms, and check both languages on compact windows and at increased scaling. | [Qt catalog](desktop/qt/language.cpp) · [Window layout](desktop/qt/mainwindow.cpp) · [GUI matrix](tests/desktop/gui_matrix.py) |
| MT, MT2, and NR introduced streaming, concurrency, and complete results. | Preserve matches across buffer boundaries, respect file and PDF worker limits, and make every retained occurrence and diagnostic available through the paged UI. | [Text reader](bridge/src/documents/text_stream.rs) · [Worker pool](bridge/src/search/pool.rs) · [Result index](desktop/qt/resultstore.cpp) · [Concurrency tests](tests/desktop/parallel_checks.py) |
| Public regression fixtures and private diagnostic documents have different permissions. | Use original generated cases for CI. Keep the private originals, excerpts, and identifying paths out of commits, logs, and packages. Preserve the public PDF form’s attribution. | [Fixture generator](tests/desktop/document_fixtures.py) · [Public fixture notice](NOTICE.md#material-included-in-the-source-tree) · [Worker checks](#project-mt-worker-checks) |
| Development packages and immutable releases follow separate procedures. | Build the FreeBSD 15.x test package on `development`. Obtain Alfredo’s approval for promotion to `main` and for release publication. Tie each released binary, checksum, and source archive to the verified build. | [Development package](.github/workflows/freebsd-package.yml) · [Native builds](.github/workflows/helloneedle.yml) · [Release publication](.github/workflows/installers-release.yml) |
| The root manual is the repository’s maintenance record. | Update the dated history, applicable directives, and file descriptions together. Preserve the standard opening and root instruction. Update links when their targets move. | [Root instruction](AGENTS.md) · [Contributor guide](CONTRIBUTING.md) · [Attribution notice](NOTICE.md) · [File map](#repository-file-map) |

## Using the desktop

Choose a local folder, enter a phrase, and press Enter. Selecting a matching occurrence in the results tree opens its preview. The folder picker also responds to the platform’s Open shortcut. The Find shortcut returns focus to the search field. Escape cancels active work. The preview’s normal Copy action copies the selected text. Opening an original file in its usual application is explicit. Searches and previews leave original files intact.

On the search form, **Options**, **Search in**, and the **Document/Source** selector sit together on one row. Above a selected preview, show its location and filename in that order, joined by ` - `. Reserve a second title line when the filename wraps, including in compact windows. Directly below it, display **Directory** with the absolute native parent directory on a separate, selectable, wrapping line. A directory that exceeds its available height can be scrolled and copied. When the results sit above the preview, one scrollbar moves through the full wrapped directory, the actions, and the document. Keep **Open original** below the directory, aligned to the same left edge. Use the reader’s own location, such as a paragraph, PDF page, source line, or sheet and cell.

Four icon-only buttons in **Results** follow this order: next document (Ctrl+Down), next match (F3 or Alt+Down), previous match (Shift+F3 or Alt+Up), previous document (Ctrl+Up). The controls become available with the first hit, including during a search. A document jump selects its first occurrence, and match navigation follows the tree across document boundaries. Wrap around the currently available results. Expand the destination group, scroll the occurrence into view and update the preview. The **View** selector beside **Results** offers **File names** (the default), **File paths** and **Folder tree**. File names sort by basename, with the relative path breaking ties. File paths displays paths relative to the search folder. Folder tree groups the same files under expandable directories, with folders first at each level. When the results pane is narrow, the selector moves below the heading so each translated option stays readable. When results sit above the preview, the navigation buttons share the selector’s row if they fit. The index uses native file identities, so two identically named files remain distinct. Switching views preserves the selected occurrence and preview, even while the search is running. Navigation opens the required ancestors and crosses page boundaries. Single and double Lucide chevrons distinguish occurrence and document navigation. Both interface languages supply accessible names and shortcut hints.

The preview centers a selected text line vertically, including the first and last lines. Leave the user free to scroll after the initial selection. In a zoomed PDF with word coordinates, center the highlighted words within the scrollable range. A 24-logical-pixel gap separates the splitter handle from the entire preview column. On short landscape windows, keep the results and preview side by side when both fit. On a narrow or portrait window that uses the stacked arrangement, the gap moves above the preview.

The left side of the status bar shows scan progress and matches. English displays **1 file scanned** or **%1 files scanned**. Spanish displays **1 archivo examinado** or **%1 archivos examinados**. Count every regular file encountered after the hidden, ignore and path filters, once per search. This includes files that fail to open, files without hits, unsupported binaries, PDFs without searchable text, and files whose provisional matches are subsequently withdrawn. On the right, show the error count immediately beside **Details…** (**Detalles…**) when a file or operation fails. An unsupported binary or an image-only PDF produces zero content matches and adds zero errors.

The centered link displays ordinary text at rest. Its English label is `Read Alfredo Llaquet-Alsina's Crumbs at TheCrumbs.org`. Hovering anywhere on the text underlines the entire label and shows `Open TheCrumbs.org in your browser`. Activating any part opens `https://www.thecrumbs.org` in the default browser. If the counts, the link and the button cannot fit on one row, center the link on its own row below the counts. Determine that layout from the width the status bar actually receives when the window opens. On a 1024 × 768 desktop at 150% scaling, the available work area on Windows can be as small as 683 × 480 logical pixels.

Ship the button icons with the application on all four platforms. Use Lucide’s open folder for **Browse…**, magnifying glass for **Search**, stop square inside a circle for **Cancel**, horizontal sliders for **Options**, bulleted list for **Details…**, and arrow leaving a square for **Open original**. Show labels on these six controls. The four result navigation buttons use icons and tooltips. Derive each icon’s color from the button palette. Keep the applicable artwork notices with the other license texts.

The default is a case-insensitive literal search. Options expose regular expressions, case sensitivity, hidden and ignored entries, matching filenames, and a path glob and **Exclude subdirectories**. By default the walk is recursive. Enabling this option searches only files directly inside the chosen folder, including for filename searches. The option and the results view are remembered independently. A filename match carries the `filename` kind and is distinct from a passage. Errors from individual files are counted while readable files continue. The worker scans until traversal finishes or the search is canceled. Each search has a temporary SQLite index of file identities, all occurrences and every error. The GUI pages files, occurrences and error details independently. The index is closed when the search is replaced or the window closes. If the temporary index can no longer be written, the search stops and the desktop explains the storage failure. Cancel retains the results already received. New searches and canceled previews have distinct process identities, so a stale response cannot revive an old selection.

The window groups matches by file, gives the preview more space, and adapts the split layout to the window. Qt supplies native control, menu and dialog behavior. Enabled prompts, typed field text, preview guidance and application-painted menu lettering are tested against a 4.5:1 glyph contrast threshold. Disabled actions and operating-system-owned controls are recorded separately. Use descriptive visible control labels, the platform font and palette, and local project artwork for the application icon. Check typed text, placeholder text, focus, selections and disabled controls against the surface they are drawn on. Settings retain the last folder, options, language choice and window layout. The clean-start test uses a fresh profile for each configuration.

The English–Spanish catalog in `desktop/qt/language.cpp` covers application controls, statuses, result locations and worker error categories. Keep both sides of every new string together, preserving placeholders and plural distinctions. The older GTK tree uses English source strings and the single `locale/es.po` translation. Preserve the original Spanish translator credits there. The operating system supplies the native file picker's own controls.

### Performance preferences

**File → Settings…** (**Archivo → Preferencias…**) opens a modal dialog. Under **Performance**, Automatic displays half the logical processors available to the worker, rounded down with a minimum of one. Selecting a number sets a manual maximum; one requests serial file processing. The **Advanced** PDF conversion setting defaults to the smaller of two and the search worker limit. It counts conversions within the file pool. Saved values use the existing per-user QSettings store under `performance/searchWorkers` and `performance/pdfConversions`. Zero means Automatic. OK saves the choices for the next search. Cancel leaves the saved values intact. The dialog queries the installed worker's `--parallelism` command asynchronously so its Automatic display reflects the same CPU allowance used for a search.

## Search, preview, and supported formats

| Reader | Searchable representation | Location and preview |
| --- | --- | --- |
| Text | Search text lists, JSON, logs and other readable files as numbered lines. Accept UTF-8 with or without a BOM, BOM-marked UTF-16 LE/BE, and readable unmarked Windows-1252. | Preserve whitespace and measure selection offsets in UTF-16 for Qt. Long lines open at the selected occurrence with bounded context. |
| HTML / Markdown | Document mode reads visible text across inline formatting. Source mode streams saved markup, links, tags and code. Both HTML modes accept isolated terminal control characters in valid decoded text and honor supported HTML charset declarations. | Document blocks can show headings, emphasis, lists and code using a local rich fragment. Source preserves the characters on the saved line and clips exceptionally long lines around the hit. |
| PDF | Poppler streams the searchable text of each page. An image-only page retains its page number. A crash during layout extraction triggers one plain-text retry. | A hit identifies the page and line. Select it to retrieve word boxes for that line and highlight the exact occurrence on the page. A recovered hit opens with its text selected. **Show page** (**Ver página**) displays the original page without a word highlight when coordinates are unavailable. |
| DOCX / ODT / FODT | Decode the document body in reading order, joining text divided by Word runs or ODF styled spans. Stream the DOCX main story a paragraph at a time, including headings and table cells. Flat ODF is read directly. | Show the selected occurrence, its paragraph or table location, and nearby text. DOCX preview reconstructs local formatting for the selected neighborhood. Page layout depends on the originating application and fonts. |
| XLSX / ODS | Decode stored text and values. XLSX resolves workbook relationships and shared strings. ODS understands repeated row and cell coordinates. | Named sheet and A1-style cell address. Show nearby entries for context. Formula evaluation belongs to the spreadsheet application. |
| PPTX / ODP | Read presentation order and text blocks on slides. | Slide number and matching text. Text is presented in context without executing presentations or embedded objects. |
| RTF | Read paragraphs, character runs, escapes and supported character encodings. | Searchable paragraph text. Formatting commands and skipped control groups are excluded from the text. |
| Legacy DOC | Follow Word 97–2003’s active piece table. Resolve inherited paragraph and character styles, then apply character-run and piece formatting, including visibility operands `0x80` (use the style value) and `0x81` (invert it). Exclude hidden and deleted text, field instructions and non-body stories. The external `antiword` and UTF-8 map handle earlier supported variants. | Text passage with nearby context. Unsupported variants, missing streams and encryption produce diagnostics. |

A Document search for `The Latest Batch` matches `The **Latest** Batch` and `The <strong>Latest</strong> Batch`. A Source search for `<strong>` finds the markup itself. The same extractor constructs the searched and previewed text. Keep matching within individual document blocks. HTML and Markdown previews admit safe local formatting. Links, images, embedded objects and scripts must not cause network access or automatic opening of files. File names and search text can use Unicode regardless of interface language.

In HTML Document mode, `bridge/src/documents/html.rs` decodes the file incrementally. The html5gum tokenizer filters embedded resource attributes before they accumulate in memory. Inline SVG drawings and image data in styles can also be skipped as they arrive. The html5ever tree builder and the existing formatted-text reader provide the searchable blocks, including alternative text and captions. The 1 GiB per-document budget makes conservative reservations for tokenizer storage, the HTML tree, searchable text, and formatted preview content. A file that reaches the budget produces a document error, and the search proceeds to the next file. Preview uses the same reader. For an exceptionally large preview, the worker sends the portion around the selected occurrence so the GUI can show the matching passage.

Text and HTML/Markdown Source searches read up to 256 KiB of disk input at a time. Total bytes and total lines impose no search limit. Literal matching retains overlap between buffers so a hit can cross a read boundary inside a single line. The regex reader also streams expressions with a provable, practical finite width, including `[n]eedle`, while preserving nonoverlapping matches across reads. Expressions that need the whole line use a 256 MiB working budget. Recognized ANSI color and control sequences in text logs and Markdown Document mode are removed from their readable representation. Markdown Source preserves the saved control sequences. Search, highlighting and copying use the same positions in that representation. Decoding preserves CRLF boundaries and multibyte characters split between reads. When unmarked text could be UTF-8 or Windows-1252, the reader can inspect later bytes before choosing the encoding. Previews use a saved byte position when the encoding supports it and decode nearby lines around the occurrence.

HTML and Markdown in both modes honor a supported encoding marker, or an HTML encoding declaration. For an unmarked document, try strict UTF-8 and fall back to readable Windows-1252. Search and preview apply the same decoding. In an otherwise readable `.txt` file, an isolated Word-export U+001E between word characters reads as an ordinary hyphen, including across read boundaries. Keep native byte bookmarks and UTF-16 selection offsets consistent. Inside an OpenDocument package or a flat OpenDocument file, decode XML according to its own encoding signature or supported declaration. Undeclared XML follows the Unicode rules for XML.

Known video, audio, archive, executable and other unsupported binary extensions bypass content extraction. Unfamiliar and extensionless files go through the text reader. Binary data found there is skipped quietly. A file identified as a supported document still reports a genuine read, decode or format failure. **Search file names** can return a name match for a skipped file.

DOCX search streams the main XML part from the ZIP file. The number of body nodes, document paragraphs and total body bytes do not set a cutoff. A 32 MiB working limit applies to individual XML tokens, retained ancestor data and paragraph text. Nesting is limited to 512 levels. Preview keeps up to twelve surrounding paragraphs on each side within an 8 MiB context budget. Table coordinates account for skipped leading grid columns and spanned cells. ZIP directory metadata and ancillary parts such as relationship and style tables retain separate working budgets.

PDF search keeps one page of text at a time, with a 128 MiB working allowance per page. Document-wide page count, word count and accumulated geometry do not set a cutoff. Geometry is requested for the selected preview line. The Poppler subprocess may continue as long as it makes progress. A 45-second idle watchdog detects a stalled converter. After a layout crash, the plain-text retry resumes emitting matches after the last complete layout page. If both attempts fail, the diagnostic preserves their exit statuses or signals and available error text. Password-protected and unreadable PDFs still report errors. PDF search uses an existing text layer and performs no OCR.

Markdown Document mode reads independent paragraph runs in batches. Constructs that can change the interpretation of distant text, such as reference links or raw HTML, use a full CommonMark parse with a working-memory budget. Preview and copying use the same resolved blocks as search.

The Office readers visit paragraphs, cells or slides as they are decoded. They can process more than 64 MiB of input, 32 MiB of extracted text or 100,000 blocks in total. XLSX shared strings can spill to temporary files and retain lookup by index. XLSX follows the Excel grid. OpenDocument spreadsheets use their own sparse coordinates. For repeated cell values the matcher can skip a whole nonmatching run, and preview and copy can seek by logical block number. In Writer tables, row and cell repetitions contribute their logical locations, and heading and style resolution support deep acyclic chains. RTF honors large Unicode fallback counts. The Word 97–2003 reader follows the active piece table in bounded reads. Earlier Word variants handled by antiword keep running while the converter makes progress.

Preview windows keep long matches accessible by part. **Copy match** retrieves the complete occurrence in revision-checked chunks. **Save match…** writes an exceptionally large selection to a file. For a PDF, **Show text** includes the page’s surrounding lines. Deep zoom renders the visible part of the printed page at the requested resolution.

## Source map

| Path | Responsibility |
| --- | --- |
| `bridge/src/main.rs`, `lib.rs`, `protocol.rs`, `paths.rs` | Rust worker entry points, reader selection, file revisions, request validation, path identity, results and preview context. |
| `bridge/src/converters.rs`, `converters/process.rs`, `desktop/qt/runtime.cpp` | Locate helper programs and runtime data. Drain the converter output and diagnostics, monitor progress, and reap canceled or stalled children. |
| `bridge/src/search.rs` | Folder traversal and filters, files examined, completed-document counts, filename and content matching, withdrawal of invalidated results, excerpts and UTF-16 match indices. |
| `bridge/src/search/` | Parallel file scheduling, resource admission, cooperative cancellation and platform memory estimates. |
| `bridge/src/documents/text_stream.rs` and `text_stream/` | Buffered decoding, source lines and byte positions, literal and regular-expression matching, clipped source previews and regression tests. |
| `bridge/src/documents/html.rs`, `markdown.rs`, `ansi.rs` and `markup.rs` | HTML and Markdown projection, working-memory accounting, local formatting and terminal escape recognition. |
| `bridge/src/documents/pdf.rs` and `pdf/` | Per-page PDF text, selected-line geometry, plain-text recovery and subprocess diagnostics. |
| `bridge/src/office/docx.rs`, `stream_xml.rs` and `package.rs` | Streaming XML for the DOCX main story, local preview context, ZIP bounds and package relationships. |
| `bridge/src/office.rs` and `bridge/src/office/` | Shared Office block model and other OOXML, ODF, RTF and binary Word readers. `legacy/word97/` handles Word style inheritance, text visibility and piece formatting. |
| `desktop/qt/application.*`, `mainwindow.*`, `searchstatus.*`, `language.*` | Application identity, startup, palette, search controls, status counts and website link, keyboard, localization and saved settings. |
| `desktop/qt/buttonicons.*`, `desktop/qt/icons/` | Bundled Lucide artwork and rendering in the current button palette. |
| `desktop/qt/resultnavigation.*`, `desktop/qt/performancesettings.*` | Document and occurrence actions, wraparound, displayed shortcut text, worker preferences and the search request fields. |
| `desktop/qt/resultstore.*`, `resultbrowser.*`, `searchpump.*` | Temporary SQLite indexes, visual and keyboard navigation across result pages, paged file diagnostics and backpressure between the worker pipe and Qt. |
| `desktop/qt/workerclient.*`, `previewpane.*`, `pdfpane.*`, `credits.*` | Async process boundary, occurrence highlighting, PDF display, explicit opening of originals, credits and offline notices. |
| `CMakeLists.txt`, `cmake/`, `packaging/` | CMake/Cargo integration, desktop metadata, platform launch and install layout, native artifacts and checksums. |
| `tests/desktop/` | Generated and project-authored documents, the public PDF form, worker protocol and large-PDF regressions, native Qt interaction and appearance tests, screenshots and machine-readable reports. |
| `.github/workflows/freebsd-package.yml` | FreeBSD 15 development package, install and X11 checks, source and evidence. Full release builds call the same job for each supported FreeBSD major version. |
| `tools/source_bundle.py`, `LICENSES/`, `NOTICE.md` | Exact dependency inventory and corresponding-source generation, third-party texts, dates and authorship. |
| `core/`, `gnome/`, `assets/`, `locale/`, Meson root files, `tests/freebsd/` | Clapgrep reference build and tests. The separate Rust workspace and GUI remain useful for comparison. |

Use descriptive names for source files, types and tests. Keep widget code responsible for interaction and display. Keep matching, file parsing and location generation in the worker. Put platform differences near their platform API, converter discovery or packaging boundary. The document readers share the same result representation across systems.

### Desktop-to-worker protocol

The front end launches the sibling `helloneedle-worker search` or `helloneedle-worker preview` with QProcess. It writes one UTF-8 JSON request and closes stdin. The worker streams one JSON object per stdout line. Separate the machine protocol on stdout from process diagnostics on stderr. The wire boundary avoids sharing toolkit objects, allocation ownership or an in-process ABI across Rust and C++.

A search supplies `folder`, `query`, `mode` (`document` or `source`) and the named option fields `regex`, `caseSensitive`, `hidden`, `ignored`, `filenames`, `excludeSubdirectories` (default false), and `pathPattern`. A `match` event carries file identity, relative display path, kind, revision, location, label, excerpt, and UTF-16 offsets. `start` and `length` identify the displayed excerpt. `blockStart` and `blockLength` identify the occurrence in the entire preview block. On Unix `pathBytes` and `folderBytes` can carry base64-encoded native bytes. On Windows the normal path uses Unicode.

Optional numeric `searchWorkers` and `pdfConversions` fields default to zero. The search resolves Automatic using its available logical CPU count and clamps the PDF limit to the effective worker count. Each request has its own settings, workers and resource budget. A single writer emits intact newline-delimited events. Results may arrive interleaved by file; occurrence order within a file is preserved. The Qt client uses a dedicated search pipe reader and a bounded queue of chunks. If the GUI falls behind, the worker is slowed by pipe backpressure. Only a page of documents and occurrences needs Qt tree rows. The result index remains available for late matches, cancellation and navigation.

One thread walks the folder and looks ahead four paths per available worker, with a minimum of 32 and a maximum of 1,024 queued paths. The coordinator starts readers on demand. Each reader owns one file, its decoder, and its matcher. A free worker can take a later text file while an earlier PDF waits for a conversion slot. A bounded channel carries excerpts and completion events back to the coordinator. The search runs at a lower scheduling priority than the separate, interactive preview process.

Before admitting another reader, the coordinator compares estimated working memory for the active files and the new file with half the available memory. It refreshes its memory estimate during the search. Streaming literal text reserves little memory. Regex, HTML, compressed Office documents and Poppler require larger reservations. A single large file can run on its own. These estimates control overlap and do not set a limit on the total file size. Each eligible file is scheduled once. The coordinator forwards occurrences, records per-file outcomes, and withdraws a file’s provisional content if its final revision or read fails.

The `files` field in both `progress` and `done` is the absolute number of eligible regular files examined. It advances before opening or skipping each file. The first file triggers a progress event, subsequent events are throttled during traversal, and `done` supplies the final count. The desktop resets its count for each search and can read `documentsScanned` from an older worker’s progress events. For compatible clients the worker also supplies `documentsScanned`, which counts searchable documents completed successfully, including those with zero hits. Skipped binaries, image-only PDFs and failures do not increment this secondary field.

Content matches can arrive before the end of a file. If later reads reveal binary data, fail, or detect a changed revision, a `discard` event identifies the file whose provisional content hits must be removed. Keep filename matches and results from other files. `done.count` reflects the retained matches. File errors use a separate `error` event.

A preview supplies the mode, file identity, revision, selected location and UTF-16 match position. `location.index` is zero-based in the decoded file. Human-facing line, page, paragraph and slide numbers are one-based. The `preview` response supplies context in `blocks` and its local selection in `index`. `totalBlocks` is optional. A streaming reader may stop after obtaining the selection and its context. An absent total means the full count is unknown. A clipped block supplies `textOffset` in UTF-16 units. PDF hits carry `page` and `pageLine`. A layout preview includes page-space word boxes for the selected line. `pdfPlain` identifies recovery text without word geometry. An `error` event with code `changed` identifies a stale file revision. A preview request with `copyMatch: true` streams the selected span in `matchText` frames. The GUI commits a copy or save only after complete delivery and the final revision check. The search completion event carries final counts and retains `truncated: false` for compatible clients. Canceling or replacing a request closes its process connection and prevents further updates to the view.

## Build, install, and package

### FreeBSD development builds

Each push to `development` runs the FreeBSD development workflow on FreeBSD 15.1 amd64. It builds the checked-out commit, installs its actual package and runs the worker and Qt/X11 checks against the installation. Development packages use `helloneedle-<VERSION>.a<RUN>_<ATTEMPT>-FreeBSD-15-amd64.pkg`. The same build and attempt numbers appear in the installed pkg version. The workflow uses `pkg version -t` to require a preview newer than the preceding release and older than the proposed final version. For the 1.2.0 series, the upgrade order runs from stable 1.1.0 through successive 1.2.0 previews to stable 1.2.0. This branch produces one native target. The full native matrix and release publication are separate operations. [Development workflow](.github/workflows/freebsd-package.yml) · [Native build and verification](packaging/native_ci.py)

The successful run summary links the exact tested package, SHA-256 digest, Git commit and matching source archive with vendored Rust dependencies. The run also keeps GUI screenshots and verification logs as a separate artifact. Actions downloads require a signed-in GitHub session. Compare the package’s `sha256 -q` output with the run summary, then install it with `pkg install ./<downloaded-filename>.pkg` on FreeBSD 15.x amd64. Use the selected build’s filename when upgrading. [FreeBSD development runs](https://github.com/AlfredoLlaquet/helloneedle/actions/workflows/freebsd-package.yml?query=branch%3Adevelopment) · [Installation instructions](README.md#freebsd-15-development-builds)

### Native builds and stable releases

During release preparation, verify the successful FreeBSD build job for each target. GitHub lists newer builds under the full native workflow’s job name followed by the reusable FreeBSD job name. Historical releases have a single job name. The 14.x package also requires its independent installation check on FreeBSD 14.5. [Native package verification](packaging/release/native_packages.py)

Hello Needle builds with CMake, a C++17 toolchain for Qt 6.4 or newer, Qt Widgets, Qt SVG, SQLite 3, and the separate Cargo lockfile under `bridge/`. CMake places the worker beside the GUI in the build and installed trees. Qt SVG renders the bundled button icons. System packages supply Qt, its native platform plugin and translations, Poppler utilities and antiword on FreeBSD and Linux. The FreeBSD pkg and Ubuntu Debian package install a native desktop entry. Uninstall them with `pkg delete helloneedle` or `apt remove helloneedle`. [Build instructions](README.md#build-from-source)

Windows and macOS follow the installer model used for Crumb Writer. Windows uses a per-user Inno Setup wizard. The Start menu and optional desktop shortcut open the root launcher, which looks for the private Qt and converter binaries in `bin`. A source build can still use an MSYS2 UCRT64 installation. The installer carries the imported runtime DLLs, required Qt plugins, Spanish translation, Poppler data and antiword character maps. The uninstaller is registered with Windows. [Windows installation and verification](packaging/WINDOWS.txt) · [Installer sources](packaging/windows/)

The macOS download is a Finder disk image containing **Hello Needle.app** and an **Applications** shortcut. The app includes a Rust worker, signed Mach-O executables, Qt's Cocoa plugin, runtime libraries, Spanish translations, font configuration, Poppler data and antiword maps. Search and preview locate helpers inside the application when launched from Finder. The build relocates library install names before signing. The universal image combines Apple Silicon and Intel machine code. The GUI uses native Cocoa on either processor. The app uses an ad hoc signature and the build supplies GitHub provenance. [Mac installation and verification](packaging/MACOS.txt) · [Disk image sources](packaging/macos/)

On macOS 27, the disk-image builder stages the signed app and uses `diskutil image create from` to produce a compressed UDZO disk image. If creation fails, it retries with an APFS volume through `hdiutil`. Earlier hosts use the HFS+ image creator. The builder runs `hdiutil verify` on a temporary file before moving it into place as the completed disk image. [Disk-image builder](packaging/macos/package.py)

The test suite installs and launches the packaged application on a clean desktop with system-only search paths. The Windows checks exercise Start, setup repair, uninstall, native styles, PDFs and Word documents. The Mac tests mount the disk image read-only, copy the app through its Applications shortcut and verify its signature, document tools and native window. The Intel builder can construct the Apple Silicon slice using matching, signed MacPorts archives and Apple’s cross compiler. A native run and a cross-build are recorded separately.

All builds install `LICENSE`, `NOTICE.md`, component notices, and the Rust dependency inventory. FreeBSD/Linux use `share/doc/helloneedle`. The Mac uses `Contents/Resources/licenses`. The Windows and Mac installers also carry the bundled native runtime inventory and applicable distribution texts under `LICENSES/native`. Each release supplies the exact project revision and all dependencies in `bridge/Cargo.lock` as an offline source archive, plus the source and build recipes for the native software bundled in each installer. The `corresponding_source` field in `BUILD-ENVIRONMENT.json` names the source archive. [Provenance and license choices](NOTICE.md) · [GNU GPL](LICENSE)

The five 1.2.0 release filenames are `helloneedle-1.2.0-FreeBSD-14-amd64.pkg`, `helloneedle-1.2.0-FreeBSD-15-amd64.pkg`, `helloneedle_1.2.0_amd64.deb`, `HelloNeedle-1.2.0-Windows-x64-Setup.exe`, and `HelloNeedle-1.2.0-macOS-Universal.dmg`. CMake supplies the product version to the desktop, operating-system metadata and package builders. The worker version in `bridge/Cargo.toml` and `bridge/Cargo.lock` must match. Build the FreeBSD 14.x package on 14.4 and run the installed checks again with that same package on 14.5. Build and test the FreeBSD 15.x package on 15.1. Both FreeBSD builds use the same source recipe. The 1.1.0 release checks ran on macOS 15 on Intel and macOS 27 on Apple Silicon. The Universal disk image targets macOS 15 or later. Historical results below identify the macOS version used for each earlier run.

The public download table belongs near the top of the README. Link each platform to its versioned file in GitHub Releases. Give FreeBSD 14.x and FreeBSD 15.x their own amd64 download rows and label each with its major version. People downloading a release should never need to find an Actions run, sign into GitHub, extract a test archive or guess which file to install. For each new version, update the filenames, installation examples, verification command and release links together. Check the five downloads without signing in after publication.

The release workflow uses an existing successful native build on the default branch or from that branch’s history. The release tag identifies the commit that produced the binaries. This allows a subsequent change to the README or release scripts to publish the exact tested packages. The source archive and Windows and Mac build records name that same build revision. The release workflow assembles the five packages, corresponding sources, and signed checksum list, compares the uploaded draft files with the verified copies, and then publishes when authorized. Published tags and files are locked. [Native build workflow](.github/workflows/helloneedle.yml) · [Release workflow](.github/workflows/installers-release.yml) · [Verify a download](README.md#verify-a-download)

The README supplies separate source-build instructions for [FreeBSD 14.x and 15.x](README.md#build-and-run-on-freebsd-14x-and-15x), [Ubuntu](README.md#build-and-run-on-ubuntu), [Windows](README.md#build-and-run-on-windows) and [macOS](README.md#build-and-run-on-macos). Keep each recipe usable on its own. Check the toolchain, package names, chosen shell, install prefix, and executable name against the native build. Windows source builds use the MSYS2 UCRT64 installation. Mac source builds use MacPorts and install a locally signed app for the host processor. The two downloadable installers each carry their own libraries.

## Verification, including native appearance

### Project MT2 and NR verification

The installed worker suite compares serial and concurrent results, exercises simultaneous PDF limits, verifies per-file error and rollback accounting, and checks that serial and parallel searches reach the final sentinel beyond 100,000 matches. The GUI regressions exercise deep navigation, all 490 individual diagnostics, duplicate basenames, view changes and top-level-only search. The FreeBSD evidence includes the time to first match, elapsed search time and peak memory for a generated mixed-format folder. Record the actual number of processors in the test environment when interpreting comparisons. The Qt tests exercise keyboard and mouse navigation, a changing results tree, centered selections, persisted settings, and splitter spacing in both interface languages. The original files used to diagnose Windows-1252 HTML and a Word-exported text manuscript stay outside the checkout. Use newly written fixtures for CI. [Concurrency checks](tests/desktop/parallel_checks.py) · [Benchmark](tests/desktop/search_benchmark.py) · [GUI checks](tests/desktop/gui_tests.cpp)

To repeat the native benchmark, run `python3 tests/desktop/search_benchmark.py --worker /usr/local/bin/helloneedle-worker`. It generates six files each of PDF, DOCX, text and JSON, tests settings 1, 2, 4 and Automatic, and repeats each search immediately. Processor availability can limit a requested setting. The operating system controls the disk cache. Sampled peak RSS includes the worker and its converters and can count shared pages more than once. The benchmark checks that the system reports resident memory for its own process group before timing searches and requires a positive sample for every measured run.

The FreeBSD 15.1 amd64 development build at `344c1dbb2330ce67f7c28bb3fa9c165fdb281964` verified 100,001 matches with both serial and parallel searches and retained all 490 file errors. The installed development package passed all 12 native X11 scenarios. [Development build and test evidence](https://github.com/AlfredoLlaquet/helloneedle/actions/runs/45715916314)

### Project MT worker checks

Generated files exercise input size, line counts, multi-byte characters at buffer boundaries, repeated occurrences and exact UTF-16 selections. Local tests found the final hit in a 1.1-million-line file and a 69 MB single line. A generated DOCX with 100,021 searchable paragraphs and over 32 MiB of body XML exercised the former whole-document limits. Generated PDFs with 101,120 and 512,000 body words check final-page results. A mixed text/image PDF checks page numbering. A controlled Poppler crash partway through a document checks a single recovery, distinct repeated matches, the text preview and diagnostics when both attempts fail. The public `Ficha.pdf` form exercises the installed Poppler’s actual behavior, which varies by build. [Text tests](bridge/src/documents/text_stream/tests.rs) · [Office tests](bridge/src/office/tests.rs) · [PDF checks](tests/desktop/pdf_checks.py) · [Worker protocol suite](tests/desktop/worker_suite.py)

Four private originals supplied by Alfredo were verified in place. The Windows-1252 text yielded 14 correctly highlighted occurrences. A DOCX phrase split across formatting runs highlighted correctly in paragraph 3,060. The legacy Word check compared three selections with an independent extraction. The saved HTML check covered valid UTF-8 containing isolated control characters. Keep the originals, their extracted text, excerpts and identifying paths out of repository history, test logs, CI and packages. Use generated cases for repeatable checks. Alfredo separately approved including the public PDF form as a regression fixture. [Fixture notice](NOTICE.md#material-included-in-the-source-tree)

### Shared verification procedures

The large-HTML and status-bar checks exercise the same worker and Qt controls as the desktop. The native Linux GUI tests intercept the browser URL and check activation at the beginning, middle and end of the link as well as from the keyboard.

On a clean Windows installation, the Start menu test records exit codes for both the installed GUI and its launcher. The directory-picker fixture resolves the temporary profile path first because Windows can give the same folder a short name such as `RUNNER~1` and a full name. The installer tests also repair the installation in Spanish, remove it, and verify the original documents by checksum. [Windows installer tests](tests/installer/verify-windows.ps1)

For older Word documents, the worker requests UTF-8 text from antiword. The macOS package includes the character maps supplied by MacPorts. The `UTF-8.txt` map selects the bundled data directory. Antiword uses its separate `fontnames` table for formatted output. The clean-install test reads a Word for DOS document containing `café` so a missing or incorrect text mapping is visible. [Document conversion](bridge/src/converters.rs) · [Installed-document tests](tests/installer/runtime-check.py)

The native Word piece-table reader uses the MIT-licensed `cfb` crate for compound storage. The worker handles compressed and UTF-16 pieces and separates field results from field instructions. The short multilingual DOC and the corresponding text source are under `tests/desktop/fixtures/`. A second Word fixture contains a recorded deletion and manually hidden text.

The filename test passes the exact bytes returned by a search into the preview request. On a filesystem that accepts non-UTF-8 names, it uses a name containing the byte 0xFF. On APFS, which rejects that fixture, it uses a decomposed accented filename and verifies its exact bytes.

The fast worker check exercises the same process protocol used by the desktop. The fixture generator writes a three-page PDF with repeated words on page two, rich Word and ODF paragraphs split across formatting, an XLSX and ODS value at Quarterly!C7, a slide-two match, RTF, markup, and original plain text with an emoji before two hits. `fixtures/sample.doc` is a real binary Word file generated from the tracked original `sample.txt` with LibreOffice Writer's “MS Word 97” export filter. Hash comparisons confirm that search and preview leave the originals byte-identical.

```sh
cargo test --locked --manifest-path bridge/Cargo.toml
python3 tests/desktop/worker_suite.py --worker build-qt/bin/helloneedle-worker --require-doc
ctest --test-dir build-qt --output-on-failure
```

For the GUI, build the `helloneedle-gui-tests` target and run `tests/desktop/gui_matrix.py` through CTest on a graphical desktop. On FreeBSD or Linux use the provided `packaging/x11-tests.sh` when there is no graphical login. The native Qt plugin is XCB on both Unix systems, Windows on Windows, and Cocoa on macOS. Use fresh settings on first launch. Capture the window before the first query, menus, editable fields, selected results, document previews, file picker, licenses, and a narrow window. Exercise the keyboard, cancellation, empty results and repeated searches. Include Spanish, whose longer controls make clipping easier to spot. Test system appearance and explicit light/dark coverage under normal and increased scaling. A deliberately supplied test palette must be recorded as such. Keep any distinction between a hosted Windows Server and a Windows 11 desktop visible in the report.

The PDF zoom test locates the painted highlight and checks it against the current viewport center as scrollbars appear. It then checks that the reader can scroll away from the selection. With the results and preview side by side, Fit uses the visible PDF pane directly. The compact-window check confirms that the entire fitted page and its Fit button are visible.

In the compact preview, the directory test scrolls to the last character and selects the full path. It checks that the filename, directory and **Open original** button occupy separate rows. Each completed scenario saves its results. If the macOS test process times out, the runner also attempts to capture a stack trace while the process is still running.

For first-launch evidence, compare the captured window’s client area with Hello Needle’s rendered controls before saving a frame. A hosted Windows 11 desktop can put a setup window in front of the application. Capture Hello Needle by its native window handle and record which capture was verified. On macOS the menu bar is separate from the window. Record the translated titles published through AppKit and verify ownership before treating a menu-bar image as evidence.

Attach the native OS, architecture, Qt version, platform plugin, theme source, scaling, checks, numerical measurements, and screenshot files to each run. Review the rendered images as well as the numerical results. A text field can have sufficient measured contrast while being crowded into half a line. A menu can be readable while displaying a generic Qt placeholder icon. A palette on an offscreen plugin cannot establish the appearance of the native platform. Keep failed evidence and any reproducible defect with the correction until it passes on the affected platform. The Actions run also records package hashes and the source archive. [Build and appearance runs](https://github.com/AlfredoLlaquet/helloneedle/actions)

### Native verification for 1.2.0

The release build used revision `88e5978aa1ccfad519d620a9456c24a2bfedb33d`. The offline source archive passed 81 Rust tests. Installed-package tests verified 100,001 matches with serial and parallel searches, including the final match, and retained all 490 file errors. [Offline source and Rust tests](https://github.com/AlfredoLlaquet/helloneedle/actions/runs/45745059210/job/139658978748) · [Installed search tests](https://github.com/AlfredoLlaquet/helloneedle/actions/runs/45745059210/job/139659395956)

Each desktop passed 12 GUI scenarios covering English and Spanish, light and dark appearances, 100% and 150% scaling, and navigation through large result sets. The counts exclude test setup and cleanup.

| Desktop tested | Qt and platform plugin | Results and screenshots |
| --- | --- | --- |
| FreeBSD 14.4-RELEASE, amd64 | 6.11.3, XCB | [121 checks](https://github.com/AlfredoLlaquet/helloneedle/actions/runs/45745059210/artifacts/15082623247) |
| FreeBSD 15.1-RELEASE-p6, amd64 | 6.11.3, XCB | [121 checks](https://github.com/AlfredoLlaquet/helloneedle/actions/runs/45745059210/artifacts/15082293818) |
| Ubuntu 24.04.5 LTS, amd64 | 6.4.2, XCB | [121 checks](https://github.com/AlfredoLlaquet/helloneedle/actions/runs/45745059210/artifacts/15082558876) |
| Windows Server 2025 Version 24H2, x64 | 6.12.0, Windows | [121 checks](https://github.com/AlfredoLlaquet/helloneedle/actions/runs/45745059210/artifacts/15082924689) |
| Windows 11 Version 25H2, x64 application on Arm | 6.12.0, Windows | [121 checks](https://github.com/AlfredoLlaquet/helloneedle/actions/runs/45745059210/artifacts/15082979635) |
| macOS Sequoia (15.7.9), Intel | 6.12.0, Cocoa | [121 checks](https://github.com/AlfredoLlaquet/helloneedle/actions/runs/45745059210/artifacts/15083229001) |
| macOS Golden Gate (27.0.1), Apple Silicon | 6.12.0, Cocoa | [121 checks](https://github.com/AlfredoLlaquet/helloneedle/actions/runs/45745059210/artifacts/15083467254) |

At 150% scaling, the Spanish controls and long preview filename fit in the compact window. The preview displayed the selected file’s directory below its title. The PDF test located the painted highlight after zooming and checked that the reader could scroll away from it. The FreeBSD test images displayed a fallback square for the thread emoji. The preview retained its Unicode text and correctly selected the second occurrence that followed the emoji.

On Windows Server and Windows 11 on Arm, the installer tests launched the installed program, repaired the installation in Spanish and uninstalled it. [Windows Server installation](https://github.com/AlfredoLlaquet/helloneedle/actions/runs/45745059210/job/139663025496) · [Windows 11 on Arm installation](https://github.com/AlfredoLlaquet/helloneedle/actions/runs/45745059210/job/139663025536)

A clean FreeBSD 14.5 machine installed the package built on FreeBSD 14.4. Clean Intel and Apple Silicon Macs each installed the same Universal disk image and ran the application natively. [FreeBSD 14.5 installation](https://github.com/AlfredoLlaquet/helloneedle/actions/runs/45745059210/job/139661977214) · [Intel installation](https://github.com/AlfredoLlaquet/helloneedle/actions/runs/45745059210/job/139669362815) · [Apple Silicon installation](https://github.com/AlfredoLlaquet/helloneedle/actions/runs/45745059210/job/139669362775)

The published tag and assets are immutable. GitHub verified the files against the tested packages and signed release checksum list. [Hello Needle 1.2.0 release](https://github.com/AlfredoLlaquet/helloneedle/releases/tag/v1.2.0) · [Release verification and publication](https://github.com/AlfredoLlaquet/helloneedle/actions/runs/45748462852)

### Native verification for 1.1.0

The 1.1.0 release worker on Debian 13 with Rust 1.85 found all ten expected matches in a 1.13 GiB image-heavy HTML export using under 10 MiB of resident memory. An 80 MiB text-only paragraph and a 120,000-row table both yielded their final match. A sparse 1 TiB test document with more than 1 GiB of printable text at the start exceeded the memory budget during the read. The worker reported the file and found the match in the next document.

The 1.1.0 packages were built from revision `ab2355d90cb9d917536636387abf58acafc6eadc`. Each full desktop run below passed 81 GUI checks across ten configurations covering English, Spanish, light and dark themes, and 100% and 150% scaling. The count excludes test setup and cleanup. [Native build and package evidence](https://github.com/AlfredoLlaquet/helloneedle/actions/runs/45498313445)

| Desktop tested | Qt and platform plugin | GUI evidence |
| --- | --- | --- |
| FreeBSD 14.4-RELEASE, amd64 | 6.11.3, XCB | [Test results and screenshots](https://github.com/AlfredoLlaquet/helloneedle/actions/runs/45498313445/artifacts/14970611891) |
| FreeBSD 15.1-RELEASE-p6, amd64 | 6.11.3, XCB | [Test results and screenshots](https://github.com/AlfredoLlaquet/helloneedle/actions/runs/45498313445/artifacts/14968963117) · [PDF search screenshot](docs/screenshots/1.1.0/freebsd-pdf-search.png) |
| Ubuntu 24.04.5 LTS, amd64 | 6.4.2, XCB | [Test results and screenshots](https://github.com/AlfredoLlaquet/helloneedle/actions/runs/45498313445/artifacts/14969082790) |
| Windows Server 2025 24H2, x64 | 6.12.0, Windows | [Installed application tests](https://github.com/AlfredoLlaquet/helloneedle/actions/runs/45498313445/artifacts/14970397653) |
| Windows 11 25H2 on Arm, running the x64 application | 6.12.0, Windows | [Installed application tests](https://github.com/AlfredoLlaquet/helloneedle/actions/runs/45498313445/artifacts/14970931797) |
| macOS Sequoia 15.7.9, Intel | 6.12.0, Cocoa | [Test results and screenshots](https://github.com/AlfredoLlaquet/helloneedle/actions/runs/45498313445/artifacts/14971811580) |
| macOS Golden Gate 27.0.1, Apple Silicon | 6.12.0, Cocoa | [Test results and screenshots](https://github.com/AlfredoLlaquet/helloneedle/actions/runs/45498313445/artifacts/14969617495) |

The FreeBSD 14.4 and 15.1 builders compiled the same source with the dependencies listed in the README. A clean FreeBSD 14.5 host installed the 14.4-built package, launched the Qt application, and found and previewed all 15 expected occurrences across 13 document formats. [FreeBSD 14.5 installed-package test](https://github.com/AlfredoLlaquet/helloneedle/actions/runs/45498313445/job/138818091001)

On both Windows desktops, the Spanish window at 150% scaling measured 622 × 429 logical pixels in a 683 × 480 work area in both light and dark mode. During the clean install tests, the Start menu launched the installed application and the test driver selected that executable by its full path.

The 1.1.0 Universal disk image contained both x86_64 and arm64 code. Clean Intel and Apple Silicon Macs each installed the same disk image and ran the application natively. Both installations verified the selected text preview, PDF search and page rendering, and Word 97 and Word for DOS documents. GitHub signed the tested Universal installer and its checksum manifest. [Clean Intel install](https://github.com/AlfredoLlaquet/helloneedle/actions/runs/45498313445/job/138839196555) · [Clean Apple Silicon install](https://github.com/AlfredoLlaquet/helloneedle/actions/runs/45498313445/job/138839196434) · [Universal installer provenance](https://github.com/AlfredoLlaquet/helloneedle/actions/runs/45498313445/job/138839759367)

### Native appearance in 1.0.0

Each environment below passed 59 GUI checks across ten configurations. The tests used fresh profiles and the installed 1.0.0 worker. Separate smoke tests launched the packaged application, searched a real folder and opened the selected passage. The galleries preserve original PNGs from the native run for commit `011e2406e5cc`. [Build, packages, manifests and full screenshot sets](https://github.com/AlfredoLlaquet/helloneedle/actions/runs/45262698979)

| Tested system | Qt | Screenshots | Window and controls |
| --- | --- | ---: | --- |
| FreeBSD 15.1-RELEASE-p6, amd64 | 6.11.3 | 77 | [First launch](docs/screenshots/1.0.0/freebsd-first-launch.png) · [Spanish dark mode at 150%](docs/screenshots/1.0.0/freebsd-spanish-dark.png) |
| Ubuntu 24.04.5 LTS, x86-64 | 6.4.2 | 81 | [First launch](docs/screenshots/1.0.0/ubuntu-first-launch.png) · [Spanish dark mode at 150%](docs/screenshots/1.0.0/ubuntu-spanish-dark.png) |
| Windows 11 Enterprise, Arm64 running the x64 build | 6.12.0 | 84 | [First launch](docs/screenshots/1.0.0/win11-first-launch.png) · [Spanish dark mode at 150%](docs/screenshots/1.0.0/win11-spanish-dark.png) |
| Windows Server 2025 Datacenter, x64 | 6.12.0 | 84 | [First launch](docs/screenshots/1.0.0/winserver-first-launch.png) · [Spanish dark mode at 150%](docs/screenshots/1.0.0/winserver-spanish-dark.png) |
| macOS Sequoia 15.7.9, Intel | 6.12.0 | 84 | [First launch](docs/screenshots/1.0.0/macintel-first-launch.png) · [Spanish dark mode at 150%](docs/screenshots/1.0.0/macintel-spanish-dark.png) |

The first-launch column shows the host’s default appearance. The dark-mode images show Spanish controls at increased scaling with the options expanded. FreeBSD and Ubuntu used X11 with Openbox. Their explicit dark runs used a test palette with the native XCB plugin. Windows used its platform settings. On macOS Sequoia, the application used Cocoa. The desktop kept its light system menu bar in both application themes. The tests verified that Hello Needle owned that menu bar and that all four application menus showed their English or Spanish titles. The screenshot manifests identify the capture source for each window.

A separate installer build at revision `3ec29a516602` passed 59 native Cocoa checks across ten configurations on Apple Silicon. [Native Apple Silicon build and tests](https://github.com/AlfredoLlaquet/helloneedle/actions/runs/45282805114/job/138071728271) · [Complete screenshot set](https://github.com/AlfredoLlaquet/helloneedle/actions/runs/45282805114/artifacts/14870284448)

| Tested system | Qt | Screenshots | Window and controls |
| --- | --- | ---: | --- |
| macOS Tahoe 26.7.2, Apple Silicon (arm64) | 6.12.0 | 84 | [First launch](docs/screenshots/1.0.0/macarm-first-launch.png) · [Spanish dark mode at 150%](docs/screenshots/1.0.0/macarm-spanish-dark.png) |

The search suite verified 15 selected occurrences across 13 document formats, checked Word 97 text with the converter path empty and compared the original files before and after the tests. The corresponding-source archive also built and installed the Qt application with an empty Cargo registry and all 110 bundled dependencies. The resulting program passed the installed search and preview tests.

## Historical FreeBSD reference

The original baseline is Clapgrep `v26.09` plus the upstream translation update at `5642bbee94b6684192fa075403222f2d4e2f7559`. The FreeBSD port revision `a88d6100d68c09405abb7f21ff55b3f1afaeb714` added native installation and real installed GTK application tests. The layout revision verified FreeBSD 15.1-RELEASE-p6 amd64 in both English and Spanish. In each locale Meson validated desktop metadata and ran the Rust workspace tests. Four installed GUI searches found a plain-text passage on line 3, a PDF match on page 2, and a DOCX paragraph, then covered empty and repeated searches. The test also exercised the optional Nautilus integration. The inherited Linux Flatpak workflow is disabled. The dedicated Hello Needle jobs build the new application independently. [Verified reference run](https://github.com/AlfredoLlaquet/helloneedle/actions/runs/45243533421) · [Historical build, installation and tests](https://github.com/AlfredoLlaquet/helloneedle/blob/b96ee0e4c4ca216b6a35bced52e6457ac7ff497f/README.md#build-the-current-freebsd-reference)

## Repository file map

Paths are relative to the repository root. The [source map](#source-map) groups the files involved in a search. The tables below give the purpose of each tracked file.

### Project documentation and build entry points

| Tracked file | Purpose |
| --- | --- |
| [AGENTS.md](AGENTS.md) | Directs every repository change to the maintenance instructions in BETTER_AGENTS.md. |
| [BETTER_AGENTS.md](BETTER_AGENTS.md) | Records project decisions, operating and development instructions, release evidence, and the purpose of each tracked file. |
| [README.md](README.md) | Directs readers to Pretty Finder and preserves the Hello Needle downloads and instructions for installation, compilation, search, and preview. |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Directs contributors to the manual and identifies where to propose Hello Needle changes. |
| [NOTICE.md](NOTICE.md) | Records authorship, the Clapgrep lineage, third-party components, fixture permissions, and corresponding sources. |
| [LICENSE](LICENSE) | Contains the GNU General Public License, version 3, referenced by the project's GPL-3.0-or-later notices. |
| [bsd-first.svg](bsd-first.svg) | Supplies the BSD first emblem displayed above the README title. |
| [.gitignore](.gitignore) | Excludes build trees, generated Rust configuration, local samples, and test output from Git. |
| [CMakeLists.txt](CMakeLists.txt) | Sets the Hello Needle version and builds, tests, and installs the Qt desktop, Rust worker, icons, and notices. |
| [cmake/Info.plist.in](cmake/Info.plist.in) | Supplies the macOS bundle identity, version, icon, and executable metadata. |
| [cmake/windows.rc.in](cmake/windows.rc.in) | Embeds the Hello Needle icon and version information in Windows executables. |
| [cmake/NATIVE-COMPONENTS.md.in](cmake/NATIVE-COMPONENTS.md.in) | Generates the installed inventory of native dependencies and their source locations. |
| [Cargo.toml](Cargo.toml) | Defines the Rust workspace shared by the retained Clapgrep core and GNOME application. |
| [Cargo.lock](Cargo.lock) | Pins the dependencies for the Clapgrep workspace. The Hello Needle worker has its own lockfile. |
| [meson.build](meson.build) | Configures the Clapgrep reference build, desktop resources, translations, and installation of notices. |
| [meson_options.txt](meson_options.txt) | Declares the Clapgrep build profile and whether Meson uses an externally supplied Cargo environment. |
| [justfile](justfile) | Provides shortcuts for building, running, testing, and translating the Clapgrep reference application. |

### GitHub workflows and development environment

| Tracked file | Purpose |
| --- | --- |
| [.devcontainer/Dockerfile](.devcontainer/Dockerfile) | Builds the Arch Linux development image with the tools used by Clapgrep. |
| [.devcontainer/devcontainer.json](.devcontainer/devcontainer.json) | Configures the editor container, development account, and access to the host Wayland display. |
| [.github/FUNDING.yml](.github/FUNDING.yml) | Declares the inherited Clapgrep funding destinations shown by GitHub. |
| [.github/scripts/installer_artifacts.py](.github/scripts/installer_artifacts.py) | Splits corresponding-source archives and writes and verifies installer checksum manifests. |
| [.github/workflows/ci.yaml](.github/workflows/ci.yaml) | Defines the inherited Linux Flatpak CI job for Clapgrep. |
| [.github/workflows/freebsd.yml](.github/workflows/freebsd.yml) | Builds the Clapgrep reference and tests its installed GTK application on FreeBSD. |
| [.github/workflows/freebsd-package.yml](.github/workflows/freebsd-package.yml) | Builds and tests FreeBSD packages. A development push builds the 15.x package, and native release jobs reuse it for both ABIs. |
| [.github/workflows/helloneedle.yml](.github/workflows/helloneedle.yml) | Builds native packages and source archives, exercises desktop and installer tests, and collects evidence across platforms. |
| [.github/workflows/installers-release.yml](.github/workflows/installers-release.yml) | Prepares and publishes an authorized release from a previously verified native build. |

### Rust worker and search protocol

| Tracked file | Purpose |
| --- | --- |
| [bridge/Cargo.toml](bridge/Cargo.toml) | Declares the standalone worker crate, its version, minimum Rust version, and platform-specific dependencies. |
| [bridge/Cargo.lock](bridge/Cargo.lock) | Pins the worker dependency graph used by Cargo, offline source archives, and notice generation. |
| [bridge/src/main.rs](bridge/src/main.rs) | Dispatches the search, preview, version, and parallelism commands and lowers the priority of a search process. |
| [bridge/src/lib.rs](bridge/src/lib.rs) | Defines document blocks and failures, selects readers, and identifies the file revision used for a result. |
| [bridge/src/paths.rs](bridge/src/paths.rs) | Preserves native path identity across JSON, including filenames with non-UTF-8 bytes on Unix. |
| [bridge/src/protocol.rs](bridge/src/protocol.rs) | Reads the JSON request, dispatches search or preview, and writes newline-delimited result and error events. |
| [bridge/src/protocol/match_copy.rs](bridge/src/protocol/match_copy.rs) | Sends a complete selected match in bounded frames and checks the source revision before completion. |
| [bridge/src/converters.rs](bridge/src/converters.rs) | Locates external document readers and their data in packaged and system installations. |
| [bridge/src/converters/process.rs](bridge/src/converters/process.rs) | Reads converter output, drains diagnostics, monitors idle time, and handles process termination. |
| [bridge/src/search.rs](bridge/src/search.rs) | Sets up traversal, filters, matching, and cancellation for a search request. |
| [bridge/src/search/file.rs](bridge/src/search/file.rs) | Scans one file, emits filename and content hits with UTF-16 offsets, and checks the final file revision. |
| [bridge/src/search/pool.rs](bridge/src/search/pool.rs) | Coordinates the bounded path queue, concurrent readers, counters, and event delivery. |
| [bridge/src/search/resources.rs](bridge/src/search/resources.rs) | Estimates per-format memory and PDF slot requirements before admitting concurrent readers. |
| [bridge/src/search/memory.rs](bridge/src/search/memory.rs) | Obtains the available-memory estimate from the operating system for search scheduling. |
| [bridge/src/search/tests.rs](bridge/src/search/tests.rs) | Checks rollback of a changed file’s content hits while preserving its filename hit and other files’ matches. |

### Text, markup, and PDF readers

| Tracked file | Purpose |
| --- | --- |
| [bridge/src/documents/mod.rs](bridge/src/documents/mod.rs) | Connects the text, markup, and PDF modules to the worker and tests HTML charset detection. |
| [bridge/src/documents/encoding.rs](bridge/src/documents/encoding.rs) | Recognizes encoding markers and distinguishes readable legacy text from binary control bytes. |
| [bridge/src/documents/ansi.rs](bridge/src/documents/ansi.rs) | Recognizes terminal escape sequences so readable text can omit them while source views retain them. |
| [bridge/src/documents/html.rs](bridge/src/documents/html.rs) | Tokenizes HTML incrementally, skips embedded resource data, and budgets memory for visible content. |
| [bridge/src/documents/markdown.rs](bridge/src/documents/markdown.rs) | Parses Markdown in batches or with document-wide context and retrieves the same blocks for previews. |
| [bridge/src/documents/markup.rs](bridge/src/documents/markup.rs) | Projects HTML and Markdown into searchable blocks and sanitizes the formatting used in previews. |
| [bridge/src/documents/text_stream.rs](bridge/src/documents/text_stream.rs) | Searches physical lines with bounded buffers and retrieves source previews and complete matches. |
| [bridge/src/documents/text_stream/source.rs](bridge/src/documents/text_stream/source.rs) | Decodes buffered input and maps native byte bookmarks to UTF-16 positions for seekable previews. |
| [bridge/src/documents/text_stream/word_hyphens.rs](bridge/src/documents/text_stream/word_hyphens.rs) | Recognizes the legacy Word in-word hyphen at U+001E, including across read boundaries. |
| [bridge/src/documents/text_stream/tests.rs](bridge/src/documents/text_stream/tests.rs) | Exercises long lines, buffer boundaries, encodings, regular expressions, clipping, and exact selections. |
| [bridge/src/documents/pdf.rs](bridge/src/documents/pdf.rs) | Coordinates page-by-page search, selected-line preview geometry, and recovery after a layout failure. |
| [bridge/src/documents/pdf/layout.rs](bridge/src/documents/pdf/layout.rs) | Reads Poppler layout XML to recover pages, lines, words, and their bounding boxes. |
| [bridge/src/documents/pdf/plain.rs](bridge/src/documents/pdf/plain.rs) | Reconstructs pages and lines from Poppler plain-text output during recovery. |
| [bridge/src/documents/pdf/process.rs](bridge/src/documents/pdf/process.rs) | Converts Poppler exit statuses and diagnostics into PDF reader failures used by the recovery logic. |

### Office and rich-text readers

| Tracked file | Purpose |
| --- | --- |
| [bridge/src/office.rs](bridge/src/office.rs) | Dispatches Office and RTF formats and supplies their common text, formatting, location, and preview model. |
| [bridge/src/office/docx.rs](bridge/src/office/docx.rs) | Streams the Word main story and reconstructs paragraphs, table positions, and local preview context. |
| [bridge/src/office/legacy.rs](bridge/src/office/legacy.rs) | Identifies binary Word formats and invokes antiword for variants outside the native reader. |
| [bridge/src/office/legacy/word97.rs](bridge/src/office/legacy/word97.rs) | Follows the active Word 97–2003 piece table to reconstruct the visible main story. |
| [bridge/src/office/legacy/word97/compound.rs](bridge/src/office/legacy/word97/compound.rs) | Checks the compound file’s allocation chains before the Word reader opens its streams. |
| [bridge/src/office/legacy/word97/properties.rs](bridge/src/office/legacy/word97/properties.rs) | Reads paragraph, character, and piece formatting used to decide which Word text is visible. |
| [bridge/src/office/legacy/word97/styles.rs](bridge/src/office/legacy/word97/styles.rs) | Resolves inherited Word styles and identifies logical paragraph boundaries. |
| [bridge/src/office/legacy/word97/tests.rs](bridge/src/office/legacy/word97/tests.rs) | Tests mixed encodings, reordered pieces, invalid offsets, and style-relative visibility in binary Word files. |
| [bridge/src/office/odf.rs](bridge/src/office/odf.rs) | Resolves OpenDocument styles and interprets paragraphs, tables, cells, and slide text. |
| [bridge/src/office/odf/stream.rs](bridge/src/office/odf/stream.rs) | Reads ODF incrementally and expands repeated rows or cells when their logical positions are needed. |
| [bridge/src/office/ooxml.rs](bridge/src/office/ooxml.rs) | Resolves OOXML parts and styles and reads workbook cells and presentation text in document order. |
| [bridge/src/office/ooxml/shared_strings.rs](bridge/src/office/ooxml/shared_strings.rs) | Indexes spreadsheet shared strings in memory and spills large indexes and strings to temporary files. |
| [bridge/src/office/package.rs](bridge/src/office/package.rs) | Opens ZIP members, enforces package bounds, and resolves document relationships to internal parts. |
| [bridge/src/office/rtf.rs](bridge/src/office/rtf.rs) | Decodes RTF paragraphs, character controls, code pages, and Unicode escapes. |
| [bridge/src/office/stream_xml.rs](bridge/src/office/stream_xml.rs) | Supplies bounded XML events and tracks namespace and ancestor context for streaming Office readers. |
| [bridge/src/office/xml_encoding.rs](bridge/src/office/xml_encoding.rs) | Selects and validates the encoding of flat documents and XML parts inside Office packages. |
| [bridge/src/office/tests.rs](bridge/src/office/tests.rs) | Tests extracted text, structure, formatting, encodings, large inputs, and diagnostics across Office formats. |

### Qt desktop

| Tracked file | Purpose |
| --- | --- |
| [desktop/qt/CMakeLists.txt](desktop/qt/CMakeLists.txt) | Builds the Qt desktop library and executable and embeds the artwork and offline license resources. |
| [desktop/qt/main.cpp](desktop/qt/main.cpp) | Starts the application, accepts an optional search folder, and implements the installed GUI smoke test. |
| [desktop/qt/application.h](desktop/qt/application.h) | Declares the shared Qt application initialization entry point. |
| [desktop/qt/application.cpp](desktop/qt/application.cpp) | Sets the app identity, version, icon, and initial language from saved or system settings. |
| [desktop/qt/buttonicons.h](desktop/qt/buttonicons.h) | Names the button artwork and declares the function that assigns it to a Qt button. |
| [desktop/qt/buttonicons.cpp](desktop/qt/buttonicons.cpp) | Renders bundled SVGs with the colors of the current button palette. |
| [desktop/qt/credits.h](desktop/qt/credits.h) | Declares the entry point for the About and Licenses dialogs. |
| [desktop/qt/credits.cpp](desktop/qt/credits.cpp) | Displays project credits and loads the license notices available offline. |
| [desktop/qt/language.h](desktop/qt/language.h) | Declares interface translation, locale selection, and result-location and error formatting. |
| [desktop/qt/language.cpp](desktop/qt/language.cpp) | Supplies English and Spanish labels, including translated locations and worker diagnostics. |
| [desktop/qt/mainwindow.h](desktop/qt/mainwindow.h) | Declares the main window’s search controls, actions, settings, and layout state. |
| [desktop/qt/mainwindow.cpp](desktop/qt/mainwindow.cpp) | Connects the search form, menus, result browser, preview, and status bar and adapts them to the window size. |
| [desktop/qt/pdfpane.h](desktop/qt/pdfpane.h) | Declares the PDF page view, rendering state, and zoom controls. |
| [desktop/qt/pdfpane.cpp](desktop/qt/pdfpane.cpp) | Fits or zooms the page, renders the visible region, and positions the selected word highlight. |
| [desktop/qt/performancesettings.h](desktop/qt/performancesettings.h) | Declares the settings dialog and the function that applies saved limits to a search request. |
| [desktop/qt/performancesettings.cpp](desktop/qt/performancesettings.cpp) | Displays the worker’s automatic concurrency and saves search-worker and PDF conversion preferences. |
| [desktop/qt/previewpane.h](desktop/qt/previewpane.h) | Declares the preview widget and its selection, layout, copy, and open-file actions. |
| [desktop/qt/previewpane.cpp](desktop/qt/previewpane.cpp) | Presents the filename and directory, text and PDF previews, selection, and copy or save actions. |
| [desktop/qt/resultbrowser.h](desktop/qt/resultbrowser.h) | Declares the paged results widget, view choices, and navigation interface. |
| [desktop/qt/resultbrowser.cpp](desktop/qt/resultbrowser.cpp) | Populates visible result rows and restores the selection while switching among file and folder views. |
| [desktop/qt/resultnavigation.h](desktop/qt/resultnavigation.h) | Declares the controls for moving between documents and occurrences. |
| [desktop/qt/resultnavigation.cpp](desktop/qt/resultnavigation.cpp) | Binds the four navigation buttons and shortcuts to result selection and updates their translated hints. |
| [desktop/qt/resultstore.h](desktop/qt/resultstore.h) | Defines file and occurrence identifiers, result ordering, and the result database interface. |
| [desktop/qt/resultstore.cpp](desktop/qt/resultstore.cpp) | Stores file identities, matches, and diagnostics in temporary SQLite tables and queries them by page. |
| [desktop/qt/runtime.h](desktop/qt/runtime.h) | Declares native tool lookup and PDF renderer process configuration. |
| [desktop/qt/runtime.cpp](desktop/qt/runtime.cpp) | Locates system or bundled helpers and configures the environment for PDF rendering. |
| [desktop/qt/searchpump.h](desktop/qt/searchpump.h) | Declares the search pipe reader thread and its cancellation and flow-control interface. |
| [desktop/qt/searchpump.cpp](desktop/qt/searchpump.cpp) | Reads search output on a separate thread and bounds delivery to the Qt event loop. |
| [desktop/qt/searchstatus.h](desktop/qt/searchstatus.h) | Declares the status widget, scan and error display, and layout updates. |
| [desktop/qt/searchstatus.cpp](desktop/qt/searchstatus.cpp) | Arranges scan and error counts, the Details button, and the centered TheCrumbs.org link. |
| [desktop/qt/workerclient.h](desktop/qt/workerclient.h) | Declares the desktop worker client and its event and completion callbacks. |
| [desktop/qt/workerclient.cpp](desktop/qt/workerclient.cpp) | Starts and stops worker requests and decodes streamed responses for the desktop. |
| [desktop/qt/helloneedle.png](desktop/qt/helloneedle.png) | Supplies the transparent astonished-cow master for the window and native application icons. |
| [desktop/qt/icons/chevron-down.svg](desktop/qt/icons/chevron-down.svg) | Lucide artwork for moving to the next occurrence. |
| [desktop/qt/icons/chevron-up.svg](desktop/qt/icons/chevron-up.svg) | Lucide artwork for moving to the previous occurrence. |
| [desktop/qt/icons/chevrons-down.svg](desktop/qt/icons/chevrons-down.svg) | Lucide artwork for moving to the next document. |
| [desktop/qt/icons/chevrons-up.svg](desktop/qt/icons/chevrons-up.svg) | Lucide artwork for moving to the previous document. |
| [desktop/qt/icons/circle-stop.svg](desktop/qt/icons/circle-stop.svg) | Lucide artwork for canceling a search. |
| [desktop/qt/icons/external-link.svg](desktop/qt/icons/external-link.svg) | Lucide artwork for opening the original file. |
| [desktop/qt/icons/folder-open.svg](desktop/qt/icons/folder-open.svg) | Lucide artwork for browsing to a search folder. |
| [desktop/qt/icons/list.svg](desktop/qt/icons/list.svg) | Lucide artwork for opening file error details. |
| [desktop/qt/icons/search.svg](desktop/qt/icons/search.svg) | Lucide artwork for starting a search. |
| [desktop/qt/icons/sliders-horizontal.svg](desktop/qt/icons/sliders-horizontal.svg) | Lucide artwork for showing search options. |

### Native packaging, releases, and corresponding source

| Tracked file | Purpose |
| --- | --- |
| [packaging/native_ci.py](packaging/native_ci.py) | Builds and stages native packages, tests installed copies, and records the build environment and artifacts. |
| [packaging/org.thecrumbs.HelloNeedle.desktop](packaging/org.thecrumbs.HelloNeedle.desktop) | Registers Hello Needle in FreeBSD and Linux desktop menus. |
| [packaging/scale-icon.cpp](packaging/scale-icon.cpp) | Checks the transparent PNG master and scales it to the sizes used by the platform packages. |
| [packaging/icons.py](packaging/icons.py) | Assembles the Windows ICO and macOS ICNS files from those scaled PNGs. |
| [packaging/x11-tests.sh](packaging/x11-tests.sh) | Starts a private X server, session bus, and window manager for the native XCB tests. |
| [packaging/WINDOWS.txt](packaging/WINDOWS.txt) | Documents the Windows Setup package, bundled runtime, installation, and verification. |
| [packaging/windows-launcher.c](packaging/windows-launcher.c) | Starts the private Windows GUI executable from the installation root. |
| [packaging/windows/installer.py](packaging/windows/installer.py) | Collects the Windows runtime and uses Inno Setup to build the per-user installer. |
| [packaging/windows/setup.iss](packaging/windows/setup.iss) | Defines Setup’s install layout, languages, shortcuts, and uninstall behavior. |
| [packaging/MACOS.txt](packaging/MACOS.txt) | Documents the Universal Mac disk image, bundled components, installation, and verification. |
| [packaging/macos/package.py](packaging/macos/package.py) | Stages application bundles, combines architectures, creates disk images, and tests installation. |
| [packaging/macos/macho.py](packaging/macos/macho.py) | Copies required Mach-O libraries and rewrites their load paths inside the app bundle. |
| [packaging/macos/poppler.py](packaging/macos/poppler.py) | Builds relocatable PDF helpers and preserves their source and build inputs for distribution. |
| [packaging/macos/poppler-bundle-data.patch](packaging/macos/poppler-bundle-data.patch) | Adapts the bundled Poppler build to locate its data after the Mac app is moved. |
| [packaging/macos/japanese-cmap.pdf](packaging/macos/japanese-cmap.pdf) | Exercises the installed Poppler reader with a Japanese character map in the Mac package test. |
| [packaging/macos/cross/archives.py](packaging/macos/cross/archives.py) | Verifies and stages signed target-architecture MacPorts archives for the cross-build. |
| [packaging/macos/cross/prepare.py](packaging/macos/cross/prepare.py) | Cross-builds the Apple Silicon application skeleton on an Intel Mac. |
| [packaging/release/native_packages.py](packaging/release/native_packages.py) | Checks the FreeBSD and Ubuntu package contents, receipts, target versions, and required build evidence. |
| [packaging/release/prepare.py](packaging/release/prepare.py) | Collects and verifies the native packages, installer attestations, and corresponding sources for release. |
| [packaging/release/notes.md](packaging/release/notes.md) | Templates the public release notes, download table, source instructions, and verification commands. |
| [packaging/release/publish.py](packaging/release/publish.py) | Stages verified assets in a draft and finishes publication against the recorded tag and checksums. |
| [packaging/release/publish.sh](packaging/release/publish.sh) | Invokes the finish stage of the Python release publisher. |
| [packaging/release/test_release.py](packaging/release/test_release.py) | Tests draft, publish, and package-validation behavior with local simulated releases. |
| [tools/source_bundle.py](tools/source_bundle.py) | Gathers locked Rust sources and notices and builds the offline project source archive. |
| [tools/runtime_sources.py](tools/runtime_sources.py) | Assembles corresponding runtime sources, file ownership records, and offline notices for the standalone installers. |
| [tools/runtime_provenance/common.py](tools/runtime_provenance/common.py) | Provides shared hashing, downloading, archive-reading, and notice-collection functions. |
| [tools/runtime_provenance/macports.py](tools/runtime_provenance/macports.py) | Resolves MacPorts receipts to source recipes, selected variants, and verified distfiles. |
| [tools/runtime_provenance/msys2.py](tools/runtime_provenance/msys2.py) | Resolves bundled UCRT64 files to owning MSYS2 packages and verifies their signed source archives. |
| [tools/tests/test_runtime_sources.py](tools/tests/test_runtime_sources.py) | Checks installer file ownership, source package verification, and checksums. |

### Desktop, worker, and installer tests

| Tracked file | Purpose |
| --- | --- |
| [tests/desktop/CMakeLists.txt](tests/desktop/CMakeLists.txt) | Builds the Qt GUI test executable with native picker and capture support and registers the GUI matrix with CTest. |
| [tests/desktop/document_fixtures.py](tests/desktop/document_fixtures.py) | Writes deterministic original PDF, Office, markup, and text examples for search and preview tests. |
| [tests/desktop/worker_suite.py](tests/desktop/worker_suite.py) | Exercises the installed worker over its public JSON protocol and checks result spans, previews, and source integrity. |
| [tests/desktop/pdf_checks.py](tests/desktop/pdf_checks.py) | Tests PDF streaming, page numbering, selected-line previews, and recovery from decoder failures. |
| [tests/desktop/parallel_checks.py](tests/desktop/parallel_checks.py) | Compares serial and parallel results and tests PDF slots, cancellation, rollback, and complete match and error counts. |
| [tests/desktop/search_benchmark.py](tests/desktop/search_benchmark.py) | Measures time to first hit, completion time, and peak resident memory for a generated mixed-format search. |
| [tests/desktop/gui_matrix.py](tests/desktop/gui_matrix.py) | Runs native GUI scenarios under specified languages, themes, and scales and gathers screenshots and reports. |
| [tests/desktop/gui_tests.cpp](tests/desktop/gui_tests.cpp) | Exercises the actual Qt controls, keyboard navigation, result views, previews, and first-launch behavior. |
| [tests/desktop/gui_appearance.h](tests/desktop/gui_appearance.h) | Declares the appearance, geometry, contrast, and button-icon inspection functions used by the GUI tests. |
| [tests/desktop/gui_appearance.cpp](tests/desktop/gui_appearance.cpp) | Measures rendered control layout, palette and glyph contrast, menu lettering, and button artwork. |
| [tests/desktop/gui_capture.h](tests/desktop/gui_capture.h) | Declares screenshot capture and checks that the image corresponds to the tested window. |
| [tests/desktop/gui_capture.cpp](tests/desktop/gui_capture.cpp) | Captures and validates first-launch window images and records how each image was obtained. |
| [tests/desktop/gui_capture_win.cpp](tests/desktop/gui_capture_win.cpp) | Captures the native Windows window and validates its frame for first-launch evidence. |
| [tests/desktop/gui_icon.h](tests/desktop/gui_icon.h) | Declares the test that compares the running application icon with the project artwork. |
| [tests/desktop/gui_icon.cpp](tests/desktop/gui_icon.cpp) | Compares rendered icon sizes against the cow master and reports discrepancies. |
| [tests/desktop/gui_search_stream.h](tests/desktop/gui_search_stream.h) | Declares controls for delivering a search in two batches during GUI tests. |
| [tests/desktop/gui_search_stream.cpp](tests/desktop/gui_search_stream.cpp) | Pauses and resumes a test search stream so navigation can be checked while hits are still arriving. |
| [tests/desktop/picker_native.h](tests/desktop/picker_native.h) | Defines the shared probe for observing and dismissing the native directory picker in GUI tests. |
| [tests/desktop/picker_mac.mm](tests/desktop/picker_mac.mm) | Finds and dismisses the native macOS directory panel for the picker test. |
| [tests/desktop/picker_win.cpp](tests/desktop/picker_win.cpp) | Finds and dismisses the native Windows folder dialog for the picker test. |
| [tests/desktop/fixtures/Ficha.pdf](tests/desktop/fixtures/Ficha.pdf) | Public form supplied by Alfredo for reproducing real Poppler behavior. The fixture notice is in NOTICE.md. |
| [tests/desktop/fixtures/sample.doc](tests/desktop/fixtures/sample.doc) | Binary Word 97 export used to exercise legacy Word search and preview. |
| [tests/desktop/fixtures/sample.txt](tests/desktop/fixtures/sample.txt) | Original text used to generate the sample.doc fixture. |
| [tests/desktop/fixtures/short-word97.doc](tests/desktop/fixtures/short-word97.doc) | Short multilingual binary Word sample for the native reader and small compound streams. |
| [tests/desktop/fixtures/short-word97.txt](tests/desktop/fixtures/short-word97.txt) | Source text for the short Word fixture, including accented characters and an emoji. |
| [tests/desktop/fixtures/revisions-word97.doc](tests/desktop/fixtures/revisions-word97.doc) | Binary Word fixture for excluding deleted and manually hidden text. |
| [tests/desktop/fixtures/revisions-word97.fodt](tests/desktop/fixtures/revisions-word97.fodt) | Editable flat OpenDocument source for the binary Word revision and visibility fixture. |
| [tests/installer/runtime-check.py](tests/installer/runtime-check.py) | Checks search, preview, bundled document helpers, and original-file checksums in a finished installation. |
| [tests/installer/verify-windows.ps1](tests/installer/verify-windows.ps1) | Tests the Windows installer, shortcuts, clean launch, Spanish repair, and uninstall in a disposable profile. |
| [tests/freebsd/installed-search.sh](tests/freebsd/installed-search.sh) | Sets up the isolated FreeBSD desktop for the installed Clapgrep reference tests. |
| [tests/freebsd/installed-search.py](tests/freebsd/installed-search.py) | Drives the installed GTK window and checks search results, language behavior, and Nautilus integration. |

### Native screenshots

| Tracked file | Purpose |
| --- | --- |
| [docs/screenshots/1.0.0/freebsd-first-launch.png](docs/screenshots/1.0.0/freebsd-first-launch.png) | Records the 1.0.0 first-launch window on FreeBSD 15.1. |
| [docs/screenshots/1.0.0/freebsd-pdf-search.png](docs/screenshots/1.0.0/freebsd-pdf-search.png) | Records a FreeBSD PDF search and preview in the 1.0.0 screenshot set. |
| [docs/screenshots/1.0.0/freebsd-spanish-dark.png](docs/screenshots/1.0.0/freebsd-spanish-dark.png) | Records Spanish controls on FreeBSD in the 1.0.0 dark, 150% scaling run. |
| [docs/screenshots/1.0.0/ubuntu-first-launch.png](docs/screenshots/1.0.0/ubuntu-first-launch.png) | Records the 1.0.0 first-launch window on Ubuntu 24.04. |
| [docs/screenshots/1.0.0/ubuntu-spanish-dark.png](docs/screenshots/1.0.0/ubuntu-spanish-dark.png) | Records Spanish controls on Ubuntu in the 1.0.0 dark, 150% scaling run. |
| [docs/screenshots/1.0.0/winserver-first-launch.png](docs/screenshots/1.0.0/winserver-first-launch.png) | Records the 1.0.0 first-launch window on Windows Server 2025. |
| [docs/screenshots/1.0.0/winserver-spanish-dark.png](docs/screenshots/1.0.0/winserver-spanish-dark.png) | Records Spanish controls on Windows Server in the 1.0.0 dark, 150% scaling run. |
| [docs/screenshots/1.0.0/win11-first-launch.png](docs/screenshots/1.0.0/win11-first-launch.png) | Records the 1.0.0 x64 application’s first-launch window on Windows 11 on Arm. |
| [docs/screenshots/1.0.0/win11-spanish-dark.png](docs/screenshots/1.0.0/win11-spanish-dark.png) | Records Spanish controls on Windows 11 on Arm in the 1.0.0 dark, 150% scaling run. |
| [docs/screenshots/1.0.0/macintel-first-launch.png](docs/screenshots/1.0.0/macintel-first-launch.png) | Records the 1.0.0 first-launch window on an Intel Mac running macOS Sequoia. |
| [docs/screenshots/1.0.0/macintel-spanish-dark.png](docs/screenshots/1.0.0/macintel-spanish-dark.png) | Records Spanish controls on the Intel Mac in the 1.0.0 dark, 150% scaling run. |
| [docs/screenshots/1.0.0/macarm-first-launch.png](docs/screenshots/1.0.0/macarm-first-launch.png) | Records the 1.0.0 first-launch window on an Apple Silicon Mac running macOS Tahoe. |
| [docs/screenshots/1.0.0/macarm-spanish-dark.png](docs/screenshots/1.0.0/macarm-spanish-dark.png) | Records Spanish controls on Apple Silicon in the 1.0.0 dark, 150% scaling run. |
| [docs/screenshots/1.1.0/freebsd-pdf-search.png](docs/screenshots/1.1.0/freebsd-pdf-search.png) | Illustrates the README walkthrough with the second PDF occurrence selected in Hello Needle 1.1.0 on FreeBSD. |

### Component licenses and attribution

| Tracked file | Purpose |
| --- | --- |
| [LICENSES/FSFAP.txt](LICENSES/FSFAP.txt) | Contains the copying permission used by the Clapgrep AppStream metadata. |
| [LICENSES/adwaita-icon-theme/AUTHORS](LICENSES/adwaita-icon-theme/AUTHORS) | Preserves the contributor credits for the bundled Adwaita artwork. |
| [LICENSES/adwaita-icon-theme/COPYING](LICENSES/adwaita-icon-theme/COPYING) | Records Adwaita’s offered license choices and requested GNOME attribution. |
| [LICENSES/adwaita-icon-theme/COPYING_CCBYSA3](LICENSES/adwaita-icon-theme/COPYING_CCBYSA3) | Preserves Adwaita’s Creative Commons Attribution-ShareAlike 3.0 United States notice and attribution instructions. |
| [LICENSES/adwaita-icon-theme/COPYING_LGPL](LICENSES/adwaita-icon-theme/COPYING_LGPL) | Contains the LGPL text supplied with the Adwaita icons. |
| [LICENSES/dotext/LICENSE](LICENSES/dotext/LICENSE) | Preserves the MIT notice for the dotext Office reader adaptations. |
| [LICENSES/gnome-icon-development-kit/COPYING.md](LICENSES/gnome-icon-development-kit/COPYING.md) | Supplies the CC0 dedication for the three GNOME Icon Development Kit action icons. |
| [LICENSES/lucide/LICENSE](LICENSES/lucide/LICENSE) | Preserves the Lucide ISC notice and the MIT notice for Feather-derived artwork. |
| [LICENSES/ripgrep/COPYING](LICENSES/ripgrep/COPYING) | Documents ripgrep’s available MIT and Unlicense options for the adapted matching helpers. |
| [LICENSES/ripgrep/LICENSE-MIT](LICENSES/ripgrep/LICENSE-MIT) | Preserves the MIT license and copyright notice for the ripgrep-derived code. |
| [LICENSES/ripgrep/UNLICENSE](LICENSES/ripgrep/UNLICENSE) | Contains the alternative Unlicense text supplied by ripgrep. |
| [LICENSES/rust-dependencies/Apache-2.0.txt](LICENSES/rust-dependencies/Apache-2.0.txt) | Supplies the full Apache License 2.0 text used by the Rust dependency notice generator. |
| [LICENSES/rust-dependencies/MPL-2.0.txt](LICENSES/rust-dependencies/MPL-2.0.txt) | Supplies the full Mozilla Public License 2.0 text for the locked selectors dependency. |

### Clapgrep reference engine and GNOME application

| Tracked file | Purpose |
| --- | --- |
| [core/Cargo.toml](core/Cargo.toml) | Declares the retained Clapgrep search engine crate and its dependencies. |
| [core/src/lib.rs](core/src/lib.rs) | Exposes the reference engine, search parameters, and result types to the GNOME client. |
| [core/src/engine.rs](core/src/engine.rs) | Starts and cancels reference searches and delivers messages through a bounded channel. |
| [core/src/search.rs](core/src/search.rs) | Walks files, applies the reference search flags and matcher, and emits results. |
| [core/src/result.rs](core/src/result.rs) | Defines reference result entries, file locations, errors, and search messages. |
| [core/src/utils.rs](core/src/utils.rs) | Provides the ripgrep-derived helpers for match ranges and line terminators. |
| [core/src/extra/mod.rs](core/src/extra/mod.rs) | Declares the PDF and Office extractors and the function signature used to invoke them. |
| [core/src/extra/office.rs](core/src/extra/office.rs) | Extracts text from Office and OpenDocument files for the reference matcher. |
| [core/src/extra/pdf.rs](core/src/extra/pdf.rs) | Reads PDF pages through Poppler and passes page text and numbers to the reference search. |
| [gnome/Cargo.toml](gnome/Cargo.toml) | Declares the Clapgrep GTK application crate, its UI dependencies, and its dependency on the core engine. |
| [gnome/meson.build](gnome/meson.build) | Builds and installs the reference GTK executable with Cargo and registers the workspace test and lint targets. |
| [gnome/src/meson.build](gnome/src/meson.build) | Generates the Rust constants that identify the app and its compiled resource bundle. |
| [gnome/src/build.rs.in](gnome/src/build.rs.in) | Templates the app ID, resource path, version, and embedded resource bytes for the Meson build. |
| [gnome/src/main.rs](gnome/src/main.rs) | Initializes localization and resources and launches the GTK application. |
| [gnome/src/app.rs](gnome/src/app.rs) | Opens the search window and registers GNOME application actions, styles, and initial folder selection. |
| [gnome/src/color.rs](gnome/src/color.rs) | Converts GTK accent colors to Pango colors and tracks theme changes. |
| [gnome/src/styles.css](gnome/src/styles.css) | Styles the GTK result entries, text view, and gutter. |
| [gnome/src/i18n.rs](gnome/src/i18n.rs) | Configures gettext and substitutes named parameters in translated and plural messages. |
| [gnome/src/config/mod.rs](gnome/src/config/mod.rs) | Loads and saves GTK preferences and exposes them as properties for the UI. |
| [gnome/src/config/v1.rs](gnome/src/config/v1.rs) | Describes the original persisted configuration and its defaults. |
| [gnome/src/config/v2.rs](gnome/src/config/v2.rs) | Defines the next configuration format and converts saved version-one settings. |
| [gnome/src/search/mod.rs](gnome/src/search/mod.rs) | Exports the result model, file headings, matches, and result objects used by GTK. |
| [gnome/src/search/heading.rs](gnome/src/search/heading.rs) | Represents a file heading, its relative path, and any filename match ranges. |
| [gnome/src/search/model.rs](gnome/src/search/model.rs) | Maintains the GTK list model and its file sections as search results arrive. |
| [gnome/src/search/range.rs](gnome/src/search/range.rs) | Wraps match start and end positions for GTK data binding. |
| [gnome/src/search/result.rs](gnome/src/search/result.rs) | Represents one result’s file heading, line or page, text, and match ranges. |
| [gnome/src/ui/mod.rs](gnome/src/ui/mod.rs) | Connects the GTK windows, preferences, result view, and preview modules. |
| [gnome/src/ui/error_window.blp](gnome/src/ui/error_window.blp) | Defines the layout and bindings for the GTK search error list. |
| [gnome/src/ui/error_window.rs](gnome/src/ui/error_window.rs) | Connects the error window and its template to the active search window. |
| [gnome/src/ui/preferences.blp](gnome/src/ui/preferences.blp) | Defines the controls in the GTK preferences dialog. |
| [gnome/src/ui/preferences.rs](gnome/src/ui/preferences.rs) | Implements preferences behavior, including installing or removing the Nautilus integration. |
| [gnome/src/ui/preview.blp](gnome/src/ui/preview.blp) | Defines the GTK preview container and its available views and controls. |
| [gnome/src/ui/preview.rs](gnome/src/ui/preview.rs) | Sets the preview title and selects the PDF, text, or unavailable view for the current result. |
| [gnome/src/ui/preview/pdf_preview.blp](gnome/src/ui/preview/pdf_preview.blp) | Lays out the PDF preview widget for the GTK reference application. |
| [gnome/src/ui/preview/pdf_preview.rs](gnome/src/ui/preview/pdf_preview.rs) | Loads and draws the selected PDF page in the GTK preview. |
| [gnome/src/ui/preview/text_preview.blp](gnome/src/ui/preview/text_preview.blp) | Defines the GTK source view and surrounding controls for a text preview. |
| [gnome/src/ui/preview/text_preview.rs](gnome/src/ui/preview/text_preview.rs) | Loads preview text and positions the GTK source view at the selected line. |
| [gnome/src/ui/result_view.blp](gnome/src/ui/result_view.blp) | Defines the GTK result display template. |
| [gnome/src/ui/result_view.rs](gnome/src/ui/result_view.rs) | Binds the result model to GTK rows and highlights the matching text. |
| [gnome/src/ui/search_window.blp](gnome/src/ui/search_window.blp) | Defines the main GTK search form, options, result list, and preview layout. |
| [gnome/src/ui/search_window.rs](gnome/src/ui/search_window.rs) | Controls reference searches, folder selection, progress, and delivery of results to the window. |

### Clapgrep reference assets, translations, and Flatpak tools

| Tracked file | Purpose |
| --- | --- |
| [assets/de.leopoldluley.Clapgrep.desktop.in.in](assets/de.leopoldluley.Clapgrep.desktop.in.in) | Templates the translated desktop launcher and icon for Clapgrep. |
| [assets/de.leopoldluley.Clapgrep.metainfo.xml.in.in](assets/de.leopoldluley.Clapgrep.metainfo.xml.in.in) | Templates AppStream descriptions, attribution, releases, and screenshot metadata for Clapgrep. |
| [assets/meson.build](assets/meson.build) | Generates, validates, and installs the reference desktop resources and compiles the resource bundle. |
| [assets/resources.xml.in](assets/resources.xml.in) | Lists the GTK dialog, metadata, Nautilus integration, and icons to embed as GNOME resources. |
| [assets/gtk/meson.build](assets/gtk/meson.build) | Compiles the keyboard-shortcuts Blueprint into a GTK UI resource. |
| [assets/gtk/shortcuts-dialog.blp](assets/gtk/shortcuts-dialog.blp) | Lists the reference application’s keyboard shortcuts for general and search actions. |
| [assets/integrations/nautilus/clapgrep.py](assets/integrations/nautilus/clapgrep.py) | Adds the “Open in Clapgrep” action to the Nautilus directory context menu. |
| [assets/icons/hicolor/scalable/actions/document-edit-symbolic.svg](assets/icons/hicolor/scalable/actions/document-edit-symbolic.svg) | Provides the Adwaita document-edit symbol for the reference UI. |
| [assets/icons/hicolor/scalable/actions/edit-find-symbolic.svg](assets/icons/hicolor/scalable/actions/edit-find-symbolic.svg) | Provides the Adwaita find symbol for the reference UI. |
| [assets/icons/hicolor/scalable/actions/external-link-symbolic.svg](assets/icons/hicolor/scalable/actions/external-link-symbolic.svg) | Provides the GNOME Icon Development Kit external-link symbol. |
| [assets/icons/hicolor/scalable/actions/go-next-symbolic.svg](assets/icons/hicolor/scalable/actions/go-next-symbolic.svg) | Provides the Adwaita forward-navigation symbol. |
| [assets/icons/hicolor/scalable/actions/go-previous-symbolic.svg](assets/icons/hicolor/scalable/actions/go-previous-symbolic.svg) | Provides the Adwaita backward-navigation symbol. |
| [assets/icons/hicolor/scalable/actions/open-menu-symbolic.svg](assets/icons/hicolor/scalable/actions/open-menu-symbolic.svg) | Provides the Adwaita menu symbol. |
| [assets/icons/hicolor/scalable/actions/right-small-symbolic.svg](assets/icons/hicolor/scalable/actions/right-small-symbolic.svg) | Provides the GNOME Icon Development Kit small right arrow. |
| [assets/icons/hicolor/scalable/actions/search-folder-symbolic.svg](assets/icons/hicolor/scalable/actions/search-folder-symbolic.svg) | Provides the GNOME Icon Development Kit folder-search symbol. |
| [assets/icons/hicolor/scalable/apps/de.leopoldluley.Clapgrep.svg](assets/icons/hicolor/scalable/apps/de.leopoldluley.Clapgrep.svg) | Supplies the standard Clapgrep application icon. |
| [assets/icons/hicolor/scalable/apps/de.leopoldluley.Clapgrep.Devel.svg](assets/icons/hicolor/scalable/apps/de.leopoldluley.Clapgrep.Devel.svg) | Supplies the application icon for the Clapgrep development profile. |
| [assets/screenshot-1.png](assets/screenshot-1.png) | Shows the reference application’s desktop main window for its AppStream listing. |
| [assets/screenshot-3.png](assets/screenshot-3.png) | Shows the reference search interface in a mobile layout. |
| [assets/screenshot-4.png](assets/screenshot-4.png) | Shows the reference results in a mobile layout. |
| [locale/LINGUAS](locale/LINGUAS) | Lists the translation catalogs enabled for the GTK reference build. |
| [locale/POTFILES](locale/POTFILES) | Lists the sources from which gettext extracts the reference application’s messages. |
| [locale/de.leopoldluley.Clapgrep.Devel.pot](locale/de.leopoldluley.Clapgrep.Devel.pot) | Provides the gettext template of untranslated messages for the GTK application. |
| [locale/es.po](locale/es.po) | Contains the inherited Spanish GTK translations and translator credits. |
| [locale/meson.build](locale/meson.build) | Configures gettext translation targets and the project’s message-extraction keywords. |
| [build-aux/de.leopoldluley.Clapgrep.CI.json](build-aux/de.leopoldluley.Clapgrep.CI.json) | Defines the Flatpak environment used to run the inherited CI commands. |
| [build-aux/de.leopoldluley.Clapgrep.Devel.json](build-aux/de.leopoldluley.Clapgrep.Devel.json) | Defines the installable development Flatpak and its Meson development profile. |
| [build-aux/fun.sh](build-aux/fun.sh) | Runs a requested command in the reference Flatpak build environment. |
