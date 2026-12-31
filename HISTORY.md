# History

## 0.3.4
- Backslashes in strings are now escaped by `to_str(quote_strs=True)` and `add_quotes()`, so strings containing backslashes and quotes survive being written and parsed again. Previously, a string ending in a backslash produced output that couldn't be parsed.
- `rmv_quotes()` now unescapes backslashes as well as quotes, using the same rules as the parser.
- Strings that merely start and end with a quote (such as a lone `"`) are no longer mistaken for already-quoted strings.
- Corrected the README examples of string quoting.

## 0.3.3
- Parsing an S-expression is about four times faster, and the parsed result uses about 45% less memory.
- `to_str()` is about three times faster.
- `search()` with a key path is about 40% faster.
- Results are unchanged.

## 0.3.2
- `to_str()` now formats the complete S-expression once instead of reformatting every nested level, making it about five times faster.
- Fixed stray spaces in `to_str()` output when `break_inc` is 2 or more. Output with the default settings is unchanged.

## 0.3.1
- Quotes within a quoted string are now escaped.

## 0.3.0
- Added Sexp method value for extracting the value from an S-expression with a single item of form (key, value). 

## 0.2.2
- Updated compatible Python versions to include 3.6.

## 0.2.1
- Updated compatible Python versions to include 3.7.

## 0.2.0
- Added Sexp method rmv_quotes for removing quotes from elements within S-expressions

## 0.1.0 (Initial Release)
- Initial release of simp_sexp
- Simple and lightweight S-expression parser
- Parse and manipulate S-expressions with an intuitive object-oriented interface
- Convert between string representations and Python data structures
- Nested expressions are handled automatically
- Pretty-printing support for readable output
- Advanced search capabilities for finding elements within complex S-expressions
- Support for quoted strings with proper escape handling
- Automatic type conversion for numbers
- Support for Python 3.8+