Tutorial: [Regular Expressions (Regex) Tutorial: How to Match Any Pattern of Text](https://www.youtube.com/watch?v=sa-TUpSx1JA)

A **regular expression** defines a search pattern for strings. The abbreviation for regular expression is **regex**. The search pattern can be anything from a simple character, a fixed string or a complex expression containing special characters describing the pattern. The pattern defined by the regex may match one or several times or not at all for a given string.

**Regular expressions can be used to search, edit and manipulate text.**

Note that
* regular expressions are case-sensitive. Searching `BKANJBWA` for `abc` won't return any matches.
* pattern `.` matches any character except new line. Searching `Poo` with `.` matches `Poo`; it's because dot is a special character. If you wanted to seach for a dot, then you would have to precede it with an escape character (`\`) like this `\.`.
* All of the characters that need to be escaped like the dot are: `.[{()}]\$|?*+` Note that if you want to search for backslash (`\`), you have to escape itself: `\\`

Types of characters that we can match are:
```
.        - any character except new line
\d       - digit (0-9)
\D       - not a digit (0-9)
\w       - word character (a-z, A-Z, 0-9, _)
\W       - not a word character
\s       - whitespace (space, tab, newline)
\S       - not whitespace

\b       - word boundary
\B       - not a word boundary
\
```