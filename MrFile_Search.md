# Search for Files

[1]: https://github.com/argallmr/MrIDLlib/wiki/MrFIle_Finder
[2]: https://github.com/argallmr/MrIDLlib/wiki/MrTokens

`MrFile_Search` is a wrapper for [`MrFile_Finder`][1], allowing you to filter files by start time, end time, version numbers, and more. These tutorials will demonstrate the functionality of `MrFile_Search` and demonstrate the difference in search results when file names include both a start and end time or just a start time. Data files from Cluster (MMS) will be used in the former (latter) case to provide a practical demonstration.

* [MMS](#mms)
  * [Basic Search](#basic-search)
  * [Most Recent Version](#most-recent-version)
  * [Specific Version](#specific-version)
  * [Filter by Time Interval](#filter-by-time-interval)
    * [Start Time](#tstart)
      * [Closest Match](#closest-match-(1))
    * [End Time](#tend)
      * [Closest Match](#closest-match-(2))
  * Version Numbers
  * Time Orders

# MMS

Say you have a file and directory structure as follows:

```
directory = '/nfs/mmsa/sdc/mms4/edi/slow/l1a/efield/2015/04/'
fname     = 'mms4_edi_slow_l1a_efield_20150422_v0.1.0.cdf'
```

We need to replace parts of these with tokens recognized by the [MrTokens][2] functions in order to generalize the search.

```
directory = '/nfs/mmsa/sdc/mms%([1-4]%)/edi/slow/l1a/efield/%Y/%M/'
fname     = 'mms%([1-4]%)_edi_slow_l1a_efield_%Y%M%d_v*.cdf'
```

The `%(` and `%)` tokens will protect the regular expression `[1-4]` from being considered part of the directory and file names, while `%Y`, `%M`, and `%d`, represent year, month, and day. I have replaced the version number with the wildcard `'*'` to capture all available versions.

## Basic Search

To find all of the files, combine the directory and file names, then perform the search

```
;Form complete file path
file_pattern = filepath(fname, ROOT_DIR=directory)

;Search
files = MrFile_Search(file_pattern, NEWEST=0)

;Print results
IDL> print, count
         101
IDL> print, files ;8 of 101
/nfs/mmsa/sdc/mms1/edi/slow/l1a/efield/2015/04/mms1_edi_slow_l1a_efield_20150419_v0.0.0.cdf
/nfs/mmsa/sdc/mms1/edi/slow/l1a/efield/2015/05/mms1_edi_slow_l1a_efield_20150505_v0.4.0.cdf
/nfs/mmsa/sdc/mms2/edi/slow/l1a/efield/2015/04/mms2_edi_slow_l1a_efield_20150419_v0.0.0.cdf
/nfs/mmsa/sdc/mms2/edi/slow/l1a/efield/2015/05/mms2_edi_slow_l1a_efield_20150511_v0.5.1.cdf
/nfs/mmsa/sdc/mms3/edi/slow/l1a/efield/2015/04/mms3_edi_slow_l1a_efield_20150418_v0.0.0.cdf
/nfs/mmsa/sdc/mms3/edi/slow/l1a/efield/2015/05/mms3_edi_slow_l1a_efield_20150502_v0.2.0.cdf
/nfs/mmsa/sdc/mms4/edi/slow/l1a/efield/2015/05/mms4_edi_slow_l1a_efield_20150510_v0.5.0.cdf
/nfs/mmsa/sdc/mms4/edi/slow/l1a/efield/2015/05/mms4_edi_slow_l1a_efield_20150510_v0.5.1.cdf
```

Note that files from all 4 spacecraft over the 2 months of operations have been found. Note also, that there are also multiple versions of the same files. In the sections that follow, we will filter these results by version number and by time.

## Most Recent Version

For this search, we will select only the most recent version of each file, discarding older versions. This is done by setting the `/NEWEST` keyword (it is set by default; hence, setting `NEWEST=0` in the previous example. We set it here explicitly for the demo's sake).

```
;Search
files = MrFile_Search(file_pattern, /NEWEST, COUNT=count)

;Show results
IDL> print, count
          36
IDL> print, files ;show 2 of 36
/nfs/mmsa/sdc/mms4/edi/slow/l1a/efield/2015/05/mms4_edi_slow_l1a_efield_20150506_v0.5.0.cdf
/nfs/mmsa/sdc/mms4/edi/slow/l1a/efield/2015/05/mms4_edi_slow_l1a_efield_20150510_v0.5.1.cdf
```

Note 65 files, including `v0.5.0` from `2015-05-10`, have been excluded.

## Select Specific Version

Instead of selecting the newest version of each file (whatever the newest for that file may be), we will select the absolute newest version, `v0.5.1`.

```
;Search
files = MrFile_Search(file_pattern, VERSION='v0.5.1', COUNT=count)

;Show results
IDL> print, count
           4
IDL> print, files
/nfs/mmsa/sdc/mms2/edi/slow/l1a/efield/2015/05/mms2_edi_slow_l1a_efield_20150509_v0.5.1.cdf
/nfs/mmsa/sdc/mms2/edi/slow/l1a/efield/2015/05/mms2_edi_slow_l1a_efield_20150511_v0.5.1.cdf
/nfs/mmsa/sdc/mms3/edi/slow/l1a/efield/2015/05/mms3_edi_slow_l1a_efield_20150510_v0.5.1.cdf
/nfs/mmsa/sdc/mms4/edi/slow/l1a/efield/2015/05/mms4_edi_slow_l1a_efield_20150510_v0.5.1.cdf
```

Only 4 of the 36 unique files have been updated to the latest version. Time to call the data manager!


## Filter by Time Interval

MMS file names include a start-time, but not an end-time. This makes it difficult to filter precisely. Furthermore, the start time may include the year, month, day, hour minute, and second, or just the year, month, and day. I will demonstrate how to deal with all of these cases.

### Start Time

We can use the `TSTART` keyword to filter out files that do not include a start time. Because there is no end-time in the file name, however, there is no way to know when the files end. Thus, the search will return all files that start at or before `TSTART`, regardless of when they end.

Furthermore, in order to sort and compare times, they are converted from strings to integers. This means largest time elements (i.e. year) must be first and smallest (e.g. second) last. By default `TIMEORDER = `'%Y%M%d%H%m%S'` to reflect this; however, EDI files contains only year, month, and day, so we must change `TIMEORDER` to `'%Y%M%d'`. Note that any token pattern recognized by the [MrTokens][2] functions can be used, so long as the tokens are in descending time order.

Choosing `TSTART = '2015-04-24T10:00:00Z'`, we search for files:

```
files = MrFile_Search(file_pattern, $
                      COUNT     = count, $
                      TSTART    = '2015-04-24T10:00:00Z', $
                      TIMEORDER = '%Y%M%d')

;Show results for MMS1 only
IDL> print, count
          11
IDL> print, files   ;3 of 11
/nfs/mmsa/sdc/mms1/edi/slow/l1a/efield/2015/04/mms1_edi_slow_l1a_efield_20150419_v0.5.0.cdf
/nfs/mmsa/sdc/mms1/edi/slow/l1a/efield/2015/04/mms1_edi_slow_l1a_efield_20150421_v0.5.0.cdf
/nfs/mmsa/sdc/mms1/edi/slow/l1a/efield/2015/04/mms1_edi_slow_l1a_efield_20150424_v0.5.0.cdf
```

Note that the lack of time information in the file name caused all files on and before `2015-04-24` to be returned.

#### Closest Match (1)

To improve the time filter and prevent extra files from creeping into the results, use the `/CLOSEST` keyword. It will return only the closest match to the given value of `TSTART`.

```
files = MrFile_Search(file_pattern, /CLOSEST, $
                      COUNT     = count, $
                      TSTART    = '2015-04-24T10:00:00Z', $
                      TIMEORDER = '%Y%M%d')

;Show results for MMS1 only
IDL> print, count
           1
IDL> print, files
/nfs/mmsa/sdc/mms1/edi/slow/l1a/efield/2015/04/mms1_edi_slow_l1a_efield_20150424_v0.5.0.cdf
```

A side effect is that it cares only about time and treats all spacecraft the same. One would have to perform four searches -- one for each spacecraft -- in order to find a set of files for the same day.

### End Time

You can use the `TEND` keyword to specify the end of a data interval.

```
files = MrFile_Search(file_pattern, $
                      COUNT     = count, $
                      TSTART    = '2015-04-24T00:00:00Z', $
                      TEND      = '2015-04-25T23:59:59Z', $
                      TIMEORDER = '%Y%M%d')

;Show results for MMS1 only
IDL> print, count
          13
IDL> print, files
/nfs/mmsa/sdc/mms1/edi/slow/l1a/efield/2015/04/mms1_edi_slow_l1a_efield_20150419_v0.5.0.cdf
/nfs/mmsa/sdc/mms1/edi/slow/l1a/efield/2015/04/mms1_edi_slow_l1a_efield_20150421_v0.5.0.cdf
/nfs/mmsa/sdc/mms1/edi/slow/l1a/efield/2015/04/mms1_edi_slow_l1a_efield_20150424_v0.5.0.cdf
/nfs/mmsa/sdc/mms1/edi/slow/l1a/efield/2015/04/mms1_edi_slow_l1a_efield_20150425_v0.5.0.cdf
```

With file names that contain only a start time, `MrFile_Search` will find all files that start before `TEND`, regardless of the last time contained in the file. This is because the end time of the file is unknown. To fix this problem, we will use the `CLOSEST` keyword again.

#### Closest Match (2)

The `CLOSEST` keyword will find the file with start time closest to `TEND` -- exactly the same as `TSTART` does. If `TSTART` is also provided, those two files, and all files in between will be returned.

```
files = MrFile_Search(file_pattern, /CLOSEST, $
                      COUNT     = count, $
                      TSTART    = '2015-04-24T00:00:00Z', $
                      TEND      = '2015-04-25T23:59:59Z', $
                      TIMEORDER = '%Y%M%d')

;Show results
IDL> print, count
           2
IDL> print, files
/nfs/mmsa/sdc/mms1/edi/slow/l1a/efield/2015/04/mms1_edi_slow_l1a_efield_20150424_v0.5.0.cdf
/nfs/mmsa/sdc/mms1/edi/slow/l1a/efield/2015/04/mms1_edi_slow_l1a_efield_20150425_v0.5.0.cdf
```

If the times are repeated, as they are here because we have multiple spacecraft, the first file closest to `TSTART`, the first first file closest to `TEND`, and each file in between are selected. That means we captured files from only MMS1. To get multi-spacecraft results, change `file_pattern` so that files from a single spacecraft are found.