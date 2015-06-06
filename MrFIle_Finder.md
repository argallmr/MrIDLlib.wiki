# Finding Files

[1]: https://github.com/argallmr/MrIDLlib/wiki/MrTokens

`MrFile_Finder` is a recursive search function. It recurses along time elements in a directory structure using [MrTokens][1].

* [Using Tokens](#represent-file-path-with-tokens)
* [Search](#search)

## Represent File Path with Tokens

Let's say you have a directory structure like this

```
/Users/argall/Documents/Work/Data/RBSP/Ephemeris/A/2013/11/
```

with file names of the form

```
rbspa_def_MagEphem_TS04D_20131101_v1.0.0.h5
rbspb_def_MagEphem_TS04D_20131101_v1.0.0.h5
```

extending through several days, months, or years. To search for these files, we can replace the year, month, and day components of the directory and file names with [MrTokens][1]. We can even replace `rbspa` and `rbspb` with tokens to make sure we get files from both spacecraft.

```
;Directory structure with MrTokens
directory = '/Users/argall/Documents/Work/Data/RBSP/Ephemeris/%((A|B)%)/%Y/%M/'

;File names with MrTokens
filename = 'rbsp%((a|b)%)_def_MagEphem_TS04D_20131101_v*.h5'
```

The `%Y`, `%M`, and `%d` tokens will find the year, month, and day, respectively. Substituting the file version with the wildcard `'*'` will ensure we capture all versions, and the `%(` and `%)` tokens protect the regular expressions `(A|B)` and `(a|b)` from being considered as part of the file name.

## Search

Now, perform the search with these strings

```
;Combine the directory and file names
file_pattern = filepath(filename, ROOT_DIR=directory)

;Search for the files
files = MrFile_Finder(file_pattern, COUNT=count)

;Show a subset of the results:
IDL> print, count
IDL> print, count
         122
IDL> print, files   ;Show 8 of 122
/Users/argall/Documents/Work/Data/RBSP/Ephemeris/A/2013/11/rbspa_def_MagEphem_TS04D_20131101_v1.0.0.h5
/Users/argall/Documents/Work/Data/RBSP/Ephemeris/A/2013/11/rbspa_def_MagEphem_TS04D_20131102_v1.0.0.h5
/Users/argall/Documents/Work/Data/RBSP/Ephemeris/A/2013/12/rbspa_def_MagEphem_TS04D_20131201_v1.0.0.h5
/Users/argall/Documents/Work/Data/RBSP/Ephemeris/A/2013/12/rbspa_def_MagEphem_TS04D_20131202_v1.0.0.h5
/Users/argall/Documents/Work/Data/RBSP/Ephemeris/B/2013/11/rbspb_def_MagEphem_TS04D_20131101_v1.0.0.h5
/Users/argall/Documents/Work/Data/RBSP/Ephemeris/B/2013/11/rbspb_def_MagEphem_TS04D_20131102_v1.0.0.h5
/Users/argall/Documents/Work/Data/RBSP/Ephemeris/B/2013/12/rbspb_def_MagEphem_TS04D_20131201_v1.0.0.h5
/Users/argall/Documents/Work/Data/RBSP/Ephemeris/B/2013/12/rbspb_def_MagEphem_TS04D_20131202_v1.0.0.h5