# MrTokens

The MrTokens set of tokens allows for parsing and automatic conversion of time segments. The table contains all tokens and their meanings. Examples of using the tokens are given below.

* [Table of Tokens](#table-of-tokens)
* [Matching Token Patterns](#matching-token-patterns)
* [Tokens & Regular Expressions](#tokens-and-regular-expressions)
* [Extracting Tokens](#extracting-tokens)

## Table of Tokens

| Token | Meaning | Example |
|-------|---------|---------|
| `'%Y'` | 4-digit year               | 2012, 2015, etc. |
| `'%y'` | 2-digit year               | 60 - 59 indicate years 1960 - 2059 |
| `'%M'` | Two-digit month            | 01 - 02 |
| `'%C'` | Calendar month             | January, February, etc. |
| `'%c'` | Abbreviated calendar month | Jan, Feb, etc. |
| `'%d'` | Day of month               | 01-31 |
| `'%D'` | Day of year                | 000-366 |
| `'%W'` | Week day                   | Monday, Tuesday, etc. |
| `'%w'` | Abbreviated week day       | Mon, Tue, etc. |
| `'%H'` | Hour on a 24 hour clock    | 00-24 |
| `'%h'` | Hour on a 12 hour clock    | 00-12 |
| `'%m'` | Minute                     | 00-59 |
| `'%S'` | Seconds                    | 00-60 |
| `'%f'` | Fraction of a second       | Decimal point followed by digits. |
| `'%z'` | Time Zone, abbreviated name | EST, CST, etc. |
| `'%o'` | Offset from UTC            | (+\|-)hh\[:mm\] (e.g. +00, +00:00, -01:30) |
| `'%1'` | Milli-seconds              | 000-999 |
| `'%2'` | Micro-seconds              | 000-999 |
| `'%3'` | Nano-seconds               | 000-999 |
| `'%4'` | Pico-seconds               | 000-999 |
| `'%A'` | A.M. or P.M. on a 12-hour clock | AM or PM |
| `'%?'` | A single, unknown character |
| `'\%'` | The "%" character |
| `'%('` | Text is copied verbatim from "%(" until "%)" |
| `'%)'` | Text is copied verbatim from "%(" until "%)" |

## Matching Token Patterns

`MrTokens_IsMatch` determines if a string can is represented by a particular token pattern. For the first example, we will use a standard ISO-8601 string

```
;Define an ISO-8601 string and its token pattern
time_string  = '2015-06-04T12:53:00Z'
time_pattern = '%Y-%M-%dT%H:%m:%S%z'

;Check if they are a match
IDL> print, MrTokens_IsMatch(time_string, token_pattern)
   1
```

And for the second example, we will use a more friendly time representation:

```
;Define a string with month and day names and its token pattern
time_string  = 'Thursday, June 04, 2015 at 10:55 AM'
time_pattern = '%W, %C %d, %Y at %h:%m %A'

;Check if they match
IDL>  print, MrTokens_IsMatch(, )
   1
```

## Tokens and Regular Expressions

MrTokens can be translated to regular expressions using `MrTokens_ToRegex`. Using the same two token patterns as in the previous example,

```
;An ISO-8601 string and its token pattern
IDL> print, MrTokens_ToRegex('%Y-%M-%dT%H:%m:%S%z')
   ([0-9]{4})-(0[0-9]|1[0-2])-([0-2][0-9]|3[0-1])T([0-1][0-9]|2[0-4]):([0-5][0-9]):([0-5][0-9]|60)(Z|AT|BT|NT|UT|[A-Z]{2}[0-9]|[A-Z]{3}|[A-Z]{4})

;A string with month and day names
IDL>  print, MrTokens_ToRegex('%W, %C %d, %Y at %h:%m %A')
   (Sunday|Monday|Tuesday|Wednesday|Thursday|Friday|Saturday), (January|February|March|April|May|June|July|August|September|October|November|December) ([0-2][0-9]|3[0-1]), ([0-9]{4}) at (0[0-9]|1[0-2]):([0-5][0-9]) (AM|PM)
```

## Extracting Tokens

If you want to extract tokens from a string, use the `MrTokens_Extract` function. With the `POSITIONS` keyword, it will tell you the position of each token within the string. The token returned does not have the token identifier `'%'` appended to it, but the positions will point to `'%'`, not the token itself.

```
;Extract tokens from the ISO-8601 pattern
theTokens = MrTokens_Extract('%Y-%M-%dT%H:%m:%S%z', POSITIONS=positions)

IDL> print, theTokens
Y M d H m S z
IDL> print, positions
0  3  6  9  12  15  17
```