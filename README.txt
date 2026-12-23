DOCUMENT TO HTML CONVERTER
==========================

A single-file tool that turns a Word document, Markdown or plain text into
simple, clean, CSS-free HTML that you can copy or download.

No installation and no internet connection needed. Everything runs in your
browser and nothing is uploaded anywhere.


HOW TO USE
----------
1. Open markdown_to_html_converter.html in Chrome, Edge, Firefox or Safari.
2. Add your content, either way:
   - Click "Upload file" (or drag a file onto the left panel).
     Supported: .docx, .md, .markdown, .txt
   - Or paste text / Markdown into the left panel.
3. Check the result on the right:
   - "Preview" shows how it looks.
   - "HTML code" shows the generated HTML.
4. Click "Copy HTML" or "Download .html".

Old .doc files are not supported. Open them in Word and Save As .docx first.


WHAT IS KEPT FROM YOUR DOCUMENT
-------------------------------
- Headings, paragraphs, bold, italic, strikethrough, links
- Bullet lists and nested lists
- Numbered lists (1. 2. 3.)
- Lettered lists (a. b. c.) and roman lists (i. ii. iii.) keep their format
  and are output as <ol type="a"> / <ol type="i">
- Tables
- Numbering keeps counting across a table
  (item 4, table, item 5, 6 ... does not restart at 1)
- Typed markers such as "a." / "b." / "1." are recognised as lists too
- Heading markers typed in a document, e.g. "Some title <h2>", become headings

Images are not included (the tool tells you how many were skipped).

Note: numbers and letters follow the position in the list. If the source
document has a typo (for example "3." typed twice), the output is numbered
in order instead.


OPTIONS (left panel)
--------------------
- Keep bold & italic     Turn off for plain text.
- Keep links             Turn off to output link text only.
- Wrap list items in <p> Puts each list item inside a paragraph tag.
- Auto-link plain URLs   Turns plain https:// addresses into links.
- Full HTML page         Wraps the output in <html><head><body> (no CSS).
- Match pasted spacing   Keeps line breaks, indents and blank lines as typed.


SAFETY
------
Output is sanitized: scripts are neutralised, and only http(s), mailto, tel,
anchor and relative links are allowed (javascript: links are removed).


FILES
-----
markdown_to_html_converter.html   The tool (open this)
README.txt                        This file
