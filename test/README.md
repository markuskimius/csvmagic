# Test Files

The files in this directory contains sample comma-separated value (csv) files
against which to test [csvmagic] scripts.


## Running the Tests

`test.sh` runs the scripts found in the `PATH` against the files in this
directory and compares their output to the reference output in `ref`:

```sh
PATH="$PWD/../bin:$PATH" ./test.sh
```

A missing reference file is generated from the current output, so review any
newly generated file in `ref` before committing it.  The script requires bash 4
or later and exits with a non-zero status if any test fails.


## Files

- `empty.*`, `typical.*`, `complex.*` - general cases, including quoted fields
  with embedded delimiters, newlines, and quotes.  `complex.*` holds two tables.
- `quotes.*` - fields that contain double quotes without being quoted, mixed
  with quoted fields.
- `detect.*` - a quoted header with more commas than actual separators
  and a pair of escaped quotes.
- `regex.csv` - comma and semicolon separators with optional spaces, including
  the same characters inside quoted and multiline fields.
- `users.*`, `stocks.*`, `multiline.*`, `multitable.*` - examples used in the
  documentation.
- `fixmessages.*`, `diff-*` - FIX messages and row-to-row differences.

The extension tells the delimiter: comma (`csv`), pipe (`psv`), tab (`tsv`),
carrot (`rsv`), and SOH (`raw`).


## Credits

Sample FIX Messages in `fixmessages.*` are from
https://fixparser.targetcompid.com/


[csvmagic]: https://github.com/markuskimius/csvmagic

