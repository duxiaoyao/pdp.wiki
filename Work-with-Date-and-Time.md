## Time Standards
* accurate measure of time, calendar: sunrise & sunset, noon, full rotation of the earth around the sun  
* Universal Time (UT1): the successor of GMT (Greenwich Mean Time)  
* International Atomic Time (TAI): the most accurate and constant measure of the second  
* Coordinated Universal Time (UTC): allows for accurate measurement of time while introducing leap seconds to ensure that the time does not deviate from UT1 by more than 0.9 seconds.  
* Computer: hardware/BIOS clock, software/OS clock, POSIX time (seconds elapsed since the Unix epoch - January 1, 1970), NTP  
* Time zone & Daylight Saving Time (DST), wall clock/time  

## Best Practice  
* Always UTC Inside and make conversion at edges  
* Always use time zones. Don’t rely on implicit local time zones.  
* Use dateutil/pytz to handle time zones.  
* Always use UTC (at least non DST-aware time zones) when working with timestamps.  
* Remember that, for some time zones, a day is not always made of 24 hours.  
* Keep your time zone database up to date.  
* Always test your code against situations such as DST changes.  

## Libraries  
**datetime** - standard lib: datetime.isoformat, datetime.fromisoformat, timezone.utc; no need for any external libraries if only plain UTC is used  
**dateutil** (recommended over pytz): Multiple utilities to work with time   
**astropy**: Useful for astronomical times and working with leap seconds

## Ref
[How to work with dates and time with Python](https://opensource.com/article/17/5/understanding-datetime-python-primer)

