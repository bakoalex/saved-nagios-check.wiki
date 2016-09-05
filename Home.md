# Usage

## check-cisco.pl
* -H = Ip/Dns Name of the Switch
* -C = SNMP Community
* -t = Check type
*         temp    - Temperature
*         fan     - Fan Fail
*         ps      - Power Supply Fail
*         cpu     - CPU Load
*         mem     - Memory
*         module          - Module Health
*         freeint - Free eth interfaces for X days (-d)
*         int - Interface Operation Stat (use with -i or -o)
* -w = Warning Value
* -c = Critical Value
* -d = number of days that the ethernet interface hasn't change state, default is 14 (only for -t freeint)
* -i = Interface Name (only for -t int)
* -o = Interface OID (only for -t int)
