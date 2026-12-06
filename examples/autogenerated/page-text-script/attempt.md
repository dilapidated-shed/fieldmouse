# Run a small inline page script in Field Mouse

The first browser-facing operation is setting an identified element's text at
load time. A reader supplies a list of IDs it already knows and the exact
classic JavaScript source. A successful result lists the final text for each
element the script touched. The reader owns the actual application of that
result.

`evaluate_page_script` accepts `List Text` and `Text` and returns
`Either Text (List (Text, Text))`. The parser represents string literals and
references to string constants as text pieces. Statements can define a string
constant or request a `textContent` update. The evaluator resolves only those
pieces and stages updates in pure values. A missing ID or later malformed
statement yields an error with no update list. Repeated writes keep one entry
with the final value. A replacement is plain text, including angle brackets.

This is an explicit embedded entry point. It uses the existing source tokenizer
with conventional string and comment checks. It has finite source, element ID,
and text sizes. No command host, browser callback, or runtime service is needed.
The full language's shell, file, and process capabilities cannot be expressed as
page statements.

## Host checks

The source is based on Field Mouse `1b18318de1a69991d080df4ea9625a21da9b1cd7`.
The host used Idriç `2bce7677f513d711875e978bd6f5ad28b9e54d58` and Chez 10.4.1.
With the compiler's matching `IDRIS2_PREFIX` and Chez on `PATH`, run:

```text
idris2 --build fieldmouse.ipkg
idris2 --build tests.ipkg
build/exec/fieldmouse-tests
sh examples/sample-code/check.sh
node tests/acceptance.mjs
```

Both package builds passed. The 107 language assertions include 15 page-script
checks for plain text, final write order, absent IDs, malformed source, lexical
errors, limits, and refusal of command effects. All five published examples and
the existing host acceptance passed. No host compiler capability blocked the
slice. Android execution is a separate test of the reader calling this entry
point and painting the staged updates.
