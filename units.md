Provides IRC interface for the powerful Unix command line tool `units`, which allows to convert units and respective sizes, also do required calculations. The command being `=units <from> <to>`, where from is the size being converted and to the unit it being converted to. Both parts must not contain any spaces or if you wish to use spaces inside one of them then surround the to or from part with `""`. Example usages: 
* `=units 5kg lb` - returns `11.023113`
* `=units 1m+3cm inch` - returns `40.551181`, notice the need to use addition (+) to mark the length 1 meter and 3 cm
* `=units 10m/2s km/hr` - returns `18`, the units can be as complex as one wants and work throughout the calculation
* `=units 10^4s hr;min;s` - returns `2;46;40`, indicating that the result is 2 hours, 46 minutes and 40 seconds
* `=units m/s mph` - returns `2.2369363`, numerical values can be omitted to get the ratio of the units, i.e. same as converting 1m/s
* `=units yard` - returns `3 ft = 0.9144m`, second unit can be omitted to get a definition of a single unit
* `=units 8-3*5` - returns `-7`, it is possible to do just calculations without any units as well
