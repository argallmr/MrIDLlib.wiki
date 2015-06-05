# Time Stamps

Say you want to generate a time stamp, taking into account different time zones and offsets from universal time. `MrTimeStamp` is what you need. You can also create a time stamp using keywords.

* [Current Time](#current-time)
* [Creating Time Stamps](#creating-time-stamps)

## Current Time

To obtain the current local time, with offset from UTC, 

```
IDL> print, MrTimeStamp()
2015-06-05T11:26:15-04:00
```

If am in the Eastern Daylight Time (EDT) zone, but want to know the time on the pacific coast (PST), or in any other time zone, I can specify the time zone in which I want the time returned.

```
;Current time EST
IDL> print, MrTimeStamp(TZ_OUT='EDT')
2015-06-05T12:54:27 EDT

;Current time PST
IDL> print, MrTimeStamp(TZ_OUT='PDT')
2015-06-05T09:54:45 PDT
```

I can also get the time stamp in UTC by setting the `/UTC` keywords.

```
IDL> print, MrTimeStamp(/UTC)
2015-06-05T16:55:56Z
```


## Creating Time Stamps

Say I have a past or future time that I want turned into a time stamp. I can simply provide the time pieces to `MrTimeStamp` and it will build one for me. By default, UTC is assumed, and a `'Z'` (zulu time) is appended to the time stamp.

```
tstamp = MrTimeStamp( YEAR   = 2015, $
                      MONTH  = 06,   $
                      DAY    = 05,   $
                      HOUR   = 11,   $
                      MINUTE = 26,   $
                      SECOND = 15 )

IDL> print, tstamp
2015-06-05T11:26:15Z
```

If I provide a time zone, it will be converted to an offset from UTC

```
tstamp = MrTimeStamp( YEAR      = 2015, $
                      MONTH     = 06,   $
                      DAY       = 05,   $
                      HOUR      = 11,   $
                      MINUTE    = 26,   $
                      SECOND    = 15,   $
                      TIME_ZONE = 'EDT' )

IDL> print, tstamp
2015-06-05T11:26:15-04:00
```

When an offset is provided, it will be appended to the string. In either case, if the `/UTC` keyword is also set, the time will be converted to UTC.

```
tstamp = MrTimeStamp( YEAR   = 2015, $
                      MONTH  =   06, $
                      DAY    =   05, $
                      HOUR   =   11, $
                      MINUTE =   26, $
                      SECOND =   15, $
                      OFFSET =   -4, $
                      /UTC )

IDL> print, tstamp
2015-06-05T15:26:15Z
```