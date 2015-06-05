# Parsing Time

`MrTimeParser` can take any date-time string representable by MrTokens, parse it, and turn it into any other date-time string.

* [Parse](#parse)
* [Convert](#convert)
* [Common Time Formats](#common-time-formats)
  * [Table of Patterns](#table-of-patterns)

## Parse

Say we want to know the current time in order to archive some data or a file. IDL's `SysTime` function will return a string formed as `'Fri Jun  5 09:29:49 2015'`. For our purposes, we only want the hour, minute, and second, so parse the time elements from this string.

A note about `SysTime`: for days of the month between 1 and 9, it returns a 1-digit number with a leading space, `' 1'`. This will change how create our parsing string.

```
;Get the current time
time = SysTime()

;Check which format is required?
parse_str = '%w %c  %d %H:%m:%S %Y'
if ~MrTokens_IsMatch(time, parse_str) $
  then parse_str = '%w %c %d %H:%m:%S %Y'

;Parse the time
MrTimeParser, time, parse_str, $
              HOUR   = hour, $
              MINUTE = minute, $
              SECOND = second

;Show the results
IDL> help, hour, minute, second
HOUR            STRING    = '09'
MINUTE          STRING    = '29'
SECOND          STRING    = '49'
```

## Convert

We can also convert from one time format to another. Say we want the current time, but need to convert it to a CDF Epoch16 epoch time. The first step is to convert the results of `SysTime` to the format recognized by IDL's CDF_Parse_TT2000 function.

```
;Current time
time = SysTime()

;Current format
parse_str = '%w %c  %d %H:%m:%S %Y'
if ~MrTokens_IsMatch(time, parse_str) $
  then parse_str = '%w %c %d %H:%m:%S %Y'

;Desired format
tt2000_fmt = '%Y-%M-%dT%H:%m:%S.%1%2%3'

;Convert
MrTimeParser, time, parse_str, tt2000_fmt, tt2000_str

;Show the results
IDL> print, tt2000_str
2015-06-05T09:49:53.000000000

;Convert to CDF_TIME_TT2000 format
tt2000 = cdf_parse_tt2000(tt2000_str)

;Show the TT2000 time
IDL> print, tt2000
    486769860184000000
```

## Common Time Formats
Some time formats are more common than others. To these I gave an index so that you do not have to type the token patterns over and over again. Each pattern is given in the table below, and to show the power of `MrTimeParser`, I will convert a single time into each of standard patterns.

```
;Pick a time and represent it by a token pattern
timeIn    = '19-March-2014 23:26:31.12'
patternIn = '%d-%C-%Y %H:%m:%S.%1'

;Convert this time to each of the indexed token patterns
timeOut   = strarr(32)
for i = 0, 31 do begin
    MrTimeParser, timeIn, patternIn, i+1, tOut
    timeOut[i] = tOut
endfor

;Print the results
IDL> print, timeOut
    2014-03-19T23:26:31Z
    19-Mar-2014 23:26:31.12
    19-Mar-2014 23:26:31.12.000.000.000
    2014-03-19T23:26:31.12000000
    19 Mar 2014
    19 Mar 2014 23:26:31
    19 Mar 2014 23h 26m 31s
    19 March 2014
    19 March 2014 23:26:31
    19 March 2014 23h 26m 31s
    Mar 19, 2014
    Mar 19, 2014 23:26:31
    Mar 19, 2014 23h 26m 31s
    Mar 19, 2014
    March 19, 2014 23:26:31
    March 19, 2014 23h 26m 31s
    March 19, 2014 23:26:31
    2014-078
    2014-078 23:26:31
    2014-078 23h 26m 31s
    078-2014
    078-2014 23:26:31
    078-2014 23h 26m 31s
    20140319
    19032014
    03192014
    Friday, March 19, 2014
    Friday, March 19, 2014 23:26:31
    Friday, March 19, 2014 23h 26m 31s
    Fri, Mar 19, 2014
    Fri, Mar 19, 2014 23:26:31
    Fri, Mar 19, 2014 23h 26m 31s
```

### Table of Patterns

| Index | Pattern | Format |
|-------|---------|--------|
|  1 | '%Y-%M-%dT%H:%m:%SZ'            | ISO-8601:        1951-01-09T08:21:10Z
|  2 | '%d-%c-%Y %H:%m:%S.%1'          | CDF_EPOCH:       09-Jan-1951 08:21:10.000
|  3 | '%d-%c-%Y %H:%m:%S.%1.%2.%3.%4' | CDF_EPOCH16:     09-Jan-1951 08:21:10.000.000.000.000
|  4 | '%Y-%M-%dT%H:%m:%S.%1%2%3'      | CDF_TIME_TT2000: 1951-01-09T08:21:10.000000000
|  5 | '%d %c %Y'                      | 09 Jan 1951
|  6 | '%d %c %Y %H:%m:%S'             | 09 Jan 1951 08:21:10
|  7 | '%d %c %Y %Hh %mm %Ss'          | 09 Jan 1951 08h 21m 10s
|  8 | '%d %C %Y'                      | 09 January 1951
|  9 | '%d %C %Y %H:%m:%S'             | 09 January 1951 08:21:10
| 10 | '%d %C %Y %Hh %mm %Ss'          | 09 January 1951 08h 21m 10s
| 11 | '%c %d, %Y'                     | Jan 09, 1951
| 12 | '%c %d, %Y %H:%m:%S'            | Jan 09, 1951 08:21:10
| 13 | '%c %d, %Y %Hh %mm %Ss'         | Jan 09, 1951 08h 21m 10s
| 14 | '%c %d, %Y'                     | Jan 09, 1951
| 15 | '%C %d, %Y %H:%m:%S'            | January 09, 1951 08:21:10
| 16 | '%C %d, %Y %Hh %mm %Ss'         | January 09, 1951 08h 21m 10s
| 17 | '%C %d, %Y %H:%m:%S'            | January 09, 1951 08:21:10
| 18 | '%Y-%D'                         | 1951-009
| 19 | '%Y-%D %H:%m:%S'                | 1951-009 08:21:10
| 20 | '%Y-%D %Hh %mm %Ss'             | 1951-009 08h 21m 10s
| 21 | '%D-%Y'                         | 009-1951
| 22 | '%D-%Y %H:%m:%S'                | 009-1951 08:21:10
| 23 | '%D-%Y %Hh %mm %Ss'             | 009-1951 08h 21m 10s
| 24 | '%Y%M%d'                        | 19510109
| 25 | '%d%M%Y'                        | 09011951
| 26 | '%M%d%Y'                        | 01091951
| 27 | '%W, %C %d, %Y'                 | Tuesday, January 09, 1951
| 28 | '%W, %C %d, %Y %H:%m:%S'        | Tuesday, January 09, 1951 08:21:10
| 29 | '%W, %C %d, %Y %Hh %mm %Ss'     | Tuesday, January 09, 1951 08h 21m 10s
| 30 | '%w, %c %d, %Y'                 | Tue, Jan 09, 1951
| 31 | '%w, %c %d, %Y %H:%m:%S'        | Tue, Jan 09, 1951 08:21:10
| 32 | '%w, %c %d, %Y %Hh %mm %Ss'     | Tue, Jan 09, 1951 08h 21m 10s